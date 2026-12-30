# 开启 kubelet serverTLSBootstrap

## 1. 前置检查

```bash
# 查看集群节点
kubectl get nodes -o wide

# 在节点上确认 kubelet 启动参数包含 --config-dir
cat /etc/kubernetes/kubelet | grep -E -- '--config-dir|--cert-dir'
```

kubelet 启动参数需包含 `--config-dir=/etc/kubernetes/kubelet.conf.d`（1.30及以上版本默认已有）。

## 2. 部署 kubelet-csr-approver

> 这里使用开源项目<https://github.com/postfinance/kubelet-csr-approver>

用于自动审批 kubelet 服务端证书 CSR。保存为 `kubelet-csr-approver.yaml` 并执行 `kubectl apply -f kubelet-csr-approver.yaml`：

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: kubelet-csr-approver
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubelet-csr-approver
rules:
- apiGroups:
  - certificates.k8s.io
  resources:
  - certificatesigningrequests
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - coordination.k8s.io
  resources:
  - leases
  verbs:
  - create
  - get
  - update
- apiGroups:
  - certificates.k8s.io
  resources:
  - certificatesigningrequests/approval
  verbs:
  - update
- apiGroups:
  - certificates.k8s.io
  resourceNames:
  - kubernetes.io/kubelet-serving
  resources:
  - signers
  verbs:
  - approve
- apiGroups:
  - ""
  resources:
  - events
  verbs:
  - create
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubelet-csr-approver
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kubelet-csr-approver
subjects:
- kind: ServiceAccount
  name: kubelet-csr-approver
  namespace: kube-system
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubelet-csr-approver
  namespace: kube-system
spec:
  replicas: 2
  selector:
    matchLabels:
      app: kubelet-csr-approver
  template:
    metadata:
      annotations:
        prometheus.io/port: "8080"
        prometheus.io/scrape: "true"
      labels:
        app: kubelet-csr-approver
    spec:
      serviceAccountName: kubelet-csr-approver
      containers:
      - name: kubelet-csr-approver
        # image: postfinance/kubelet-csr-approver:v1.2.9 # 无法下载则使用uhub加速然后替换加速后的地址,下面为使用uk8s测试使用的镜像
        image: uhub.service.ucloud.cn/uk8stest/kubelet-csr-approver:v1.2.9 
        args:
        - -metrics-bind-address
        - ":8080"
        - -health-probe-bind-address
        - ":8081"
        - -leader-election
        env:
        - name: PROVIDER_REGEX
          value: '^10\.60\.[0-9]+\.[0-9]+$' # 按节点 vpc 网段调整
        - name: PROVIDER_IP_PREFIXES
          value: "10.60.0.0/16" # 填写节点所在 VPC 网段
        - name: MAX_EXPIRATION_SEC
          value: "31622400"
        resources:
          requests:
            cpu: 10m
            memory: 32Mi
          limits:
            cpu: 500m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8081
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/control-plane
        operator: Equal
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
        operator: Equal
```

需按集群实际情况调整：

- `PROVIDER_IP_PREFIXES`：节点 IP 所在网段（CIDR），如 `10.60.0.0/16`；
- `PROVIDER_REGEX`：节点名匹配的正则，如 `^10\.60\.[0-9]+\.[0-9]+$`。

> 注意：
>
> - 不配置时组件仍可正常运行，但限制会失效：`PROVIDER_REGEX` 默认 `.*`（不限制 SAN DNS 名），
>   `PROVIDER_IP_PREFIXES` 默认 `0.0.0.0/0,::/0`（不限制 IP），此时任何节点都可以获得任意 IP 的 serving 证书，
>   生产环境务必按实际网段配置；
> - 不要将变量显式设置为空字符串，组件会因解析失败直接退出；

确认部署成功：

```bash
kubectl -n kube-system get pods -l app=kubelet-csr-approver
```

## 3. 节点开启 serverTLSBootstrap

在每台节点上以 root 执行（建议先单节点验证）：

```bash
cat > /etc/kubernetes/kubelet.conf.d/99-server-tls.conf <<'EOF'
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
serverTLSBootstrap: true
rotateCertificates: true
EOF

systemctl restart kubelet
systemctl status kubelet --no-pager
```

### 3.1 节点池配置开启 serverTLSBootstrap

> 对于新增的节点可以在节点池中配置自定义脚本来实现

- 新增节点池，或者更新已有的节点池下面添加开启脚本

![](../images/administercluster/server_tls_bootstrap.png)

## 4. 验证

```bash
# CSR 应为 Approved,Issued
kubectl get csr | grep kubelet-serving

# 配置已生效
kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" | grep -E 'serverTLSBootstrap|rotateCertificates'

# apiserver 访问 kubelet 正常，返回 ok
kubectl get --raw "/api/v1/nodes/<node>/proxy/healthz"

# 节点上确认证书由集群 CA 签发
openssl x509 -in /etc/kubernetes/ssl/kubelet-server-current.pem -noout -subject -issuer -ext subjectAltName
```

如未部署 kubelet-csr-approver，需手动审批 CSR：

```bash
kubectl get csr | grep kubelet-serving
kubectl certificate approve <csr-name>
```

## 5. 开启 apiserver 校验 kubelet 证书

在所有节点证书切换完成后，在每台 master 上轮流执行(建议业务低峰期)：

```bash
sed -i '/--kubelet-client-key=/a\                --kubelet-certificate-authority=/etc/kubernetes/ssl/ca.pem \\' /etc/kubernetes/apiserver
systemctl restart kube-apiserver
```

验证 apiserver 正常：

```bash
kubectl get --raw "/api/v1/nodes/<node>/proxy/healthz"   # 返回 ok
kubectl get --raw /readyz
```

回滚：

```bash
sed -i '/--kubelet-certificate-authority=/d' /etc/kubernetes/apiserver
systemctl restart kube-apiserver
```

## 6. 回滚

```bash
rm -f /etc/kubernetes/kubelet.conf.d/99-server-tls.conf
systemctl restart kubelet
```

回滚节点前，需先执行第5节中的回滚步骤，移除 apiserver 的 `--kubelet-certificate-authority` 参数并重启 apiserver。

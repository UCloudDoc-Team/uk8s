# ALB Ingress

> ALB Ingress 是使用 UCloud ALB 实现 [K8s Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)，得益于 UCloud ALB 超高的性能，您的服务可以具备大规模应用层流量处理能力。

## 原理

在 Nginx Ingress 模型中，所有的 Ingress 都使用 Nginx Controller SVC 绑定的 LB 作为流量入口，再通过 Nginx 的7层路由发送到对应的后端。

与 Nginx Ingress 不同，在 ALB Ingress 模型中，一个 Ingress 对象对应一个 ALB，流量从 ALB 通过转发规则直接路由到对应的后端 Pod IP。

![ALB](../../images/ingress/alb.png)

## 安装

> UK8S 1.19以上版本支持，建议1.30以上

* 控制台 --> 插件 --> ALB Ingress 插件

![enable_loadbalancer_controller](../../images/ingress/enable_loadbalancer_controller.png)

关于设置默认 IngressClass，参考 [Ingress 概述](README.md#设置默认-ingressclass)

## 使用

### 控制台表单

* 在 服务 --> Ingress 页面中点击表单添加

![alt text](../../images/ingress/add_alb_ingress-1.png)

* 在 IngressClass 中选择 ALB

![alt text](../../images/ingress/add_alb_ingress-2.png)

* 选择 ALB 之后会出现 ALB 专属配置表单，根据实际的业务情况配置即可，部分配置创建之后无法修改

![alt text](../../images/ingress/add_alb_ingress-3.png)

### 使用 YAML

* 下面的例子是一个使用 UCloud SSL 证书部署2个服务，端口为 HTTP 80和 HTTPS 443
* ALB Ingress 大部分配置是通过注解完成的，详情可以查看[注解参数说明](#注解参数说明)和[所有功能完整的例子](#所有功能完整的例子)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-app-ingress
  labels:
    uk8s: ingress-test
  annotations:
    # LB 类型，outer 公网，inner 内网，默认公网，如果只使用内网 LB 请解除下面的注释
    alb.ingress.kubernetes.io/load-balancer-type: 'outer'
    # 监听端口
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    # 第一个为默认证书，多个使用逗号隔开，且默认证书不可从其他证书中切换
    alb.ingress.kubernetes.io/certificates: 'ssl-xxx'
    # 使用多个证书时解除下面的注释
    # alb.ingress.kubernetes.io/certificates: 'ssl-xxx,ssl-yyy'
spec:
  ingressClassName: alb
  defaultBackend:
    service:
      name: demo-app-1-svc
      port:
        number: 80
  rules:
    - host: demo-app.example.com
      http:
        paths:
          - path: /demo-app-1
            pathType: Prefix
            backend:
              service:
                name: demo-app-1-svc
                port:
                  number: 80
          - path: /demo-app-2
            pathType: Prefix
            backend:
              service:
                name: demo-app-2-svc
                port:
                  number: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app-1
  labels:
    app:  demo-app-1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app-1
  template:
    metadata:
      labels:
        app: demo-app-1
    spec:
      containers:
        - name: demo-app-1
          image: uhub.service.ucloud.cn/jenkins_k8s_cicd/echo_nginx:v11
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app-1-svc
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
  selector:
    app: demo-app-1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app-2
  labels:
    app:  demo-app-2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: demo-app-2
  template:
    metadata:
      labels:
        app: demo-app-2
    spec:
      containers:
        - name: demo-app-2
          image: uhub.service.ucloud.cn/jenkins_k8s_cicd/echo_nginx:v11
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app-2-svc
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
  selector:
    app: demo-app-2
```

### Pod Readiness Gate

UCloud ALB Ingress Controller 支持 [pod-readiness-gate](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-readiness-gate)，用于通知 Pod 已经注册到 ALB 中并可以正常接受流量。

> 每个 Listener 一个 ReadinessGate

* 在需要开启的 NS 上加上下面的标签

```shell
kubectl label ns <ns> alb.k8s.ucloud/pod-readiness-gate-inject=enabled
```

* 开启后可以看到 READINESS GATES 有标签

```shell
kubectl get po -o wide
NAME                          READY   STATUS    RESTARTS   AGE     IP              NODE            NOMINATED NODE   READINESS GATES
demo-app-1-7d8dc8f966-7bgmh   1/1     Running   0          5s      10.60.103.142   10.60.247.141   <none>           0/2
demo-app-1-7d8dc8f966-t2ggq   1/1     Running   0          5s      10.60.201.32    10.60.57.16     <none>           0/2
demo-app-2-d98469768-gvl5b    1/1     Running   0          5s      10.60.114.222   10.60.247.141   <none>           0/2
demo-app-2-d98469768-mpln4    1/1     Running   0          5s      10.60.41.90     10.60.96.249    <none>           0/2
demo-app-2-d98469768-t2tpp    1/1     Running   0          5s      10.60.64.103    10.60.57.16     <none>           0/2
```

* 稍等片刻 ALB 监控检测都通过之后则全部满足

```shell
❯ kubectl get po -o wide
NAME                          READY   STATUS    RESTARTS   AGE     IP              NODE            NOMINATED NODE   READINESS GATES
demo-app-1-7d8dc8f966-7bgmh   1/1     Running   0          51s     10.60.103.142   10.60.247.141   <none>           2/2
demo-app-1-7d8dc8f966-t2ggq   1/1     Running   0          51s     10.60.201.32    10.60.57.16     <none>           2/2
demo-app-2-d98469768-gvl5b    1/1     Running   0          51s     10.60.114.222   10.60.247.141   <none>           2/2
demo-app-2-d98469768-mpln4    1/1     Running   0          51s     10.60.41.90     10.60.96.249    <none>           2/2
demo-app-2-d98469768-t2tpp    1/1     Running   0          51s     10.60.64.103    10.60.57.16     <none>           2/2
```

* 如果 NS 开启了 Readiness Gate，但是某个工作负载不想开启则使用下面的标签

```shell
kubectl label deployment alb.k8s.ucloud/pod-readiness-gate-inject=disabled
```

### IPv6 双栈

ALB Ingress 支持为 ALB 开启 IPv4/IPv6 双栈，开启后 ALB 在原有 IPv4 地址的基础上额外分配一个 IPv6 地址，客户端可以通过 IPv6 访问服务。

> 双栈仅作用于 ALB 的访问地址（VIP），ALB 转发到后端 Pod 时仍使用 IPv4，集群和 Pod 无需开启 IPv6。

* 通过注解 `alb.ingress.kubernetes.io/ip-version: 'dualstack'` 开启双栈，创建时和创建后均可设置
* 公网 ALB（`load-balancer-type` 为 `outer`）开启双栈时，会自动开通 IPv6 公网访问：
  * 使用集群所在 VPC 的 IPv6 网关，VPC 中没有 IPv6 网关时会自动创建（一个 VPC 只能有一个 IPv6 网关，删除 Ingress 时不会删除 IPv6 网关）
  * 为 ALB 的 IPv6 地址开通公网带宽，可通过 `ipv6-bandwidth`、`ipv6-chargetype`、`ipv6-quantity` 注解配置
* 内网 ALB（`load-balancer-type` 为 `inner`）开启双栈时，只分配 IPv6 内网地址，不开通 IPv6 公网访问；从公网切换为内网时会释放 IPv6 公网带宽

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-app-ingress
  annotations:
    alb.ingress.kubernetes.io/load-balancer-type: 'outer'
    # 开启 IPv4/IPv6 双栈
    alb.ingress.kubernetes.io/ip-version: 'dualstack'
    # IPv6 公网带宽，单位 Mbps，范围 [1, 2000]，默认 2
    alb.ingress.kubernetes.io/ipv6-bandwidth: '10'
    # IPv6 公网带宽付费模式，默认 dynamic（按时付费）
    alb.ingress.kubernetes.io/ipv6-chargetype: 'dynamic'
spec:
  ingressClassName: alb
  defaultBackend:
    service:
      name: demo-app-1-svc
      port:
        number: 80
```

* 创建成功后，Ingress 的 ADDRESS 中会同时包含 IPv4 和 IPv6 地址

```shell
kubectl get ingress demo-app-ingress
NAME               CLASS   HOSTS   ADDRESS                              PORTS   AGE
demo-app-ingress   alb     *       106.75.x.x,2002:xxxx:xxxx::xxxx      80      2m
```

> ⚠️注意：
>
> * `ipv6-bandwidth` 创建后可修改；`ipv6-chargetype` 和 `ipv6-quantity` 只在开通 IPv6 公网带宽时生效，之后修改不会变更已有带宽。
> * `ipv6-bandwidth` 超出 [1, 2000] 范围、`ipv6-quantity` 小于 1 时使用默认值。
> * 将 `ip-version` 从 `dualstack` 改为 `ipv4`（或删除该注解）会回收 ALB 的 IPv6 地址并释放其公网带宽；再改回 `dualstack` 会分配新的 IPv6 地址，原 IPv6 地址不再可用，请同步更新 DNS 等配置。

### 所有功能完整的例子

```yaml
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-app-ingress
  labels:
    uk8s: ingress-test
  annotations:
    # LB 类型，outer 公网，inner 内网，默认公网，如果只使用内网 LB 请解除下面的注释
    alb.ingress.kubernetes.io/load-balancer-type: 'outer'
    # 监听端口
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    # 第一个为默认证书，多个使用逗号隔开，且默认证书不可从其他证书中切换
    alb.ingress.kubernetes.io/certificates: 'ssl-xxx'
    # 使用多个证书时解除下面的注释
    # alb.ingress.kubernetes.io/certificates: 'ssl-xxx,ssl-yyy'

    # 子网 ID 默认：集群所在的子网
    # alb.ingress.kubernetes.io/subnet-id: 'subnet-xxx'

    # LB 付费模式 默认：month
    # month（按月付费）；year（按年付费）；dynamic（按时付费）
    # alb.ingress.kubernetes.io/load-balancer-chargetype 'month'
    # LB 付费时长 默认：1 chargetype 为 dynamic 时无需填写
    # alb.ingress.kubernetes.io/load-balancer-quantity: '1'

    # LB 使用按时付费模式示例
    # alb.ingress.kubernetes.io/load-balancer-chargetype: 'dynamic'

    # EIP 计费模式 默认：bandwidth 支持 traffic（流量计费）、bandwidth（带宽计费）、sharebandwidth（共享带宽）
    # alb.ingress.kubernetes.io/eip-paymode: 'bandwidth'
    # EIP 共享带宽 ID 仅在 eip-paymode 为 sharebandwidth 时生效
    # alb.ingress.kubernetes.io/eip-sharebandwidthid: '<共享带宽id>'
    # EIP 外网带宽 默认：2，单位为 Mbps。共享带宽模式下无需指定，或者配置为0；流量计费模式下，该参数为流量计费 EIP 带宽上限
    # alb.ingress.kubernetes.io/eip-bandwidth: '2'
    # 付费模式 默认：month  支持 month（按月付费）、year（按年付费）、dynamic（按时付费）
    # alb.ingress.kubernetes.io/eip-chargetype: 'month'
    # EIP 付费时长 默认：1 chargetype 为 dynamic 时无需填写
    # alb.ingress.kubernetes.io/eip-quantity: '1'
    # EIP 弹性 IP 线路 默认：BGP/International
    # 国际线路：International；BGP 线路：Bgp；精品 BGP：BGPPro；电信：Telecom
    # 默认值根据所处地域决定（华北（北京2）、上海、华南（广州）、华北（乌兰察布）为 BGP，其他地域为 International）
    # alb.ingress.kubernetes.io/eip-operator-name: 'BGP'

    # 外网带宽计费，以下是 10Mbps 包月的配置示例
    # alb.ingress.kubernetes.io/eip-paymode: 'bandwidth'
    # alb.ingress.kubernetes.io/eip-bandwidth: '10'
    # alb.ingress.kubernetes.io/eip-chargetype: 'month'
    # alb.ingress.kubernetes.io/eip-quantity: '1'

    # 外网流量计费，以下是 300Mbps 带宽上限，按时付费
    # alb.ingress.kubernetes.io/eip-paymode: 'traffic'
    # alb.ingress.kubernetes.io/eip-bandwidth: '300'
    # alb.ingress.kubernetes.io/eip-chargetype: 'dynamic'
    # alb.ingress.kubernetes.io/eip-quantity: '1'

    # 外网共享带宽，以下是使用共享带宽计费的配置示例
    # alb.ingress.kubernetes.io/eip-paymode: 'sharebandwidth'
    # alb.ingress.kubernetes.io/eip-sharebandwidthid: 'bwshare-xxx'

    # LB 的 IP 协议版本 默认：ipv4 支持 ipv4、dualstack（IPv4/IPv6 双栈）
    # 双栈时 LB 额外分配 IPv6 地址，后端仍为 IPv4；load-balancer-type 为 outer 时同时开通 IPv6 公网访问
    # 注意：从 dualstack 改为 ipv4 会回收 IPv6 地址并释放其公网带宽，再改回 dualstack 会分配新的 IPv6 地址
    # alb.ingress.kubernetes.io/ip-version: 'dualstack'
    # IPv6 公网带宽 默认：2，单位为 Mbps，范围 [1, 2000]
    # alb.ingress.kubernetes.io/ipv6-bandwidth: '2'
    # IPv6 公网带宽付费模式 默认：dynamic 支持 month（按月付费）、year（按年付费）、dynamic（按时付费），只在开通时生效
    # alb.ingress.kubernetes.io/ipv6-chargetype: 'dynamic'
    # IPv6 公网带宽付费时长 默认：1 chargetype 为 dynamic 时无需填写，只在开通时生效
    # alb.ingress.kubernetes.io/ipv6-quantity: '1'

    # 以下参数设置任何一个则使用 HTTP 方式的健康检查，另一个则是默认，默认为 Port
    # HTTP 的方式做健康检查的域名 默认：""
    # alb.ingress.kubernetes.io/monitor-domain: "example.com"
    # HTTP 的方式做健康检查的路径 默认：""
    # alb.ingress.kubernetes.io/monitor-path: "/healthz"
    # HTTP 的方式做健康检查的请求方法 默认："HEAD" 可以选择 "GET" 或 "HEAD"
    # alb.ingress.kubernetes.io/monitor-method: "GET"

    # 安全组配置，多个使用逗号隔开
    # 优先级为顺序
    # alb.ingress.kubernetes.io/security-groups: 'secgroup-xxx,secgroup-yyy'
spec:
  ingressClassName: alb
  defaultBackend:
    service:
      name: demo-app-1-svc
      port:
        number: 80
  rules:
    - host: demo-app.example.com
      http:
        paths:
          - path: /demo-app-1
            pathType: Prefix
            backend:
              service:
                name: demo-app-1-svc
                port:
                  number: 80
          - path: /demo-app-2
            pathType: Prefix
            backend:
              service:
                name: demo-app-2-svc
                port:
                  number: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app-1
  labels:
    app:  demo-app-1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app-1
  template:
    metadata:
      labels:
        app: demo-app-1
    spec:
      containers:
        - name: demo-app-1
          image: uhub.service.ucloud.cn/jenkins_k8s_cicd/echo_nginx:v11
          ports:
            - containerPort: 80
      # readinessGates:
      #   - conditionType: "80.target-health.alb.k8s.ucloud/demo-app-ingress"
      #   - conditionType: "443.target-health.alb.k8s.ucloud/demo-app-ingress"
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app-1-svc
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
  selector:
    app: demo-app-1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app-2
  labels:
    app:  demo-app-2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: demo-app-2
  template:
    metadata:
      labels:
        app: demo-app-2
    spec:
      containers:
        - name: demo-app-2
          image: uhub.service.ucloud.cn/jenkins_k8s_cicd/echo_nginx:v11
          ports:
            - containerPort: 80
      # readinessGates:
      #   - conditionType: "80.target-health.alb.k8s.ucloud/demo-app-ingress"
      #   - conditionType: "443.target-health.alb.k8s.ucloud/demo-app-ingress"
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app-2-svc
spec:
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
  selector:
    app: demo-app-2
```

## 注解参数说明

| 注解名称 | 说明 | 默认值 | 创建后是否可修改 |
| --- | --- | --- | --- |
| alb.ingress.kubernetes.io/load-balancer-id | 绑定的 LB 的 ID | "" | 否 |
| alb.ingress.kubernetes.io/load-balancer-type | LB 的类型 (outer/inner) | outer | 是 |
| alb.ingress.kubernetes.io/listen-ports | LB 监听端口，默认 HTTP 80和 HTTPS 443 JSON 数组格式 | [{"HTTP":80},{"HTTPS":443}] | 否 |
| alb.ingress.kubernetes.io/certificates | 指定 UCloud SSL 证书 ID，数组逗号隔开，第一个为默认证书 | "" | 是 |
| alb.ingress.kubernetes.io/subnet-id | 子网 ID | 集群的子网 | 否 |
| alb.ingress.kubernetes.io/load-balancer-chargetype | LB 付费模式 (month/year/dynamic) | "month" | 否 |
| alb.ingress.kubernetes.io/load-balancer-quantity | LB 付费时长 | 1 | 否 |
| alb.ingress.kubernetes.io/monitor-domain | HTTP 的方式做健康检查的域名 | "" | 是 |
| alb.ingress.kubernetes.io/monitor-path | HTTP 的方式做健康检查的路径 | "" | 是 |
| alb.ingress.kubernetes.io/monitor-Method | HTTP 的方式做健康检查的请求方式 (HEAD/GET) | "HEAD" | 是 |
| alb.ingress.kubernetes.io/security-groups | 安全组配置，多个使用逗号隔开，优先级为顺序 | "" | 是 |
| alb.ingress.kubernetes.io/eip-paymode | EIP 计费模式 (traffic/bandwidth/sharebandwidth) | "bandwidth" | 否 |
| alb.ingress.kubernetes.io/eip-sharebandwidthid | EIP 共享带宽 ID | "" | 否 |
| alb.ingress.kubernetes.io/eip-bandwidth | EIP 带宽，单位为 Mbps | 2 | 是 |
| alb.ingress.kubernetes.io/eip-chargetype | EIP 付费模式 (month/year/dynamic) | "month" | 否 |
| alb.ingress.kubernetes.io/eip-quantity | EIP 付费时长，chargetype 为 dynamic 时无需填写 | 1 | 否 |
| alb.ingress.kubernetes.io/eip-operator-name | EIP 弹性 IP 线路 (International/Bgp/BGPPro/Telecom) | 根据地域 | 否 |
| alb.ingress.kubernetes.io/ip-version | LB 的 IP 协议版本 (ipv4/dualstack) | "ipv4" | 是 |
| alb.ingress.kubernetes.io/ipv6-bandwidth | IPv6 公网带宽，单位为 Mbps，范围 [1, 2000] | 2 | 是 |
| alb.ingress.kubernetes.io/ipv6-chargetype | IPv6 公网带宽付费模式 (month/year/dynamic) | "dynamic" | 否 |
| alb.ingress.kubernetes.io/ipv6-quantity | IPv6 公网带宽付费时长，chargetype 为 dynamic 时无需填写 | 1 | 否 |

* LB 类型：
  * outer：外网
  * inner：内网

* IP 协议版本：
  * ipv4：仅 IPv4
  * dualstack：IPv4/IPv6 双栈，详见 [IPv6 双栈](#ipv6-双栈)

* 付费模式：
  * month：按月
  * year：按年
  * dynamic：按时

* EIP 计费模式：
  * traffic：按流量
  * bandwidth：按带宽
  * sharebandwidth：共享带宽

* EIP 默认线路：
  * BGP：华北（北京二）、上海、华南（广州）、华北（乌兰察布）
  * International：其他地域

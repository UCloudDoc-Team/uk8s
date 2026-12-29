# ALB/NLB 双栈 IPv6 使用说明

UK8S 支持在创建 ALB/NLB 类型的 LoadBalancer Service 时开启双栈，使负载均衡同时拥有 IPv4 和 IPv6 两个 VIP。

> ⚠️ 双栈仅支持 ALB 和 NLB，且只在创建负载均衡时生效，已有负载均衡不支持切换 IP 协议版本。

## 1. 使用前提

1. 集群 CloudProvider 需升级到 `26.12.29` 及以上版本（>= 26.12.29）才支持双栈，升级方法请参见[CloudProvider 插件更新](/uk8s/service/cp_update)。

2. 集群所在 VPC 需已开通 IPv6 能力；若 VPC 尚未创建 IPv6 网关，CloudProvider 会在首次同步外网双栈 Service 时自动创建一个名为 `ipv6gw` 的 IPv6 网关。

3. 后端节点与 Pod 仍使用 IPv4 网络，双栈只作用于负载均衡的 VIP，无需修改集群网络或 CNI 插件。

4. 集群 Kubernetes 版本需不低于 1.21（双栈自 1.21 起为 beta 且默认开启）。若集群版本低于 1.21，CloudProvider 会忽略 `ucloud-load-balancer-ip-version: dualstack` 并记录告警，仍按 IPv4 创建负载均衡。

## 2. 相关参数

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| service.beta.kubernetes.io/ucloud-load-balancer-ip-version | ipv4 | 负载均衡的 IP 协议版本，枚举值为 ipv4 / dualstack。仅 ALB/NLB 创建时生效，且不支持后续修改；集群 Kubernetes 版本低于 1.21 时忽略 dualstack 并记录告警，按 ipv4 创建；CLB 配置该参数会被忽略并记录告警。|
| service.beta.kubernetes.io/ucloud-load-balancer-ipv6-bandwidth | 0 | IPv6 公网带宽，单位为 Mbps，默认 `0` 表示不开通。取值 [1, 2000] 时仅外网双栈负载均衡在首次开通 IPv6 公网带宽时生效；超过 2000 时会告警并取 2000，非数字时告警并使用默认值 `0`；`0` 或负数表示不开通 IPv6 公网带宽。|
| service.beta.kubernetes.io/ucloud-load-balancer-ipv6-chargetype | dynamic | IPv6 公网带宽付费模式，枚举值为 dynamic（按时付费）、month（按月付费）、year（按年付费）。|
| service.beta.kubernetes.io/ucloud-load-balancer-ipv6-quantity | 1 | IPv6 公网带宽购买时长，chargetype 为 dynamic 时无需填写。|

以上参数均在创建负载均衡时解析，完整参数列表请参见[ULB 参数说明](/uk8s/service/annotations)。

## 3. 内网双栈 ALB

内网双栈负载均衡只会额外分配一个 IPv6 VIP，不会开通 IPv6 公网带宽。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-dualstack-inner
  labels:
    app: nginx-dualstack-inner
  annotations:
    # 内网访问
    "service.beta.kubernetes.io/ucloud-load-balancer-type": "inner"
    # 使用 ALB
    "service.beta.kubernetes.io/ucloud-load-balancer-listentype": "application"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-protocol": "http"
    # 开启双栈
    "service.beta.kubernetes.io/ucloud-load-balancer-ip-version": "dualstack"
spec:
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: nginx-dualstack-inner
```

## 4. 外网双栈 NLB

外网双栈负载均衡在首次同步时，若 `ucloud-load-balancer-ipv6-bandwidth` 大于 0，会通过集群所在 VPC 的 IPv6 网关为 IPv6 VIP 开通 IPv6 公网带宽；不填写该参数时默认不开通 IPv6 公网带宽。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-dualstack-outer
  labels:
    app: nginx-dualstack-outer
  annotations:
    # 外网访问，outer 为默认值，可省略
    "service.beta.kubernetes.io/ucloud-load-balancer-type": "outer"
    # 使用 NLB
    "service.beta.kubernetes.io/ucloud-load-balancer-listentype": "network"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-protocol": "tcp"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-monitor-type": "port"
    # 开启双栈
    "service.beta.kubernetes.io/ucloud-load-balancer-ip-version": "dualstack"
    # IPv6 公网带宽配置，可按需修改
    "service.beta.kubernetes.io/ucloud-load-balancer-ipv6-bandwidth": "10"
    "service.beta.kubernetes.io/ucloud-load-balancer-ipv6-chargetype": "month"
    "service.beta.kubernetes.io/ucloud-load-balancer-ipv6-quantity": "1"
    # IPv4 EIP 配置
    "service.beta.kubernetes.io/ucloud-load-balancer-eip-bandwidth": "2"
spec:
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: nginx-dualstack-outer
```

## 5. 不开通 IPv6 公网带宽

外网双栈负载均衡默认不开通 IPv6 公网带宽。如果只需要 IPv6 VIP 而不需要 IPv6 公网访问，不填写 `ucloud-load-balancer-ipv6-bandwidth`，或将其设置为 `0` 或负数即可，CloudProvider 将跳过 IPv6 网关查询和带宽开通，负载均衡仍为双栈，但 IPv6 VIP 无法从公网访问。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-dualstack-no-ipv6-internet
  annotations:
    "service.beta.kubernetes.io/ucloud-load-balancer-listentype": "application"
    "service.beta.kubernetes.io/ucloud-load-balancer-ip-version": "dualstack"
    # 默认即为 0（不开通），也可显式设置为 0
    "service.beta.kubernetes.io/ucloud-load-balancer-ipv6-bandwidth": "0"
spec:
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: nginx
```

## 6. 查看 VIP 与注意事项

1. 创建完成后，可通过 `kubectl get svc <service-name> -o yaml` 查看 `status.loadBalancer.ingress`，其中同时包含 IPv4 和 IPv6 地址。

2. IPv6 公网带宽默认不开通，需显式配置 `ucloud-load-balancer-ipv6-bandwidth` 为大于 0 的值才会开通；带宽只在首次开通时生效，开通后不支持通过修改 Annotation 调整带宽，也不支持更换付费模式。

3. 使用 `ucloud-load-balancer-id` 指定已有的双栈 ALB/NLB 时，外网场景下若配置了大于 0 的 `ucloud-load-balancer-ipv6-bandwidth`，同样会为该负载均衡的 IPv6 VIP 开通 IPv6 公网带宽。

4. 删除 Service 时，CloudProvider 会先释放 IPv6 VIP 的 IPv6 公网带宽，再删除负载均衡；VPC 的 IPv6 网关属于 VPC 资源，不会被删除。如果删除时查询 IPv6 网关或释放带宽失败，删除操作会返回错误并持续重试；如长时间失败，请检查 CloudProvider 的 IPv6 网关访问权限，或到控制台的 IPv6 网关页面确认带宽状态。该流程仅适用于由 CloudProvider 创建并删除的负载均衡；通过 `ucloud-load-balancer-id` 指定的已有负载均衡在删除 Service 时只清理 CloudProvider 创建的监听器，不会删除负载均衡，也不会释放其 IPv6 公网带宽。

5. IPv6 安全组放行规则请参考[ALB/NLB 安全组使用说明](/uk8s/service/lb_security_group)，双栈场景下请确保安全组同时放行 IPv4 与 IPv6 流量。

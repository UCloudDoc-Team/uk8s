# ALB/NLB 安全组使用说明

UK8S 支持在创建 ALB/NLB 类型的 LoadBalancer Service 时，通过 Annotation 为负载均衡绑定安全组。

> ⚠️ 安全组仅在创建负载均衡时生效，已有负载均衡不支持通过修改 Annotation 变更安全组，仅支持 ALB 和 NLB。

## 1. 使用前提

1. 集群 CloudProvider 需升级到 `26.12.29` 及以上版本（>= 26.12.29）才支持安全组，升级方法请参见[CloudProvider 插件更新](/uk8s/service/cp_update)。

2. 安全组需与负载均衡在同一个 VPC 内，且已提前在[安全组控制台](https://console.ucloud.cn/vpc/secgroup)创建完成。

3. 安全组绑定的是负载均衡的 VIP，请确保安全组规则允许对应协议、端口以及客户端的源地址访问。

## 2. 相关参数

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| service.beta.kubernetes.io/ucloud-load-balancer-security-groups | / | 安全组 ID，多个用英文逗号 `,` 分隔。按填写顺序决定优先级，第一个优先级最高（数值越小优先级越高），最多支持绑定5个安全组。|

参数说明：

- 安全组 ID 不区分大小写，空项和重复项会被忽略。
- 该参数仅 ALB/NLB 支持，CLB 配置后会报错导致创建失败。

## 3. 外网 ALB 绑定安全组

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-alb-sg
  labels:
    app: nginx-alb-sg
  annotations:
    # 外网访问，outer 为默认值，可省略
    "service.beta.kubernetes.io/ucloud-load-balancer-type": "outer"
    # 使用 ALB
    "service.beta.kubernetes.io/ucloud-load-balancer-listentype": "application"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-protocol": "http"
    # 绑定安全组，按顺序决定优先级，最多 5 个
    "service.beta.kubernetes.io/ucloud-load-balancer-security-groups": "secgroup-xxxxxxxx,secgroup-yyyyyyyy"
    # ALB 计费配置
    "service.beta.kubernetes.io/ucloud-load-balancer-paymode": "month"
    "service.beta.kubernetes.io/ucloud-load-balancer-quantity": "1"
spec:
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: nginx-alb-sg
```

## 4. 内网 NLB 绑定安全组

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nlb-sg
  labels:
    app: nginx-nlb-sg
  annotations:
    # 内网访问
    "service.beta.kubernetes.io/ucloud-load-balancer-type": "inner"
    # 使用 NLB
    "service.beta.kubernetes.io/ucloud-load-balancer-listentype": "network"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-protocol": "tcp"
    "service.beta.kubernetes.io/ucloud-load-balancer-vserver-monitor-type": "port"
    # 绑定安全组
    "service.beta.kubernetes.io/ucloud-load-balancer-security-groups": "secgroup-xxxxxxxx"
spec:
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  selector:
    app: nginx-nlb-sg
```

## 5. 注意事项

1. 安全组需与负载均衡位于同一 VPC 内，且安全组 ID 需真实存在，否则创建负载均衡时云侧接口会返回安全组不存在的错误。

2. 安全组绑定到负载均衡的 VIP 后，未在安全组中放行的流量会被拒绝，请在创建 Service 前确认安全组规则已放行业务端口。

3. ALB/NLB 绑定的安全组不会影响后端节点的安全组，节点侧的安全组规则仍需按需配置。

4. 删除 Service 时，由 CloudProvider 创建的负载均衡会同步删除，安全组本身不会被删除。

---
title: "CareLink 实战 02：从 Helm 配置走到健康 Pod，读懂 Kubernetes 的每一层"
description: "结合四个 Spring Boot 服务，解释 Deployment、Service、Ingress、探针、跨 AZ 调度和容量预算，附逐层排障命令与配置覆盖顺序。"
date: 2026-11-12
slug: "carelink-02-kubernetes-operations"
categories: [Documentation]
tags: [CareLink, Kubernetes, EKS, Helm, 面试]
toc: true
---

“用了 Kubernetes”太笼统。面试官真正想知道的是：一次请求怎么找到 Pod？新 Pod 启动时如何避免过早接流量？发布时多出来的容器放在哪？一个节点坏了，又是谁负责恢复？

CareLink 的答案藏在 Helm 模板、环境覆盖文件和现场状态里。本文沿着“配置生成对象 → 对象运行 → 请求进入 → 故障定位”展开。读完应该能够解释一张 EKS 截图，而不只是认出上面的绿色状态。

<!-- SERIES_NAV -->

> 代码基准为 `24a9aa7`，描述 2026 年 10 月的历史环境；当前不重建集群。下面的 `kubectl` 查询需要已有授权、正确 context 和可达的私有 EKS endpoint。命令示例不表示本次执行过。

## 1. 四个服务，不等于四台服务器

core、visit、report、notification 是四个 Spring Boot HTTP 服务。常态各两个 Pod，因此基础是八个业务 Pod；它们分布在两台 EC2 Worker 上。后来 report 使用 API/Worker 两个运行角色，Worker 是额外的 Deployment，可以缩到零。

| 对象 | 管什么 | CareLink 的例子 |
| --- | --- | --- |
| EKS Cluster | Kubernetes 控制平面与集群边界 | `carelink-runtime` |
| Node | 提供 CPU、内存和容器运行能力 | 两台 `t3.large` |
| Namespace | 逻辑组织、授权与配置作用域 | 常驻应用 `staging`、隔离 HPA 实验 namespace |
| Deployment | 应用模板与期望副本数 | `visit` |
| ReplicaSet | 某个 Pod 模板版本的副本集合 | 滚动发布产生新旧两组 |
| Pod | 实际运行的容器实例 | `visit-<hash>-<suffix>` |
| Service | 稳定名称、端口与后端选择 | `visit:80` 关联 visit Pod 的 8080 |
| Ingress | 声明 HTTP 路径到 Service 的关系 | `/api/...` 到对应后端 |

`staging` 是这个项目实际应用所在 namespace 的名字，不代表它拥有一套与所有测试完全隔离的 AWS 硬件。隔离 namespace 也不会自动隔离数据库、Redis、节点资源和外部 API。

## 2. 配置究竟从哪个文件生效

只看 `charts/carelink-service/values.yaml` 会误判最终 HPA 配置。默认值与覆盖值要按发布脚本的加载顺序合成：

```text
Chart defaults
  → services/visit/deploy/values.yaml
  → deploy/environments/staging.yaml
  → staging-visit-hpa.yaml（只对 staging/visit）
  → 发布脚本的其他显式设置
  → 渲染后的 Deployment / Service / HPA
```

本例 Chart 默认 autoscaling 为 false、maxReplicas 为 6；最终 staging/visit 覆盖成 enabled=true、min=2、max=3、CPU target=70。不能拿默认 6 向老师解释历史测试为什么只扩到 3。[实际加载逻辑][deploy]

### 2.1 不连集群，先看渲染结果

在项目根目录执行以下**仅渲染**示例。`review-only` 镜像和 Secret 名用于阅读 YAML，不可拿去真实部署。

```bash
helm template visit charts/carelink-service \
  --namespace staging \
  -f services/visit/deploy/values.yaml \
  -f deploy/environments/staging.yaml \
  -f deploy/environments/staging-visit-hpa.yaml \
  --set-string image.repository=example.invalid/carelink/visit \
  --set-string image.tag=review-only \
  --set-string envFromSecret=visit-runtime \
  > /tmp/carelink-visit-review.yaml
```

检查四个位置：Deployment 的 containers/resources、探针、topologySpreadConstraints，以及 HPA 的 scaleTargetRef/metrics。最终线上渲染还包含 release digest 和其他发布参数；此命令用于理解覆盖关系，不冒充实际发布清单。

一个重要细节是：开启 HPA 时模板不再输出 Deployment 的 `spec.replicas`。这样日常 Helm 发布不会反复把 HPA 管理的副本数写回固定值。副本由一个控制回路负责，交付脚本仍负责版本和其他配置。

### 2.2 在线状态和 Helm 值要交叉看

```bash
kubectl -n staging get deployment visit -o json \
  | jq '{desired:.spec.replicas,ready:.status.readyReplicas,
      containers:[.spec.template.spec.containers[]|
        {name,image,resources,startupProbe,readinessProbe,livenessProbe}]}'

kubectl -n staging get hpa visit -o json \
  | jq '{spec:.spec,status:.status}'
helm get values visit -n staging --all
```

最后一条只在私有终端检查，分享前确认没有配置中的敏感值。Deployment 的 `spec.replicas` 在线有值是正常的：模板不设置它，不代表控制器不能写它。

## 3. 一次 HTTP 请求怎样经过 Service 和 Ingress

浏览器的 API 请求先到 CloudFront，再进 internal ALB。Ingress 声明某条路径使用哪个 Service、哪个端口；AWS Load Balancer Controller 根据它配置 ALB 和目标组。在本项目 IP target 模式下，实际请求可从 ALB 直接到 Pod IP，不必在架构图上画成“每个请求必经 ClusterIP 再转一次”。

内部服务调用则可以使用 Service DNS，例如 Worker 配置的 `http://core` 和 `http://visit`。同 namespace 下可以用短名字；跨 namespace 通常使用包含 namespace 的 DNS 名称。服务地址稳定，背后 Pod IP 可以随重建改变。

```bash
kubectl -n staging get service visit -o yaml
kubectl -n staging get endpointslices \
  -l kubernetes.io/service-name=visit -o wide
kubectl -n staging get ingress
```

核对 Service selector 是否匹配 Pod label、`targetPort` 是否对应容器端口，以及 EndpointSlice 中是否存在 Ready 的后端。**Service 存在但没有可用 endpoint，仍然不能提供业务。**

`/internal/v1/...` 服务契约与公开 `/api/...` 路由分开；不在公网 Ingress 路由里，并不替代应用自身的身份校验。client/server 是调用角色：visit 的 Java HTTP adapter 调 core，core 的 Controller 接收请求，项目没有因此变成 gRPC。

## 4. Running、Ready 和业务成功为什么不同

Running 主要描述 Pod 生命周期，Ready 表示 Pod 满足可接流量的条件；成功登录后读到正确数据，是更高一层的业务验收。

| 检查 | 项目配置 | 失败会怎样 |
| --- | --- | --- |
| startupProbe | liveness 路径，每 5 秒，默认 36 次；visit 最终覆盖 60 次 | 启动窗口耗尽会重启容器 |
| livenessProbe | `/actuator/health/liveness`，每 10 秒 | 持续失败触发容器重启 |
| readinessProbe | `/actuator/health/readiness`，每 5 秒 | 失去 Ready，通常不作为健康业务后端 |
| 公网 smoke test | 登录、角色读取、版本核对 | 证明实际路径是否可用 |

startupProbe 为启动较慢的 Java 服务留出时间。在它成功之前，liveness/readiness 不按正常稳态检查运行。visit 的 60×5 秒是配置的启动容忍窗口量级，**不是每次必须等 300 秒才 Ready**。

探针也不是越多越好。将所有下游依赖故障都放进 liveness，可能造成依赖抖动时所有应用一起重启。判断探针应先看它回答的是“进程还活着”还是“适合现在接流量”。项目具体分组由 Spring Boot actuator 配置决定，不要只看路径名字推断它检查了哪些数据库。

### 4.1 新版本如何替换旧版本

项目采用 `maxUnavailable: 0`、`maxSurge: 1`。对一个正常双副本 Deployment，发布时允许多启动一个 Pod，并等它准备好后再减少旧 Pod。但这是一份滚动更新约束，并不保证现有 Pod 永远不会自己崩溃。

同时发布四个服务，理论上会争用多个 surge 的资源。本项目最终先等待 core，再等待 report 就绪，然后最多并行发布 visit 和 notification，既控制容量，也避免新生产者先于新消费者上线。这个顺序同时服务于运行资源和业务兼容性。

退出时，HTTP 服务配置 preStop 10 秒和 terminationGracePeriodSeconds 40 秒，给流量摘除及进程优雅退出留空间。时间预算必须覆盖 hook 和应用退出过程；不要把 40 秒理解为容器可以额外等待 preStop 之外的完整 40 秒。

## 5. 跨 AZ 调度和容量怎样一起核对

最终代码使用 `DoNotSchedule`、zone topologyKey、maxSkew=1，并通过 `pod-template-hash` 按 rollout revision 区分分布。早期讨论里的 `ScheduleAnyway` 不是最终模板，博客和面试都应该标清版本。

这个约束努力维持符合规则的跨 AZ 分布，但要同时考虑可参与调度的节点、taints、容量和 revision。硬约束不等于“任何故障后都能放到剩余 AZ”，也不会自动搬走已经运行的 Pod。[Deployment 模板][deployment]

```bash
kubectl get nodes -L topology.kubernetes.io/zone
kubectl -n staging get pods -o wide
kubectl -n staging get pdb
kubectl describe node NODE_NAME
```

先由 Pod 的 NODE 列找到节点，再由节点的 zone label 找 AZ；不能从 Pod 名字的随机后缀推断 AZ。`NODE_NAME` 替换为第一条得到的真实名字。

PDB 的 minAvailable=1 限制遵守 Eviction API 的自愿中断，例如受控 drain。EC2 突然失效不受 PDB 阻止，Deployment rollout 的可用性主要由其策略管理，不能把三者混为一谈。

### 5.1 为什么两台 4 GiB 节点不够证明单节点容灾

基础八个 HTTP Pod 的 requests：core 两个各 768 MiB，其余六个各 512 MiB，总共 4608 MiB。只剩一台物理 4 GiB 节点时，这个数已经放不下，更不用说系统组件。

后来换成 `t3.large`，历史单节点 Allocatable 约 7078.5 MiB。一份估算是：

```text
业务 requests 4608 MiB
+ 系统预算     1024 MiB
+ surge 预算   1024 MiB
=              6656 MiB
预算余量约      422.5 MiB
```

这是当时基础部署的 requests 预算，不能沿用来证明增加 HPA 第三个 Pod、两个 Worker、隔离测试存储之后仍有相同余量。CPU 预算也曾非常紧。每次增加工作负载，要重算“当前 requests + 新增 Pod + 并行发布峰值”，并同时观察实际 CPU、内存和 Pending。

`requests` 是调度和部分资源分配的基准，`limits` 是运行限制，`kubectl top` 是当前测量。三者都需要，任何一个都不能独自代表业务峰值容量。

## 6. 按症状排障，避免一上来就重启

| 症状 | 第一检查 | 接着检查 |
| --- | --- | --- |
| Pending | `describe pod` 的 Events | requests、剩余容量、taints、AZ 约束 |
| ImagePullBackOff | Events 中拉镜像错误 | digest 是否存在，节点拉取权限，ECR/S3 网络 |
| CrashLoopBackOff | 当前/上次容器日志 | 启动参数、Secret 键、迁移失败、退出原因 |
| Running 但不 Ready | probe Events 与应用启动日志 | 数据库、迁移、依赖连接，是否仍在冷启动 |
| Pod Ready 但公网 5xx | Target Group 健康、Ingress、EndpointSlice | ALB 路径、端口、Host、CloudFront behavior |
| HPA 显示 `<unknown>` | HPA Conditions | metrics-server API、资源 requests、采样时机 |

选定具体 Pod 后：

```bash
kubectl -n staging describe pod POD_NAME
kubectl -n staging logs POD_NAME --timestamps --since=15m
kubectl -n staging logs POD_NAME --previous --timestamps
kubectl -n staging get events --sort-by=.metadata.creationTimestamp
```

`--previous` 只适合该 Pod 有上次终止容器实例的情况；Pod 被删除后不能依靠它长期取回日志。因此测试期间要主动导出带时间戳的日志和 Events。Events 有保留期限，控制台今天没显示，不代表历史没有发生。

## 7. 面试可以怎样回答

> 我用 Helm 把四个 Spring Boot 服务部署到 EKS。Deployment 管副本和滚动发布，Service 提供内部服务发现，Ingress 配合 AWS Load Balancer Controller 把私有 ALB 路由到健康 Pod。应用配置了 startup、readiness 和 liveness 三种探针，避免 Java 冷启动期间过早接流量。两个 AZ 之间通过 topology spread 调度，PDB 约束自愿驱逐。启用 HPA 后，Helm 模板不再固定副本数，避免发布覆盖自动伸缩结果。

如果被问“这就保证高可用了？”：我们做了节点故障和真实业务探测，但双副本、PDB、调度约束和峰值容量是不同证据。节点测试中业务自动恢复，之后跨 AZ 分布复原仍有人工操作；我会把这两件事分开讲。

**复习练习**：给出一个 Running/NotReady Pod，沿 Events → probes → logs 找到下一步；给出一份 Helm 默认值和环境覆盖值，能算出最终 HPA 上限；给出两台节点 requests，能判断一次发布的 surge 是否放得下。

[deploy]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/scripts/deploy.sh
[deployment]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/charts/carelink-service/templates/deployment.yaml

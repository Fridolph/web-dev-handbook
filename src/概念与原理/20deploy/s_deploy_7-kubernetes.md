# Kubernetes 入门与部署边界

Kubernetes 用声明式配置描述期望状态，控制器持续把实际运行状态向期望状态协调。一个 NestJS 应用可以由 Deployment 维护副本，用 Service 提供稳定入口，经 Ingress 暴露 HTTP 路由。模块化单体和微服务都能部署到 Kubernetes。

| 资源 | 主要职责 |
| --- | --- |
| Pod | 最小调度单位，包含一个或多个共享网络环境的容器 |
| Deployment | 管理无状态应用副本和滚动发布 |
| Service | 为一组后端 Pod 提供稳定访问入口 |
| Ingress | 声明 HTTP / HTTPS 路由，需要对应的 Ingress Controller 实现 |
| ConfigMap | 提供普通环境配置 |
| Secret | 提供敏感配置，访问应由 RBAC 控制并核对存储侧加密设置 |

镜像交给集群前应明确资源请求、资源限制、应用监听端口和退出信号处理。慢启动可用 Startup Probe，就绪探针控制流量，存活探针匹配需要重启的故障。发布时观察副本就绪、上游路由、错误率与延迟。实例停止接流后还需要在宽限期内排空请求和释放连接。

Compose 适合本地定义 API、数据库等依赖。多主机调度、故障替换和滚动更新有明显需求时，再评估 Kubernetes。持久化数据库还要单独考虑存储、备份、故障切换及恢复责任。回退 Deployment 的镜像版本时，需要验证该版本与已经迁移的数据库仍兼容。关联 [Docker 与部署边界](./s_deploy_6-docker) 和 [部署排障自测](/学习自测/20deploy/q_deploy_1-delivery_troubleshooting)。

> 来源 [Kubernetes 概述](https://kubernetes.io/docs/concepts/overview/) · [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

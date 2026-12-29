# we ontology 对外介绍页

`we ontology` 是面向高校与组织场景的跨业务制度问答、口径版本化复算与业务数据核验平台。本仓库托管其公开静态介绍页（演示案例均采用虚构合成数据）。

- 在线浏览：https://esong8952.github.io/we-ontology-intro/
- 架构演进（私有核心库 `we-ontology`）：
  - `ontology/`：业务无关的跨业务本体内核（政策版本时间线、2×2 跨期/跨版反事实复算矩阵、发布快照与影响分析）
  - `employment/`：高校三方就业本体子系统（声明式 YAML 元数据、RBAC 行级范围拦截、只读 MCP 服务与 Web 审核台）
  - `shift/`：学生组织排班本体子系统（跨业务内核复用验证域）
  - `portal/`：统一融合门户与透明免密桥接
  - 配套离线单测与 GitHub Actions CI

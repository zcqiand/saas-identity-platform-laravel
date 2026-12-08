# 更新日志

格式照 `v<MAJOR>.<MINOR>.<PATCH>-<YYYYMMDD>`（tag 即放行：全量回归绿后打 tag）。

历史版本（tag 底账，明细见 git log）：

- `v0.2.2-20261025`（2026-10-25）— fix(docker): 镜像补 COPY resources/——blade 壳页视图进镜像（v0.2.1 首航红第二层修正）
- `v0.2.1-20261025`（2026-10-25）— fix(swagger): 文档面路由挪 bootstrap then: 闭包 + 契约落盘改文件 public/api-docs.yaml——v0.2.0 首航红双根因修正（REQ-2026-002）
- `v0.2.0-20261025`（2026-10-25）— feat(docs): REQ-2026-002 swagger 文档面——shared openapi.yaml 派生零漂移 + pinned swagger-ui + 根跳转
- `v0.1.5-20261025`（2026-10-25）— docs(req): REQ-2026-001 翻已上线——T-4 首航闭环（v0.1.4-20261025 prod /health 200 实证）+ 首航取证六指纹入册
- `v0.1.4-20261025`（2026-10-25）— fix(docker): install-php-extensions 补 zip——composer --prefer-dist 无 zip/unzip 装不了
- `v0.1.3-20261025`（2026-10-25）— fix(docker): COPY database/ 删行——DB-First 无 migrations，目录 git 内不存在致 build checksum 失败
- `v0.1.2-20261025`（2026-10-25）— fix(deploy): 首航指纹修正——frankenphp 官方镜像替静态二进制 + APP_KEY 进 env 契约
- `v0.1.1-20261025`（2026-10-25）— fix(deploy): octane:start 显式 --admin-port=2019——端口 5110 触发 admin 端口推算负数

## [Unreleased]

- fix(oauth authorize scope 必填，2026-12-08 人裁③批)：shared `AuthorizeCodeRequest.scope`
  optional→required（`@minLength(1)`，0aa9bf7）回放本仓——`App\Services\OAuth\AuthorizeService`
  responseType 校验后补 `scope` 缺/空守卫（`INVALID_REQUEST: scope required` → 400），
  授权码必须锚定 scope 落库供 token 交换校验，缺/空不再落 code 行（rails
  authorize_service.rb 镜像）。本仓无 invitations 实现（探明零改动，人裁①不适用）。
  TDD：`OauthFlowTest` 新增 `authorize_without_scope_is_400` /
  `authorize_with_blank_scope_is_400` 2 例先红（200→期望 400，红证据 L4
  2026-12-08 在案 .state/red.json），守卫后绿；合法流 authorizeParams 补
  `scope => 'lab.read lab.write'`。兄弟仓同步清单（同批回放）：shared（主批）/
  nextjs（零改动）/ aspnetcore / springboot / rails / fastapi / kotlin /
  contract-test / flutter（codegen + 邀请 UI 移除）；go / django 探明零改动。

- fix(tenant): 读侧两态转正 1=active/0=suspended——恒 active quirk 退役（2026-12-05 人裁，
  全家族 tenant status 两态收敛批；plan `2026-12-05-tenant-status-two-state.md` Task 7）。
  `AdminTenantsController.php` tenantDto 改 `status == 1 ? 'active' : 'suspended'`，
  「springboot toDto 忠实镜像（已知 quirk 勿修）」注记清除改注两态正典；写侧 active->1
  其余->0 不动。测试面 AdminFlowTest 两处 quirk 钉子翻转（list DB 0 行读 suspended +
  update PATCH suspended 读回 suspended），TDD 红先（157 测试 2 失败取证 19:54:49）。
  兄弟仓同步清单：nextjs / aspnetcore / django / springboot / fastapi / shared（同批各自转正），
  rails 同 commit 同形状（新增 admin_tenants_test.rb 两例）。
- chore(rename): 系统显示名统一（suite 全家族批）——「实验室管理系统」→「建筑工程实验室管理系统」；「身份平台」名称位（标题/品牌/包描述/UI 标签）→「SaaS 多租户多应用身份平台」，行文短称保留。同批兄弟仓同节奏提交。

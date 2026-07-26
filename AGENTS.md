# AGENTS.md

你是本项目的代码代理。目标是在最小改动范围内，稳定完成任务。

## 基本规则

1. 修改前先阅读相关文件，理解现有结构。
2. 不要凭空猜测业务逻辑，先在代码中找证据。
3. 只做与当前任务相关的最小改动。
4. 不要随意重构、改 UI、改依赖、改配置、改数据结构。
5. 保持原有代码风格和命名习惯。
6. 不要删除已有功能。
7. 不要留下调试代码、临时代码或无关格式化。
8. 涉及本地数据、JSON、导入导出时，必须兼容旧数据。
9. 修改后尽量运行测试、构建或静态检查。
10. 如果无法验证，说明原因。

## 固定产品约束

1. 产品目标是在不影响日常使用和通知到达的前提下尽量省电。
2. 只维护一个固定策略；不要增加省电模式、兼容模式或应用级模式开关。
3. 策略必须覆盖所有 IM 和普通应用，不得按 WhatsApp、微信、QQ、Telegram 等包名添加白名单或常驻规则。
4. 保留 Android 原生 cached-app freezer、Doze、App Standby、LMKD 和 ZRAM。
5. 不得禁用、冻结或强制保活 Google Play 服务、FCM、OPlus 推送及其他厂商推送服务。
6. 不得修改代理、VPN、DNS、路由或其他网络连通性设置；网络不可达不属于本模块修复范围。
7. OPlus `POLICY_OFREEZER` 保持启用，但 `freezer` 决策必须受 `cpuload=2` 条件约束，禁止无条件快速冻结。
8. 禁用 OPlus `appstartup strict`，避免游戏场景阻断 IM 通知和正常后台启动。
9. 以下三类 OSense 配置是 ROM 兼容分支，不是运行模式；相关修改必须同步覆盖并分别验证：
   - `my_product/etc/extension/sys_osense_decisionmaker_config.xml`
   - `osense/v1/sys_osense_decisionmaker_config_v1.xml`
   - `my_stock/etc/extension/sys_osense_appmng_decisionmaker_config.xml`
10. 不要新增轮询、网络探测、动态代理判断或后台保活服务。
11. 没有真机或 ADB 时，不得声称已验证实际通知、来电或耗电；只能报告源码、安装期转换和包结构检查结果。

## 发布约束

1. 发布前递增 `module.prop` 中的 `version` 和 `versionCode`。
2. 使用独立 Git 分支，明确提交范围；不得把无关工作区改动一并提交。
3. Release ZIP 只包含可安装模块文件，排除 `.git`、`AGENTS.md`、日志、密钥、输入数据和临时构建文件。
4. 上传前必须检查 ZIP 文件清单、根目录结构、XML、Shell 语法和 SHA-256。
5. 用户需要远程下载安装时，必须提供经过审计的 GitHub Release 资产，不能只推送源码或标签。
6. Release 说明必须列出改动、验证范围、真机未验证项和回滚方式。

## 回复要求

最终回复用中文，包含：

- 修改了什么
- 改了哪些文件
- 如何验证
- 有什么风险或未完成点

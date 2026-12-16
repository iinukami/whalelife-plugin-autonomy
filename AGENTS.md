# 插件开发与发布约束

- 仅修改本插件及其测试、文档，通过宿主公开契约接入；不得修改主干或无关插件来完成业务。
- 开发会话负责实现、验证和本地提交。GitHub push、远端标签和 Release 统一交给专门发布会话；用户针对具体动作的明确指令优先。
- 遵守[开发与 GitHub 发布规范](https://github.com/iinukami/whalelife/blob/main/architecture/RELEASING.md)。同级源码目录中的 `../whalelife/architecture/RELEASING.md` 是本地入口。
- 交接明确基线及提交范围、测试证据、兼容影响和排除项。保留他人未提交改动，不使用 `git add .` 或清空工作区来发布。
- 不上传真实配置、凭据、Cookies、登录态、私人记忆/人格、日志、备份或其他插件实现；只发布已审查的源码和明确授权的构建产物。
- 发布前验证声明支持的最低宿主与当前宿主，保留冻结契约基线。普通回归不用正式账号或付费模型。
- 保留现有许可证、版权声明及第三方许可；构建产物携带仓库规定的法律文件。

## Git 提交标题

每条新提交都用 `类型: 中文摘要` 或 `类型(范围): 中文摘要`，例如 `test(autonomy): 补充唤醒失败时的回归测试`。用半角括号和冒号，冒号后留一个空格。

按[主仓提交标题规范](https://github.com/iinukami/whalelife/blob/main/architecture/RELEASING.md#提交标题)选择小写前缀。功能用 `feat`，修复用 `fix`，性能优化用 `perf`，重构用 `refactor`，文档用 `docs`，测试用 `test`，持续集成用 `ci`，构建用 `build`，日常维护用 `chore`。提交前核对标题，不重写历史。

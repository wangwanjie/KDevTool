# KDevTool

iOS 工程的本地开发辅助工具（macOS）：一键切换分支 / worktree、把指定 Pod 切到本地开发、执行 pod 命令、编译并打开工程。

本仓库仅托管发布产物：

- [Releases](https://github.com/wangwanjie/KDevTool/releases)：已签名并公证的安装包（`arm64` / `x86_64`）
- `appcast-arm64.xml`、`appcast-x86_64.xml`：Sparkle 自动更新源
- `release-notes/`：各版本发布说明

最新版下载请到 [Releases](https://github.com/wangwanjie/KDevTool/releases/latest)。系统要求 macOS 14.6 及以上。

## SourceTree 自动分组

使用 worktree 模式时，KDevTool 可以把这次创建的 worktree 自动加到 SourceTree 的书签里，省去逐个拖入仓库的操作。

**开启方式**：在「Worktree」设置中勾选「自动在 SourceTree 中创建分组」（默认开启）。本机未安装 SourceTree 时该选项不可用。

**分组内容**：

- 分组名为 worktree 顶层文件夹名，如 `SeniorKugou-feature_xxx`
- 第一项为主工程仓库（仓库根目录）
- 其后为本次处理成功的各个 Pod 仓库（`Modules/<Pod>`），按名称排序

**注意事项**：

- 只在「完整流程」中执行，「只 Pod」「Pod + 编译」模式不会创建分组
- 分组在 Pod 检出完成后、执行 pod 命令前创建，后续 pod 或编译失败不影响分组
- 同名分组已存在时不会重复创建，只补充其中缺少的仓库
- SourceTree 会在退出时写回书签，直接修改会被覆盖，所以 SourceTree 正在运行时，KDevTool 会先让它正常退出，写入后再在后台重新打开；15 秒内未能退出（如有弹窗或进行中的操作）则跳过本次创建，并在日志中提示
- 写入前会把书签文件备份为 `~/Library/Application Support/SourceTree/browser.plist.kdevtool.bak`，书签异常时可退出 SourceTree 后用它覆盖 `browser.plist` 恢复
- 创建失败只记录警告，不会中断执行流程

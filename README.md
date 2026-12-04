hhhhhhh

you are good
'm not happy
i/m happy now
my name is kkk
# test-auto-work

向 main 推送 work-input/ 下的变更后，GitHub Actions 为这次推送创建一个标题以 `[work-demo]` 开头的 PR。一个推送中的多个文件共用一次运行。PR 正文记录源提交，可在验证后关闭 PR。

## 在 ChatGPT Work 中配置一次

在 ChatGPT 网页设置中连接 GitHub，授权 kning32/test-auto-work。在 Work 中粘贴下段文字，核对触发器、条件和任务指令后保存。

> 为 kning32/test-auto-work 创建 GitHub 事件触发任务。触发事件选 PR opened，条件为目标分支 main、标题以 [work-demo] 开头、来源是同仓库的 work-run/ 分支且作者为 github-actions[bot]。每次运行从 PR 正文提取 Source commit，并从分支名取 run_id。在该提交读取 work-input/prompt.md 和 work-input/input.json，按固定 Prompt 处理输入，在 Work 结果中显示完整 JSON。无法读取指定提交或文件时返回 INPUT_ERROR，附上原因。

## 验收

1. 配好 Work 任务后，在 GitHub 网页编辑 work-input/input.json，将 marker 改为一个新值并直接提交到 main。
2. 在 Actions 查看 Open Work run PR，在 Pull requests 查看本次创建的 PR。
3. 在 ChatGPT 的 Scheduled 打开该任务的运行结果，核对 marker、source_sha 和 run_id。默认样例应处理两步，得到 SUCCESS 和 WOULD_EMAIL。
4. 再将 attempts 改为三个“解密失败”，同时换 marker，预期为 EXHAUSTED 和 NONE。只更新目录外的 README 时应无新触发 PR。

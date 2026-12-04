读取同次提交的 work-input/input.json。marker 是本次测试标记，attempts 是按时间排序的模拟结果。

依次读取最多三项。遇到“解密失败”时记录“继续”并尝试下一项。遇到“解密成功”时立即结束，verdict 设为 SUCCESS，notification 设为 WOULD_EMAIL。若尝试用尽仍未成功，返回 EXHAUSTED 和 NONE。输入缺失或格式错误时返回 INPUT_ERROR 和 NONE。

输出一个 JSON 对象，其中包含 run_id、source_sha、marker、history、verdict 和 notification。history 只记录实际处理的步骤。本次为通知演练，只记录通知决定。

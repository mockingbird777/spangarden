# SpanGarden · 追踪智能体的重试和延迟

[English](README.md) · [在线演示](https://mockingbird777.github.io/spangarden/) · [全部工具](https://mockingbird777.github.io/)

从智能体导出的链路记录中，找出耗时最长的调用、重试过程以及模型的令牌用量。

## 先运行样例

准备 Node.js 20 或更新版本、npm 和 Git。首次运行需要联网获取代码并构建，演示数据随工具提供。

```bash
npx --yes github:mockingbird777/spangarden#v0.2.0 --demo
```

先看 `Recovery Ledger`。天气工具的前两次调用失败，第三次成功。从第一次失败结束到恢复共 680 毫秒。整条链路的实际耗时为 2.85 秒，嵌套调用的时长可能重叠。

## 在自己的项目里使用

```bash
npx --yes github:mockingbird777/spangarden#v0.2.0 ./trace.json --format html --output trace-report.html
```

把 `./trace.json` 换成自己的导出文件，打开 `trace-report.html`。支持 OpenTelemetry 等格式。缺失的令牌或费用会标为未知，计算成本需要提供本地价格表。

参考[输入格式](README.md#input-adapters)和[重试判定条件](README.md#recovery-ledger-confidence-boundary)。只有满足同一链路、父节点和操作身份等条件的连续调用才会进入恢复记录。

## 反馈与参与

遇到问题时，请附上操作系统、Node.js 版本、命令和脱敏后的最小示例。可以[提交反馈](https://github.com/mockingbird777/spangarden/issues/new/choose)或查看[项目计划](https://github.com/mockingbird777/spangarden/issues/3)。安全问题请参阅[安全报告流程](SECURITY.md)。

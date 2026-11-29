# 埃尔派在线客服 · 内部测试页

> 建于 2026-11-23 · 最后更新 2026-11-23

单文件测试页，用来试跑接在 TRTC 上的 AI 客服。页面本身没有后端，只有一个 `index.html`；点「打开对话框」调起右下角的客服浮窗，知识库来自产品手册与官网常见问题。

在线使用：<https://3698688050-pixel.github.io/alpa-chat-test/>

## 页面里有什么

| 区块 | 作用 |
|---|---|
| Hero | 一句话说明这是内部测试，以及「把浮窗当真实客户来问」的要求 |
| 建议这样测 | 5 条预设提问，每条附「应该答什么」的期望值 |
| 反馈要记的四件事 | 提问原话 / 回答截图 / 判定（对·错·编造·答非所问）/ 正确说法 |
| 底部浮窗 | TRTC SDK 注入的对话窗口，`contactWidget.showChat()` 调起 |

判定口径写在页面上：答得出手册内容算合格；答不上但明确说「无法确定，转人工」也算合格；**编造不存在的事实**才算问题。

## 改页面

只有一个文件，直接编辑 `index.html`。样式是内联 `<style>`，没有构建步骤、没有依赖安装。

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

`file://` 直接双击也能看，但浮窗 SDK 需要 https 或 localhost 才能加载。

## 注意

- 页面底部加载的 `https://trtc.io/knocket-sdk/sdk.js?identifier=...` 是外部脚本，`identifier` 直接写在 HTML 里。
- 这是内部页面，页脚写明「请勿外传」；仓库是 public 的，改内容前先确认没有把内部资料写进 HTML。

## 相关

- 粉体选型知识库：[alpa-powder-kb](https://github.com/3698688050-pixel/alpa-powder-kb)

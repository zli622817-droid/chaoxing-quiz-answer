# DOM 结构与选择器

> 以下选择器与域均在学习通整卷预览页（`/mooc2/exam/preview`）实测验证。版本更新后若失效，先在页面上用同类元素复核类名，不要照搬猜测。

## 题目容器与题型

- 每题容器：`.questionLi`，按文档顺序即题号序号（从 0 起）。
- qid：`.stemText` 元素的 `data` 属性；取不到时回退内层 `[qid]` 属性。
- 题型：`[aria-label]`，形如 `1. (单选题, 0.5 分)`；正则取括号内类型名：`单选题 / 多选题 / 判断题 / 材料分析题 / 论述题`。
- 题干：`.stemText` 的 `innerText`。
- **题型顺序不固定**：主观题可能插在判断题之间。不要按固定序号判断题型，一律以“是否存在 textarea/iframe”判定主观题，以选项 `data` 判定判断题。

## 选择题选项

- 选项容器：`.answerBg`（单选/多选/判断同构）。
- 内层：`span[data=字母]`（`data` 为 `A/B/C/D` 或判断的 `true/false`）+ `.answer_p`（选项文字）。
- 选中态：内层 `span` 带 `.check_answer` 类。
- 内联处理器（预览页）：
  - 单选、判断：`saveSingleSelect(this,'{qid}')`
  - 多选：`clickSaveMultiSelect(this,'{qid}')`
  - 分页作答页（StartNew）：`addChoice(this)`。
- 不要在 `bu.js` 里直接调用上述函数（隔离世界不可见）；点击 `.answerBg` 触发其 `onclick` 即可。

## 隐藏答案域

| 题型 | 选择器 | 写入值 |
| --- | --- | --- |
| 单选、判断 | `#answer{qid}` | 单个字母；判断为整串 `true` / `false` |
| 多选 | `#answers{qid}` | 连续字母串，如 `ABCD`（顺序以页面为准，比对时排序后比较） |

- 判断选项 `data` 是 `true` / `false`，**必须按整串匹配**，不能把答案拆成字符（否则匹配不到 `true`/`false`）。
- 判断题识别：该题第一个选项 `[data]` 等于 `true` 即为判断题。

## 主观题（材料分析 / 论述 / 简答）

- 文本域：`textarea#answer{qid}`（部分题 id/name 为 `answerEditor{qid}1`、`answerEditor{qid}2`）。
- 编辑器：UEditor iframe，`id` 形如 `ueditor_0`、`ueditor_1`。
- 保存按钮：`.saveButtonClass`，内联 `saveQuestion('{qid}','{qid}')`，按钮 id 形如 `save_{qid}`。
- 同步机制：保存走 `submitForm`，内部 `UE.getEditor('answer'+qid).sync()` 把编辑器正文回写 textarea。
  - **必须把答案 HTML 写进 iframe 正文**；只写 textarea 会在 sync 时被编辑器空正文覆盖清空。
  - 同时把纯文本写入 textarea 作为兜底。
- 一题双编辑器：个别题含两个 textarea、两个 iframe、两个保存按钮（如小问 1 / 小问 2），分别填写、分别点各自保存按钮，不要合并到一个域。

## 隔离世界限制

- `bu.js` 与页面全局环境隔离：`UE`、`saveQuestion`、`addChoice`、`$` 等页面全局对象在脚本里 `undefined`。
- 可做：读/写 DOM、给真实元素派发 `.click()`。
- 不可做：直接调用页面函数、依赖页面全局变量。
- 每个脚本包成 IIFE，`return JSON.stringify(...)`；传箭头函数会被当作函数对象返回，触发序列化错误。

## 会话与抓页限制

- `bu.http_get` 不带浏览器 cookie，直接抓考试 URL 会落到 `passport2` 登录页；所有页面读取/作答都必须走已登录的浏览器标签。
- 票据串（`enc`、`openc`、`relationAnswerLastUpdateTime`）随会话刷新，不要复用旧链接。

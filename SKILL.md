---
name: chaoxing-quiz-answer
description: "在学习通（超星/chaoxing）章节练习、课程测验、在线考试、AI 情景对话（situationalDialogue）、阶梯闯关等页面协助作答：整卷提取题目与选项、判定答案、批量勾选单选/多选/判断、把主观题答案写入 UEditor 并逐题保存、整卷回读复核；AI 对话类任务按工况-质询-纠错-汇总推进。当用户在豆包内置浏览器打开学习通考试/练习/AI 实践标签页并要求答题、刷题、填写测验或对话答案时使用；覆盖选择题自动保存、主观题编辑器同步保存，以及禁止粘贴输入框的 execCommand 注入。交卷/评估一律留给用户。"
---

# 学习通（超星）批量答题

## 适用范围

- 站点：`mooc1-2.chaoxing.com`、`i.chaoxing.com` 等学习通/超星页面。
- 题型：单选、多选、判断、材料分析题、论述题（简答/作文类主观题同理）。
- 前提：用户已登录，并在**新标签页**打开考试/练习的整卷预览界面。直接定位该考试标签，不要操作个人空间/base 旧标签。

## 硬性规则

1. **交卷按钮永远不替用户点**。只勾选、填写、临时保存（题目自带的“保存”按钮），复核后把提交交给用户。
2. 登录失效跳转到 `passport2.chaoxing.com` 时，不绕过登录，交接给用户完成登录后再继续。
3. 页面不回显标准答案；答案依据课程教材/题干内容判定，无法确认的题目标记后留给用户，不要乱猜硬填。
4. 已有与目标冲突的勾选时，先记录题号；按用户明确授权再替换，不擅自改已有答案。

## 执行工具

- 走内置浏览器后端（Browser Use / `bu`），不用外部浏览器、不连外部 Chrome 插件。
- 所有读写通过 `bu.js(script, target_id=<考试标签 id>)`；脚本必须是 IIFE 且 `return JSON.stringify(...)`。
- `bu.js` 运行在隔离世界：页面自身全局函数（`UE`、`saveQuestion`、`addChoice` 等）不可见，只能读写 DOM；内联 `onclick` 在真实 DOM `.click()` 时仍会在页面世界触发。

## 批量流程（默认整卷预览页）

1. **定位标签**：列出标签页，按 URL 中的 `preview`/`courseId`/`classId` 匹配本次考试标签，记下 `target_id`。
2. **提取整卷**：遍历 `.questionLi`，抽取题号序号、qid、题型、题干、选项、当前勾选、主观题 textarea/iframe/保存按钮，落盘为本地 JSON。详见 [references/batch-workflow.md](references/batch-workflow.md)。
3. **判定答案**：离线逐题判定，建答案映射 `序号 → 选项字母`；判断题值为 `true`/`false` 整串，不能按字母拆分。
4. **批量勾选选择题**：按目标字母点击对应 `.answerBg`，先比对 `.check_answer` 状态避免误切换；回读隐藏域校验。
5. **填写主观题**：把答案 HTML 写进 UEditor iframe 正文、纯文本写入 textarea，再逐题点该题 `.saveButtonClass` 保存；sync 后正文才同步到隐藏域。
6. **整卷复核**：全卷回读，选择题与答案映射逐题比对（多选按排序后字符串比对），主观题编辑器正文与 textarea 均非空且内容一致；报告题数、遗留题号与原因，不提交。

## 结构与 DOM 细节

选择器、隐藏答案域、题型处理器、判断题识别、双编辑器等边界情况，见 [references/dom-selectors.md](references/dom-selectors.md)。
可直接复用的提取/勾选/填写/复核 JS 片段，见 [references/batch-workflow.md](references/batch-workflow.md)。

## 分页界面兜底

若打开的是一题一屏的 `reVersionTestStartNew` 分页页（DOM 只有一个 `.questionLi`，无整卷数据）：优先请用户切到整卷预览；无法切换时，按“读当前题 → 作答 → 点“下一题”(`getTheNextQuestion(1)`)”逐题 traversal，不要用无 cookie 的 `http_get` 直接抓页面（会落到登录页）。

## AI 情景对话 / 阶梯闯关类任务

- `situationalDialogue`（AI 情景对话）：先读任务说明，按“工况描述 → 主动质询（牌号含义/供货状态/性能指标/合金元素，至少 3 类）→ 识别并反驳错误推荐 → 给正确牌号与工艺 → 汇总技术清单”推进；AI 自我纠正不代表学生完成了纠错，我方发言必须明确说出“错误—失效后果—正确方案”。详见 [references/situational-dialogue.md](references/situational-dialogue.md)。
- `think-ladder`（阶梯闯关）：页面空白、`load-data` 接口 302 跳 `passport2` 且 CORS 报错时，是登录态失效，交接用户登录，不绕过。
- 对话输入框普遍禁止粘贴：`typeText` 长文本会被清空，改用 `execCommand('insertText')` 注入、等待发送按钮异步启用后回车发送。详见 [references/input-paste.md](references/input-paste.md)。
- “结束练习并评估 / 提交”等最终按钮默认留给用户；系统自动出分后只汇报成绩与分项，不代点提交。

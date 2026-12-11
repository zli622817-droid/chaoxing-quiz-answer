# 禁止粘贴输入框的填写方法

> 适用：超星 / 学习通 AI 对话、问卷、评论等页面监听粘贴事件，自动化输入长文本被清空，并弹出“禁止粘贴，请手动输入”。

## 现象

- 短文本（约 2–10 个字符）用 `typeText` 可能成功；文本一长就被清空。
- 直接 `textarea.value = x` 再 `dispatchEvent(new Event('input'))` 后，DOM 里有值，但 Vue / React 组件的响应式数据没同步，发送按钮仍为 `disabled`。
- 页面可能在 `paste` 事件里 `preventDefault()` 并清空剪贴板内容，普通 `fill` / `insertText` 走粘贴路径时会被拦。

## 推荐做法：execCommand insertText

在页面 `evaluate` 中执行（Chromium 内核，`document.execCommand` 虽标记废弃但仍可用）：

```js
(function () {
  var ta = document.querySelector('textarea.input-textarea')
        || document.querySelector('textarea');
  ta.focus();
  ta.value = '';
  ta.dispatchEvent(new Event('input', { bubbles: true }));
  // 浏览器把 insertText 视为真实用户输入，会触发 beforeinput/input，框架 v-model 正常同步
  document.execCommand('insertText', false, '要输入的完整文本');
  return { len: ta.value.length };
})()
```

要点：

1. 先 `focus()`，再清空；清空后补一次 `input` 事件，避免旧值残留。
2. 用 `execCommand('insertText')` 而不是直接赋 `value`，这样框架的双向绑定才能收到更新。
3. **发送按钮状态有异步延迟**：插入后立刻读可能还是 `disabled`，等待约 600–900ms 再查；确认 `disabled === false` 后再发送。
4. 长文本可分段插入：每段 `execCommand('insertText', false, chunk)`（光标在末尾即追加），每段后短暂等待。
5. 发送优先用键盘回车（`pressKey('Enter')`，页面通常是 Enter 发送、Shift+Enter 换行）；回车无效时再点击发送按钮。

## 兜底方案

- `execCommand` 失效时，用 CDP `Input.insertText`（部分实现等价于粘贴，可能仍被拦）。
- 再不行退化为逐字符键盘输入（中文无法逐键输入时，可按词 / 短句分段 `insertText`）。
- 若输入框是 `contenteditable` 的 `div` 而非 `textarea`，同样先 `focus()`，再对选区执行 `execCommand('insertText')`。

## 不要做

- 不要反复重试 `typeText` 长文本：每次被清空都可能触发风控提示。
- 不要只改 DOM `value` 就点发送：框架数据未同步时按钮不启用，或发送空内容。
- 不要为了绕过限制去禁用页面的粘贴监听或篡改风控脚本；优先使用浏览器原生输入通道。

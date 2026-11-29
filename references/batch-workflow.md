# 批量作答工作流与复用片段

> 所有片段通过 `bu.js(script, target_id=<考试标签 id>)` 执行；`ans` 为本地构建的答案映射，键为题号序号（字符串）。Python 侧用 `json.dumps(ans)` 注入脚本。

## 1. 提取整卷

```js
(function(){
  var lis=[...document.querySelectorAll('.questionLi')];
  var out=[];
  lis.forEach(function(li,i){
    var al=li.querySelector('[aria-label]');
    var type=al?(al.getAttribute('aria-label').match(/\(([^,]+),/)||[])[1]:'?';
    var stemEl=li.querySelector('.stemText');
    var qid=stemEl?stemEl.getAttribute('data'):null;
    if(!qid){var sp=li.querySelector('[qid]');qid=sp?sp.getAttribute('qid'):null;}
    var opts=[...li.querySelectorAll('.answerBg')].map(function(b){
      var s=b.querySelector('[data]');
      return {d:s?s.getAttribute('data'):'',t:(b.querySelector('.answer_p')||b).innerText.trim(),
              c:b.querySelector('.check_answer')!=null};
    });
    var ta=li.querySelector('textarea');
    out.push({i:i,qid:qid,type:type,stem:stemEl?stemEl.innerText.trim():'',
              opts:opts,ta:ta?ta.id:null,
              ans:(document.querySelector('#answer'+qid)||{}).value,
              ma:(document.querySelector('#answers'+qid)||{}).value});
  });
  return JSON.stringify(out);
})()
```

题量大时分两批提取（`i<70` / `i>=70`），落盘本地 JSON 后再离线判答案。

## 2. 答案映射

- 单选/多选：值为字母串，如 `"B"`、`"ABCD"`。
- 判断：值为整串 `"true"` / `"false"`。
- 主观题：另存题干与参考答案，不进选择题映射。

## 3. 批量勾选选择题并校验

```js
(function(){
  var ans=/*ANSWER_MAP*/;
  var lis=[...document.querySelectorAll('.questionLi')];
  var res=[];
  lis.forEach(function(li,i){
    if(!ans[String(i)]) return;
    var qid=li.querySelector('.stemText').getAttribute('data');
    var firstData=li.querySelector('.answerBg [data]');
    var isJudge=firstData&&firstData.getAttribute('data')==='true';
    var want=isJudge?[ans[String(i)]]:ans[String(i)].split("");
    [...li.querySelectorAll('.answerBg')].forEach(function(b){
      var s=b.querySelector('[data]');var d=s?s.getAttribute('data'):'';
      var on=b.querySelector('.check_answer')!=null;
      var sh=want.indexOf(d)>=0;
      if(on!==sh) b.click();
    });
    var multi=document.querySelector('#answers'+qid);
    var single=document.querySelector('#answer'+qid);
    res.push({i:i,got:multi?multi.value:(single?single.value:null)});
  });
  return JSON.stringify(res);
})()
```

校验：多选/判断比对前对取值与期望值做排序归一化（`"".join(sorted(s))`），忽略字母顺序。

## 4. 填写主观题（单编辑器）

```js
(function(){
  var li=[...document.querySelectorAll('.questionLi')][/*IDX*/];
  var ta=li.querySelector('textarea');
  var ifr=li.querySelector('iframe');
  var d=ifr.contentDocument||ifr.contentWindow.document;
  d.body.innerHTML=/*HTML*/;
  ta.value=/*PLAIN_TEXT*/;
  return 1;
})()
```

保存：点击该题 `li.querySelector('.saveButtonClass')`；每题保存后稍等（约 1.5s）让临时保存 ajax 完成，再处理下一题。

### 一题双编辑器

两个 textarea、两个 iframe、两个保存按钮，按索引 `[0]/[1]` 分别写正文与纯文本，再分别点各自 `.saveButtonClass`，回读两个 textarea 都非空。

## 5. 整卷复核

```js
(function(){
  var lis=[...document.querySelectorAll('.questionLi')];
  var res=[];
  lis.forEach(function(li,i){
    var qid=li.querySelector('.stemText').getAttribute('data');
    var multi=document.querySelector('#answers'+qid);
    var single=document.querySelector('#answer'+qid);
    var choice=multi?multi.value:(single?single.value:null);
    var tas=[...li.querySelectorAll('textarea')].map(function(t){
      var ifr=[...li.querySelectorAll('iframe')];
      var body=0;
      // 对应第 k 个编辑器正文长度（双编辑器时按序配对）
      return {len:t.value.length,body:body};
    });
    res.push({i:i,choice:choice,tas:tas});
  });
  return JSON.stringify(res);
})()
```

复核口径：
- 选择题：归一化后与答案映射逐题相等。
- 主观题：每个 textarea 长度 ≥20，对应 iframe 正文 `innerText` 长度 ≥20；抽题比对去标签纯文本与参考答案一致。
- 检查无未保存标记（`.unsave` / `.unSaveQues` 等）。

## 6. 交接报告

复核通过后向用户报告：试卷名称、姓名、各题型已答题数、遗留题号及原因；明确**未交卷**，由用户自行检查提交。

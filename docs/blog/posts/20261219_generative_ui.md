---
date: 2026-12-19
categories:
  - aigc
tags:
  - llm
  - agent
  - generative-ui
  - chatgpt
  - a2ui
---

# 从 ChatGPT Intelligent UI 看，什么样的回答值得做成一个工具？

## 0. Insight

- **有些工具只用十分钟，却值得跟着回答一起生成。** 比如调整首页推荐接口的超时时间，看完整体数据，我还想单独给新用户多等 200ms，看看有多少请求能拿到个性化推荐
- **试参数时，连模型都不用再调。** 两个人群、17 档超时时间，提前算好 34 个计数和两组请求总数，就够来回试了
- **用户已经改了参数，模型可能还停在第一轮对话。** 追问「剩下这 40 次请求为什么这么慢」时，要把当时的人群、实际生效的超时时间和样本编号一起带回去
- **模型还在生成界面时，用户可能已经操作起来了。** ChatGPT 在服务端增量编译，客户端更新界面时还得保留用户刚改过的状态

最近看了 OpenAI 的 [How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/)，我在想，平时用 Agent 查数据，什么情况下我会希望它顺便给我做个页面？

<!-- more -->

## 1. 一个可能只用十分钟的工具

假设我们想让 App 首页加载得快一点。首页有个推荐接口，原来最多等 1 秒，能拿到结果就展示个性化推荐，超时就用默认内容兜底。

> 如果把超时时间从 1 秒调到 400ms，昨天有多少请求会从个性化推荐变成默认内容？

拿一组模拟的请求日志回放一下。昨天能拿到推荐结果的 10 万次请求里，有 680 次会改走兜底，占 **0.68%**。

单看这个数，我觉得还好。再按新老用户拆开看一下呢？

[![新用户请求占原成功请求的 5%，却占新增兜底请求的 47.1%。新用户组内有 320 次请求受影响，老用户组内有 360 次。](https://img.zhengyua.cn/image20261220001404147.svg?image)](https://img.zhengyua.cn/image20261220001404147.svg?image)

新用户的请求只占 5%，却占了新增兜底的将近一半。那老用户还等 400ms，单独给新用户多等 200ms，能少走多少次兜底？

可以直接在下面试一下。先保持默认的 **400ms**，看一眼新用户那一行，再打开「给新用户多等 200ms」。

<iframe title="首页推荐超时试算，模拟数据" sandbox="allow-scripts" style="display:block;width:100%;height:462px;border:0;color-scheme:light dark" srcdoc="&lt;!doctype html&gt; &lt;html lang=&quot;zh-CN&quot;&gt; &lt;meta charset=&quot;utf-8&quot;&gt; &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width,initial-scale=1&quot;&gt; &lt;style&gt; :root{color-scheme:light dark;--fg:#172d32;--sub:#526c70;--tone:#006e65;--bg:#f3f9f7;--line:#ccdfd9;--paper:#fff} @media(prefers-color-scheme:dark){:root{--fg:#e6efee;--sub:#abc7c4;--tone:#79dbc6;--bg:#162929;--line:#345251;--paper:#1c3334}} *{box-sizing:border-box} body{margin:0;color:var(--fg);background:transparent;font:14px/1.55 -apple-system,BlinkMacSystemFont,&quot;PingFang SC&quot;,sans-serif;font-variant-numeric:tabular-nums} main{background:var(--bg);padding:19px 21px 16px;border:1px solid var(--line);border-radius:14px} header,.flex{display:flex;align-items:center;justify-content:space-between;gap:8px} header b{font-size:16px}small,header span{color:var(--sub);font-size:12px} .ctl{margin-top:16px} output{font-size:20px;letter-spacing:-.4px;color:var(--tone);font-weight:600} input{accent-color:var(--tone);cursor:pointer} input[type=range]{width:100%;height:24px;display:block;margin:0} label.check{display:flex;align-items:center;gap:7px;cursor:pointer;min-height:42px} input[type=checkbox]{height:17px;width:17px;margin:0} table{width:100%;border-collapse:collapse;text-align:right;margin:4px 0 10px;white-space:nowrap} td,th{padding:8px 0;border-bottom:1px solid var(--line);font-weight:400} th{color:var(--sub);font-size:12px} tr&gt;*:first-child{text-align:left} td:last-child{font-weight:650}tbody tr:first-child td:last-child{color:var(--tone)} footer{font-size:13px;color:var(--sub)}footer strong{color:var(--tone)} button{cursor:pointer;border:1px solid var(--line);margin-top:12px;border-radius:8px;padding:9px 10px;width:100%;background:var(--paper);color:var(--tone);font-family:inherit;font-size:13px;font-weight:600;line-height:1.55} pre{font:12px/1.72 ui-monospace,monospace;color:var(--fg);margin:8px 0;overflow-wrap:anywhere;white-space:pre-wrap;min-height:141px} @media(max-width:350px){pre{font-size:10.6px}button{font-size:12px}header{flex-wrap:wrap}td,th{font-size:11.5px}} @media(max-width:460px){main{padding:13px 11px}body{font-size:13px} header b{font-size:14px} header span,th{font-size:11px} .ctl{margin-top:10px} td,th{padding:8px 0} } &lt;/style&gt; &lt;main&gt; &lt;header&gt;&lt;b&gt;首页推荐 · 超时试算&lt;/b&gt;&lt;span&gt;10 万次请求 / 模拟数据&lt;/span&gt;&lt;/header&gt; &lt;div class=&quot;flex ctl&quot;&gt;&lt;label for=&quot;delay&quot;&gt;默认等待上限&lt;/label&gt;&lt;output id=&quot;val&quot; for=&quot;delay&quot;&gt;400 ms&lt;/output&gt;&lt;/div&gt; &lt;input type=&quot;range&quot; min=&quot;200&quot; max=&quot;1000&quot; step=&quot;50&quot; value=&quot;400&quot; id=&quot;delay&quot;&gt; &lt;div class=&quot;flex&quot;&gt;&lt;small&gt;200 ms&lt;/small&gt;&lt;small&gt;1,000 ms&lt;/small&gt;&lt;/div&gt; &lt;label class=&quot;check&quot;&gt;&lt;input id=&quot;extra&quot; type=&quot;checkbox&quot;&gt;给新用户多等 200ms（上限 1 秒）&lt;/label&gt; &lt;table aria-live=&quot;polite&quot;&gt;&lt;thead&gt;&lt;tr&gt;&lt;th&gt;分组&lt;/th&gt;&lt;th&gt;上限&lt;/th&gt;&lt;th&gt;新增兜底 / 原成功&lt;/th&gt;&lt;th&gt;占比&lt;/th&gt;&lt;/tr&gt;&lt;/thead&gt; &lt;tbody id=&quot;rows&quot;&gt;&lt;/tbody&gt;&lt;/table&gt; &lt;pre id=&quot;payload&quot; hidden aria-live=&quot;polite&quot;&gt;&lt;/pre&gt; &lt;footer id=&quot;compare&quot; aria-live=&quot;polite&quot;&gt;&lt;/footer&gt; &lt;button id=&quot;ask&quot; type=&quot;button&quot; aria-controls=&quot;payload&quot; aria-expanded=&quot;false&quot;&gt;预览追问条件&lt;/button&gt; &lt;/main&gt; &lt;script&gt; const byId = id =&gt; document.getElementById(id); const recent = [1780,1190,830,530,320,189,112,68,40,28,20,14,10,7,4,2,0]; const regular = [5150,2520,1190,635,360,209,133,89,58,39,26,17,11,7,4,2,0]; const fmt = n =&gt; n.toLocaleString(&quot;en-US&quot;); function draw() { const ms = Number(byId(&quot;delay&quot;).value); const i = (ms - 200) / 50; const j = Math.min(i + (byId(&quot;extra&quot;).checked ? 4 : 0), 16); const n = recent[j], o = regular[i]; byId(&quot;val&quot;).textContent = fmt(ms) + &quot; ms&quot;; const rows = [[&quot;新用户&quot;,200+j*50,n,5000],[&quot;老用户&quot;,ms,o,95000],[&quot;整体&quot;,null,n+o,100000]]; byId(&quot;rows&quot;).innerHTML = rows.map(([name,limit,count,total])=&gt;{ const pct = 100*count/total; const display = pct &gt; 0 &amp;&amp; pct &lt; 0.01 ? &quot;&amp;lt;0.01&quot; : pct.toFixed(2); return &quot;&lt;tr&gt;&lt;td&gt;&quot;+name+&quot;&lt;/td&gt;&lt;td&gt;&quot;+(limit?fmt(limit)+&quot; ms&quot;:&quot;—&quot;)+&quot;&lt;/td&gt;&lt;td&gt;&quot;+fmt(count)+&quot; / &quot;+fmt(total)+&quot;&lt;/td&gt;&lt;td&gt;&quot;+display+&quot;%&lt;/td&gt;&lt;/tr&gt;&quot;; }).join(&quot;&quot;); const inspect = !byId(&quot;payload&quot;).hidden; byId(&quot;compare&quot;).innerHTML = inspect ? &quot;当前条件预览 · 不会向外发送数据&quot; : &quot;相比统一等待 &quot;+fmt(ms)+&quot; ms，新用户少走兜底 &lt;strong&gt;&quot;+fmt(recent[i]-n)+&quot; 次&lt;/strong&gt;&quot;; byId(&quot;payload&quot;).textContent=JSON.stringify({sample_id:&quot;home-feed-20261218-v1&quot;,cohort:&quot;new_user&quot;,timeout_ms:200+j*50,original_timeout_ms:1000},null,2); byId(&quot;ask&quot;).textContent=inspect?&quot;返回分组结果&quot;:n?&quot;预览追问条件 · 分析新用户这 &quot;+fmt(n)+&quot; 次&quot;:&quot;预览新用户筛选条件&quot;; } byId(&quot;ask&quot;).addEventListener(&quot;click&quot;,()=&gt;{ const panel = byId(&quot;payload&quot;); panel.hidden = !panel.hidden; document.querySelector(&quot;table&quot;).hidden = !panel.hidden; byId(&quot;ask&quot;).setAttribute(&quot;aria-expanded&quot;,String(!panel.hidden)); draw(); }); byId(&quot;delay&quot;).addEventListener(&quot;input&quot;,draw); byId(&quot;extra&quot;).addEventListener(&quot;change&quot;,draw); draw(); &lt;/script&gt; &lt;/html&gt; "></iframe>

统一等 400ms 时，新用户的 5,000 次请求里有 320 次会走兜底，占 **6.4%**。打开开关，新用户最多等 600ms，只剩 **40 次，占 0.8%**。老用户的等待上限没动。

如果让我专门提个需求，在监控平台上加个按人群模拟超时的功能，我大概率不会提。等页面开发完，这次优化可能都已经结束了。

但实际用起来，我想试的几种方案，拖两下滑块、点一下开关就比较完了。这是我觉得 Generative UI（生成式用户界面）很有意思的地方。

## 2. 一个滑块背后，需要模型做多少事？

做服务端的同学可能会想，这不就是写段 JS？确实，前面这个例子里，每拖一下滑块，连后端都不用请求。

要想清楚的是，第一轮给页面什么数据，下一轮又把哪些信息交还给 Agent。

### 2.1 查一次数据，够不够后面反复试？

如果 Agent 调完工具只拿到「占比 0.68%」，或者拿到 P95、P99 两个分位数，前面那个滑块其实做不出来。知道排在第 99% 位置的请求耗时多少，推不出有多少请求超过了 450ms。

反过来，也没必要把 10 万条请求日志全部塞给模型。

比如上面的滑块从 200ms 到 1,000ms，每次调整 50ms，一共 17 个可选值。对每个人群，查出每个阈值下，有多少原本成功的请求会超时就可以了。

| 等待上限 | 超过上限的新用户请求 | 超过上限的老用户请求 |
| --- | ---: | ---: |
| 400ms | 320 | 360 |
| 500ms | 112 | 133 |
| 600ms | 40 | 58 |

表里只列了三档。全部算下来，两个数组、34 个计数，再加上两组的请求总数，就够滑块和开关用了。开关叠加后的上限也封在 1 秒，因为这批样本里看不到原先等了 1 秒还没成功的请求。

这里还有个容易忽略的地方。**推荐接口少等了 200ms，首页就能提前 200ms 展示吗？**

[![调整前推荐请求耗时 600ms，调整后在 400ms 走兜底。另一个请求始终耗时 800ms，前后两次首屏都要等 800ms。](https://img.zhengyua.cn/image20261220001417666.svg?image)](https://img.zhengyua.cn/image20261220001417666.svg?image)

假设推荐和另一个接口并行请求，两个都有结果才能展示首屏。把耗时 600ms 的推荐请求截在 400ms，另一个接口依然要跑 800ms。对这次访问来说，首屏一点没快，个性化推荐倒是没了。

所以试算器能算出每组有多少次请求会改走兜底。首屏到底能快多少，还得看推荐请求在不在加载的关键路径上。

### 2.2 追问「剩下这 40 次为什么这么慢」，Agent 知道是哪 40 次吗？

我打开开关后，页面上新用户的超时时间已经变成了 600ms。模型能看到的上一条消息里，写的还是 400ms。按 400ms 去查，会多查出 280 次。

[![查询工具固定原本成功的 10 万次请求，传给页面两组计数和总数。页面本地试算，追问时将样本编号、新用户和实际的 600ms 上限一并传回，按权限查询明细。](https://img.zhengyua.cn/image20261220001417667.svg?image)](https://img.zhengyua.cn/image20261220001417667.svg?image)

我会在用户发起追问时，把当时生效的条件一起带回去。上面的试算器用新用户这一行做了个本地演示。保持默认的 400ms，打开开关，点「预览追问条件」，就能看到下面这几个字段。

```json
{
  "sample_id": "home-feed-20261218-v1",
  "cohort": "new_user",
  "timeout_ms": 600,
  "original_timeout_ms": 1000
}
```

服务端得保留第一次查询的明细快照，或者能按数据版本还原同一批请求。`sample_id` 指向这批数据，过了零点再追问，也不会因为「昨天」变了而查到另一天。

拿到这几个条件，查询工具就可以在原样本里找出耗时大于 600ms、在 1 秒内成功返回的新用户请求。如果当初只存了那张统计表，给它编个样本号也找不回明细。至于能查哪些日志，仍然由服务端按当前用户的权限决定。

### 2.3 一个生成式 UI 请求，完整走过哪些环节？

前面的 JSON 只描述了追问条件，还没有描述页面本身。如果让我做这套试算器，我会给每个页面实例分配一个唯一的 `view_id`，再给页面结构分配一个递增的 `revision`。组件也要有稳定的 `component_id`，不能因为模型多输出了一段文字就换一个身份。

页面第一次交给客户端时，可以只带上允许使用的组件和数据引用。

```json
{
  "view_id": "view_20261219_a8f2",
  "revision": 1,
  "sample_id": "home-feed-20261218-v1",
  "components": [
    {"component_id": "base-timeout", "type": "slider", "value": 400},
    {"component_id": "new-user-bonus", "type": "switch", "value": false},
    {"component_id": "new-user-fallback", "type": "metric", "value": 320}
  ]
}
```

[![服务端先返回带 view_id、revision 和 sample_id 的页面描述。UI Runtime 负责隔离执行和状态合并，服务端负责鉴权、数据查询和写操作。](https://img.zhengyua.cn/image20261220010236368.svg?image)](https://img.zhengyua.cn/image20261220010236368.svg?image)

这里要把两类交互分开。拖动滑块、打开「给新用户多等 200ms」这类操作，可以直接用已经下发的 34 个计数在客户端重算，不需要再调模型，也不需要回服务端。只有切换分组、下钻具体请求或保存线上配置时，才需要发事件。

```json
{
  "view_id": "view_20261219_a8f2",
  "revision": 1,
  "client_seq": 8,
  "action": "inspect_slow_requests",
  "sample_id": "home-feed-20261218-v1",
  "cohort": "new_user",
  "timeout_ms": 600
}
```

服务端收到这类事件后，要先检查用户是否有权访问 `view_id` 和 `sample_id`，再把动作映射到已注册的查询函数。`client_seq` 用来丢弃乱序的旧响应，`revision` 用来标识服务端发来的页面结构。模型继续输出一段解释时，只更新对应组件，客户端保留用户已经改过的值。需要修改共享状态时，还要要求事件里的 `revision` 仍然匹配，并在冲突时返回最新快照，不静默覆盖。

追问时不需要把整棵页面或全部日志再塞给模型。可以带回 `sample_id`、`view_id`、人群和实际生效的超时时间，原始上限由 `sample_id` 的元数据反查。服务端重新检查用户权限，再从同一批样本里查明细。如果样本已经过期，就明确提示快照失效，询问是否按新的时间窗口重查，不能静默换成另一批数据。

### 2.4 哪些能力可以交给模型？

我会把模型的权限分成三层。

- **可以交给模型的部分**：选择标题、布局、已有的只读组件，把滑块绑定到已注册的本地或远端函数
- **需要由运行时限制的部分**：组件类型、函数参数、调用次数、执行时间和内存上限。模型生成的 JavaScript 只能在隔离环境里运行，具体可以是带严格 CSP 的独立 iframe，也可以是只通过白名单桥接通信的受限 JS VM
- **必须留在服务端的部分**：租户和数据范围、`view_id` 与 `sample_id` 的归属、敏感字段脱敏、修改线上配置、写入数据库和发送消息。写操作还要由可信宿主界面展示服务端解析后的真实参数，再经过用户确认，不能因为模型生成了一个按钮就拥有写权限

所以，前面这个试算器可以允许模型组合滑块、分组表和本地交互。真正把首页超时改成 600ms，应该调用一个有明确参数、权限和审计记录的服务端接口。组件异常时由 Error Boundary 隔离，并退回静态汇总表或 Markdown。远端查询超时则回滚控件，或者把旧指标标成「对应 400ms」，不能让页面看起来像是 600ms 的结果。

如果组件目录已经覆盖了这些交互，我会优先让模型在目录里组合。只有只读探索确实需要临时交互，而且组件目录表达不了时，才开放受限代码。

[Alation 分享的接入案例](https://www.alation.com/blog/a2ui-mcp-apps-component-catalog/)里也有类似的分工。Claude 调用 `show_feed` 后，模型读到一份精简摘要，展示所需的数据另交给查看器。用户可以自己展开指标、查看 SQL，点「Go deeper」才把新的问题发回对话。在这个场景里，报表和查看器都是现成的，模型用不着现场写代码。

换到 ChatGPT，用户上一秒可能在对比两份旅行计划，下一秒又想拖动时间轴看星轨。要提前把这些界面都准备好，就很难了。

## 3. ChatGPT 为什么没有把 HTML 作为默认回答格式？

上面的试算器就是用 HTML 和 JavaScript 写的，单独交付这样一个工具完全够用。ChatGPT 要考虑的事情又多了一层。用户希望像看一段普通回答那样，内容一边出来，自己就可以一边操作。

OpenAI 在文章里提到，他们之前试过两种方式。

- **提前做好卡片。** 问一个城市的天气，模型填几个参数就能展示。问两个城市周末去哪儿玩，原来的卡片可以放两张，但很难临时把两地同一时段的降雨量对齐比较
- **直接写 HTML。** 布局和交互都很灵活，但每次都要生成样式和页面结构。移动端还要在对话里嵌入 WebView，多个 WebView 同时打开时，他们甚至遇到过应用崩溃

Intelligent UI 保留了 Markdown，让模型可以穿插使用自有组件的 JSX 和 JavaScript。这里面有两个实现细节我觉得很有意思。

### 3.1 代码都没写完，怎么先把界面展示出来？

比如模型刚写完一个容器的开始标签，结束标签还没出来。照常规做法，得先等这段 JSX 写完整，才能编译。

服务端的编译器会先帮它补上结束标签，客户端先把目前能展示的部分画出来。后面子组件陆续生成，再往里面补。滑块需要的那一小段交互逻辑，也可以紧挨着滑块提前输出，不用等到整篇回答末尾。

组件本身还带有默认的间距、样式和行为。一个很直接的收益是，**模型少写的那几行样式，也就是用户不用等的那一段生成时间。**

### 3.2 我刚打开的开关，怎么又关了？

假设模型还在继续输出分析，我已经把「给新用户多等 200ms」打开了。要是每收到一版程序就重新初始化，等分析写完，这个开关又会回到关闭状态。

[![服务端增量编译模型输出，客户端先渲染控件，用户将开关打开。后续的分析到达时，保留同一控件的状态，新用户上限仍为 600ms。](https://img.zhengyua.cn/image20261220001417668.svg?image)](https://img.zhengyua.cn/image20261220001417668.svg?image)

ChatGPT 在客户端的隔离环境中运行服务端编译出来的 JavaScript。随着程序更新，运行时会识别哪些组件还是之前的组件，保留它们的状态，再把需要更新的部分交给各端渲染。移动端最终展示的是原生视图。

这套机制还会影响只需要文字回答的请求。按 OpenAI 披露的压测数据，早期启用整套机制后，他们测试的各种负载下，服务端 CPU 用量都翻了一倍多。经过优化，到发布时，额外开销降到了百分之几。

## 4. 如果是自己做 Agent，要不要也写一套编译器？

如果是我来做上面的试算器，用现成的组件就够了。

今天看新老用户，明天按地区看，后天比较两个 App 版本。分组方式一直在变，给定一个超时时间，怎么从数据里取出对应的计数，这段逻辑倒是挺稳定的。

这里可以参考 Google 的 [A2UI 1.0](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)。应用提前注册可以使用的组件和函数，Agent 通过结构化消息描述页面，客户端用自己的组件渲染。[协议](https://a2ui.org/specification/v1.0-a2ui/)也支持单独更新数据、调用本地或远端函数。

拿试算器举例，可以提前注册一个「按超时上限取计数」的函数。Agent 把滑块、开关和分组表放到一起，再把控件的值绑定到这个函数的参数上。这样哪怕换了页面布局，新老用户的统计口径也能保持一致。

两种方案都能复用客户端已有的组件。我比较关心的区别在于，临时缺一段交互逻辑的时候，Intelligent UI 允许模型现场写一段 JavaScript。用上面这套 A2UI 方案，应用得先把相应的函数提供出来。

| 场景和约束 | 我会怎么选 |
| --- | --- |
| 高频查看，布局稳定，延迟和权限要求严格 | 固定看板或普通业务页面 |
| 人群和指标经常变化，但取数逻辑可以提前封装 | 让 Agent 从组件目录和函数里组合 |
| 低频探索，交互临时，数据只读，组件目录表达不了 | 让模型生成一小段受限代码，在隔离环境里运行 |
| 需要修改线上配置、发送消息或写入业务数据 | 使用服务端写接口和明确的确认流程 |

## 5. 什么样的回答值得做成一个工具？

我觉得这个例子里，最能体现生成式 UI 价值的，是那个「给新用户多等 200ms」的开关。

如果我一开始就知道要对比哪两个方案，让 Agent 返回一张对比表就够了。实际查数据的时候，往往是看到那 680 次里有 320 次来自新用户，我才想到还可以这么调。

**这个工具可能只在今天这场讨论里用得上，但在这十分钟里，我想来回试十几次。**

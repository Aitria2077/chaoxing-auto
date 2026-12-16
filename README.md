# 学习通自动播放助手（chaoxing-auto）

用本机 **Microsoft Edge** 驱动学习通网页：正常 1.0x 播放视频、静音保活、翻完 PPT/文档、自动做章节测验、全部任务点完成后进下一节。

**不做的事**：不改 `currentTime`、不加速、不伪造 `ended`、不伪造进度上报。所有进度都来自真实播放。

两种用法：**图形界面**（推荐）和 **命令行**。


## 运行环境（换电脑跑之前必看）

> **下载的是 247 MB 的 `chaoxingAuto.zip`（便携版）？**
> 那这一节可以直接跳过 —— Node.js 和 Chromium 内核都已经打包在里面，解压双击就能用。
>
> 只有下载 **6.6 MB 的 `学习通托管助手.zip`（精简版）** 才需要看下面这些。

这个包 **不是完全绿色免安装的**。除了自带的 `node_modules`，还依赖两样外部东西，缺了会直接报错。

### 1. Node.js

`学习通托管助手.exe` 只是个启动器，它得找到 `node.exe` 才能把服务跑起来。

**报错长这样：**

```
找不到 Node.js
```

**两种解法：**

| 方式 | 做法 |
|---|---|
| 省事 | 装 [Node.js LTS](https://nodejs.org/)，装完重开程序 |
| 便携 | 把 `node.exe`（约 80 MB）复制到 `学习通托管助手.exe` 旁边 |

先在命令行敲 `node -v`，能出版本号就说明有了。

### 2. Playwright 的浏览器内核

`node_modules` 里只有 `playwright-core` 的**代码**，**没有浏览器二进制**。它默认会去这个目录找内核：

```
C:\Users\<用户名>\AppData\Local\ms-playwright\chromium-1255\chrome-win64\chrome.exe
```

**报错长这样：**

```
browserType.launch: Executable doesn't exist at
C:\Users\Administrator\AppData\Local\ms-playwright\chromium-1255\chrome-win64\chrome.exe
```

**解法：在报错的那台电脑上执行一次**

```bash
npx playwright install chromium
```

如果提示找不到 npx，先装完整版：

```bash
npm i -g playwright
npx playwright install chromium
```

下载约 150 MB，只做一次。内核缓存在 `%LOCALAPPDATA%\ms-playwright\`，以后换项目也能复用。

**如果那台电脑上不了外网：** 把本机的 `C:\Users\<你的用户名>\AppData\Local\ms-playwright\` 整个文件夹拷过去，放到同样的位置即可。

### 3. Microsoft Edge

程序用 `playwright-core` 驱动系统自带的 Edge，一般 Windows 10/11 都有。

检查这个路径在不在：

```
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

### 换电脑前的检查清单

| 需要 | 怎么查 |
|---|---|
| Node.js | 命令行敲 `node -v`，能出版本号 |
| Playwright 内核 | `%LOCALAPPDATA%\ms-playwright\chromium-*` 是否存在 |
| Microsoft Edge | 上面那个 msedge.exe 路径是否存在 |

三样齐了再双击 `学习通托管助手.exe`，就不会再报上面那些错。

---
---

## 一、图形界面（托管面板）

双击 **`学习通托管助手.exe`**。

窗口会自己起服务并打开控制面板（`http://127.0.0.1:5959`）。关掉这个窗口 = 停止任务 + 关浏览器 + 结束服务。

### 使用流程

```
点「一键托管启动」
  → Edge 自动打开学习通
  → 已登录则跳过扫码；没登录就等你扫
  → 你在浏览器里点进课程、点开章节
  → 面板自动进入「托管中」，两个助手按钮亮起
  → 按需开启助手
```

### 两个助手是解耦的

```
导航（常驻）  检查任务点 / 翻文档 / 进下一节
   ├─ 视频助手   只管播放、保活、多段切换
   └─ 解题助手   只管章节测验、视频弹题
```

- 只开视频助手 → 播完照样能进下一节
- 只开解题助手 → 做完题也能推进
- 两个都关 → 仍会检查任务点，并提示你开哪个

### 没有 API Key 时

点「解题助手」会弹窗要求填写 Key，并说明需要**多模态（能看图）模型**。Key 存在 `.secrets/answer-api.json`，不进 `config.json`，也不会上传。

---

## 二、命令行

```bat
:: 直接进某一章
run.cmd --url "https://mooc1.chaoxing.com/mycourse/studentstudy?chapterId=xxx&courseId=xxx&clazzid=xxx&cpi=xxx&enc=xxx&mooc2=1&hidetype=0&fanyaVersion=0&openc=xxx"

:: 或者从首页开始，手动点进课程
run.cmd
```

首次运行：Edge 会打开登录页，**手动登录一次**，登录态存在 `.edge-profile/`，之后免登录。

### 配置 AI 自动答题（可选）

```bat
set-key.cmd
```

按提示粘贴 API Key（输入不回显），会先做一次连通性测试。Key 存在 `.secrets/answer-api.json`：

- 不写进 `config.json`
- 已在 `.gitignore` 中排除
- 也支持环境变量 `ANSWER_API_KEY` / `ANSWER_API_URL` / `ANSWER_API_MODEL`

支持任何 OpenAI 兼容的多模态接口。实测这套 key 下可用的模型：

| 模型 | 读图 | 耗时 | 适合 |
|---|---|---|---|
| `qwen3-omni-flash` | ✔ | 321ms | 选择/判断题 |
| `qwen-vl-ocr` | ✔ | 283ms | 纯文字识别 |
| `qwen3.5-omni-plus` | ✔ | 698ms | 通用 |
| `qwen3-vl-plus` | ✔ | 1177ms | 填空/简答（默认） |
| deepseek / glm / kimi | ✘ | — | 这个网关下不吃图片 |

脚本默认分档：选择/判断走 `fastModel`，填空/简答走 `model`。

---

## 三、自己编译 exe

exe 只是个启动器：找 Node → 起面板 → 打开浏览器 → 退出时清理。真正的逻辑在 `src/`，改完代码**不用重新编译 exe**，刷新页面就生效。

改动了 `tools/Launcher.cs` 才需要重编：

```bat
cd chaoxing-auto
"C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe" ^
  /nologo /target:winexe /optimize+ ^
  /out:"学习通托管助手.exe" ^
  /reference:System.dll ^
  /reference:System.Drawing.dll ^
  /reference:System.Windows.Forms.dll ^
  /reference:System.Management.dll ^
  tools\Launcher.cs
```

编译产物约 11 KB，不依赖 .NET SDK（Windows 自带 .NET Framework 4.x 的 `csc.exe` 就够）。

**为什么不做成单文件**：Playwright 带浏览器驱动上百 MB，全塞进 exe 会到 100 MB 以上，且每次改逻辑都要重打包。启动器 + 项目目录的组合更实用。

exe 找 Node 的顺序：

1. 同目录 `node.exe`
2. 同目录 `runtime\node.exe`
3. 系统 `PATH`
4. `Program Files\nodejs\node.exe`
5. 本机 `.dsh\dsh-runtimes\...\node.exe`

换电脑时装个 Node.js，或把 `node.exe` 拷到 exe 旁边即可。

---

## 工作流程

```
进入章节
  ├─ 视频助手开着      → 播放（1.0x，静音），播完自动找本章其它视频
  ├─ 视频播完 / 无视频 → 翻 PPT、文档
  ├─ 解题助手开着      → 做章节测验（题库 → 模型 → 需要时联网搜索）
  ├─ 全部任务点满足    → 点「下一节」
  ├─ 点不动           → 下滑扫描一次，找没加载出来的任务点
  ├─ 本章什么东西都没有 → 用左侧目录跳到下一章
  └─ 你正在操作页面    → 暂停自动跳转（20 秒无操作后恢复）
```

两个助手都是**默认关闭**的，点「一键托管启动」不会自动打开，需要手动点。

判断依据全部来自学习通自己的 DOM：

| 状态 | DOM |
|---|---|
| 章节是否完成 | `.posCatalog_select#cur<id> > .icon_Completed` |
| 单个视频任务点是否完成 | `.ans-attach-ct.ans-job-finished` |
| 视频播放器状态 | `.video-js` 容器 + `<video>` |
| 待完成任务点数量 | `.catalog_points_yi`（"N个待完成任务点"） |

---

## 踩过的坑（重要）

这些都是实际调试中踩到并修掉的，改代码前先看一遍。

### 1. 点进课程开了新标签页，脚本只盯第一个

**现象**：登录后点课程，脚本一直说"等待播放页"。
**原因**：学习通点课程开新 tab，`context.pages()[0]` 拿不到。
**修法**：`pickPage()` 每轮按 URL 打分选页面（含 `studentstudy` 最高分），`context.on('page')` 跟踪新标签。

### 2. 点击目录切换章节，主页面 URL 不变

**现象**：点了 7.3，脚本还认为在旧章节。
**原因**：学习通用 AJAX 换 `knowledge/cards` 里的内容，`history` 不更新。
**修法**：从目录项的 `onclick="getTeacherAjax('courseId','classId','chapterId')"` 里直接取 chapterId 构造 URL。

### 3. `.nextChapter` 绕过任务点校验

**现象**：章节测验没做，却被跳到下一节。
**原因**：`clickNext()` 的候选里有 `.nextChapter`，那是侧边目录的跳转链接，不走校验。
**修法**：只保留页面底部的 `#prevNextFocusNext` / `.prev_next .next`。

### 4. 文本兜底点到弹窗里的「下一节」

**现象**：弹"当前章节还有任务点未完成，是否去完成？"，点了「下一节」后强跳。
**原因**：`clickNext()` 有 `text=下一节` 兜底，命中了弹窗按钮。
**修法**：删掉文本兜底，只认底部那个真按钮。

### 5. 章节测验懒加载，检测不到

**现象**：脚本以为这章没测验，直接下一节。
**原因**：测验 iframe 在页面下方，不滚动不加载。
**修法**：点下一节前从头到尾慢速滚一遍（500px 一步，350ms），统计 iframe 增量。

### 6. 填空题是 UEditor，不是 input

**现象**：填空全部空白提交。
**原因**：学习通填空/简答用 UEditor 富文本（内嵌 iframe），没有 `<input>`。
**修法**：`UE.getEditor('answerEditor<qid><空序号>').setContent(text)` + `sync()`。qid 从题目里的 `input[name^=tiankongsize]` 或 `li[qid]` 取。

### 7. 选择题 DOM click 不生效

**现象**：选项看着选了，提交后全空。
**原因**：学习通选项靠 `onclick="addChoice(this)"`，直接 `.click()` 不触发状态更新。
**修法**：调 `window.addChoice(el)`，再回退真实鼠标点击。

### 8. 提交按钮混进了"暂时保存"

**现象**：日志说"已提交"，作业状态还是"待完成"。
**原因**：候选列表里 `#tempsave` 排在 `.btnSubmit` 前面，点成了暂存。
**修法**：删掉 `#tempsave`，只点 `.completeBtn` / `.btnSubmit` / `text=提交`。

### 9. 确认弹窗的按钮也叫「提交」

**现象**：提交后卡住，作业没交。
**原因**：二次确认弹窗按钮是「取消 / 提交」，脚本却在找"确定"。
**修法**：`confirmDialog()` 先定位含「取消」的弹窗，再点它内部的「提交」，最多连续确认 3 层。

### 10. 题干是字体反爬，文本是乱码

**现象**：DOM 里读到 `岏MySQL岌,岍局岎量前面使岋岐字岊是()`。
**原因**：学习通用自定义字体映射生僻字，渲染正常但 `textContent` 是乱码。
**修法**：题库按 `workId + 题号` 定位而不是题干文字；新题靠截图 + 视觉模型作答。

### 11. 视频被 2 倍速播放

**现象**：10:31 的视频 5 分 15 秒就播完，任务点判不过。
**原因**：播放器记住了之前的倍速设置。
**修法**：`readState()` 每轮强制 `playbackRate = 1`。

### 12. 播完后播放器重置回封面，脚本误判

**现象**：日志刷"本段视频播放完毕"，但页面停在封面，点下一节一直被拦。
**原因**：学习通把 `currentTime` 清零、显示播放按钮，脚本仍读到结尾值。
**修法**：点下一节失败时先看 `paused || t < 1`，是就重新拉起播放。

### 13. 一节有两个视频，只播了第一个

**现象**：8.6 反复播 10:31 那个视频，任务点永远不过。
**原因**：`findVideoFrame()` 只返回第一个 `<video>`，第二个（15:15）从头到尾没人管。
**修法**：`videoFrames()` 遍历所有 `ananas/modules/video` frame，`keepAllVideosPlaying()` 逐个拉起。

### 14. 第二段视频 `duration` 为 0 被跳过

**现象**：找到了第二个视频但不播。
**原因**：懒加载视频元数据未就绪，`duration = null`，`if (!(s.d > 0)) continue` 直接跳过。
**修法**：`d` 为 0 也要尝试点播放按钮（点一下就会触发加载）。

### 15. 已播完的视频反复重播

**现象**：每次重启都从第一个视频开始，浪费十几分钟。
**原因**：脚本不记得哪个视频播过。
**修法**：优先用学习通的 `.ans-job-finished` class 判断；读不到时回退到 `video-state.json`（10 位哈希，每章上限 30 条）。

### 16. `dismissPopups` 点「去学习」把页面拽回测验

**现象**：用户滚上去看视频，页面自己滑回章节测验。
**原因**：「去学习」是学习通"滚动到未完成任务点"的按钮，每 tick 都被点一次。
**修法**：从弹窗关闭列表里删掉，只留「继续学习 / 我知道了 / 继续观看」。

### 17. `detectQuiz` 把作业页题目当成视频弹题

**现象**：章节测验的选项被反复点击，页面反复滚动。
**原因**：弹题识别器扫所有 frame 找 `.questionBox`，作业页每道题也带这个 class。
**修法**：`detectQuiz` 跳过 `doHomeWorkNew` / `work` / `exam` frame，作业统一交给 `handleChapterQuiz`。

### 18. 任务点没完成时日志刷屏 + 重复点下一节

**现象**：`本段视频播放完毕` 从第 1 段刷到第 55 段。
**修法**：同一段视频 20 秒冷却 + `finishedLogged` Set 去重。

### 19. 页面跳转时 Playwright 调用挂住

**现象**：点下一节后日志彻底停住，进程还在但不做事。
**原因**：旧 iframe 被销毁，`evaluate` 长时间不返回。
**修法**：所有关键调用套 `withTimeout()`，超时走兜底值；加 15 秒心跳日志证明循环还活着。

---

### 20. 选项的选中态在 `aria-checked`，不在 class

**现象**：点了几十次，一个选项都没选上，日志一直 `选中0/4`。
**原因**：选项长这样——

```html
<li class="font-cxsecret before-after" onclick="addChoice(this);"
    qid="406106903" role="radio" aria-checked="false">
  <span class="num_option choice406106903"></span>
</li>
```

`font-cxsecret` 是字体反爬用的 class，**点击前后永远不变**。真正的状态在 `aria-checked`（选中后变 `true`），选中时还会给 `num_option` 加 `check_answer`。
**修法**：判断选中一律读 `aria-checked === 'true'`，class 只作老版页面的兜底。

### 21. 用 `page.mouse` 点 iframe 里的元素，坐标会错位

**现象**：点击选项毫无反应，页面还会来回闪。
**原因**：`frame.locator(...).boundingBox()` 返回的是 **iframe 内部坐标**，而 `page.mouse.click(x, y)` 按**页面坐标**处理。iframe 有偏移时，点击落到页面别处。
**修法**：一律用 `locator.click()`，Playwright 会自动换算。**绝不**用 `page.mouse` 点 iframe 内元素。

### 22. 直接执行 `onclick` 属性，`this` 绑定错了

**现象**：手动执行 `new Function(onclick).call(el)` 看起来"执行成功"，但选项没变化。
**原因**：`new Function` 里的 `this` 不是 `el`，`addChoice(this)` 收到的是 `window`。
**修法**：改用 `el.click()`——原生 DOM click 会正确触发 `onclick="addChoice(this)"`，`this` 自动指向元素。

### 23. 「填过就不再填」导致空卷提交

**现象**：第一次填失败后，第二次直接提交了空卷。
**原因**：为了"避免反复点击"，我加了 `filledQuiz` 记录填过的作业，第二次跳过填答直接提交。但**页面重新加载后选项是空的**，脚本却以为还填着。
**修法**：去掉这个假设，每次进来都重新填（已选中的会跳过，是幂等的）。

### 24. 空卷检查只看「有没有答案」，不看「每道题有没有」

**现象**：单选中了几个、多选一个没中，照样提交了。
**原因**：检查写的是"页面上有没有任何答案"，只要有 1 个就算通过。
**修法**：逐题统计，**任何一题没答就不提交**，日志报出题号：

```
⚠ 还有 8 题没答上（第 13,14,15,16,17,18,19,20 题），拒绝提交
```

### 25. 学习通切章节是 AJAX，主页面 URL 不变

**现象**：点目录换章节后，用 `page.url()` 判断"章节变了"永远失败。
**原因**：学习通只换 `knowledge/cards` iframe 的内容，主 URL 保持原样。
**修法**：`chapterKey()` 跨 frame 取标识——主 URL 没有 `chapterId` 时，从 iframe 的 `knowledgeid` 取。

### 26. 用户交互检测把脚本自己的点击也算进去了

**现象**：点一次下一节后，再也不自动继续了。
**原因**：监听 `mousedown` 来判断"用户是否在操作页面"，但 Playwright 点提交、点选项、点下一节**都会触发 mousedown**。于是脚本自己把自己锁死了。
**修法**：只监听脚本不会做的事——`wheel` / `keydown` / `touchstart`。脚本的 `window.scrollTo` 也不触发这些。

### 27. 登录 cookie 是 session cookie，关浏览器就丢

**现象**：命令行模式一直免登录，换成 GUI 后每次启动都要扫码。
**原因**：学习通的 `_uid` 没设过期时间，属于会话 cookie，Chromium 关闭时按规范丢弃。之前浏览器进程一直没关，所以看起来"记得"。
**修法**：`stop()` 时把 `context.cookies()` 存进 `.auth-state.json`，启动时 `addCookies` 注回去。**关键是把 `expires` 改成 30 天后**，否则注入回去还是会话 cookie，下次照样丢。

### 28. 启动程序会打开两个控制面板

**现象**：双击 exe 出来两个一样的控制面板。
**原因**：`server.js` 启动成功后 `start http://127.0.0.1:5959`，`Launcher.exe` 检测到端口通了又调一次 `OpenPanel()`。加上 Edge 的"恢复上次标签页"，叠成两个。
**修法**：exe 启动子进程时传 `NO_AUTO_OPEN=1`，`server.js` 见到就不自己开；面板改用 `--app` 模式开独立窗口，不参与标签恢复。

### 29. `.secrets` 里的模型配置没被读全

**现象**：交叉验证一直用最弱的模型当第二裁判，准确率反而下降。
**原因**：`resolveAnswerApi()` 只复制了 `model` / `fastModel`，漏了 `strongModel` / `crossCheck`，配置写了等于没写。
**修法**：把 `.secrets` 里的字段全部读进来。这类"配置项静默失效"最难查，新增字段时记得同步读取逻辑。

### 30. Bing 中文搜索基本不可用

**现象**：拿整段题干去搜，返回的全是"进一步"这个词的词典解释。
**原因**：Bing 会把长句拆成词条，前面的虚词干扰严重。
**修法**：换成 360 搜索（`so.com`），题库类站点覆盖好很多；同时在搜索前清掉题号、`【单选题】` 这类噪声。

---

## 答案准确率

**当前水平：思政/文科类章节测验 50–70%**。这不是程序 bug，是模型能力上限。

| 手段 | 实测效果 |
|---|---|
| 主模型 `qwen3-vl-plus` | 三个模型里最准的 |
| 双模型投票 | **更差**（弱模型拖后腿），默认已关 |
| 联网搜索辅助 | 能救回搜到题库原题的题目，不是每题都有 |
| 提示词优化 | 有小幅改善（强调"资料里有答案就优先用"） |

### 什么题容易错

纯知识记忆题，比如：

```
（　）进一步充实了国防和军队现代化的目标任务和发展步骤，
  明确提出确保2027年实现建军一百年奋斗目标。
```

模型不知道具体是哪个全会提的，就一定会猜错。多问几次也没用。

### 怎么补救

最有效的是**人工补答案**：

```bat
:: 桌面文件夹里的题库核对清单
type 题库核对.txt
```

打开学习通的「答题详情」，对照清单找出错题，然后两种改法：

1. 直接编辑 `answers.json`：找到对应 `workId` 条目，改 `a` 字段
2. 告诉我「55351432 第7题应该是 C」，批量改

题库命中时不再调模型，所以补一次就一劳永逸。

### 搜索配置

```json
{
  "model": "qwen3-vl-plus",
  "fastModel": "qwen3-omni-flash",
  "strongModel": "qwen3.5-omni-plus",
  "crossCheck": false,
  "searchAssist": true
}
```

- `crossCheck: true` 会开双模型投票，实测降准确率，建议保持 `false`
- `searchAssist: true` 时，模型答不上来或题干含知识型关键词（提出/确立/会议/全会/于XXXX年…）才联网，常识题不搜，省 token

### 深度搜题（控制面板开关）

面板上有个「深度搜题」开关，开了之后**每道题都联网**，并且同时查 360 和 Bing，结果合并去重后再交给模型比对。

| | 普通模式 | 深度搜题 |
|---|---|---|
| 触发条件 | 模型答不上 / 知识型题干 | 每道题 |
| 搜索源 | 360 优先，失败退 Bing | 360 + Bing 并行 |
| 每题耗时 | 约 0.6–1.7 秒 | 约 2–3 秒 |
| token 消耗 | 1–2 次调用 | 2–3 次调用 |

**开关上写明了**：「虽然会提高正确率，但会更消耗时间和 token」。默认关闭，用户自己权衡。

开关状态存在 `config.json` 的 `searchAlways` 字段，重启后保留（两个助手不保留，每次默认关闭，这个是配置项所以记住）。

---

## 运行产物的清理

程序会自己管好磁盘占用，不会无限堆积：

| 对象 | 策略 |
|---|---|
| shots/ 测验截图 | 启动时清理：超过 7 天或超出 200 张的全部删掉 |
| shots/ 单份作业 | 该作业提交成功后立即删除它的题目图 |
| untime.log | 超过 5 MB 自动轮转为 untime.log.old（只保留一份） |
| nswers.backup-*.json | 手动清理，每次改题库前自动生成 |

如果磁盘紧张，直接把 shots/ 整个删掉也没事——那是诊断用的临时文件，不影响运行。

---

## 体积与磁盘占用

### 实测占用（桌面副本）

| 项 | 大小 | 说明 |
|---|---|---|
| `node_modules` | 13.3 MB | 只有 playwright-core 一份 |
| `shots/` | 约 5 MB | 测验截图，会自动清理 |
| `src/` + `ui/` | 0.2 MB | 源码 |
| **总计** | **约 20 MB** | 不含浏览器配置目录 |

### 两个吃空间的坑（已修）

**① `node_modules` 里 playwright-core 存了两份**

pnpm 的目录结构是 `node_modules/playwright-core` 加 `node_modules/.pnpm/playwright-core@x.y.z`。用 Copy-Item 复制整个文件夹时，符号链接会被展开成实体副本，于是变成 13 MB × 2。

打包时删掉 `.pnpm` 即可，功能不受影响（已验证：能加载、能启动浏览器、e2e 全过）。

**② `.panel-profile` 涨到 758 MB**

控制面板用 `--app --user-data-dir=.panel-profile` 开独立窗口。Edge 会往这个目录塞缓存：`component_crx_cache` 185 MB、`ProvenanceData` 168 MB、`Default` 288 MB……

面板只是显示本地页面，不需要任何持久数据。现在改成：

- 每次打开面板前先删掉整个 `.panel-profile`，让 Edge 重建（重建后只有 12 MB）
- 启动参数加 `--disk-cache-size=1 --disable-application-cache`，从源头抑制缓存

### 想进一步压缩

`shots/` 里的 png 是诊断用的临时文件，随时可以整个删掉，不影响运行。

---

## 豆包模式（免 API Key）

没有 API Key 也能答题：把题目交给本机登录的**豆包网页版**，用它内置的联网搜索找答案。

### 怎么用

1. 点面板上的「打开豆包网页」
2. 在弹出的窗口扫码登录（只需一次，登录态存在 `.doubao-profile`）
3. 打开「豆包模式」开关
4. 进课程，开解题助手

### 面板开关

```
豆包模式  [免 Key]
开启后答题交给本机的豆包网页版，不消耗 API token。
豆包内置联网能力，可以自己搜资料。
需要先登录网页版豆包（点下面的按钮打开豆包网页，扫码登录一次，之后免登录）

[ 已关闭 ]  [ 打开豆包网页 ]
```

### 答题流程

```
每道题
  → 截图（复用测验页已有的题图）
  → 传给豆包输入框（图片 + 文字题干 + 选项）
  → 等回答稳定（连续 3 次内容不变）
  → 解析答案字母 / 填空内容
  → 写入题库，标记来源「豆包」
  → 解析不出来 → 自动退回 API 模型
```

### 答案解析

豆包的回答格式不固定，所以解析做了四层兜底：

| 模式 | 例子 |
|---|---|
| 答案标记 | `答案是B`、`正确答案：B` |
| 选择动词 | `应选 B 项` |
| 开头字母 | `B`、`（B）`、`AC` |
| 选项文本反查 | `这道题选博鳌亚洲论坛年会开幕式` → B |

解析不出来会记日志：`豆包回答里解析不出字母，原文：…`

### 实测

用两道真题验证（正确答案都是 B）：

```
2022年4月，习近平在（　）上提出全球安全倡议。
→ 豆包：搜索 1 个关键词，参考 6 篇资料 | B   ✓

全面推进依法治国总目标是（　）。
→ 豆包：搜索 1 个关键词，参考 6 篇资料 | B   ✓
```

豆包会自己联网搜索，不需要额外配置。

### 注意

- **独立浏览器配置**：豆包用 `.doubao-profile`，和学习通浏览器完全隔离
- **答题间隔**：两次提问至少隔 3 秒，避免被限流
- **单题超时**：最多等 90 秒
- **免费额度**：豆包网页版有免费次数，超了会提示
- **UI 自动化**：不是官方 API，豆包改版时可能失效，选择器都写了候选列表

---

### 豆包模式和 API Key 的关系

**豆包模式开启时，不需要 API Key。** 解题助手的开启条件按这个规则判断：

```
点「解题助手」
  ├─ 豆包模式开着        → 直接开启，不弹 Key
  ├─ 豆包模式关着 + 有 Key → 直接开启
  └─ 豆包模式关着 + 无 Key → 弹出 Key 输入框
```

解题助手卡片上现在有：

```
[ 已关闭 ]  [ 输入 API Key ]  输入 API Key 后才会解题
```

状态文案会跟着变：

| 情况 | 显示 |
|---|---|
| 都没配 | `输入 API Key 后才会解题` |
| 有 Key | `API Key 已配置`（绿色） |
| 豆包开着 | `豆包模式已开启，无需 API Key`（绿色） |

另外：两个助手卡片在「未运行」状态下是禁用的（`.card.disabled` 带 `pointer-events: none`），
必须点过「一键托管启动」进入课程后才能切换。这是原有设计。

### 缓存清理（体积优化）

浏览器 profile 里的缓存会不断增长，实测能到 ~200 MB。程序启动时会自动清掉这些**纯缓存**目录：

```
Default/Cache、Default/Code Cache、Default/GPUCache、Default/ShaderCache
GPUPersistentCache、BrowserMetrics、component_crx_cache
extensions_crx_cache、ProvenanceData、Edge Wallet、Edge Shopping
```

**登录态完全不受影响**——Cookies、Local Storage、Login Data 都不在清理范围。

实测效果：

| | 清理前 | 清理后 |
|---|---|---|
| `.edge-profile` | 106.8 MB | 8.6 MB |
| `.doubao-profile` | 95.5 MB | 15.6 MB |
| `.panel-profile` | 52.8 MB | 启动时重建 |
| **总计** | **270 MB** | **39 MB**（不含面板运行时） |

注意事项：

- 清理必须在浏览器关闭时进行，文件被占用会跳过（不会报错）
- 面板窗口开着时它的 profile 删不掉，关掉面板后下次启动会清
- 删完浏览器会自己重建缓存，所以第一次打开页面会稍慢一点

## 参数

```bat
run.cmd --url <章节地址> [--no-ask] [--bank answers.json] [--profile 目录] [--headless]
```

| 参数 | 说明 |
|---|---|
| `--url` | 启动后直接打开的地址 |
| `--no-ask` | 不做人工兜底输入（无人值守） |
| `--bank` | 指定题库文件 |
| `--profile` | 指定浏览器配置目录（换账号用） |
| `--headless` | 无头模式（仅调试） |
| `--exit-after <秒>` | N 秒后自动收尾 |

`config.json` 常用项：

| 键 | 默认 | 说明 |
|---|---|---|
| `tickMs` | 1200 | 状态轮询间隔 |
| `autoNext` | true | 播完自动下一节 |
| `skipCompletedChapter` | true | 已完成的章节直接跳过 |
| `stuckTimeoutSec` | 120 | 进度多久不动算卡死 |
| `noVideoTimeoutSec` | 40 | 无视频页面停留多久跳下一节 |
| `keepAliveMouse` | true | 轻微移动鼠标防挂机 |
| `answerApi.model` | qwen3-vl-plus | 填空/简答用的模型 |
| `answerApi.fastModel` | qwen3-omni-flash | 选择/判断用的模型 |

---

## 故障排查

| 现象 | 先看什么 |
|---|---|
| 一直"等待播放页" | 是否开了新标签页？`pickPage` 会跟，但登录页不算 |
| 日志停住不动 | 看还有没有"心跳"，没有说明某个 Playwright 调用挂住了 |
| 反复播同一个视频 | 检查 `.ans-job-finished` 有没有正确加上；`video-state.json` 是否残留旧记录 |
| 弹"还有任务点未完成" | 看 `待完成任务点` 数量，多半是第二段视频或测验没做 |
| 测验填了但提交后是空的 | 选择题要用 `addChoice`，填空要用 `UE.getEditor().setContent()` |
| 题干全是怪字 | 正常，那是字体反爬；靠截图和 workId 定位 |
| exe 提示找不到 Node.js | 装个 Node.js，或把 `node.exe` 拷到 exe 旁边 |
| `Executable doesn't exist at ...\ms-playwright\chromium-xxx\chrome.exe` | 缺浏览器内核，在那台电脑跑 `npx playwright install chromium`（详见「运行环境」） |
| 换电脑后一堆报错 | 先把「运行环境」那三样备齐：Node.js、Playwright 内核、Edge |
| 面板打不开（`127.0.0.1:5959`） | 端口被占；关掉其他实例，或设 `UI_PORT` 环境变量换端口 |
| 面板显示"服务已断开" | 后台 node 进程被杀了，关掉 exe 重开 |
| 点了助手没反应 | 还没进课程；状态要是「托管中」助手才生效 |
| 每次启动都要扫码 | `.auth-state.json` 缺失或过期；检查 `stop()` 是否正常执行（强杀进程不会保存） |
| 怎么点都选不中选项 | 看日志 `选中0/N`，确认判断用的是 `aria-checked` 不是 class |
| 选项选了又取消 | 幂等判断失效；已选中的不该再点 |
| 提交了但答案是空的 | 逐题检查没生效，看日志有没有 `还有 N 题没答上` |
| 手动点的章节被跳走 | 看日志有没有「检测到你正在操作页面」；可能 `chapterKey` 取不到 |

运行产物：

```
runtime.log              全量日志（去掉颜色码）
summary.json             本次运行汇总
pending-questions.json   没答上的题（题干是乱码，但 workId+题号可定位）
video-state.json         已播完视频的记录（哈希）
shots/                   测验题目截图、任务点兜底截图
```

---

## 目录

```
chaoxing-auto/
├─ 学习通托管助手.exe    双击启动（启动器）
├─ start-ui.cmd          同上，但保留命令行窗口
├─ run.cmd               命令行模式
├─ set-key.cmd           配置 AI Key
├─ config.json           配置
├─ answers.json          题库（68 条）
├─ src/
│  ├─ engine.js          托管引擎（导航/视频/解题三部分解耦）
│  ├─ server.js          控制面板 HTTP 服务
│  ├─ index.js           命令行入口（复用同一套逻辑）
│  ├─ player.js          静音 / 播放检测 / 恢复 / 弹窗
│  ├─ quiz.js            弹题识别 + 题库匹配 + 作答
│  ├─ catalog.js         下一节
│  ├─ selectors.js       选择器（改版只改这里）
│  ├─ set-key.js         交互式配置 Key
│  └─ util.js            日志 / 相似度 / 读写
├─ ui/
│  └─ index.html         控制面板页面（单文件，无依赖）
├─ tools/
│  └─ Launcher.cs        exe 启动器源码
└─ test/
   ├─ e2e.js             端到端自测（本地仿真播放页）
   ├─ selftest.js        题库匹配纯逻辑测试
   └─ fixture/           仿真页面
```

## 自测

```bat
node src\selftest.js     :: 题库匹配、归一化，无浏览器
node test\e2e.js         :: 仿真播放页 + 真实 Edge 无头驱动
```

e2e 会验证：静音、暂停恢复、弹题作答、播完下一节、未加速。
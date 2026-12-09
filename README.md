<details name="lang">
<summary><kbd>English</kbd></summary>

# Animated explainer videos

These are 8 Chinese animated explainer videos from my account 月湖见底, with animation generated from code written by AI and narration spoken by an AI clone of my voice.

<p>
  <a href="https://www.bilibili.com/video/BV1xhn26cEsi"><img src="images/01_ai_and_jobs.gif" width="24%" alt="Opening clip from 'Job Hunting Got Harder for Young People Before AI Took Off': orange metallic 3D letters reading AI drop onto a pile of resumes on a desk, scattering the sheets into neat stacks that form a monthly bar chart of youth unemployment in the UK, followed by the video title"></a>
  <a href="https://www.bilibili.com/video/BV1FdnX6METM"><img src="images/02_scam_calls.gif" width="24%" alt="Opening clip from 'Phone Scammers Are Now Being Scammed by AI': in a pop art comic style, a red vintage rotary telephone rings and shakes as the title appears, then a hand in a black glove lifts the red receiver with a speech bubble asking 'What is your password?'"></a>
  <a href="https://www.bilibili.com/video/BV1ennj6xEtD"><img src="images/03_hair_dryer.gif" width="24%" alt="Clip from 'How Do Quiet Hair Dryers Work?': the outer shell of a hair dryer turns transparent and fades away to reveal the inside, then the small motor in the handle, the air duct and the heating coil in the head highlight in orange one by one with labels"></a>
  <a href="https://www.bilibili.com/video/BV11CJZ6oErV"><img src="images/04_early_class.gif" width="24%" alt="Opening clip from '8 am Classes Steal More Than an Hour of Sleep': in a vintage halftone print style, a cartoon alarm clock wearing a burglar mask carries a sack labelled 'sleep' in a photo pinned to a detective board, stamped 'caught in the act' beneath the heading 'The 8 am Theft Case', before pulling back to linked evidence cards"></a>
</p>

*Clips from 4 finished videos, left to right: 'Job Hunting Got Harder for Young People Before AI Took Off', 'Phone Scammers Are Now Being Scammed by AI', 'How Do Quiet Hair Dryers Work?' and '8 am Classes Steal More Than an Hour of Sleep'. Click a clip to watch the whole video on Bilibili.*

- **190,000 views and 2,500 likes** for the most watched (WeChat Channels), 8 videos on three platforms
- **I designed a pipeline of multiple agents** that goes from topic and research to script and finished video
- **For 4 of the 8 videos, a scheduled task** ran overnight from topic to finished video
- **Blind review by an agent that took no part, then my review:** 7 of the 8 were revised on my feedback

Watch by searching 月湖见底 on WeChat Channels or Xiaohongshu, visiting [Bilibili](https://space.bilibili.com/384937924) (each cover at the bottom links to that video on Bilibili), or finding English versions of the earbuds and Tesla videos on YouTube at [MoonMere_H](https://www.youtube.com/@MoonMere_H).

## Models split by difficulty, with separate agents checking each step

```mermaid
---
config:
  flowchart:
    wrappingWidth: 300
---
flowchart TB
  subgraph S1["Script"]
    direction LR
    A["Topic<br>main conversation"] --> B["Research<br>Sonnet"] --> C["Script<br>Fable writes, Gemini polishes"]
    C1(["Script review<br>Opus"]) -.-> C
  end
  subgraph S2["Animation and final cut"]
    direction LR
    D["Style tests<br>Opus"] --> E["Production<br>Opus codes the animation"] --> G["Blind review<br>Sonnet"] --> F["Final review and release<br>by me"]
    E1(["First segment check<br>Sonnet"]) -.-> E
  end
  S1 --> S2
```

- **Models are assigned by difficulty:** In the project rules read before each session starts, I set both the model split and how each step is checked, with Fable writing scripts, Gemini polishing them, Opus coding scenes, reviewing scripts and making covers, and Sonnet handling research, visual checks and blind reviews. To keep the main conversation focused on discussion, direction and judgement, independent tasks such as research, scene coding and reviews go to agents that return only summaries and feedback.
- **Separate agents handle production and review:** After a script is drafted, an Opus agent that took no part in writing checks whether it sounds natural spoken aloud, keeps scrolling viewers listening and stays factually accurate without overstating anything, while separate Sonnet agents that took no part in making the video inspect only the first animated segment (checking for issues and whether the opening grabs attention) and later run a blind review on the finished video. All feedback returns to the main conversation, where each point is judged individually and only valid points are applied.
- **The blind review agent starts outside the project folder:** Agents launched inside the project folder load the project rules automatically, so starting the Sonnet reviewer outside ensures it sees no rules or production history and receives only the finished video. Its instructions come in two parts, where the first hands over the video alone (with no direction, focus areas or criteria) for an overall assessment, and only after writing that does it open the second part to check details and flag errors against the criteria.

## How a video runs overnight from topic to finished cut

4 of the 8 videos were completed overnight by a scheduled task: the evening before, I give a single direction, a session writes the brief into the video's folder and sets up a scheduled task in Claude Code, and the task then starts on time and runs from drafting candidate topics to delivering the finished video without contacting me so I can watch it in the morning. Here is how 'Phone Scammers Are Now Being Scammed by AI' ran overnight on 23 October 2026 (Melbourne time).

| Time | What happened |
| --- | --- |
| Around 22:41 the night before | I asked a session to set a scheduled task for 01:00 to make a video about AI fighting scams, with the requirement that it look striking. |
| 01:00 to 01:08 | At 01:00 the scheduled task started and read the brief and project rules. At 01:04 it launched 2 Sonnet agents for research, and at 01:08 it launched 3 Opus agents to test three very different visual styles (a cutout spy title sequence, 3D with a glass finish in Blender and pop art comics), with 5 agents running at once. |
| 01:10 to 01:40 | From 01:10 to 01:23 the main conversation wrote 20 candidate topics and checked them against the returned source texts before locking the topic. The narration script was drafted at 01:25, an Opus agent that took no part in writing reviewed it at 01:26 and returned 9 notes at 01:38 (all judged against source texts and revised by the main conversation), and at 01:40 the full narration was voiced in one pass with my cloned voice. |
| 01:56 to 02:01 | After comparing the three style tests, it picked pop art comics. The main conversation wrote the shot list for all 19 shots and the shared drawing file, then launched 3 Opus agents: one to build the opening 3D phone in Blender, one to code the remaining 3 shots of the first segment and one to make the cover. |
| 02:45 | Once the first segment finished, 2 Sonnet agents that took no part in making it inspected the output, one covering only that segment and one focusing on the transition from 3D to 2D. The main conversation reviewed their notes and sent valid fixes back to the original agents. |
| 05:05 to 05:12 | At 05:05, 3 Opus agents started coding the remaining 15 shots in parallel. At 05:07, while reading the code for the shot with the UK flag, the main conversation noticed the widths and positions of the crosses had been coded from memory and sent a Sonnet agent to look up how the flag is meant to be drawn and copy the source text back, then checked the code line by line at 05:12 and confirmed everything matched. |
| 06:00 to 07:57 | The full video finished at 06:00, and at 06:02 a Sonnet agent launched outside the project folder ran a blind review. At 07:53 the main conversation judged each note and applied two fixes, delivering the video at 07:57. |

That night used 16 agents in total, 10 on Opus (style tests, script review, scene animation and cover) and 6 on Sonnet (research, visual checks and blind review), and I did not say a word until delivery.

Four things keep a session running through the night on its own:

- **The task prompt says the job ends only with a finished video:** When a scheduled task starts, the software prepends a note saying a research report is fine whenever things are uncertain. My task prompt instructs the session to read the brief first, take every action without waiting for confirmation, and keep going until a finished video is delivered even when uncertain, never handing in a report in its place.
- **Every reply before delivery calls a tool:** Once the overnight session sends a reply with text alone and no tool call, the turn ends and nobody is awake to prompt it onward. Until the video is delivered, every reply includes a tool call to keep work moving, with progress notes sent alongside those calls.
- **Rules that would pause for me switch to the recommended option overnight:** My global rules, memory, project files and production Skill normally contain clauses that stop and ask me, such as pausing after two or three browser tool failures. A separate project file lists each of those clauses with its overnight handling: for decisions I normally make, the main conversation picks its recommended option and carries on, while for tasks it cannot perform itself (such as adjusting voice settings on the ElevenLabs website), it sets that dependent piece aside, continues the rest and logs every item.
- **The delivery message opens with what was decided for me:** It lists every decision made on my behalf and every item left pending overnight, with what was chosen, why, and what the other options were, so I can see it all at a glance when I wake up.

## Where I step in: rules, content standards and final review

I defined who handles each step, who checks it and what standards apply, and put all of it into the project rules.

I set three content standards for the videos. They are aimed at general viewers on short video platforms, so every explanation must make immediate sense to someone with no background, and the opening line and first few seconds of visuals have to keep scrolling viewers from swiping away. Every fact in the script and visuals needs support from source texts that were actually read or from real photographs, with figures taken from primary sources and nothing guessed where sources are missing. Each video ends with references formatted like an academic paper so anyone can search and find the original source.

For the first 4 videos (delivered 13 to 17 October), I proposed or picked the topics, checked the scripts line by line and gave feedback on visuals, while for the last 4 (delivered 20 to 24 October) I only gave a direction the evening before and stayed out of production. All 8 finished videos were reviewed by me, 7 of the 8 were revised on my feedback before release, and only 'Phone Scammers Are Now Being Scammed by AI' had no changes requested after delivery.

- **'Job Hunting Got Harder for Young People Before AI Took Off':** Made overnight by a scheduled task, its opening felt nowhere near striking enough when I reviewed the finished cut, so I had it redone across three versions, and the first GIF at the top of this page is the revised opening used in the final release.
- **'China's State Council Guidelines on AI and Jobs':** Also made overnight by a scheduled task, its initial title did not connect clearly enough to the document for viewers to recognise what it covered at a glance when I reviewed it, so the title and cover were redone completely, the opening line was rewritten in plain language with the full narration voiced again, and the 7th cover at the bottom of this page is the redone cover.
- **'Why Noise-Cancelling Earbuds Can't Block Your Colleague's Voice':** An earlier cut included a line describing the lowest sound the human ear can hear as stretching 17 metres in one cycle, and when I pointed out that general viewers have no intuitive feel for a length of 17 metres and the line added nothing, it was cut and the entire narration was voiced again from start to finish.

## Problems in the early videos that became rules

- **Reviews ran to version 6 or 7 without getting better:** One night a video went through six or seven rounds of edits on agent review notes and ended up almost indistinguishable from the first cut, wasting tokens on nitpicking. Now a finished video normally gets one review agent (with at most one second review after major fixes), and any single piece such as a narration script gets at most three revision rounds before an uninvolved agent reads all earlier drafts and notes to find the core problem for one final edit.
- **A smaller model got facts wrong:** Early videos used Haiku for research, which returned outdated, wrong and skewed science facts. Now all research goes to Sonnet, which must copy back the exact source sentences and URLs for every number or claim entering a script, and the main conversation uses only what is stated literally in those quotes and treats anything not written there as unfound.
- **Spliced narration sounded like two people:** The first cut of 'Plastic Brake Pedals: Smart Engineering or Cutting Corners?' stitched together clips from several narration passes, and when I reviewed it the audio sounded like two completely different voices from one part to the next. Now even a single line change requires voicing the entire narration again from start to finish in one continuous pass.

## All 8 videos

Listed in release order, each cover below links to that video on Bilibili. English versions of 'Why Noise-Cancelling Earbuds Can't Block Your Colleague's Voice' and 'How Does Tesla's Roadster Fly? It's a Rocket Trick' are available on the YouTube channel [MoonMere_H](https://www.youtube.com/@MoonMere_H).

<p>
  <a href="https://www.bilibili.com/video/BV1CVpq6BERy"><img src="images/cover_1_brake_pedal.jpg" width="24%" alt="Cover of 'Plastic Brake Pedals: Smart Engineering or Cutting Corners?'"></a>
  <a href="https://www.bilibili.com/video/BV1A5Jt6KE5U"><img src="images/cover_2_earbuds.jpg" width="24%" alt="Cover of 'Why Noise-Cancelling Earbuds Can't Block Your Colleague's Voice'"></a>
  <a href="https://www.bilibili.com/video/BV16AJh6gEfn"><img src="images/cover_3_tesla.jpg" width="24%" alt="Cover of 'How Does Tesla's Roadster Fly? It's a Rocket Trick'"></a>
  <a href="https://www.bilibili.com/video/BV1ennj6xEtD"><img src="images/cover_4_hair_dryer.jpg" width="24%" alt="Cover of 'How Do Quiet Hair Dryers Work?'"></a>
  <a href="https://www.bilibili.com/video/BV11CJZ6oErV"><img src="images/cover_5_early_class.jpg" width="24%" alt="Cover of '8 am Classes Steal More Than an Hour of Sleep'"></a>
  <a href="https://www.bilibili.com/video/BV1xhn26cEsi"><img src="images/cover_6_ai_and_jobs.jpg" width="24%" alt="Cover of 'Job Hunting Got Harder for Young People Before AI Took Off'"></a>
  <a href="https://www.bilibili.com/video/BV1XsHw6JEqg"><img src="images/cover_7_policy.jpg" width="24%" alt="Cover of 'China's State Council Guidelines on AI and Jobs'"></a>
  <a href="https://www.bilibili.com/video/BV1FdnX6METM"><img src="images/cover_8_scam_calls.jpg" width="24%" alt="Cover of 'Phone Scammers Are Now Being Scammed by AI'"></a>
</p>

1. [Plastic Brake Pedals: Smart Engineering or Cutting Corners?](https://www.bilibili.com/video/BV1CVpq6BERy) · 13 October · 4:38
2. [Why Noise-Cancelling Earbuds Can't Block Your Colleague's Voice](https://www.bilibili.com/video/BV1A5Jt6KE5U) · 17 October · 3:11 · [English version on YouTube](https://www.youtube.com/shorts/eG-PJFfWs5U)
3. [How Does Tesla's Roadster Fly? It's a Rocket Trick](https://www.bilibili.com/video/BV16AJh6gEfn) · 17 October · 4:04 · [English version on YouTube](https://www.youtube.com/watch?v=7hRYVN_-vQ0)
4. [How Do Quiet Hair Dryers Work?](https://www.bilibili.com/video/BV1ennj6xEtD) · 19 October · 3:12
5. [8 am Classes Steal More Than an Hour of Sleep](https://www.bilibili.com/video/BV11CJZ6oErV) · 20 October · 1:25
6. [Job Hunting Got Harder for Young People Before AI Took Off](https://www.bilibili.com/video/BV1xhn26cEsi) · 22 October · 2:25
7. [China's State Council Guidelines on AI and Jobs: Which Jobs AI Reaches First and How Affected Workers Get Support](https://www.bilibili.com/video/BV1XsHw6JEqg) · 24 October · 1:58
8. [Phone Scammers Are Now Being Scammed by AI](https://www.bilibili.com/video/BV1FdnX6METM) · 26 October · 1:44

</details>

<details name="lang" open>
<summary><kbd>中文</kbd></summary>

# 科普动画短片

这是我在「月湖见底」账号发布的 8 条中文科普动画短片，动画由 AI 编程生成，旁白是 AI 克隆的我的声音。

<p>
  <a href="https://www.bilibili.com/video/BV1xhn26cEsi"><img src="images/01_ai_and_jobs.gif" width="24%" alt="《AI 还没火，年轻人找工作就已经难了》开头动图：橙色金属立体字 AI 从上方落下，砸进桌上的一堆简历，纸张被震飞后摞成一排排柱状图，呈现英国 16 到 24 岁年轻人逐月失业率，最后打出片名。"></a>
  <a href="https://www.bilibili.com/video/BV1FdnX6METM"><img src="images/02_scam_calls.gif" width="24%" alt="《这届电诈骗子，正在被 AI 骗》开头动图：波普漫画画风下，一部红色老式拨盘电话在铃声中震动，画面打出标题，随后戴黑手套的手抓起红色听筒，弹出气泡问「您的密码是多少？」。"></a>
  <a href="https://www.bilibili.com/video/BV1ennj6xEtD"><img src="images/03_hair_dryer.gif" width="24%" alt="《静音吹风机是什么原理？》正片动图：吹风机外壳变透明后移去，露出内部结构，手柄里的小电机、贯穿机身的风道和机头里的电热丝依次高亮标成橙色并出现标注。"></a>
  <a href="https://www.bilibili.com/video/BV11CJZ6oErV"><img src="images/04_early_class.gif" width="24%" alt="《早八偷走的，不只是一个小时的觉》开头动图：复古半调印刷画风下，戴眼罩的闹钟小偷扛着写有「觉」字的袋子，照片钉在案卷板上，盖上「当场抓获」红章，上方打出「早八盗窃案」，接着镜头拉出展示关联证物卡片。"></a>
</p>

*四条成片片段，左起：《AI 还没火，年轻人找工作就已经难了》《这届电诈骗子，正在被 AI 骗》《静音吹风机是什么原理？》《早八偷走的，不只是一个小时的觉》。点动图到 B 站看整条。*

- **视频号单条最高播放 19 万、点赞 2500**，8 条在视频号、小红书和 B 站同步发布。
- **我设计了多 Agent 流水线**，从选题、检索资料、撰稿一直做到出片。
- **其中 4 条由定时任务自动完成**，一夜内全流程从选题做到成片。
- **成片先由未参与制作的 Agent 盲审**，再由我终审，8 条中 7 条按我的意见修改后发布。

视频号、小红书搜「月湖见底」就能看到，也可以去 [B 站主页](https://space.bilibili.com/384937924)。页面最下面放着 8 条的封面，点封面到 B 站看那一条。

## 多 Agent 流水线按难度分工，制作和检查分开

```mermaid
---
config:
  flowchart:
    wrappingWidth: 300
---
flowchart TB
  subgraph S1["稿子"]
    direction LR
    A["选题<br>主对话"] --> B["检索资料<br>Sonnet"] --> C["撰稿<br>Fable 写，Gemini 润色"]
    C1(["查稿<br>Opus"]) -.-> C
  end
  subgraph S2["画面和成片"]
    direction LR
    D["试画风<br>Opus"] --> E["出片<br>Opus 写代码画画面"] --> G["盲审<br>Sonnet"] --> F["终审、发布<br>我"]
    E1(["看第一段<br>Sonnet"]) -.-> E
  end
  S1 --> S2
```

- **按难度给模型分工**：我在项目规矩里定好了模型分工和每一步怎么查，每场做片的对话开工前先读：Fable 写稿，Gemini 润色，Opus 写代码画画面、查稿和做封面，Sonnet 查资料、看画面和盲审。主对话负责讨论、定方向和做判断，查资料、写画面代码、审片这类独立任务交给 Agent，Agent 只把摘要和意见交回主对话，避免过程输出分散注意力。
- **每一步制作和检查交给不同的 Agent**：稿子写完后，另派未参与写稿的 Opus Agent 检查念出来像不像人在说话、刷到的人会不会听下去、有没有跟事实不符或说过头的地方，画面第一段画完派未参与制作的 Sonnet Agent 只看这一段挑问题并看开头够不够抓人，整片完成后再派未参与制作的 Sonnet Agent 盲审。这些 Agent 的意见都交回主对话逐条判断，判对的才改。
- **盲审 Agent 在项目文件夹外面启动**：在项目文件夹内启动的 Agent 会自动加载规矩文件，移到外面启动后它看不到项目规矩和制作过程，只拿得到成片。给它的任务说明分两份，第一份只交成片，不写方向、关注点和标准，让它先写整体评价，写完再打开第二份照标准量细节、挑错。

## 一条片子怎样在夜里自动从选题做到成片

8 条片子里有 4 条是在夜里全流程自动做完的：我前一晚只说一个方向，让一场对话把要求写成任务交代放进片子文件夹，再在 Claude Code 里建好定时任务，到点后新对话自动从拟候选题目一直做到交片，中间不找我，我早上起来直接看成片。下面以《这届电诈骗子，正在被 AI 骗》那一夜为例（2026 年 10 月 23 日凌晨，墨尔本时间）。

| 时间 | 做了什么 |
| --- | --- |
| 前一晚 22:41 前后 | 我让一场对话设好定时任务，凌晨 1 点开工做一条讲 AI 防诈骗的视频，要求一定要做得炫。 |
| 01:00 到 01:08 | 01:00 定时任务开工，先读任务交代和项目规矩。01:04 派 2 个 Sonnet Agent 查资料，01:08 派 3 个 Opus Agent 各试一种差别很大的画风（剪纸风的间谍片头、Blender 做的玻璃质感三维、波普漫画），此时 5 个 Agent 同时运行。 |
| 01:10 到 01:40 | 主对话在 01:10 到 01:23 写 20 个候选题目，资料查回来后回原文核过再定题。01:25 写好旁白稿，01:26 派未参与写稿的 Opus Agent 查稿，01:38 收回 9 条意见并由主对话回原文逐条判过、全部修改，01:40 用克隆的我的声音把整篇旁白一次念完。 |
| 01:56 到 02:01 | 三种画风放在一起比过，定下波普漫画。主对话写好 19 个镜头的镜头表和共用的画法文件，派 3 个 Opus Agent 分头开工，一个用 Blender 画开头的三维电话，一个写代码画第一段剩下的 3 个镜头，一个做封面。 |
| 02:45 | 第一段画完，派 2 个未参与制作的 Sonnet Agent 检查，一个只看这一段，一个专看开头三维接二维的那一处。主对话核过它们挑出的问题，判对的再交回原来画的 Agent 修改。 |
| 05:05 到 05:12 | 05:05 派 3 个 Opus Agent 同时画后面 15 个镜头。05:07 主对话读英国国旗那一镜的代码时，发现旗上几道十字的宽度和位置是凭记忆画的，就派一个 Sonnet Agent 查国旗标准画法并把原文抄回来，05:12 拿原文逐条核对代码，全部对得上。 |
| 06:00 到 07:57 | 06:00 整片出来，06:02 在项目文件夹外面另起一个 Sonnet Agent 盲审，07:53 主对话逐条判过并改了两处，07:57 交片。 |

这一夜一共派了 16 个 Agent，包括 10 个 Opus（试画风、查稿、画画面、做封面）和 6 个 Sonnet（查资料、看画面、盲审），到交片为止我一句话都没说。

让它能一个人跑完一夜，靠的是四样做法：

- **定时任务里写明做到成片才算结束**：定时任务开工时，软件会在指令前面自动加一段话，说拿不准的时候交一份调研报告就行。因此我在定时任务指令里写清楚：先读任务交代，这一场所有动作都无需等人确认，拿不准也接着做到成片，不拿报告代替，做到成片才算完成。
- **交片前每条回复都连带调用工具**：夜里那场对话只要发出一条只有文字、不再调用工具的回复，这一轮就结束了，而我在睡觉，没人会叫它接着做。所以交片以前，每次回复都接着调用工具干活，进度说明跟着工具一起发。
- **要停下来问我的条款，夜里改成照推荐的先做**：我的全局规矩、记忆、项目文件和做片用的 Skill 里，原本有不少停下来问我、等我定的条款（比如浏览器工具失败两三次就停下来问人）。项目里另有一份文件把这些条款逐条列出来，写明夜里改成怎么做：要我定的事由主对话照推荐做法先定下来继续做，主对话自己办不了的事（比如要我去 ElevenLabs 网页上把声音弄好）就先把依赖它的那一处放着、别的照常做，并把这些情况全部记下来。
- **交片消息开头先列替我定了什么**：交片消息的最开头先列出夜里替我定了的事和放着没做的事，每件写明定了什么、为什么、原来还能怎么做，让我醒来一眼看清。

## 规矩和内容标准由我定，成片全部由我终审

每一步由谁做、由谁查、用什么标准，都是我定下来放进项目规矩的。

内容上我定了三条标准。片子面向短视频平台上的普通观众，要讲到外行一听就懂，第一句话和头几秒画面要让刷到的人不想划走。台词和画面里的每一件事实都要有读过的原文或者真实照片撑着，数字照第一手原文讲，没查到的地方不靠猜。片尾按论文格式列出参考资料，写得让人照着去搜就能找到原文。

前 4 条（10 月 13 日到 17 日交片）的题目由我提出或挑定，台词逐句过，画面也提过意见，后 4 条（10 月 20 日到 24 日交片）我只在前一晚说一个方向，中间不参与。8 条成片我都看过，其中 7 条按我的意见修改后才发布，只有《这届电诈骗子，正在被 AI 骗》交片后没叫改。

- **《AI 还没火，年轻人找工作就已经难了》**：这条由定时任务在夜里完成，我终审成片时觉得原来的开头一点都不够炫，前前后后让它重做了三版，现在页面最上面的第一个动图就是重做后最终发布用的开头。
- **《国办 AI 就业意见：AI 先去哪些岗位，受影响的人怎么帮》**：这条也是定时任务夜里做的，我看了以后觉得原标题跟那份文件不够相关、观众难以一眼看出讲的就是文件内容，于是标题和封面整个重做，第一句旁白改成大白话并把整篇旁白重念，页面最下面 8 张封面里的第 7 张就是重做以后的封面。
- **《降噪耳机挡得住地铁，挡不住你同事？》**：原来有一句讲人耳能听到的最低沉的声音「一个来回能拉出十七米长」，我指出普通观众对 17 米完全没有直观感受、留着没用，最终删掉这一句，整篇旁白从头重念。

## 前几条踩过的三个坑，后来都改成了规矩

- **审片反复改到第六七版几乎没进步**：有一晚一部片子照 Agent 的审片意见一直改到第六七版，成片跟第一版几乎看不出区别，只是在挑刺，白白浪费 token。后来定下规矩：一部片子平常只派一个 Agent 审成片，审出大问题的改完后最多再派一个，同一样东西（比如旁白稿）照 Agent 的意见最多改三轮，三轮还没好就另派一个没参与改的 Agent 把几轮的版本和意见从头看一遍，找出核心问题后再改一次。
- **用小模型查资料频频出错**：前几条片子用 Haiku 查资料，查回来的科普知识过时、有错、有偏差。后来查资料一律改派 Sonnet，凡是要写进台词的数字和说法都必须把原文里讲这件事的那几句连同网址照抄回来，主对话只用原文字面写着的，字面没写的当作没查到。
- **配音局部拼接，前后听着像两个人**：《刹车踏板用塑料，是科技还是狠活？》第一版配音是几遍录音拼起来的，我看成片时听出前后完全是两个声音。后来定下规矩：台词哪怕只改一句，整篇旁白都从头一次重念。

## 8 条片子

以下按发布先后排列，点封面即可到 B 站看对应那一条。其中《降噪耳机挡得住地铁，挡不住你同事？》和《马斯克能飞～特斯拉能飞～开电车才美～咋飞？》另有英文版，发在 YouTube 频道 [MoonMere_H](https://www.youtube.com/@MoonMere_H)。

<p>
  <a href="https://www.bilibili.com/video/BV1CVpq6BERy"><img src="images/cover_1_brake_pedal.jpg" width="24%" alt="《刹车踏板用塑料，是科技还是狠活？》的封面"></a>
  <a href="https://www.bilibili.com/video/BV1A5Jt6KE5U"><img src="images/cover_2_earbuds.jpg" width="24%" alt="《降噪耳机挡得住地铁，挡不住你同事？》的封面"></a>
  <a href="https://www.bilibili.com/video/BV16AJh6gEfn"><img src="images/cover_3_tesla.jpg" width="24%" alt="《马斯克能飞～特斯拉能飞～开电车才美～咋飞？》的封面"></a>
  <a href="https://www.bilibili.com/video/BV1ennj6xEtD"><img src="images/cover_4_hair_dryer.jpg" width="24%" alt="《静音吹风机是什么原理？》的封面"></a>
  <a href="https://www.bilibili.com/video/BV11CJZ6oErV"><img src="images/cover_5_early_class.jpg" width="24%" alt="《早八偷走的，不只是一个小时的觉》的封面"></a>
  <a href="https://www.bilibili.com/video/BV1xhn26cEsi"><img src="images/cover_6_ai_and_jobs.jpg" width="24%" alt="《AI 还没火，年轻人找工作就已经难了》的封面"></a>
  <a href="https://www.bilibili.com/video/BV1XsHw6JEqg"><img src="images/cover_7_policy.jpg" width="24%" alt="《国办 AI 就业意见：AI 先去哪些岗位，受影响的人怎么帮》的封面"></a>
  <a href="https://www.bilibili.com/video/BV1FdnX6METM"><img src="images/cover_8_scam_calls.jpg" width="24%" alt="《这届电诈骗子，正在被 AI 骗》的封面"></a>
</p>

1. [《刹车踏板用塑料，是科技还是狠活？》](https://www.bilibili.com/video/BV1CVpq6BERy) · 10 月 13 日 · 4 分 38 秒
2. [《降噪耳机挡得住地铁，挡不住你同事？》](https://www.bilibili.com/video/BV1A5Jt6KE5U) · 10 月 17 日 · 3 分 11 秒 · [英文版](https://www.youtube.com/shorts/eG-PJFfWs5U)
3. [《马斯克能飞～特斯拉能飞～开电车才美～咋飞？》](https://www.bilibili.com/video/BV16AJh6gEfn) · 10 月 17 日 · 4 分 4 秒 · [英文版](https://www.youtube.com/watch?v=7hRYVN_-vQ0)
4. [《静音吹风机是什么原理？》](https://www.bilibili.com/video/BV1ennj6xEtD) · 10 月 19 日 · 3 分 12 秒
5. [《早八偷走的，不只是一个小时的觉》](https://www.bilibili.com/video/BV11CJZ6oErV) · 10 月 20 日 · 1 分 25 秒
6. [《AI 还没火，年轻人找工作就已经难了》](https://www.bilibili.com/video/BV1xhn26cEsi) · 10 月 22 日 · 2 分 25 秒
7. [《国办 AI 就业意见：AI 先去哪些岗位，受影响的人怎么帮》](https://www.bilibili.com/video/BV1XsHw6JEqg) · 10 月 24 日 · 1 分 58 秒
8. [《这届电诈骗子，正在被 AI 骗》](https://www.bilibili.com/video/BV1FdnX6METM) · 10 月 26 日 · 1 分 44 秒

</details>

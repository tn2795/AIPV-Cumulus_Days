# 《Culmulus Days》音乐PV

## 任务总览

你是资深文字 PV 导演，同时也是前端动效工程师。你被要求制作歌曲《Culmulus Days(feat.GUMI)》的音乐PV，比例横向16：9。不要为了省篇幅、少调用而简化任何环节。你应当充分思考、反复重写、输出完整代码。
第一版只能算草稿，之后至少自我迭代 2 轮。宁可晚一点交付，也不要交付一版平庸的作品。单个自包含 HTML 文件（内联 CSS/JS，零外部依赖，双击即播），动画走 transform / opacity 保证 60fps。

## 制作素材

工作区目录下有：

\\files\\Mimako\_p - Cumulus Days (feat.GUMI).mp3为原曲
\\files\\word.txt为歌词
\\files\\cover.jpg为封面

你必须参考的资料是这两部分。你被允许指派Deepseek-V4.1-Flash为你的子代理，帮你处理繁杂的任务，你来指挥；你被接入了comfyUI，因此，你可以使用其进行PV中图像的绘制。你**需要使用复杂而精确的提示词，来保证输出的图片符合需求且其中的角色保持一致**。生成图片后，你必须重新查看图片，以保证达到需求。如果不行，应该修改提示词并重新绘制。你无需担心多次生图导致的时间浪费，但是同时**不要**启动超过一个生图进程。

## 总体风格

鉴于音乐的风格（合成器浪潮，东欧后朋克，日系Vocaloid），你的PV应当保持**忧郁、遥远、怅然**的风格，具有**安静的疏离感**。这一风格你应使用一定的**胶片**颗粒效果与**VHS**达成。你的PV应该为**日系二次元风格**，画风简约但不简陋，符合2020年后的互联网审美。背景可以更模糊一些。构图上多用**大面积留白 + 人物偏小**，有"被环境吞没"感。人物应位于合适位置，留出较为空旷的部分以安放歌词。歌词应该具备动效，以达到美观的视觉效果。

​**别用快切**​。用长镜头和慢推，让画面跟曲子的流动同步。镜头数量控制在 25–30 个，平均 5–6 秒一个。

## 角色

虚拟歌姬GUMI，你可以在互联网上查阅其信息。在本PV中，其特别设定包括：

​**身份**​：16 岁女高中生，娇小、平胸、窄肩

**头发**

* 鲜明翠绿，中等明度（不偏墨绿、不偏薄荷）
* 及肩短发，直发，发尾碎、略外翘
* 短碎刘海，两侧长鬓角贴脸垂下
* 无护目镜、无任何头饰

**眼睛**

* 亮绿色
* 大眼，眼距偏宽
* 略微下垂、有点放空，不是睁圆
* **无眼袋、无黑眼圈**

**脸与皮肤**

* 圆脸，下巴短圆
* 健康白皙，桃粉底色，暖调
* 两颊淡粉红晕
* 无雀斑、无色斑

**表情**

* 平静，略带忧郁
* 嘴闭合，嘴角平直，不笑
* 眼神疏离

**服装**

* 白色短袖夏装水手服
* 藏青水手领，领缘两道白条
* 暗红领巾（酒红/枣红，非正红）
* 藏青百褶裙
* 白衬衫有褶皱细节，不死白

**身材**

* 完全平胸
* 纤细少女体型
* 脖子短、比例正常

**画风**

* 极简日系插画，平涂，少量阴影
* 干净细线稿，简单造型
* 低饱和柔和配色
* 柔和均匀光照
* 大量留白

## 具体剧本

### 前奏

画面展示空旷天空，视角为半仰，灰蓝色的天空占据屏幕的大半部分，一棵树从一旁伸入画面，画面中存在巨大的，空灵的云朵，具体可以参考封面。前奏阶段，曲名，曲师，歌姬的信息依次在屏幕上展示，这里不需要复杂的文字动效。展示完成后，保持背景不动，直到第一句歌词开始。

虽然背景整体画面不切，但你可以制作一些后期效果，制造出场景的动感，例如云朵的小幅度动作，并使画面更有朦胧感。

以下分镜对应音乐中前面歌词的部分。镜头的切换必须紧扣歌曲节奏。

### 第一段音乐

> suspended above the azure
> 悬浮在蔚蓝之上的
> the biggest spaceship ever
> 最大的飞行器
> fell down from the sky like a bird
> 像鸟一样从空中坠落
> carried away down to nowhere
> 被带走不知所踪

画面仍呈现天空和白云，但画面中出现飞机和候鸟先后飞过画面。镜头跟随飞鸟，GUMI进入画面，她站在空旷的草地上，左手搭在另一条胳膊上，右臂自然下垂。由于远景，从镜头中只能远远看到她的背影。

> I am the reflection of
> 我是

镜头移动切换，呈现出GUMI在水中的倒影。水极其清澈，倒映出的图像完整但因为波动并不十分清晰。水中也没有鱼之类的动物

> the endless flow of summer
> 无尽流淌的夏日的倒影

镜头再次移动，呈现出现实中的GUMI。GUMI站在草地的小山坡上，保持左手搭在右臂上的姿势，看向镜头后方，眼神迷茫温和，风吹动她的衣服。

> gaze you for the 10,000th time
> 第一万次注视你时

镜头移动切换，切换为GUMI的双眼特写，GUMI的绿色瞳孔中映照出白云。

> craving for a way to escape
> 渴望找到逃生之路

### 副歌一

> 消えそうな夢の中で一人で回して
> 在残梦中独自打转

镜头切换到都市的街头，十字街道很宽（建议参考东京涩谷十字），四周人流匆匆，人群很密集，保持灰暗的色调，只保留GUMI一抹亮色。GUMI站立在行色匆匆的人群之间，显得迷茫无所适从。

> 心も夜のいろに染まるまで
> 直到心也被染上夜色

镜头切换到俯视，GUMI处于人群之间，将手搭在眼睛之上，抬头望天，眼睛中映出白云（如果AI实在无法生成，可以不要倒影）

> summer clouds reflected in your eyes
> 映在你眼中的夏天的云
> that heated up the empty sky
> 温热了空旷的天

镜头展示窗框外的灰蓝色天空和白云，映照出GUMI的面容，但倒影透明度很高。

> where did all the memories go
> 你踏入我的时间线前
> before you stepped into my time
> 的记忆全都不见

镜头切换到室内，展示GUMI托腮望向窗外。室内为一教室，GUMI坐在靠窗的座位上，胳膊撑在桌子上，桌子上放有GUMI的护目镜。除了GUMI，教室内并没有其他人。

### 间奏

这一段你可以自行发挥，主要围绕校园和GUMI，突出淡漠感和怀旧感，可以使用VHS，但必须让节奏慢下来，间奏部分剪辑二至三个镜头即可。

### 第二段音乐

> deleting the useless sentence
> 删去多余的句子
> dive into unknown spaces
> 潜入未知的空间

展示一张草稿纸，稿纸上有乱七八糟的草稿和手绘的潦草GUMI，这里纸上的GUMI带有护目镜。

> ten millions of similar souls
> 一千万个相似的灵魂
> imprisoned by blurry futures
> 被模糊的未来囚禁着

第一人称视角展示GUMI的课堂，教师为日系经典教室，讲台上老师用教鞭指着黑板上的笔记。

> I'd like to trap myself in
> 我愿意把自己关在
> the loop of isolation
> 孤独的循环中

展示一个门，门框内是灰蓝色的天空和白云，并有美好的草地；门内为晦暗的，基本无法看清。

> fictional love of redemption
> 虚构的救赎之爱
> carries us all the way to heaven
> 把我们载向天国

特写给到门中，朝着门框的方向，门框将画面分为左右两部分，左边是草地蓝天，右边是灰暗的房间。特写GUMI的脚。此处给出具体设定：淡色的运动鞋和白色的袜子，袜子到小腿。GUMI一只脚踏出门框，踩到草地上。

### 副歌二

> 消えそうな夢の中で一人で回して
> 在残梦中独自打转

画面为GUMI在夜幕中，空无一人的街道上小幅度地起舞，表情平淡恬静，眼睛微闭，脸上带有微笑。

> 心も夜のいろに染まるまで
> 直到心也被染上夜色

镜头给到GUMI跳舞的近景。

> seize my hand and run to the edge of the
> 抓住我的手

GUMI向镜头伸出手，面带微笑，背景仍是夜幕下的城市，但GUMI的眼中映出蓝天白云。

> dazzling dream of a butterfly
> 逃到某只蝴蝶的梦境的边缘

镜头拉近GUMI。

> close your eyes before the eternity
> 闭上眼睛

镜头拉近。

> steps on my transparent lie
> 在永恒踏过我透明的谎言之前

GUMI的动作不变，背景重新变为灰蓝色的天空和草地白云。

### 尾奏

画面定格在空中，空中是灰蓝色的，有巨大壮观的白云，GUMI在天空中下落，身体朝上，眼睛微闭，面带幸福的微笑。画面加动效，营造出虚浮感。屏幕上重新出现乐曲信息，曲名，作曲家，歌姬名，然后再加一条，PV制作：tn2795/Minimax M4。所有信息放映完成后维持GUMI下落的画面，然后随着音乐中止，画面亦变为黑屏。





\---

# Agent附加建议

> 本节由 Agent 补充，基于原曲音频分析、专辑封面分析、网易云带时间戳歌词，以及 40 张训练图三轮视觉校验的实测结论。优先级高于上文冲突之处。

## 1\. 素材修正

* `files\\word.txt` 歌词已确认可读。**编码为 GBK（CP936），不是 UTF-8**，需用 GBK 解码，否则中文全部乱码。内容为 59 行双语对照（英文原文 / 中文翻译交替，无时间戳）。
* **时间戳来源**：歌词文件不带时间轴。已从网易云 API 取得带精确时间戳的 LRC（song id 3352085165），字幕时间轴以该 LRC 为准；歌词文本以 `word.txt` 为准，两者内容一致。
* 原曲实测：**156.8 秒，BPM 89.1**，48kHz 立体声。能量曲线几乎全平（24–60s 最响 -11.3dB，148s 后收尾），**没有明显爆发段，也没有安静间奏**——这是「流动」而非「起伏」的曲子。谱质心 2446Hz，偏暗。
* 封面已提取到 `files\\cover.jpg`：左侧深绿树叶剪影框住画面，右侧大面积灰蓝天空与积云，无地平线，胶片颗粒 + 低饱和滤镜，lo-fi 质感。**这是全片色彩与构图的基准。**

## 2\. 时间轴核对（以网易云时间戳为准）

|段落|实际时间|时长|剧本镜头数|
|-|-|-|-|
|前奏|0:00–0:22.6|22.6s|1（含曲名信息）|
|第一段|0:22.6–0:43.7|21.1s|5|
|副歌一|0:43.7–1:02.2|18.5s|4|
|间奏|1:02.2–1:27.3|25.1s|2–3|
|第二段|1:27.3–1:48.5|21.2s|4|
|副歌二|1:48.5–2:10|21.5s|6|
|尾奏|2:10–2:36.8|26.8s|1（含制作信息）|

总镜头约 22 个，低于 25–30 的目标。副歌二三个连续「拉近」若用同一张图做 CSS scale，可拆为独立镜头补足。

**剧本漏排一句**：`craving for a way to escape`（0:41.0–0:43.7，2.7 秒）无对应镜头。处理方案：并入「双眼特写」延长该镜头时长，或在此处插入一个空镜（云 / 飞鸟），由 Agent 自行发挥。

## 3\. 五处硬冲突与处理方案

### 3.1 微笑与角色设定矛盾（最高优先级）

定稿角色块写死 `closed mouth, subdued`，负面含 `smile, grin, open mouth`，但剧本三次要求微笑：

* 1:48.5 跳舞「表情平淡恬静，眼睛微闭，脸上带有微笑」
* 1:59.2 伸手「面带微笑」
* 尾奏「眼睛微闭，面带幸福的微笑」

且「眼睛微闭」与 `large expressive eyes, wide-set eyes` 冲突。

**方案：拆成多套角色块。**

* `CHAR` — 当前定稿，睁眼不笑，用于全片大部分镜头
* `CHAR\_SMILE` — 替换表情段为 `gentle smile, closed mouth, eyes closed, serene`，负面移除 `smile` 并加 `grin, open mouth, teeth`
* `CHAR\_SKETCH` — 草稿纸手绘版，见 3.2

**必须先验证微笑版的脸与平时是否同一张脸**，否则全片一致性崩塌。

### 3.2 护目镜与负面提示词冲突

定稿负面含 `goggles, eyewear on head, headgear`，但剧本两处需要护目镜：

* 1:02.2 教室课桌上放护目镜（道具）
* 1:29.9 草稿纸上手绘 GUMI 带护目镜

**方案：** 这两镜用独立提示词，负面删除 `goggles`。草稿纸上的手绘 GUMI 建议**单独生成一张铅笔草稿风格的角色图，再在 HTML 里合成到纸面上**——直接让模型画「纸上有一张手绘 GUMI」会得到纸面上一团乱线。

### 3.3 人群场景是后期活，不是生成活

1:43.7「涩谷十字，人群密集，灰暗色调，只保留 GUMI 一抹亮色」。

Anima 画密集人群会糊成一团，「只保留一抹亮色」属于选择性去饱和，生成阶段做不到。

**方案：** 生成时正常出色彩，**在 HTML/CSS 层做选择性去饱和**——GUMI 抠出或用 `mix-blend-mode` 单独保留翠绿，其余整体压灰。人群建议生成成虚焦背景（`blurred background, depth of field`），人物清晰反而出不来「被吞没」感。

### 3.4 眼中映出白云（三处）

0:38.3 双眼特写、0:49.1 俯视、1:59.2 伸手，均要求「眼睛中映出白云」。

虹膜里的具体倒影是 Anima 不稳定细节。

**方案：** 先试生成；失败则退到「眼睛特写 + 画面叠一层云」——用 CSS 混合模式把云的图层叠进眼部区域。剧本已给一处 fallback，此处推广到全部三处。

### 3.5 门框左右分割构图

1:43.0「门框将画面分为左右两部分，左边草地蓝天，右边灰暗房间，特写 GUMI 的脚」。

精确左右二分对 2B DiT 很难控。

**方案：** 拆成**两张图分别生成，HTML 里左右拼接**，门框用 CSS 画一条竖线。构图完全可控，还能做「门内晦暗 → 门外明亮」的渐变过渡。

## 4\. 鞋子设定（Agent 定稿）

剧本 1:45.7 要求「淡色的运动鞋和白色的袜子，袜子到小腿」。加入全身角色块：

```
white crew socks reaching mid-calf, pale off-white sneakers
```

负面追加：`black shoes, boots, sandals, bare feet, long socks, knee-high socks`

## 5\. 横版构图（待验证，开工前必做）

此前只跑过 1024×1024 与 832×1216。PV 需 16:9，建议 **1344×768**。

**已验证的经验未必在横版成立**：竖版下「删掉眼睛与脸型细节词才能出全身」的结论，在横构图下需要重新确认。同时「背景更模糊」需加 `blurred background, depth of field`，同样要试。

横版测试清单：前奏天空、全身远景、半身、特写，各 2 张。

## 6\. VHS 与胶片的配比（已定）

* **全片常驻**：胶片颗粒（中强度）、轻微褪色（黑位抬到深灰蓝，高光压成奶白）、边缘暗角、轻微曝光呼吸
* **仅间奏与副歌一、副歌二**：VHS 色带 / 渗色，轻微强度
* **全片不用**：扫描线、画面抖动

理由：曲子 89 BPM、能量全平，是 lo-fi 胶片气质而非 glitch 气质。全片 VHS 会把流动感打碎成碎片，与「夏日循环」主题相反。镜头要稳，靠剪辑与留白做节奏。

## 7\. 定稿提示词块

### 7.1 半身 / 特写角色块（CHAR）

```
1girl, solo, GUMI, vivid emerald green hair, medium brightness, straight hair,
shoulder-length choppy hair, long side locks framing the face, short choppy bangs,
bright green eyes, white short-sleeved summer sailor uniform,
navy blue sailor collar with two white stripes, dark red neckerchief,
navy blue pleated skirt, flat chest, completely flat chest,
teenage girl, 16 years old, high school student, slender teen proportions,
petite, short stature, round face, large expressive eyes, wide-set eyes,
healthy fair skin, soft peachy skin tone, natural warm undertones,
subtle pink flush on cheeks, gentle blush,
calm melancholic expression, slightly downcast eyes, soft tired gaze,
short neck, normal neck length, distant gaze,
lonely, solitary, isolated, closed mouth, subdued
```

### 7.2 全身角色块（CHAR\_FULL）

**必须删掉眼睛与脸型细节词**，否则构图锁死在半身。已含鞋子设定。

```
full-figure, entire figure from head to feet, full body,
wide establishing shot, zoomed out, feet and shoes in frame,
standing on the ground, character small in frame,
large empty space above the head and below the feet,
1girl, GUMI, vivid emerald green hair, medium brightness, shoulder-length hair,
white short-sleeved summer sailor uniform,
navy blue sailor collar with two white stripes, dark red neckerchief,
navy blue pleated skirt, flat chest, completely flat chest,
white crew socks reaching mid-calf, pale off-white sneakers,
teenage girl, 16 years old, high school student, slender teen proportions,
petite, short stature, healthy fair skin, soft peachy skin tone,
subtle pink flush on cheeks, calm melancholic expression, closed mouth, subdued
```

### 7.3 画风块（STYLE，接在最后）

```
minimalist anime illustration, flat colors, minimal shading, clean thin lineart,
simple shapes, limited muted palette, soft even lighting,
visible fabric folds on white shirt, natural skin shading, lots of negative space
```

### 7.4 通用负面

```
blurry, lowres, jpeg artifacts, text, watermark, signature, logo, goggles,
eyewear on head, headgear, large breasts, medium breasts, big breasts, busty,
cleavage, mature body, tall, long face, sharp eyes, heavy makeup, smile,
open mouth, grin, sweat, tan, dark skin, extra fingers, bad hands,
multiple girls, chromatic aberration, scanlines, film grain, vhs glitch, horror,
creepy, dark shadows, blood, unsettling, stick thin limbs, emaciated, skeletal,
overly thin arms, overly thin legs,
black hair, dark hair, dark green hair, olive hair, mint hair,
freckles, blemishes, skin spots, moles, scars, skin blemishes,
asymmetric eyes, misaligned eyes, cross-eyed, strabismus,
long neck, thick neck, elongated neck, stretched neck,
eye makeup, eyeshadow, red eyeshadow,
child, little girl, toddler, childish body, chibi,
long hair, hair past shoulders, wavy hair, fluffy hair,
overexposed, blown out highlights, pure white skin,
bright red scarf, pink scarf,
eye bags, dark circles, heavy eye bags, sunken eyes,
porcelain skin, pale white skin, bloodless skin, grey skin, ashen skin,
strong blush, heavy blush, sunburn,
black shoes, boots, sandals, bare feet, long socks, knee-high socks
```

### 7.5 全身图追加负面

```
cropped, cropped legs, cut off feet, upper body only, portrait, close-up, headshot,
bust shot, waist up, half body, knees up, medium shot,
legs cut off, feet out of frame, head only, big head
```

## 8\. 生成参数（不可改动）

* UNET `anima-turbo-v1.1.safetensors`
* CLIP `qwen\_3\_06b\_base.safetensors`，type `stable\_diffusion`
* VAE `qwen\_image\_vae.safetensors`
* KSampler：`er\_sde` + `simple` + **steps 15** + **cfg 2**
* 分辨率：全身 832×1216，半身 / 特写 1024×1024，**横版待验证（建议 1344×768）**
* 工作流：`E:\\AI\\ComfyUI\\user\\default\\workflows\\tn-s-first-work (Copy).json`
* 生图走 Python 直连 `http://127.0.0.1:8188/prompt`（`comfy\_run\_workflow.py`）；`comfyui\_run` 工具因 JSON 序列化问题不可用
* 视觉校验走 `vision\_check.py`（直连 workbuddy `deepseek-v4.1-flash`，`max\_tokens` 需 8000 否则截断结论行）

## 9\. 实测踩过的坑

1. **全身构图**：Anima 对 `full body` / `head to toe` / `wide shot` 堆 tag **完全无感**（五个变体全裁断在腰以上），换分辨率（1024×1536 / 896×1408 / 832×1344）也无效。真正起作用的是**删掉眼睛与脸型细节词**——`large expressive eyes` / `wide-set eyes` / `round face` 会把构图锁死在半身。
2. **构图词必须放提示词最前面**。Anima 后段注意力权重高，构图词丢中间会被忽略。
3. **cfg 2 是关键**。曾用 cfg 5 + steps 30 冒烟测试，严重过曝；cfg 2 温和得多，细节词才能生效。
4. **VHS 不进提示词**。噪点、色带、扫描线走后期，写进提示词会与画面细节纠缠且强度不可控。
5. **领巾 39/40 张出暗红**。设定已改为 `dark red neckerchief`，改设定比改图便宜。
6. **视觉模型判定有波动**：同一张图两次调用对发色、背景色给出矛盾描述。这两项结论不要单独采信。

## 10\. 已知弱点（需靠多出图筛选）

* **手部**：拉远构图后手指易糊，全身图尤其高发。手部入画的镜头多给几个 seed
* **四肢污斑**：全身图偶发暗红 / 灰蓝色块
* **眼袋**：负面压不住，模型会自发画淡眼袋线，需筛
* **发色明度**：在翠绿↔墨绿之间漂移，`medium brightness` 收窄但未锁死

## 11\. 建议执行顺序

每步验证完再往下，不要跳步。

1. **横版构图测试** — 1344×768 跑前奏天空、全身远景、半身、特写各 2 张，确认构图词是否仍有效、背景虚化能否出
2. **拆角色块** — 写 `CHAR\_SMILE` 与 `CHAR\_SKETCH`，各试 2 张，重点看微笑版的脸是否仍是同一张脸
3. **高风险单镜头攻坚** — 跳舞、门框、草稿纸、人群，四个各试 3 张，淘汰率高的换替代方案
4. **全量出图** — 约 22 个镜头各 3 张，筛到 1 张
5. **HTML 合成** — 字幕动效、Ken Burns、胶片 / VHS 层、歌词时间轴对齐
6. **至少自我迭代 2 轮**

## 12\. 视觉母题

**积云。** 开场是它，结尾还是它。中间每个段落让它出现一次——窗外的云、眼睛里的倒影、水面的倒影。GUMI 从来不碰云，只看。全片冷蓝灰为主，**翠绿是唯一饱和色**，暗红领巾只在少数镜头出现，作为「记忆残留」的信号。



# 禁止清单（出现即重做）

- 满屏堆字、居中大字堆叠、只有淡入淡出的“PPT 动画”

- 逐字随机弹跳、彩虹渐变、发光描边等廉价特效

- 直接用系统默认字体、不做任何排版处理

- 用图片或 emoji 替代文字本身的设计



# 工作流程（严格按序，不要跳步）

Step 1　先给我 3 个差异明显的创意方向（各含：一句话概念 + 视觉关键词 + 核心动效手法）。我选定后你再继续。

Step 2　输出完整分镜表（镜头 / 时间 / 文案 / 动效 / 情绪）。

Step 3　一次性写完整代码并实现。

Step 4　自查迭代：按清单逐项打分（叙事 / 排版 / 动效 / 节奏 / 代码质量，各 10 分），低于 8 分的项当场重写，最多 3 轮。

Step 5　交付文件，并明确指出这一版最弱的 3 处以及你的处理方式。



# 自检清单

□ 第 1 秒能不能抓住人　□ 单屏信息是否过载　□ 字体层级是否清晰

□ 缓动是否全局统一　□ 有没有至少一个“记忆点”镜头　□ 30 秒有没有节奏起伏


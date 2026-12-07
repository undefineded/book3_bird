---
name: childrens-picturebook-illustration
description: Create and revise warm cartoon children's picture-book illustrations with immersive habitats, scene-appropriate outfits, concise Chinese text, consistent bird species, and chapter-based file organization.
---

# Children's Picture-Book Illustration

Create illustrations that help a child follow, feel, and remember a story. Prioritize a clear emotional beat, readable action, warmth, and continuity over visual novelty.

## 图片生产规则与适用范围

- 本 Skill 适用于《羽毛图书馆》的上册《家门口的羽毛邻居》和下册《飞越地球的奇鸟冒险》。按[仓库索引](../../README.md)定位当前采用稿，根据用户最新指示、确认图稿和逐页剧本制作。
- 制作前读取[鸟类绘本制图约束](../../鸟类绘本/制图约束规范.md)和[通用制图约束](../../制图规范/通用制图约束规范.md)。人物造型见[小满和羽羽的透明底立绘](../../鸟类绘本/制图参考/角色独立立绘/README.md)，记录设备见[录音机参考](../../鸟类绘本/制图参考/README.md)，姿态、视线与侧脸见[上册插画制作复盘](../../鸟类绘本/上册插画制作复盘.md)。
- 生成、去字、分层及交付遵循[图片生产与验收规范](references/image-production.md)。保存生成图实际像素尺寸，超分由用户在本地另行处理。场景无字页和文字封面独立归档。

## Scope and defaults

- Intended readers: ages 4–8 and shared parent–child reading.
- Default format: 1:1 square single-page artwork, including covers and chapter openers. Only use a landscape spread when explicitly requested; for spreads keep key objects away from the gutter.
- Default visual direction: child-friendly cartoon illustration with rounded, expressive shapes, clear silhouettes, playful but restrained proportions, and watercolor-and-colored-pencil texture. Use soft natural light and avoid photorealism. Match a supplied reference or requested medium instead.
- Default palette: warm and inviting—sunlit cream, honey yellow, peach, coral, terracotta, warm leaf green, and muted sky blue—with one or two gentle cool accents for balance. Favor soft midtones, warm highlights, and comfortable contrast over neon colors, muddy grays, or a harsh dark mood.
- Preserve a calm, hopeful tone. Tension may be present, but its visual treatment must remain age-appropriate and emotionally containable.
- Warmth does not mean every page is golden sunset: use habitat-appropriate greens, blues, earth tones, moonlight, snow and indoor light while preserving a friendly, cohesive mood.
- Never add lettering, captions, logos, watermarks, or pseudo-text unless the user explicitly requests it. For a composed page, plan quiet space for the approved text. For a separate text-free scene, restore a complete natural environment with continuous habitat to all edges.

## Start with an illustration brief

Before generating, derive or request the smallest useful brief:

1. **Story beat:** What changes in this moment? State it in one sentence.
2. **Emotion:** Name the main feeling and a secondary feeling (for example, curious but cautious).
3. **Characters:** Record each recurring character's species/age, silhouette, proportions, face, clothing, colors, and distinctive props.
4. **Setting and time:** Identify location, season, time of day, weather, and cultural or historical details that must be accurate.
5. **Page role:** Choose establishing, discovery, action, quiet pause, transition, or closing image.
6. **Text placement:** Identify the page/area that needs quiet negative space. Keep important visual information out of that area.
7. **Production constraints:** Note orientation, trim/bleed, spread versus single page, color limits, and whether artwork must work in print.

If essential facts are absent, make a short, explicit assumption rather than inventing a complex backstory. Ask a clarifying question only when a choice would materially alter the artwork, such as the protagonist, target age, visual style, or page format.

## Design the image before prompting

Use this sequence:

1. **Choose the visual sentence.** Identify who is doing what, where, and why the child should look.
2. **Set hierarchy.** Make one focal point unambiguous; support it with gesture, contrast, framing, and leading shapes. Limit competing focal points.
3. **Make action legible.** Favor readable poses and silhouettes. Show cause and effect with props, expressions, tracks, motion cues, or reactions.
4. **Build depth simply.** Use foreground/middle-ground/background layers without crowding the scene. Let background detail reward a second look, never obscure the plot.
5. **Plan the delivery layers.** For composed pages, use a quiet physical sky, wall, snowbank or grass area for text. For separate text-free artwork, complete the habitat and put readability backgrounds on the independent lettering PNGs.
6. **Check the spread.** Keep focal action away from the center gutter; balance the two pages without making them mirror each other.

## Character continuity

For a sequence, create and maintain a character bible before generating page art. Include:

- a concise visual anchor (for example, “small russet fox, oversized teal raincoat, one cream ear tip, round amber satchel”);
- height and proportion relative to companions and objects;
- palette names or approximate colors for clothing and signature items;
- facial features and expression range;
- recurring locations and their fixed landmarks;
- explicit exclusions: no changed facial identity or eye color, no altered limb count, no age shift, no missing signature prop unless the plot calls for it. Clothing is scene-dependent: document outfit changes instead of treating one costume as permanent.

Repeat only the most important anchors in every image prompt. For revisions, say what must stay unchanged before describing the requested change.

For the recurring cast, use the approved portraits and pages for the actual drawing. Xiaoman is five years old, with short brown hair and a recognizable face and silhouette. Keep her cloth bag, notebook, colored pencils and scene-appropriate recorder setup. Yuyu has a warm golden-brown hoopoe body, a slender black down-curved bill, a black-tipped fan crest, black-and-cream barred wings, a bookmark-shaped tail and a small rust-red, gold-edged book pendant. The crest and pendant can be partly occluded by the pose. Keep the hoopoe distinct from parrots and from the common cuckoo. See the [bird-specific constraints](../../鸟类绘本/制图约束规范.md) for the confirmed winter outfit, seasonal covers and production notes by page.

## 画面叙事：小满亲历场景

- 小满应真正进入鸟类所在的环境，通过走、停、听、跨树根、扶栏、记录、侧身寻找等动作推进探索。人物的动作与视线要有明确对象，眼睛应看向正在观察的鸟或记录内容。
- 每页先锁定一个具体观察目标，再按实际图中的左右、高低和距离同时调整头颈、下巴仰俯角及双眼瞳孔；不能用通用仰头笑脸代替观察，也不能只挪眼珠而让脸仍朝着空白处。目标是鸟时，核对是否误看羽羽、录音机、天空或另一只鸟；设备挡住视野时，在当前授权范围内自然降低持物手。全图与面部放大图都要看，成品不画视线箭头。
- 默认采用有亲历感的儿童高度中景，兼顾人物表情与环境。不要把小满缩成远处的小点，也不要把她固定放在画面边角、让鸟类排成展示队列。
- 用前景遮挡、中景行动、远景栖息地，以及道路、水流、树枝的走向建立透视。需要拉开人与鸟距离时，可让鸟停在另一棵远树上；不要仅靠极端拉远镜头来表达高度。
- 不同页面改变人物位置、动作、朝向、镜头角度和空间层次，避免反复使用同一蹲姿、同一条栈道、同一片金色芦苇或同一夕阳。
- 真实探索页使用连续的实地环境，不默认使用巨书托起场景、分框拼贴、标本式陈列或第三方讲解舞台。封面与明确需要魔法的转场可按脚本使用书本元素；图书馆整理页则表现实际桌面、书架和活动。
- 正文保留简短动作、感受或直接对话，让画面承担细节；鸟类知识随当页文字交付范围放在独立百科贴纸中。

## 栖息地多样性与服饰适配

**优先根据鸟类活动选择环境，不为制造变化强行轮换四季。** 草原、田边、森林、灌丛、溪流、湿地、开阔湖岸、城市和室内都可以构成差异；仅在鸟类习性与情节适合时使用冰川、雪地或明显季节变化。

| 环境与活动 | 衣着、鞋帽选择 |
| --- | --- |
| 干燥开阔草地、晴天郊游 | 轻便上衣、合适长短裤、帆布鞋或运动鞋；需要时戴遮阳帽 |
| 干燥田边、石路 | 合适长袖或马甲、长裤、稳固徒步鞋；不默认穿雨靴 |
| 浓密或带刺灌丛、林下探索 | 长袖长裤、包脚步行鞋，避免裸露腿部钻刺丛 |
| 溪流、浅水、湿地泥地 | 防水雨靴和适当衣物；湿地干燥栈道可按实际情况选鞋，不一概强制雨靴 |
| 开阔湖岸、日照较强的干地 | 轻便衣物、运动鞋或徒步鞋、遮阳帽；鞋是否防水取决于站立地面 |
| 寒冷、雪地或极地 | 保暖外套、帽子、围巾及合适保暖防水鞋靴 |
| 室内整理、画画 | 轻便上衣、开衫或舒适衣裤，室内鞋或适合室内的便鞋；帽子外套可收好 |

- 小满保持5岁、脸型、短发与布包等身份特征，换衣换帽不改变人物身份。服装色彩可以变化，不固定黄色外套和黄色雨靴。
- 各页同时检查植被、地面干湿、气温、光照、服装厚度和鞋底用途是否相符。不要把不适合该环境的鸟搬到雪地或草原，只为增加视觉变化。
- 章节生成前列出各页的“栖息地／活动／镜头／衣服／鞋帽／光线”简表，检查相邻页是否过度相似。

## 精简正文与版式层级

- 正文目标为每页约20—40个汉字、2—3行，围绕一个主要动作或情绪，当前剧本的确认文案优先。知识细节由百科小贴士承担，不挤进正文。
- 普通内页的图内标题只保留文字，例如 `湿地里的三位邻居`，不印页码、`P19`、`19｜` 或其他页码分隔符，避免与不展示页码的非正文页形成断号。标题字高约为正文字高的115%，即比正文大一点点；不能小于正文，也不恢复为占满顶部的巨大标题。默认使用柔和古金色，正文用清晰暖深棕色，留足行距和页边距。
- 章扉使用“第几章＋章名”的独立层级，可适当放大。封面另用主书名层级；文件名中的 `P` 不自动变成印在画面中的页标题。
- 先安排人物和行动，再利用安静的天空、墙面或其他低细节区排字；必要时加轻薄米白底。不得为大段文字牺牲主画面，也不得让文字盖住脸、鸟或关键道具。
- 用户要带字图时，提示词中提供标题、正文、贴士的逐字内容和建议断行，检查漏字、重字、错字与标点。不得因默认“避免生成文字”规则而交付空白正文；无字底图以完整环境出图。
- 分区排版，避免将百科标题加到封底正文上。检查正文与画面是否一致，例如已删除啄木鸟的页面不再沿用啄木鸟故事文案。
- 笔记本内容也要叙事清楚：用几组可辨识的鸟形贴纸配长线、小点、彩色弧线；声音线索按当页采用稿安排。录音机的真实波形和儿童自创记录符号分开表达。
- 新增科普对话时，先核对小满此刻看见、听见或正在做什么，再用五岁孩子自然的口吻写观察、比较、猜测或提问。羽羽承接具体疑问，解释机制、用途或区别，保留物种和个体差异。新增台词要另行按页核对，正式剧本文案按用户确认的修订更新。

## 人体比例、手指与接触关系（重点验收）

- 用户指定身体转向时，同步调整肩线、胸廓、腰胯与必要的步态，不能只转头而保留相反朝向的躯干。手的位置先按画面左右明确，再检查其属于哪侧肩；拢耳手从同侧肩自然抬到头侧，不跨胸伸向对侧耳，也不误画成托腮或遮阳。迈步先明确哪只脚承重，再对齐鞋尖、膝盖、裤缝和肩胯。
- **小满每只手的结构必须是四根手指加一根拇指，共五指。** 儿童卡通风格可以简化线条，但不能把人手简化成四指卡通手、连指手套或没有结构的肉团；不得出现多指、少指、融合、分叉、漂浮手指或重复手掌。
- **五指结构不等于任何角度都必须看见五个指尖。** 侧面、握持、弯曲或遮挡可以使部分手指不可见，但可见轮廓、拇指位置和遮挡顺序必须合理。不得为了数齐五指而强行摊手、画成爪形，或把被遮挡的指头补到手背、手腕及错误一侧。
- 手掌、手腕和前臂应连贯，左右手的拇指方向随朝向正确；掌背不能混淆，手腕不得异常扭折。手的大小符合5岁儿童比例，不用成人大手，也不画细长尖爪。
- **托脸／捧脸：** 掌根或掌面真实承托下颌或脸颊，弯曲的手指顺着脸侧排列；拇指位于合理的掌侧。手指不能穿入脸部、与头发融合，也不能把双手拼成一只无法辨认的手。
- **扶膝／扶栏：** 手掌顺着膝盖或栏杆表面接触，四指与拇指的走向、弯曲和受力关系自然。不得只画四根向下的手指而遗漏本应可见的侧拇指，也不得画悬空贴在物体上的手。
- **捧书／画画／持物：** 先明确哪只手支撑、哪只手翻页或握笔，再画手指包握与物体边缘的前后关系。书、笔、栏杆不得穿过手掌；物体遮挡的手指不额外补出，手指也不得与书页或笔杆融为一体。
- 身体保持5岁儿童的头身、躯干与四肢比例。检查肩、肘、腕、髋、膝、踝的连接和重心；站姿脚底落地，坐姿臀部有真实支撑，身体不得穿过椅子、桌子或栏杆。不要靠拉长上半身迁就家具；需要改为站姿等动作变化时，遵循用户确认的修订范围。
- 修手优先保持原动作、表情、服饰、道具和构图，只调整必要的掌指与接触区域。若原姿势无法合理成立，再提出或在用户授权范围内改用更自然的动作，不顺带重画整页。
- **双侧楼梯护栏：** 先区分近侧和远侧扶手，再检查人物所扶的是哪一侧。扶手经过身体、背包遮挡后仍需沿同一条楼梯边缘连续出现；近侧护栏按透视遮挡人物，不能为露出全身移到其身后。两侧只在合理的平台连接处衔接，不在胳膊位置误连、分叉或消失。

## 鸟类解剖、动态与道具连续性

- 按物种检查鸟喙、翅膀、腿脚、脚趾及其可见遮挡，不把一种鸟的脚趾结构套用到所有鸟。鸵鸟每脚为一大一小两趾，无后趾；不得画成三趾、猛禽爪或蹄形。
- 飞起、停栖和奔跑须能从姿态辨认：停栖时脚趾真实抓握枝条；已离枝的起飞瞬间，双脚应与枝条有可见间隙，双翼和身体动势协调，不画成展翅却仍牢牢站在原处。不要把“刚准备起飞”与“已离枝”混用。
- 表现快速前行时，步幅、重心、衣摆、头发和道具的动势一致，不能只加速度线而主体仍静止。下册地图书在飞行转场中也应读得出书脊、页厚、开合方向与人物支承关系。
- 逐页检查羽羽的戴胜鸟特征、书签尾羽和颈间小书挂件；运动和遮挡可以改变可见程度，但不能无故丢失标志性道具。保留各页已确认的鞋型和穿着，不因局部修图恢复错误旧版。
- **平放打开的精装书：** 先按视点确定书槽、左右纸张堆、封皮与地面的关系。朝向读者的近侧前沿通常呈现层叠纸边，绿封皮贴在纸张堆下方；装订处在书槽下方自然圆转，不画成一整块竖直面板，也不把左右外封面同时正面竖起当成书页支座。保留百科应有的厚度、人物手与纸页接触、纸张透视和落地阴影。不将此平放结构套用到明确腾飞或翻转的魔法封面。

## 水中倒影、透视与遮挡

- 先确定水面、视点，以及人物、鸟、栏杆与栈道的前后位置，再推断倒影的大致位置、尺度和可见范围；不能把主体简单上下翻转贴进任意空白水面。
- 同一水面上的人物、鸟和栏杆倒影应服从一致的空间关系。分别核对倒影对应哪一根立柱、哪一侧横栏及其上的角色，避免把近侧栏杆的倒影误当成远侧栏杆的倒影。
- **未看见倒影不自动等于漏画。** 倒影可能被栈道、岸边、前景、版面贴纸遮挡，或落在画幅外。根据构图核对后再判断；无法确定时如实说明，不为“补齐”而凭空添加位置错误的倒影。
- 应当可见的倒影须保留相应的形体和身份特征，允许水纹造成轻微破碎、变淡和扭曲，但不能改变物种、凭空少掉关键对象，或出现与实物不对应的栏杆、肢体和道具。
- 排版时尽量让重要的倒影关系可读；知识贴纸不得无意遮住叙事重点。若需移动贴纸或调整构图才能露出倒影，先核对留白、正文与主体遮挡，并在当前授权范围内处理；不得为了补倒影擅自大幅改变布局。

## 文件命名与归档

- 使用各册已确认的 P01–P40 页码及现有文件名。图片按册放入 `无字页/` 或 `文字封面/`，页码用于查找和排序。文字层与阅读 PDF 如需新增，按[图片生产与验收规范](references/image-production.md)命名和交付。
- 更新已采用文件前核实可从 Git 恢复的版本。只修改当前授权范围，将跨页适用且已确认的新规则记入本 Skill 或制图规范。
- 用户要求同步上传时，验收后提交、推送并核实远端。只在用户明确要求时重置 Git 历史。

## Prompt template

Write prompts in this order, using concrete and visual language:

```text
[format and page role].
Story moment: [one clear action and emotional turn].
Characters: [locked identity, scene-appropriate clothing/shoes/hat, action, expression, gaze target].
Setting: [real habitat, ground conditions, weather/time, meaningful story details].
Composition: [immersive camera angle, focal point, foreground/middle-ground/background, text-safe areas].
Art direction: [child-friendly cartoon style, medium, rounded line quality, texture, warm palette, lighting, level of detail].
Typography: [exact title, concise story with line breaks, exact fact, heading/body size ratio; or explicitly requested text-free output].
Keep: [continuity requirements, approved props and footwear; anatomically five-digit hands with natural occlusion and contact; physically coherent reflections where applicable].
Avoid: [unwanted elements, four-digit cartoon hands, extra/fused digits, distorted wrists, body–object intersections, missing signature props, misplaced reflections, accidental text, watermark, repetitive staging, clutter, unsafe or age-inappropriate material].
```

Prefer sensory specifics such as “misty pear orchard at sunrise” over abstract adjectives such as “magical.” Do not overload a prompt with incompatible styles, many simultaneous actions, or unranked details.

## Safety and age appropriateness

- Depict children and child-coded characters with dignity, practical age-appropriate clothing, and non-sexualized presentation.
- Avoid graphic injury, gore, cruelty, terror, weapons as a focal appeal, substance use, or hopelessness. If the story includes fear or danger, soften it through distance, implication, a trusted companion, visible escape, or a reassuring resolution.
- Avoid stereotypes and caricatures. Treat culture, disability, family structure, religion, and body diversity with specificity and respect; use supplied references for culturally grounded details.
- Do not imitate a living artist's style. Translate requests into non-identifying visual qualities instead (for example, “loose watercolor washes and lively ink contours”).

## Revision protocol

When revising an image, first separate **locked** from **editable** elements.

- Locked: story beat, character identity, count of characters, composition or camera, reading direction, style, and text-safe space unless explicitly changed.
- Editable: the user's named change and only the visual consequences needed to integrate it.

Phrase the revision as: “Preserve [locked elements]. Change only [requested elements].” Recheck that the edit did not introduce extra limbs, altered faces, changed costumes, accidental text, or a shifted focal point.

## Quality gate

Before delivering, verify:

- A child can identify the main action and emotion at thumbnail size.
- The image advances the story rather than merely decorating it.
- Characters are continuous with the character bible and each other.
- Hands, limbs, eyes, clothing, and objects are coherent and usable.
- Both hands have been inspected individually at an enlarged view for five-digit structure, plausible occlusion, correct thumbs, child-sized proportions, and believable contact. A thumbnail-only review is insufficient for hand corrections.
- Bodies do not pass through furniture or props; bird feet and action match the species and story; approved footwear and Yuyu's book pendant remain continuous.
- Where water is present, reflections match their sources, perspective and occlusion. Missing reflections have been distinguished from genuinely hidden or off-canvas reflections, and fact stickers do not inadvertently conceal a key story relationship.
- The focal point is clear; background detail does not compete with it.
- Composed pages have quiet, usable text space; separate text-free scenes have complete backgrounds without leftover typography masks or sticker outlines.
- Spread artwork respects the gutter and reading direction.
- No accidental lettering, logo, watermark, visual artifact, or unsafe/age-inappropriate content is present.
- Palette, contrast, and texture support the intended feeling and reproduce plausibly in print.
- The image reads as a warm children's-book cartoon: forms are friendly and expressive, colors feel sunlit and cohesive, and no photorealistic or cold, oppressive treatment has slipped in.
- The habitat, pose, framing and light are sufficiently distinct from neighboring pages without forcing a season change or moving a bird into an unsuitable environment.
- Xiaoman's outfit and footwear suit the actual activity and ground; her face, age and short hair remain recognizable.
- Requested text is complete and legible, story remains concise, title is slightly larger than body and contains no printed page-number prefix, and story/fact content matches the final scene.
- Files use the current page directories and numbering. Verify the Git revision of any approved file being replaced.

If any check fails, revise the prompt or image with the smallest targeted correction rather than regenerating blindly.

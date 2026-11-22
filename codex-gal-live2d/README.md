# 《慢一拍的来信》角色美术包

旧车站的钟每天慢七秒。星钟修复师月代纱夜来校准它，装帧师纸谷灯里却从一本旧时刻表的书脊里拆出了那七秒的来历。两位成年女主采用日漫赛璐璐画风，以正面半身构图适配对话演出。

| 月代纱夜 · Sayo | 纸谷灯里 · Akari |
| --- | --- |
| <img src="sayo/sprites/neutral.png" width="300" alt="银紫长发、罗盘领针与深蓝马甲的月代纱夜"> | <img src="akari/sprites/neutral.png" width="300" alt="铜红短发、黄铜发夹与朱红工作服的纸谷灯里"> |
| 27 岁，星钟修复师。对方说话时，她先看指针，再看对方的眼睛。冷蓝虹膜、细长前发和领口的罗盘星形成纵向轮廓。 | 24 岁，书籍装帧师。她能用拇指摸出书脊里的夹层。发现秘密时，总是先抬一边眉毛，再决定要不要说。铜红短发、双发夹与菊纹呼应手工装帧的材料色。 |
| [分层 PSD](sayo/model.psd) · [透明立绘](sayo/sprites) · [面部动作预览](sayo/acting.webp) · [表情参数](sayo/presets) | [分层 PSD](akari/model.psd) · [透明立绘](akari/sprites) · [面部动作预览](akari/acting.webp) · [表情参数](akari/presets) |

## 可直接使用的对白表情

每张 PNG 均为 1200 × 1600 RGBA，保持同一画布与底部中心锚点。静态 Galgame 可以直接替换整图。WebP 为循环面部近景，依次展示自然眨眼、A／I／U 发音和下表的角色反应。

| 角色 | 立绘 | 演出与台词 |
| --- | --- | --- |
| 纱夜 | [平静 neutral](sayo/sprites/neutral.png) | 正视，唇线放松。“先等秒针走过十二。” |
| 纱夜 | [审视 appraise](sayo/sprites/appraise.png) | 一侧眼睑压低，两眉一收一抬。“这枚齿轮，昨天还没换过。” |
| 纱夜 | [迟疑 hesitate](sayo/sprites/hesitate.png) | 视线向画面左下移，微热的脸颊先于回答。“你也……听见那一声了？” |
| 纱夜 | [释怀 soften](sayo/sprites/soften.png) | 目光落低，双眼微眯，唇角松开。“那就让它，再慢七秒吧。” |
| 灯里 | [倾听 neutral](akari/sprites/neutral.png) | 双眼自然张开，等玩家把话说完。“嗯，你翻到哪一页了？” |
| 灯里 | [认出 recognize](akari/sprites/recognize.png) | 双眉先扬起，视线抬高，嘴角随后弯起。“啊，这针脚是我外婆的。” |
| 灯里 | [打趣 tease](akari/sprites/tease.png) | 一眼半眯，单侧嘴角抬高。“我可还没说，信是写给谁的。” |
| 灯里 | [害羞 shy](akari/sprites/shy.png) | 目光偏向画面右下，抿唇，脸颊泛红。“……最后一行，你自己看。” |

## Live2D 交接

纱夜有 58 个绘画层，灯里有 59 个，均按 11 组组织。PSD 提供整张底脸、完整虹膜、独立左右袖与有重叠余量的前发分件。建模所需的层对应、参数范围、口型冲突处理和两段带时间点的演出见[绑定与微表情说明](RIGGING.md)。

本包交付到绑定前的美术与表情设计阶段。运行时使用表情预设前，需在 Cubism Editor 中建立对应参数和关键形，完成网格与变形器绑定，再导出模型。

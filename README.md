# Kling Video Director

把一个故事想法写成可拍的分镜和视频生成提示词，也能对照成片找出问题。面向可灵等视频模型，适用于剧情、动作、产品和氛围短片。中文编写，保留技能调用名 `kling-fight-prompts`。

> 一位修车师傅舍不得学徒走，只有十四秒，没有对白。镜头该留在谁身上？
>
> 先让观众学会两人的暗号。学徒按两声车铃，师傅敲两下扳手。黄昏，学徒拖着行李又按两声铃。这次镜头留下来，等不到回答。切到行李袋，扳手碰到搭扣，轻轻响了两声。

这个[无对白场景](skills/kling-fight-prompts/references/story.md)演示了整个方法。先想清楚观众在哪一刻明白了什么，再安排视点、时间和声音。换成[动作场面](skills/kling-fight-prompts/references/impact.md)，同样的方法能让观众看懂一个人抱着箱子、双手都被占用时，如何赶上正在离岸的船。

## 第一次使用

有本地文件读取能力的助手可以直接试用。在仓库根目录开启新对话，发送下面这段。

```text
请先读 skills/kling-fight-prompts/SKILL.md，再按需要读它链接的参考。
为一段 12 秒横屏短片做分镜。关店前，花店老板发现门外有人
把刚买的花留给了自己。无对白，观众要比老板先看懂。
只交付带时间段、镜头动作和现场声的分镜。不要生成或上传媒体。
```

想长期复用时，把 [`skills/kling-fight-prompts/`](skills/kling-fight-prompts/) 整个文件夹复制到目标项目的 `.agents/skills/`。保留里面的 `references/`。在新会话中用 `$kling-fight-prompts` 点名调用。已有同名技能时先比较版本，避免覆盖本地修改。

[安装、调用与改稿示例](docs/reuse.md) · [如何在全新对话检验效果](docs/evaluation.md)

## 从哪里开始读

| 想解决的问题 | 对应内容 |
| --- | --- |
| 一个想法如何变成完整短片 | [技能入口](skills/kling-fight-prompts/SKILL.md) · [叙事与表演](skills/kling-fight-prompts/references/story.md) |
| 人物怎么走位，摄影机该跟谁 | [场面调度](skills/kling-fight-prompts/references/staging.md) · [摄影与剪辑](skills/kling-fight-prompts/references/camera.md) |
| 如何安排首尾帧、逐镜作画、台词和声效 | [详细稿与输入规划](skills/kling-fight-prompts/references/script.md) · [美术与声音](skills/kling-fight-prompts/references/production.md) |
| 怎样让高速动作可读，碰撞有后果 | [攻防编排](skills/kling-fight-prompts/references/impact.md) · [速度与反馈](skills/kling-fight-prompts/references/speed.md) · [战斗类型](skills/kling-fight-prompts/references/modes.md) |
| 如何在花费生成额度前找错，出片后怎样复盘 | [盲审与成片诊断](skills/kling-fight-prompts/references/preflight.md) |

## 使用边界

- 仓库提供 Markdown 技能与示例。阅读和编写提示词无需可灵 API 密钥，仓库不会执行生成、上传或付费操作。
- 成稿盲审依赖可用且获准的独立审阅者。缺少隔离条件时应说明采用了自检。成片复盘需要能读取相应视频和原声的工具。
- 机位、时长和强调帧用于说明创作意图。实际支持的输入、容量和输出效果取决于所选入口，成片需要另行核对。
- 这是独立整理的创作方法。示例均以文字呈现，外部阅读链接不随仓库打包。使用自己的参考素材时请确认授权范围。

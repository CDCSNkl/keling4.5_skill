# 在自己的项目中使用

[回到首页](../README.md) · [查看技能入口](../skills/kling-fight-prompts/SKILL.md) · [检查复用效果](evaluation.md)

## 选择一种用法

| 使用场景 | 操作 |
| --- | --- |
| 偶尔使用 | 在仓库根目录打开对话，指定读取 `skills/kling-fight-prompts/SKILL.md`。直接阅读时也可以从首页按问题选章节。 |
| 一个项目长期使用 | 复制整个 `kling-fight-prompts` 文件夹，得到 `<目标项目>/.agents/skills/kling-fight-prompts/SKILL.md`。 |
| 多个项目共用 | 使用自己的 Codex 技能目录。若已配置 `CODEX_HOME`，放在其 `skills/` 下，否则可用 `~/.codex/skills/`。避免同名副本同时生效。 |

复制后，`SKILL.md` 与 `references/` 应在同一层。复制不建立同步关系。更新时先比较入口与全部参考文件，保留自己的修改。只试读可以跳过安装。

### 在 Windows 中复制到指定项目

从仓库根目录打开 PowerShell。以下命令只向一个已存在的项目添加技能，检测到同名路径会停止。

```powershell
$project = (Resolve-Path -LiteralPath (Read-Host '目标项目的目录') -ErrorAction Stop).Path
$source = (Resolve-Path -LiteralPath './skills/kling-fight-prompts' -ErrorAction Stop).Path
$parent = Join-Path $project '.agents/skills'
$target = Join-Path $parent 'kling-fight-prompts'
if (Test-Path -LiteralPath $target) { throw '同名技能已存在，请先比较版本。' }
[System.IO.Directory]::CreateDirectory($parent) | Out-Null
Copy-Item -LiteralPath $source -Destination $target -Recurse -ErrorAction Stop
Get-ChildItem -LiteralPath $target -Name
```

新会话中可以直接输入 `$kling-fight-prompts` 和任务。希望项目自动选用时，可将下面一条合并到目标项目自己的 `AGENTS.md`。保留原有协作规则。只需显式调用时可跳过。

```markdown
- 为视频或动画构思、设计分镜运镜、写改生成提示词或复盘成片时，先读 kling-fight-prompts 的 SKILL.md，按题材选读参考。纯静态图、一般文案及平台操作跳过。要求只看正文的独立盲审按指定材料范围执行。
```

## 提需求时先说清哪些事

写出希望观众看到的变化、必须保留的画面或结局、时长与画幅、能提供的材料和想收到的交付物。对白语言、不能换手的道具、不可移动的机位、字符预算等确有限制再加。附图时说明哪张决定外观、哪张是开场构图、哪张只提供空间参照。

下面三段分别用于创作、局部改稿和复盘。复盘示例仅在本地文件可用且允许读取时使用。

### 从零构思

```text
$kling-fight-prompts
18 秒，横屏，手绘动作短片。一名邮差抱着易碎包裹穿过移动的人行道，
对手试图截住他。他必须保住包裹并赶上即将关闭的出口。
让观众始终看得清出口在哪里。只用脚步、包裹里的轻响和机械声。
交付一份可直接使用的中文提示词，最复杂的镜头分开写机位、作画和声音。
```

### 修一个问题，保留已有优点

```text
$kling-fight-prompts
基于下方原稿，只调整中间 6 秒。观众现在看不出邮差为什么改道。
保留原来的开头、结局、总时长和包裹归属。先核对前后镜头的位置，
再给可替换的段落，简述改动依据。只改文字，不执行生成。
```

### 已有成片

```text
$kling-fight-prompts
以下是本次实际提交稿、参考图与对应成片。先按正常速度看一遍，再对照稿子。
找出影响第一次观看的两处问题和最值得保留的一处，给出时间码与证据。
区分稿子漏写、指令互相冲突、明写却未呈现、目前无法判断。
若听不到原声，请注明，别推断音乐和拟音。只分析，先不改稿。
```

## 如何判断输出是否够细

拿一句“镜头快速推进，突出紧张感”做检查。推进从哪里开始？什么动作让相机靠近？最后让观众读懂了什么？例如从包裹侧面跟拍，在箱里传出一声脆响时靠近，停在邮差收紧的指尖。下一镜让出口警示灯映在箱扣上。这样每个镜头都交代了新的信息。

普通镜头可以一句写完。接触、交接、错位或重要反应发生在同一拍时，分开写动作、镜头、作画和声音更容易校对。把固定约束写在开头，把变化放在它发生的位置。

交付直接生成的整稿前，按[独立盲审流程](../skills/kling-fight-prompts/references/preflight.md)复核。有独立审阅条件时先只给正文，再补任务条件。若不能隔离上下文，标明自检及限制。所有审阅都遵守当前用户的材料范围和授权。

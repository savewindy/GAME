# GAME · 四人游戏工作室

一组能在不同游戏项目里复用的中文协作方法和游戏开发技能。用一个入口，让项目经理、开发、独立测试和美术围绕同一个可玩版本工作。团队从玩家实际点了什么开始，交付时给出能重走的路线。

## 新会话第一句话

> $game-studio 组建四人团队。你兼任项目经理和策划，分别安排游戏开发、独立测试和美术。读取本项目的交接单，沿用已确认版本，先复现上一轮尚未解决的问题，再用 $game-loop 推进一条完整可玩的路线。

如只需要方案，追加“先给我看方案，暂不开发”。已有仓库先看项目自己的协作约定。工作室负责组织，Game Loop 负责记录每轮试验和复测。项目经理算在四人内。支持委派的宿主才能真正开出三名专员。技能会在新会话中按角色重新组织工作，私有进度来自项目交接单和本地日志。

| 角色 | 先解决什么 | 交给下一位什么 |
| --- | --- | --- |
| 项目经理兼策划 | 玩家为什么要做，哪处最影响继续玩 | 定稿、暂缓项、选择后果与验收场景 |
| 开发 | 哪个状态使承诺的操作失效 | 可运行版本、改动、自测与风险 |
| 独立测试 | 真实控件能否走通，犯错后能否回来 | 最小复现、账目、回档与相邻分支证据 |
| 美术 | 第一眼该看哪里，动作中能否认出同一角色 | 同一版本的前后对照与复看意见 |

## 6 类 · 9 个可单独安装的 Skill

| 分类目录 | 入口 | 什么时候用 |
| --- | --- | --- |
| [团队](skills/team/) | [game-studio](skills/team/game-studio/SKILL.md) | 统一派工、定稿、修改、复测、会审和换会话 |
| [迭代](skills/workflows/) | [game-loop](skills/workflows/game-loop/SKILL.md) | 从实玩证据挑下一处改动，保留有效尝试，记录进度 |
| [设计](skills/design/) | [game-design](skills/design/game-design/SKILL.md) | 核对玩家行为、反馈、奖励和节奏 |
| [开发](skills/development/) | [2d-games](skills/development/2d-games/SKILL.md) | 2D 精灵、镜头和交互 |
| 开发 | [unity-scriptdesign](skills/development/unity-scriptdesign/SKILL.md) | 分清配置、状态、规则和 Unity 表现 |
| [测试](skills/testing/) | [game-flow-audit](skills/testing/game-flow-audit/SKILL.md) | 复核不可达提示、时限、临界库存、误扣费与恢复 |
| 测试 | [unity-testability](skills/testing/unity-testability/SKILL.md) | 确定哪些能用纯规则验证，哪些要进入场景 |
| [美术](skills/art/) | [game-art](skills/art/game-art/SKILL.md) | 选择风格和规划素材制作 |
| 美术 | [game-art-review](skills/art/game-art-review/SKILL.md) | 复查站位、文字、遮挡、角色一致性与连续动作 |

## 安装到一个项目

**在 Codex 里**，可直接在目标项目的对话中说下面这句。使用远程安装前先核对来源和目标目录。

> 用 $skill-installer 从 savewindy/GAME 安装 skills/team/game-studio 和 skills/workflows/game-loop 到当前项目的 .agents/skills。保留现有同名修改。

**手工安装**时，下载仓库后，选择所需的 `skills/分类/技能名/` 完整目录，复制到目标项目的 `.agents/skills/技能名/`。例如 `.agents/skills/game-studio/SKILL.md` 与 `.agents/skills/game-loop/SKILL.md`。同时保留各技能的参考文档、脚本和许可。不要把分类目录再套一层。只装团队入口时，也能按角色协作。

开新会话用 `$game-studio`，或单独调用某个技能。列表尚未刷新时重开项目。可参阅 [Codex Skills](https://developers.openai.com/codex/skills/) 和 [子智能体](https://developers.openai.com/codex/subagents/) 的使用说明。

## 延续上次工作

1. 每轮在游戏自己的私有文档中保留[当前交接单](skills/team/game-studio/assets/handoff.md)，已有记录就沿用。保留最后验证版本、用户定下的选择和一条下一步操作。若项目本身公开，请把私有记录置于不发布的位置。
2. 在游戏根目录运行 `python .agents/skills/game-loop/scripts/game_loop.py status`。只有开过日志的项目才有记录。没有日志也能从交接单和当前可玩版本开始。
3. 让成员重走原路线、相邻分支和一条失败退路。把经过验证且与具体项目无关的方法写回技能。见[维护流程](skills/team/game-studio/references/maintenance.md)。
4. 更新前对照上次使用的提交和本地改动。遇到同名自定义内容，先保留副本再合并。更新后以隔离目录验证技能入口和日志读取。

## 维护与来源

仓库只收录技能、调用说明和相关许可。游戏源码、素材、存档、运行日志和真实交接记录全部留在项目本地。公开的交接单是空白模板。

本仓库自编 `game-studio`、`game-flow-audit`、`game-art-review` 三个技能。下列第三方技能按固定版本收录，保留原作者的许可和署名。各自许可仅适用于相应内容。

| 来源与固定版本 | 所含技能 | 许可 |
| --- | --- | --- |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/cee2f348184fea7f908ff898177fc9294eca00ae/skills/workflows/game-loop) | game-loop | [Apache 2.0](skills/workflows/game-loop/LICENSE) · [NOTICE](skills/workflows/game-loop/NOTICE) |
| [ag-kit](https://github.com/vudovn/ag-kit/tree/549ba3dc2eb1d40fccb5b6d792eba4101c80cd69/.agents/skills/game-development) | game-design、game-art、2d-games | [MIT](skills/design/game-design/LICENSE) |
| [Unity-Skills](https://github.com/Besty0728/Unity-Skills/tree/9227e7fe3a4e0944c03e3f5f97c5016776c9e079/SkillsForUnity/unity-skills~/skills) | unity-scriptdesign、unity-testability | [MIT](skills/testing/unity-testability/LICENSE) |

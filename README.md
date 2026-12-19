# 合大俊剧本风格深度蒸馏 & 谐音梗短剧 Agent Skill

> **深度蒸馏抖音博主「合大俊」10 部剧情短片剧本风格，用了它，你（和你的 AI）也能写出同款高浓度谐音梗剧本！**

本仓库从 10 部竖屏冷幽默短片（总长约 22 分钟、逐帧音画与字幕核对）中，系统拆解并蒸馏出一套**可直接复用、可直接投喂给任意 AI 的编剧方法论与通用 Agent Skill**，聚焦「一人分饰两角 / 多角底翻」、「0 BGM 干声单人正反打」、「三层立体谐音网」与「规则回旋镖硬闭环」。

---

## 核心亮点

1. **10 部样本逐片拆解 + 7 维度共性分析**
   - 覆盖时间线节点与时长占比、完整逐轮对话还原、视听/表演/剪辑依赖要点，明确区分**稳定共性**、**系列运行梗**与**个例**。
   - 涵盖 6 部严格一人分饰两角、3 部多角底翻变体、1 部双人合演但沿用同一套不同框正反打语言的作品。

2. **独创拆解「三层立体谐音架构」**
   - **第一层｜明面台词音根锁链**：每走一步行业 SOP 就用同音/近音劫持对话方向盘，死咬 1–2 个主题音根贯穿首尾。
   - **第二层｜脑海未说出口的 `*` 花字（5 大工业化技法）**：四字成语一字置换、双人无声隔空谐音对仗、隔山打牛不点破联想、CPU 过载 3–4 秒谐音雪崩刷屏、同音跨级崩塌阶梯。
   - **第三层｜隐性读音与元喜剧潜台词**：同音错听不点破、正字偏读与元喜剧谐音彩蛋。

3. **开箱即用的通用 Agent Skill**
   - 位于 [`.agents/skills/hedajun-pun-comedy-script/`](./.agents/skills/hedajun-pun-comedy-script/)，兼容 Antigravity、Claude Code、Cursor、Codex 等支持 Skills 的 AI 工具。
   - 内置强制 `Step 0 → Step 5` 创作流水线（**先建谐音词根矩阵表，再搭五段骨架写双轨剧本**）、反抄袭力学迁移表，以及交付前 **10 项红线自查门禁**。

4. **两份完整实战验证范例**
   - **实拍/通用脚本范例**：[《健身办卡（高浓度全链路谐音终极版）》](./.agents/skills/hedajun-pun-comedy-script/examples/gym-membership-script.md)（130 秒，含 11 组明面/隐性台词谐音 + 18 条脑内无声 `*` 花字谐音 + U 型锁物理闭环）。
   - **AI 视频生成专用范例**：[《理发店办卡（120 秒 AI 分镜与提示词）》](./理发店办卡_120秒AI分镜与提示词.md)（`8 × 15s` 硬切纯对话分镜、零思考文字污染，附《茶啊二中》3D 转 2D 动漫画风的一人分饰两角**人物三视图**与**固定空场景**中英双语提示词）。

---

## 快速上手（3 种使用方式）

### 方式 A：作为 Agent Skill 安装到你的 AI 工具

- **当前项目级使用（推荐）**：直接克隆或下载本仓库，用支持 `.agents/skills/` 的 AI 工具打开即可自动识别技能 `hedajun-pun-comedy-script`。
- **本机全局安装（以 Antigravity 为例）**：
  ```bash
  cp -r .agents/skills/hedajun-pun-comedy-script ~/.gemini/config/skills/
  ```
  *(Windows PowerShell 可用 `Copy-Item -Recurse .agents/skills/hedajun-pun-comedy-script "$env:USERPROFILE\.gemini\config\skills\"`)*

安装后直接向 AI 提问即可触发：
> “用 `hedajun-pun-comedy-script` 写一集 2 分钟的《4S 店买车》一人分饰两角谐音梗剧本。”

### 方式 B：直接投喂给任意大模型（ChatGPT / Claude / Gemini / DeepSeek）

将以下文件内容粘贴或上传作为系统提示 / 上下文：
1. 必投核心：[SKILL.md](./.agents/skills/hedajun-pun-comedy-script/SKILL.md)
2. 强烈建议附带：[pun-engine-guide.md](./.agents/skills/hedajun-pun-comedy-script/references/pun-engine-guide.md) 与 [structure-and-tropes.md](./.agents/skills/hedajun-pun-comedy-script/references/structure-and-tropes.md)
3. 可选 One-Shot 校准：[gym-membership-script.md](./.agents/skills/hedajun-pun-comedy-script/examples/gym-membership-script.md)

然后输入你想要的新主题（如“医院挂号”“驾校练车”“相亲角”“宠物医院”）即可输出同款高浓度谐音冷幽默剧本。

### 方式 C：直接用于 AI 视频生成工作流

参考 [理发店办卡_120秒AI分镜与提示词.md](./理发店办卡_120秒AI分镜与提示词.md)：
1. 用 **角色 A 三视图提示词**生成基准脸 → 垫图生成 **角色 B（100% 同脸换装）**；
2. 生成 **空场景 A / 空场景 B**（9:16 竖屏、无人、无字、顶部留白）；
3. 按 `Clip 1`–`Clip 8`（每段严格 15 秒硬切、零字幕零思考文字）批量生成干声对话片段；
4. 进剪映拼接，在保留的 2–3 秒无字反应镜上人工叠加黄色 `*` 号谐音吐槽花字。

---

## 仓库目录结构

```text
.
├── .agents/
│   └── skills/
│       └── hedajun-pun-comedy-script/
│           ├── SKILL.md                           # 通用 Agent Skill 主指令（流水线/铁律/门禁）
│           ├── references/
│           │   ├── pun-engine-guide.md            # 三层立体谐音架构 & 5 大脑内花字技法
│           │   └── structure-and-tropes.md        # 五段模板、多角底翻变体、钩子反转库
│           └── examples/
│               └── gym-membership-script.md       # 标杆范例：《健身办卡》130s 全链路谐音版
├── docs/
│   └── style-distillation-report.md               # 10 部视频完整拆解、7 维度共性与风格手册全文
├── 理发店办卡_120秒AI分镜与提示词.md                # AI 漫剧 8×15s 分镜 + 三视图/空场景提示词
├── .gitignore                                     # 屏蔽所有音视频原素材
├── LICENSE                                        # MIT 协议
└── README.md
```

---

## 免责与合规声明

- 本仓库**不包含任何原博主视频、音频或截图素材**，所有内容均为基于公开作品的原创剧作结构研究、方法论蒸馏、原创提示词与原创示例剧本。
- 方法论强调**学习底层喜剧力学、严禁照搬原片具体情节、台词与运行梗**，仅供创作者与 AI 编剧学习交流使用。

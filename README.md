# YourOS — 你的个人 AI 操作系统

> 一个以文件夹为载体、以 AI 为大脑的个人知识与成长管理系统。

---

## 什么是 YourOS？

YourOS 是一套**个人 AI 操作系统**框架。它把你的记忆、目标、项目、文章、日志、技术栈等所有关键信息，以结构化的方式存储在本地文件系统中，并通过 Git 同步到 GitHub 云端。每次你与 AI 对话时，只需将 `maintenance.md` 喂给 AI，它就能立刻理解你是谁、你在做什么、你想要什么，从而给出真正「懂你」的回答和帮助。

核心理念：**AI 的上下文 = 你的文件**。文件越丰富，AI 越了解你。

---

## 项目结构

```
YourOS/
├── maintenance.md                        # 核心维护手册（每次和AI对话都要喂给它）
├── LICENSE                               # Apache 2.0 开源协议
│
├── memory/                               # 记忆模块（你的数字大脑）
│   ├── description.md                    # 记忆模块说明
│   ├── record.txt                        # 每日个人日志
│   ├── profile/
│   │   └── profile.md                    # 个人画像（基本面、人格、能力、目标等）
│   ├── mbti/
│   │   └── from_articles_and_record.md   # 基于文章+日志的 MBTI 自我探索记录
│   ├── tech_stack/
│   │   └── tech_stack.md                 # 个人技术栈选型（AI vibe coding 参考）
│   ├── todo/
│   │   └── goal.md                       # 短期/中期/长期目标
│   ├── articles/                         # 个人撰写的文章（独立 Git 仓库）
│   ├── projects_or_researches/
│   │   ├── description.md                # 项目/研究模块说明
│   │   └── <project-name>/               # 每个项目各自独立的 Git 仓库
│   └── papers/                           # 已发表的论文（有则放入）
│
└── tolearn/                              # 学习模块（待学 & 已学内容）
    ├── description.md                    # 学习模块说明
    ├── papers/
    │   ├── have_not_learned/             # 待学论文
    │   └── have_learned/                 # 已学论文
    └── projects/
        ├── have_not_learned/             # 待学项目（各自独立 Git 仓库）
        └── have_learned/                 # 已学完项目（各自独立 Git 仓库）
```

---

## 快速上手

### 第一步：Fork 或 Clone 本仓库

```bash
git clone https://github.com/ZHYsfl/YourOS.git
cd YourOS
```

### 第二步：填写你自己的信息

按照以下顺序逐步完善你的 OS：

| 文件/目录 | 填写内容 |
|---|---|
| `memory/profile/profile.md` | 个人画像：基本面、人格、技能、目标 |
| `memory/tech_stack/tech_stack.md` | 你的技术栈偏好（vibe coding 时 AI 会参考） |
| `memory/todo/goal.md` | 短期、中期、长期目标 |
| `memory/record.txt` | 每天写一条日志 |
| `memory/articles/` | 个人撰写的文章（独立 Git 仓库，首次需连接 GitHub） |
| `memory/projects_or_researches/` | 个人项目或研究（每个项目独立 Git 仓库，首次需连接 GitHub） |
| `memory/projects_or_researches/description.md` | 记录你有哪些项目、Git 工作流等 |
| `memory/papers/` | 已发表的论文（有则放入） |
| `memory/mbti/from_articles_and_record.md` | MBTI 自我探索记录（文章 ≥10 篇 + 日志 ≥15 天后解锁） |
| `tolearn/papers/have_not_learned/` | 待学论文 |
| `tolearn/papers/have_learned/` | 已学完的论文 |
| `tolearn/projects/have_not_learned/` | 待学项目（独立 Git 仓库，需连接 GitHub） |
| `tolearn/projects/have_learned/` | 已学完的项目（独立 Git 仓库，需连接 GitHub） |

### 第三步：每次和 AI 对话时

把 `maintenance.md` 的内容喂给 AI（或直接上传文件），AI 就能理解这套系统的运作逻辑，并作为你的专属助手运行。

---

## 核心功能

### 记忆模块 (`memory/`)

- **个人画像**：记录你的基本信息、认知特质、技能树、人生目标，让 AI 每次都能从「了解你」的角度出发。
- **每日日志**：在 `record.txt` 中持续记录，积累足够后可让 AI 分析你的 MBTI 人格。
- **文章库**：存放你写过的所有文章，是 AI 理解你思想深度的重要素材。
- **项目库**：每个项目都是独立的 Git 子仓库，连接到 GitHub 云端。
- **论文库**：存放你发表的学术论文。
- **MBTI 探索**：当文章 ≥ 10 篇且日志 ≥ 15 天时，可让 AI 基于你的真实内容分析你的 MBTI 人格类型。

### 学习模块 (`tolearn/`)

- 管理你想学的**论文**和**开源项目**。
- 用 `have_not_learned` / `have_learned` 两个文件夹追踪学习进度。
- 每个待学项目都可连接到 GitHub 仓库，方便 fork 学习和提交笔记。

### AI 同步助手

把 `maintenance.md` 喂给 AI，再说一声 **"OK"**，AI 会自动：
1. 检测所有改动
2. 生成 commit 信息
3. `git push` 同步主仓库到 GitHub
4. 对有内容变动的子仓库（文章、项目等）分别执行独立的 `git push`

---

## 日常使用工作流

```
每次和 AI 对话（必做）
  └── 把 maintenance.md 喂给 AI（上传文件或粘贴内容）

每天
  └── 写一条日志 → memory/record.txt

写文章
  └── 新建文件 → memory/articles/你的文章.md

做项目
  └── 新建文件夹 → memory/projects_or_researches/<project-name>/
      更新 → memory/projects_or_researches/description.md

学新东西
  └── 放入 → tolearn/papers/have_not_learned/ 或 tolearn/projects/have_not_learned/
  └── 学完后移动到 have_learned/

想同步到 GitHub
  └── 把 maintenance.md 喂给 AI + 告诉 AI："OK"
```

---

## MBTI 自我探索（进阶功能）

当你满足以下条件后，可开启 MBTI 自我探索：

- `memory/articles/` 中有 **10 篇以上**文章
- `memory/record.txt` 中有 **15 天以上**日志记录

将你的文章库和日志喂给 AI（推荐 DeepSeek 或 Claude），让它分析你的 MBTI 类型，再结合你的成长经历进行深度自我探索。将对话记录保存到 `memory/mbti/from_articles_and_record.md`。

---

## 权限说明

AI 在使用本系统时遵循以下权限规则：

- 对所有文件有 **读取** 权限（`.env` 文件除外，需用户授权）
- **不得删除** 任何文件，除非获得用户明确授权
- 每次分析/解答前，应先阅读 `memory/description.md` 和 `tolearn/description.md`，建立对用户的理解

---

## 开源协议

本项目基于 [Apache License 2.0](./LICENSE) 开源。

---

## 理念

> 你的 AI 助手越了解你，它就越有用。  
> YourOS 就是让 AI 真正「认识」你的那把钥匙。

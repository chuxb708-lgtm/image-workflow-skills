<div align="center">
  <img src="./assets/image-workflow-hero.png" alt="图片工作流 Skill 集合库" width="100%" />
</div>

<br />

# 图片工作流 Skill 集合仓库（Image Workflow Skills）

专门用于整理、归档与沉淀高质量 **AI 图片 / 视觉设计工作流 Agent Skills** 的集合仓库。涵盖商业产品摄影、人像光影质感、品牌海报与平面排版、多图角色/场景一致性锁定、大师级视觉美学流派以及可执行图像 Prompt 编译复核工作流。

> 姊妹仓库（视频方向）：[**`chuxb708-lgtm/video-workflow-skills`**](https://github.com/chuxb708-lgtm/video-workflow-skills)（视频工作流 Skill 集合仓库，已收录抖音阿宇骑车/汽车摄影博主《阿宇电影感汽车视觉 CV1.0》）

所有收录的 Skill 均遵循标准 `SKILL.md` 规范结构（放置在 `skills/<skill-name>/` 下），可直接挂载至 **Caret / Claude Code / Codex / Cursor / OpenAI Agents** 等主流智能体环境开箱使用。

---

## 已收录图片工作流 Skill 清单

| 序号 | Skill 名称 | 目录路径 | 版本 | 来源 / 原作者标注 | 核心适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | *持续收录中* | `skills/<skill-slug>` | — | 待新增收录时标注来源博主 / 原作者 | 商业摄影 / 平面视觉 / 角色一致性 / 图像 Prompt 工程 |

---

## 仓库目录与收录规范

```text
image-workflow-skills/
├── assets/                          # 仓库主视觉横幅封面
├── README.md                        # 图片工作流 Skill 集合总览与索引
└── skills/
    ├── README.md                    # 新增图片工作流 Skill 的标准目录结构模板
    └── <skill-slug>/                # 每个图片工作流 Skill 独立一个子目录
        ├── assets/                  # 该 Skill 样张配图与对比画廊
        ├── README.md                # 该 Skill 独立说明、来源博主署名与适用范围
        ├── SKILL.md                 # Agent 核心工作流指令入口（含 YAML Frontmatter）
        ├── references/              # （可选）构图、布光、色彩、风格等分步参考文档
        ├── templates/               # （可选）需求卡、改图复核卡模板
        └── docs/                    # （可选）配套 PDF 手册或视觉样张说明
```

---

## 快速安装与使用方式

```bash
# 克隆本集合仓库
git clone https://github.com/chuxb708-lgtm/image-workflow-skills.git

# 按需将单个图片工作流 Skill 复制到全局 skills 目录
cp -r image-workflow-skills/skills/<skill-slug> ~/.claude/skills/
```

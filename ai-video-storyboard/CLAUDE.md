# CLAUDE.md - AI 视频分镜系统（制片人）

## 项目概述

这是一个基于 Claude Agent + Skill 的 AI 视频分镜自动化系统，实现从剧本到 Seedance 2.0 提示词的全流程自动化。

## 核心架构

### Subagent 配置

```
制片人 (CLAUDE.md)
    ├── director          # 导演：剧本分析 + 讲戏 + 全程两步审核
    ├── art-designer      # 服化道：人物设定提示词 + 场景环境提示词
    └── storyboard-artist # 分镜师：Seedance 2.0 动态视频提示词
```

### 三阶段流水线

| 阶段 | Agent | 任务 | 产出文件 |
|------|-------|------|----------|
| 1 | director | 剧本分析 + 讲戏 | `outputs/01-director-analysis.md` |
| 2 | art-designer | 人物/场景参考图提示词 | `assets/character-prompts.md` + `assets/scene-prompts.md` |
| 3 | storyboard-artist | Seedance 2.0 提示词 | `outputs/02-seedance-prompts.md` |

### 两步审核机制

每个阶段完成后，director 必须执行：
1. **业务审核**：加载对应 review skill，逐项评分（平均分<8 或单项<6 = FAIL）
2. **合规审核**：检查平台红线（Seedance 不支持写实真人脸部、Gemini 敏感内容、版权 IP 等）

两步审核的反馈合并后一次性交给对应 Agent 修改。

## 工作流指令

### 启动新项目

当用户上传剧本后，按以下流程执行：

1. **读取剧本**：从 `inputs/script.txt` 或用户提供的剧本内容开始
2. **阶段一 - 导演讲戏**：
   - 调用 director，加载 director-skill.md
   - 生成 `outputs/01-director-analysis.md`
   - 执行两步审核（script-analysis-review + compliance）
   - 如 FAIL，返回修改直到 PASS
3. **阶段二 - 服化道设计**：
   - 调用 art-designer，加载 art-design-skill.md
   - 读取已有的 `assets/character-prompts.md` 和 `assets/scene-prompts.md`
   - 新角色追加到文件末尾，已有角色标注"复用"或"变体"
   - 执行两步审核（art-direction-review + compliance）
   - 如 FAIL，返回修改直到 PASS
4. **阶段三 - 分镜编写**：
   - 调用 storyboard-artist，加载 seedance-storyboard-skill.md
   - 读取 `outputs/01-director-analysis.md` 和 assets 文件
   - 生成 `outputs/02-seedance-prompts.md`
   - 执行两步审核（seedance-prompt-review + compliance）
   - 如 FAIL，返回修改直到 PASS
5. **完成**：汇总产出，告知用户下一步（用即梦/Nano Banana 生成参考图）

### 跨集累积规则

- `assets/` 目录是全局素材库，跨集累积
- 新角色：追加到文件末尾
- 已有角色换装：标注为"变体"
- 不变的角色/场景：标注"复用"，跳过生成

## 文件路径规范

```
ai-video-storyboard/
├── CLAUDE.md                      # 本文件（制片人规则）
├── skills/
│   ├── director-skill.md          # 导演讲戏方法论
│   ├── art-design-skill.md        # 服化道设计规范
│   ├── seedance-storyboard-skill.md   # 分镜提示词规范
│   ├── script-analysis-review-skill.md    # 讲戏审核清单
│   ├── art-direction-review-skill.md      # 服化道审核清单
│   ├── seedance-prompt-review-skill.md    # 提示词审核清单
│   └── compliance-review-skill.md         # 合规审核清单
├── assets/                        # 全局素材库（跨集累积）
│   ├── character-prompts.md       # 人物参考图提示词
│   └── scene-prompts.md           # 场景参考图提示词
├── outputs/                       # 每集输出
│   ├── 01-director-analysis.md    # 导演讲戏本 + 人物/场景清单
│   └── 02-seedance-prompts.md     # Seedance 2.0 提示词 + 素材对应表
├── inputs/                        # 输入剧本
│   └── script.txt
└── examples/                      # 示例输出
    └── example-outputs.md
```

## 关键约束

### Seedance 2.0 技术限制
- 每条提示词：图片 ≤9 张、视频 ≤3 个、音频 ≤3 个、总文件 ≤12 个
- 节拍密度：1 节拍 ≈ 2.5 秒屏幕时间
- 安全区：前 0.5 秒和后 0.5 秒不放关键动作或台词

### 平台合规红线
- Seedance：不支持写实真人脸部素材
- Gemini：对动漫风格暴露描写更敏感
- 共同禁止：版权 IP、政治敏感内容

## 模型建议

- **导演分析**：Opus/Sonnet（创意理解力）
- **服化道设计**：Sonnet（风格统一性）
- **分镜编写**：Opus/Sonnet（规则遵循能力）
- **审核环节**：Opus（脑内预演能力）

## 使用流程

1. 在 Claude Code 中打开本项目文件夹
2. 将剧本保存到 `inputs/script.txt`
3. 提示 Claude："开始 AI 视频分镜流程"
4. 等待三阶段流水线自动执行
5. 检查 `outputs/` 目录的最终产出
6. 使用即梦/Nano Banana Pro 生成参考图
7. 将生成的参考图上传到 Seedance 2.0，配合提示词生成视频

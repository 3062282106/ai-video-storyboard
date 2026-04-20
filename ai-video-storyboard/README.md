# AI 视频分镜系统

基于 Claude Agent + Skill 的自动化视频分镜工作流，从剧本到 Seedance 2.0 提示词的全流程自动化。

## 系统架构

```
制片人 (CLAUDE.md)
    ├── director          # 导演：剧本分析 + 讲戏 + 审核
    ├── art-designer      # 服化道：人物/场景参考图提示词
    └── storyboard-artist # 分镜师：Seedance 2.0 动态提示词
```

## 三阶段流水线

| 阶段 | 任务 | 产出 |
|------|------|------|
| 1 | 导演分析剧本并"讲戏" | `outputs/01-director-analysis.md` |
| 2 | 服化道设计参考图提示词 | `assets/character-prompts.md` + `scene-prompts.md` |
| 3 | 分镜师编写 Seedance 提示词 | `outputs/02-seedance-prompts.md` |

每阶段完成后执行**两步审核**（业务质量 + 平台合规）。

## 快速开始

### 1. 准备剧本

将你的剧本保存到 `inputs/script.txt`

### 2. 启动流程

在 Claude Code 中打开本项目，然后提示：

```
请根据 CLAUDE.md 的指令，启动 AI 视频分镜流程。
剧本位于 inputs/script.txt
```

### 3. 等待执行

Claude 将自动执行：
- 阶段一：生成导演讲戏本
- 阶段二：生成人物/场景提示词
- 阶段三：生成 Seedance 提示词

每阶段会执行两步审核，如未通过会返回修改。

### 4. 使用产出

1. 用即梦/Nano Banana Pro 生成参考图
2. 将参考图上传到 Seedance 2.0
3. 使用生成的提示词生成视频

## 文件结构

```
ai-video-storyboard/
├── CLAUDE.md              # 制片人规则（流程定义）
├── README.md              # 本文件
├── skills/                # 7个 Skill 文件
│   ├── director-skill.md
│   ├── art-design-skill.md
│   ├── seedance-storyboard-skill.md
│   ├── script-analysis-review-skill.md
│   ├── art-direction-review-skill.md
│   ├── seedance-prompt-review-skill.md
│   └── compliance-review-skill.md
├── assets/                # 全局素材库（跨集累积）
│   ├── character-prompts.md
│   └── scene-prompts.md
├── outputs/               # 每集输出
│   ├── 01-director-analysis.md
│   └── 02-seedance-prompts.md
└── inputs/                # 输入剧本
    └── script.txt
```

## 模型建议

- **导演分析**：Opus/Sonnet（创意理解力）
- **服化道设计**：Sonnet（风格统一性）
- **分镜编写**：Opus/Sonnet（规则遵循能力）
- **审核环节**：Opus（脑内预演能力）

## 关键约束

### Seedance 2.0 技术限制
- 每条提示词：图片 ≤9、视频 ≤3、音频 ≤3、总文件 ≤12
- 1 节拍 ≈ 2.5 秒，密度过高会导致动作模糊
- 安全区：前/后 0.5 秒不放关键动作

### 平台合规红线
- 不支持写实真人脸部素材
- 无版权 IP（迪士尼、漫威、日本动漫等）
- 无政治敏感内容

## 跨集累积

`assets/` 目录是全局素材库，会自动跨集累积：
- 新角色 → 追加到文件末尾
- 变体角色 → 标注"变体"和变化点
- 不变角色 → 标注"复用"，跳过生成

## 手动环节

目前仍需手动完成的步骤：
1. 用即梦/Nano Banana Pro 生成参考图
2. 将参考图上传到 Seedance 2.0
3. 根据实际生成效果微调提示词

## 注意事项

1. 这是一个高质量起点，不是一步到位的成品
2. 生成的提示词需要根据 Seedance 实际效果调整
3. 首次使用建议先用一个短场景跑全流程测试
4. 整集流程大约需要 30 分钟（取决于剧本长度）

## 参考

原始方案来自飞财 AI 俱乐部的分享：https://feicaiclub.feishu.cn/wiki/TcDDwsdYGibLdqkgi15c7rBTnch

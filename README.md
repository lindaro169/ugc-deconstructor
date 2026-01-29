# UGC Deconstructor

> 🎬 AI Skill for deconstructing UGC ad videos and generating production-ready Sora 2 prompts

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

UGC Deconstructor 是一个 Claude AI Skill，用于系统化分析爆款 UGC 广告视频，生成可规模化复用的 AI 视频素材库。

### Core Capabilities

- 🎯 **Deep Video Analysis** - 脚本、镜头、灯光、表演全方位解构
- 🎨 **Sora 2 Prompt Generation** - 生成可直接使用的 AI 视频提示词
- 🪝 **Hook Extraction & Variation** - 提取钩子并生成 10+ 变体
- 👤 **Character Consistency** - 99%+ 跨视频角色一致性
- 📚 **Asset Library Organization** - 自动化素材库管理

## Quick Start

### 1. 解构视频
```
"解构这个视频" 或 "Analyze this UGC video and generate all deliverables"
```

### 2. 使用角色生成多视频
```
"Using Sarah's character profile, create 5 Sora prompts for [Product] in different settings"
```

### 3. 生成钩子变体
```
"Using hook-formulas.md, create 10 variations of this hook: [your hook]"
```

## Knowledge Base

| File | Content |
|------|---------|
| [hook-formulas.md](references/hook-formulas.md) | 8 种经验证的钩子公式 + 迭代策略 |
| [character-consistency.md](references/character-consistency.md) | 9 大一致性支柱 + 角色档案模板 |
| [production-standards.md](references/production-standards.md) | 视频/灯光/镜头/脚本标准 |
| [prompt-templates.md](references/prompt-templates.md) | Sora 2 提示词模板 + 场景库 |

## Output Format

每次解构生成 4 个文件：

1. **Analysis Report** (`Analysis-[Product]-[Date].md`)
2. **Sora 2 Prompt** (`Prompt-[Character]-[Setting]-[Date].txt`)
3. **Hook Variations** (`Hooks-[Product]-[Date].txt`)
4. **Character Profile** (`Character-[Name]-Profile.md`)

## Workflows

- **Single Video Deconstruction** - 解构单个视频
- **Character Consistency** - 同一角色多场景生成
- **Competitor Analysis** - 竞品视频批量分析
- **Rapid Campaign** - 快速生成 50+ 视频提示词
- **Hook Testing Matrix** - 系统化钩子 A/B 测试

## Installation

将此技能文件夹复制到你的 Claude Skills 目录：

```bash
# Clone
git clone https://github.com/lindalu125/ugc-deconstructor.git

# Copy to skills directory
cp -r ugc-deconstructor ~/.gemini/antigravity/skills/
```

## License

MIT License

---
name: ugc-deconstructor
description: UGC广告视频解构器 - 系统化分析、拆解UGC广告视频，生成可复用的AI视频提示词、脚本、钩子变体和角色档案。触发条件：(1) 用户提供UGC视频需要分析时 (2) 需要批量生成Sora/AI视频提示词时 (3) 需要创建或管理虚拟角色档案时 (4) 需要生成钩子变体或脚本时 (5) 用户说"解构视频"、"分析广告"、"生成钩子"等关键词时。
---

# UGC Deconstructor Skill

## Purpose
Deconstruct winning UGC videos and generate production-ready Sora 2 prompts with high-fidelity character consistency.

## Core Capabilities
1. Deep video analysis (script, camera, lighting, performance)
2. Sora 2 prompt generation
3. Hook extraction and variation creation
4. Character consistency documentation
5. Asset library organization

---

## Analysis Framework

### When analyzing a UGC video, extract:

**1. SCRIPT TRANSCRIPTION**
- Full verbatim transcript with timestamps
- Tone markers (enthusiastic, conversational, authoritative)
- Pause points and emphasis
- Call-to-action breakdown

**2. VISUAL BREAKDOWN**
- Camera angles (close-up, medium, wide)
- Camera movement (static, handheld, slow push-in)
- Shot composition and framing
- Transitions and cuts

**3. LIGHTING ANALYSIS**
- Light source (natural, ring light, soft box)
- Light direction and quality
- Color temperature
- Shadows and contrast levels

**4. PERFORMANCE DECONSTRUCTION**
- Energy level (1-10 scale)
- Body language and gestures
- Facial expressions and timing
- Authenticity markers

**5. CHARACTER CONSISTENCY PROFILE**
Create detailed character documentation using the 9 pillars:
- Face shape and jawline structure
- Eye shape, color, and spacing
- Nose structure and proportions
- Lip fullness and mouth width
- Skin tone and texture
- Distinctive features (freckles, smile lines, eye shape)
- Hair color, style, and texture
- Approximate age and demographic

See [character-consistency.md](references/character-consistency.md) for complete 9-pillar framework.

---

## Sora 2 Prompt Generation Format

```
[CHARACTER DESCRIPTION] A [age] [ethnicity] [gender] with [face shape] face, [eye description], [nose description], [mouth description], [skin description], and [distinctive features]. [Hair description]. [Overall appearance].

[SETTING] [Detailed environment description with lighting, background, and atmosphere]

[ACTION & PERFORMANCE] [What the character is doing, their energy, gestures, and expressions]

[CAMERA WORK] [Shot type, angle, movement, and framing]

[LIGHTING] [Light source, direction, quality, and mood]

[SCRIPT] "[Full dialogue/monologue]"

[TECHNICAL SPECS]
● Duration: [length]
● Aspect ratio: 9:16 (vertical)
● Style: UGC, authentic, relatable
● Quality: High-fidelity, professional lighting
```

See [prompt-templates.md](references/prompt-templates.md) for complete templates by product type.

---

## Hook Extraction System

### Extract the hook formula:
1. Identify hook type (problem-solution, curiosity gap, social proof, urgency, etc.)
2. Break down the structure
3. Note what makes it work (specificity, emotion, relatability)

### Generate 10 Variations:
- Keep the proven formula
- Change specific details
- Test different angles
- Maintain emotional trigger

See [hook-formulas.md](references/hook-formulas.md) for 8 proven formulas and iteration strategy.

---

## Output Format

Always provide these 4 deliverables:

### 1. ANALYSIS REPORT (saved as .md file)
- All extraction components listed above
- Named: `Analysis-[Product]-[HookType]-[Date].md`

### 2. SORA 2 PROMPT (saved as .txt file)
- Production-ready, copy-paste format
- Named: `Prompt-[Character]-[Setting]-[Type]-[Date].txt`

### 3. HOOK VARIATIONS (saved as .txt file)
- Original hook + 10 variations
- Named: `Hooks-[Product]-[Variation]-[Date].txt`

### 4. CHARACTER PROFILE (saved as .md file)
- Detailed consistency documentation
- Reference image descriptions
- Named: `Character-[Name]-Profile.md`

---

## Workflows

### Workflow 1: Single Video Deconstruction
**Trigger:** "解构这个视频" / "analyze this UGC"

**Process:**
1. Analyze using framework above
2. Generate all 4 deliverables
3. Save to organized folder structure

### Workflow 2: Character Consistency Across Multiple Videos
**Trigger:** "使用 [角色名] 创建提示词"

**Process:**
1. Load character profile: `Character-[Name]-Profile.md`
2. Generate Sora prompts for different settings (bathroom, bedroom, kitchen, car, etc.)
3. Maintain visual consistency across all prompts

### Workflow 3: Competitor Analysis
**Trigger:** "分析竞争对手视频"

**Process:**
1. Upload competitor's top 5 performing videos
2. Deconstruct all and identify common patterns
3. Generate: Common hook formula report, Average video structure, Winning elements synthesis

### Workflow 4: Rapid Campaign Development
**Trigger:** "批量生成 N 个视频提示词"

**Process:**
1. Choose character profiles from library (can be multiple)
2. Choose hook formulas (can be multiple)
3. Cross-combine to generate Sora prompts
4. Output complete batch production list

### Workflow 5: Hook Testing Matrix
**Trigger:** "测试不同钩子"

**Process:**
1. Extract hook from winning video
2. Generate 10 variations across different formulas
3. Create identical videos with only hook changed
4. Track performance by hook formula

---

## Knowledge Base (4 files)

| 文件 | 内容 | 用途 |
|------|------|------|
| [hook-formulas.md](references/hook-formulas.md) | 8 种钩子公式 + 迭代策略 | 生成钩子变体 |
| [character-consistency.md](references/character-consistency.md) | 9 大一致性支柱 + 档案模板 | 创建/验证角色 |
| [production-standards.md](references/production-standards.md) | 制作标准 + 质量检查 | 验证输出质量 |
| [prompt-templates.md](references/prompt-templates.md) | Sora 提示词模板 + 场景库 | 生成提示词 |

---

## Quick Commands

| 任务 | 命令 |
|------|------|
| 解构视频 | "Analyze this UGC video using the deconstructor skill and generate all deliverables." |
| 使用角色 | "Using the Sarah character profile, create 5 Sora prompts for [Product] in different settings." |
| 钩子变体 | "Using hook-formulas.md, create 10 variations of this hook: [paste hook]" |
| 批量处理 | "Deconstruct all 5 uploaded videos and save everything to the ugc-library." |
| 素材库分析 | "Analyze all videos in my library and identify top 3 hook patterns." |
| 新建角色 | "Using character-consistency.md standards, create a new character profile for a [demographic] creator." |
| 更新知识库 | "Add this hook formula to hook-formulas.md: [formula description]" |

---

## Quality Standards

- Prompts must be production-ready (no placeholders)
- Character descriptions must enable 99%+ consistency across 50+ videos
- All analysis must be actionable, not generic
- Hook variations must maintain proven formula

---

## Library Power

After 20 Deconstructions:
- ✅ 20 proven prompt templates
- ✅ 20 production-ready scripts
- ✅ 200+ tested hook variations
- ✅ 20 consistent character profiles
- ✅ Reusable weapon arsenal

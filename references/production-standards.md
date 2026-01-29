# UGC Production Standards

UGC 广告视频的完整制作标准指南。

## 视频质量要求

### 分辨率与格式
| 参数 | 要求 |
|------|------|
| Aspect ratio | 9:16 (vertical, mobile-optimized) |
| Minimum resolution | 1080x1920 |
| Frame rate | 24-30 fps |
| Duration | 15-60 seconds (sweet spot: 30-45 seconds) |

---

## 灯光标准

### Natural Light (自然光)
- Soft, diffused window light 柔和漫射窗光
- Golden hour quality for warm authenticity 金色时刻质量带来温暖真实感
- Avoid harsh shadows 避免生硬阴影
- Face should be evenly lit 面部应均匀照明

### Artificial Light (人工光)
- Ring light: 18" minimum, positioned eye-level 环形灯：最小18"，眼平位置
- Softbox: 24"x24" for professional look 柔光箱：24"x24"专业外观
- 3-point lighting for high-end UGC 三点布光用于高端UGC
- Color temperature: 5000-5600K (daylight balanced) 色温：5000-5600K日光平衡

---

## 镜头工作

### Shot Types (镜头类型)
| 类型 | 描述 | 使用频率 |
|------|------|----------|
| Close-up | Face fills 70% of frame | 高频 |
| Medium close-up | Head and shoulders | 高频 |
| Medium | Waist up | 中频 |
| Wide | Full body | 低频 (rare in UGC) |

### Camera Movement (镜头运动)
| 类型 | 使用比例 | 效果 |
|------|----------|------|
| Static | 60% | 获奖UGC的主流 |
| Subtle handheld | 30% | 增加真实感 |
| Slow push-in | 10% | 建立紧张感 |

**避免:** Fast movements, shaky footage, zooms

### Angles (角度)
| 角度 | 使用比例 | 效果 |
|------|----------|------|
| Eye-level | 70% | 最真实 |
| Slightly above | 20% | 更有魅力 |
| Slightly below | 10% | 权威感 |

**避免:** Extreme angles

---

## 场景标准

### Background Requirements (背景要求)
- Real environments (bedroom, kitchen, living room, car, outdoors) 真实环境
- Avoid: Plain walls, obvious studios 避免：纯色墙、明显影棚
- Depth: Slight blur for focus on subject 景深：轻微模糊突出主体
- Props: Natural, not staged 道具：自然，非摆拍
- Lighting: Consistent with environment 光线：与环境一致

### Popular Settings by Product Type (按产品类型的热门场景)

| 产品类型 | 推荐场景 | 光线 |
|----------|----------|------|
| Beauty/Skincare | Bathroom, bedroom | Natural light |
| Health/Supplements | Kitchen | Morning light |
| Tech/Gadgets | Desk setup, modern interior | Ambient + key light |
| Fashion | Bedroom, closet | Natural light |
| Food/Beverage | Kitchen, dining area | Warm natural light |

---

## 表演标准

### Energy Levels (能量级别 1-10)
| 级别 | 分数 | 适用类型 |
|------|------|----------|
| High Energy | 8-10 | Fitness, beauty, excitement-driven |
| Medium Energy | 5-7 | Problem-solution, testimonials |
| Low Energy | 2-4 | Intimate, vulnerable, serious topics |

### Authenticity Markers (真实性标记)
- Natural speech patterns (um, uh, you know) 自然的语言模式
- Genuine emotional expressions 真实的情感表达
- Casual gestures and movement 随意的手势和动作
- Direct eye contact with camera 直接看向镜头
- Conversational tone (talking to a friend) 对话语气

### What to Avoid (避免)
- Over-scripted delivery 过于照本宣科
- Unnatural enthusiasm 不自然的热情
- Stiff body language 僵硬的肢体语言
- Reading from script 明显在读剧本
- Professional acting quality (paradoxically worse) 专业演技（反而更差）

---

## 脚本标准

### Structure (30-45秒视频结构)

| 时间段 | 内容 | 目的 |
|--------|------|------|
| 0-3秒 | HOOK | Grab attention immediately, promise value |
| 3-10秒 | PROBLEM/RELATE | Identify with pain point, build connection |
| 10-35秒 | SOLUTION/DEMO | Introduce product, show benefits (2-3 max) |
| 35-45秒 | CALL-TO-ACTION | Clear next step, create urgency |

### Script Tone (脚本语气)

**Conversational Words (口语化用词):**
- "You know what?"
- "Here's the thing..."
- "I'm telling you..."
- "Literally"
- "Honestly"
- "So basically"

**Avoid (避免):**
- Corporate jargon 企业术语
- Overly formal language 过于正式的语言
- Marketing speak 营销话术
- Superlatives without proof 没有证据的夸张词

### Script Length (脚本长度)
| 时长 | 字数 |
|------|------|
| 30 seconds | 100-130 words |
| 45 seconds | 150-180 words |
| 60 seconds | 200-230 words |

---

## 文件命名规范

### Prompts 命名
```
Prompt-[Character]-[Setting]-[Type]-[Date].txt
```
示例: `Prompt-Sarah-Kitchen-Testimonial-2025-01-28.txt`

### Analysis 命名
```
Analysis-[Product]-[HookType]-[Date].md
```
示例: `Analysis-SleepAid-ProblemSolution-2025-01-28.md`

### Hooks 命名
```
Hooks-[Product]-[Variation]-[Date].txt
```
示例: `Hooks-SleepAid-V1-2025-01-28.txt`

### Characters 命名
```
Character-[Name]-Profile.md
```
示例: `Character-Sarah-Profile.md`

---

## 输出目录结构

```
ugc-library/
├── prompts/
│   ├── Prompt-Sarah-Kitchen-Testimonial-2025-01-28.txt
│   └── Prompt-Mike-Bedroom-Tutorial-2025-01-28.txt
├── scripts/
│   ├── Script-Sarah-Skincare-2025-01-28.txt
│   └── Script-Mike-Fitness-2025-01-28.txt
├── analysis/
│   ├── Analysis-SleepAid-ProblemSolution-2025-01-28.md
│   ├── Analysis-Skincare-SocialProof-2025-01-28.md
│   └── Analysis-Fitness-Transformation-2025-01-28.md
├── hooks/
│   ├── Hooks-SleepAid-V1-2025-01-28.txt
│   ├── Hooks-Skincare-V1-2025-01-28.txt
│   └── Hooks-Fitness-V1-2025-01-28.txt
└── characters/
    ├── Character-Sarah-Profile.md
    ├── Character-Mike-Profile.md
    └── Character-Emma-Profile.md
```

---

## 质量检查清单

### 视频质量
- [ ] 9:16 竖屏格式
- [ ] 1080x1920 或更高分辨率
- [ ] 24-30 fps
- [ ] 15-60 秒时长

### 灯光
- [ ] 面部均匀照明
- [ ] 无生硬阴影
- [ ] 色温一致

### 表演
- [ ] 能量级别与内容匹配
- [ ] 眼神直视镜头
- [ ] 自然的语言模式
- [ ] 真实的情感表达

### 脚本
- [ ] Hook 在前 3 秒
- [ ] 口语化语气
- [ ] CTA 清晰
- [ ] 长度符合时长

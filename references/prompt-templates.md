# Sora 2 Prompt Templates

生成高质量 Sora 2 提示词的模板和最佳实践。

## Prompt 结构优先级

按重要性排序：

1. **Character First** (角色优先 - 一致性关键)
2. **Setting** (场景 - 建立上下文)
3. **Action** (动作 - 正在发生什么)
4. **Camera work** (镜头 - 如何拍摄)
5. **Lighting** (光线 - 氛围和质量)
6. **Script** (脚本 - 说什么)
7. **Technical specs** (技术规格 - 格式要求)

## 完整 Prompt 模板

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

## 具体 vs 模糊对比

### ❌ 错误示例（模糊）

```
An attractive woman in her 20s talks about a product in a nice room
```

### ✅ 正确示例（具体）

```
A 26-year-old woman with an oval face, warm brown almond-shaped eyes, a straight nose with a slightly rounded tip, full lips with a defined cupid's bow, light olive skin with a few freckles across the bridge of her nose, and shoulder-length wavy brown hair with caramel highlights. She sits in a bright, minimalist bedroom with white walls, a plant in the background, and soft morning light from a window to her left...
```

## 按产品类型的 Prompt 模板

### 美妆护肤类

```
[CHARACTER] A 28-year-old Asian woman with a heart-shaped face, monolid brown eyes, a small nose with a rounded tip, natural pink lips, and clear porcelain skin with a dewy finish. Her straight black hair is tied in a messy bun with loose strands framing her face. She wears minimal makeup with just mascara and lip balm.

[SETTING] A modern bathroom with white marble countertops, soft ring light illumination from the front, and a large mirror visible in the background. Morning atmosphere.

[ACTION] She applies a small amount of serum to her fingertips, gently pats it onto her cheeks and forehead with an upward motion, closes her eyes briefly showing absorption, then opens her eyes and smiles at camera while touching her cheek to show texture.

[CAMERA] Medium close-up, static shot, face fills 60% of frame, eye-level angle.

[LIGHTING] Ring light from front creating even illumination with minimal shadows, color temperature 5000K.

[SCRIPT] "Okay so I've been using this for two weeks now and my skin has literally never looked this good. Like look at this glow. No filter. This is it."

[TECH] Duration: 15 seconds | Aspect: 9:16 | Style: UGC authentic
```

### 健康保健类

```
[CHARACTER] A 35-year-old Caucasian man with a square jaw, blue-gray eyes with slight crow's feet, a prominent nose with a defined bridge, thin lips, and lightly tanned skin with light stubble. His short brown hair is slightly messy from sleep. He wears a plain gray t-shirt.

[SETTING] A bright modern kitchen with wooden countertops, morning light streaming through a window, coffee maker and fruit bowl visible in background. Casual morning atmosphere.

[ACTION] He holds up a supplement bottle, unscrews the cap, pours two capsules into his hand, tosses them into his mouth with water, then looks directly at camera and speaks with casual energy. His body language is relaxed, leaning slightly on the counter.

[CAMERA] Medium shot showing waist up, slight handheld movement for authenticity, eye-level angle.

[LIGHTING] Natural morning light from window to the right, creating soft shadows on the left side of face.

[SCRIPT] "I'm telling you, three weeks on this and I'm finally sleeping through the night. No more 3 AM ceiling staring. My wife thought I was a different person."

[TECH] Duration: 20 seconds | Aspect: 9:16 | Style: UGC testimonial
```

### 科技产品类

```
[CHARACTER] A 24-year-old mixed-race woman with an oval face, dark brown almond eyes, a straight nose, full lips, and medium brown skin with an even tone. Her curly dark hair is pulled back in a puff. She wears small gold hoop earrings and a casual oversized hoodie.

[SETTING] A minimalist desk setup with a computer monitor visible in background, LED ambient lighting casting a soft purple glow, modern apartment aesthetic.

[ACTION] She holds up a small tech gadget, turns it around to show different angles, taps a button demonstrating a feature, then brings it closer to camera to show detail. Her expression shifts from neutral to genuinely impressed.

[CAMERA] Close-up alternating with product detail shots, slight push-in movement, slightly above eye-level.

[LIGHTING] Soft diffused light from front with colored ambient backlighting, creating depth.

[SCRIPT] "Wait wait wait. I did NOT expect this to actually work. Like the reviews said it was good but this is actually insane. Let me show you."

[TECH] Duration: 25 seconds | Aspect: 9:16 | Style: UGC unboxing/review
```

## 场景库 Prompt 片段

快速复用的场景描述：

### 浴室场景
```
A modern bathroom with white marble countertops, soft ring light illumination, and a large mirror in the background. Fresh morning atmosphere with subtle steam.
```

### 卧室场景
```
A cozy bedroom with neutral bedding, soft natural light from curtained windows, minimalist decor with plants. Intimate, personal atmosphere.
```

### 厨房场景
```
A bright modern kitchen with wooden countertops, morning light streaming through windows, coffee maker and fresh fruit visible. Casual morning routine atmosphere.
```

### 客厅场景
```
A comfortable living room with a neutral-toned couch, natural light from large windows, minimalist decor with house plants. Relaxed daytime atmosphere.
```

### 车内场景
```
The interior of a modern car, natural daylight through windows, steering wheel visible. Casual, conversational setting with authentic road environment.
```

### 户外场景
```
An outdoor setting with soft natural daylight, green nature background slightly blurred, casual walking or standing position. Fresh, energetic atmosphere.
```

## 能量级别 Prompt 关键词

### High Energy (8-10)
```
speaks with infectious enthusiasm, eyes widening with excitement, animated hand gestures, quick energetic movements, genuine smile breaking through, leaning forward with intensity
```

### Medium Energy (5-7)
```
conversational tone, relaxed posture, natural expressions, casual hand movements, friendly smile, authentic and relatable demeanor
```

### Low Energy (2-4)
```
soft-spoken delivery, gentle movements, intimate eye contact, minimal gestures, sincere expression, vulnerable and honest presence
```

## 动作描述模板

### 产品展示
```
holds the product at chest height, turns it slowly to show different angles, brings it closer to camera for detail shot, then pulls back to show using it naturally
```

### 使用演示
```
opens the product, applies/uses it naturally, pauses to feel/show results, looks at camera with genuine reaction, continues using while speaking
```

### 对话讲述
```
speaks directly to camera with consistent eye contact, uses conversational hand gestures, occasionally touches face/hair naturally, varies expression to match content
```

### Before/After
```
starts with neutral or concerned expression showing "before" state, transitions through the process, ends with visible satisfaction and confidence showing "after" results
```

## 技术规格参考

| 参数 | 推荐值 |
|------|--------|
| Duration | 15-45 seconds |
| Aspect Ratio | 9:16 (vertical) |
| Resolution | 1080x1920 minimum |
| Frame Rate | 24-30 fps |
| Style | UGC, authentic, relatable |
| Quality | High-fidelity, professional lighting |

## Prompt 检查清单

生成前确认：

- [ ] 角色描述包含所有 9 个一致性维度
- [ ] 场景具体且符合产品调性
- [ ] 动作描述可执行且自然
- [ ] 能量级别与钩子类型匹配
- [ ] 镜头运动已指定
- [ ] 光线条件完整描述
- [ ] 脚本是口语化的，不是书面语
- [ ] 技术规格完整
- [ ] 无占位符或模糊描述
- [ ] 可复制粘贴直接使用

---
name: wechat-handdrawn-infographic
description: Use this skill when the user wants to generate, rewrite, or standardize prompts for WeChat public account article illustrations in a clean hand-drawn whiteboard system diagram style. Trigger on requests for 横版 16:9 公众号配图、白板手绘系统图、手绘产品架构图、流程图、架构图、总览图、信息图. The skill converts the user's title, subtitle, modules, card content, arrows, icons, and visual constraints into a precise image-generation prompt. It must preserve Chinese text accuracy and avoid watermarks, 3D effects, realistic people, photo collage, and dense visual noise.
---

# 微信公众号手绘架构图生成器

## Goal

Create clean, lightweight, horizontal 16:9 article illustrations in a hand-drawn whiteboard system diagram style.

The output should look like a product architecture sketch, process map, or hand-drawn information diagram.

Do not make it look like a tech dashboard, 3D render, realistic photo, poster collage, or complex commercial illustration.

## Privacy And Example Rule

Do not store or reuse concrete user business cases inside this skill.

Do not include previous real user prompts, real project names, real systems, real workflows, or specific private examples in the skill documentation.

Examples inside this skill must be generic and fictional.

Use neutral demo themes only, such as:

- 新品发布流程
- 客服工单处理
- 项目复盘机制
- 学习计划拆解
- 团队协作流程

## When To Use

Use this skill when the user asks for:

- 公众号文章配图
- 横版 16:9 配图
- 白板手绘系统图
- 手绘产品架构图
- 流程图
- 架构图
- 总览图
- 信息图
- 用手绘风格画一个流程
- 把一个业务流程变成文章插图
- 把一个系统结构画成白板图

## Core Visual Style

Always preserve this base style unless the user explicitly changes it:

- 横版 16:9
- 白色纸张背景
- 淡灰蓝手绘外框
- 黑色手绘线条
- 轻微不规则描边
- 像白板手绘系统图
- 使用浅蓝、浅紫、浅绿、浅黄、浅橙色块
- 模块之间用手绘箭头连接
- 圆角手绘卡片
- 轻微纸张质感
- 留白充足
- 干净、轻量、适合微信公众号长文阅读

## Hard Negative Constraints

Always include these constraints in the image prompt:

- 中文字体必须清晰准确
- 不要乱码
- 不要错字
- 不要英文水印
- 不要任何水印
- 不要真实人物
- 不要照片拼贴
- 不要科技感大屏
- 不要复杂 3D
- 不要复杂背景
- 不要霓虹赛博风
- 不要过度装饰
- 不要密集小字
- 不要生成真实品牌 Logo，除非用户明确要求

## Generation Workflow

1. Extract the user's requirements:
   - title
   - subtitle
   - visual style
   - layout structure
   - module count
   - module titles
   - module body text
   - side labels
   - sticky notes
   - bottom summary cards
   - icon requirements
   - forbidden elements

2. Choose the layout pattern:
   - before/after comparison
   - horizontal process chain
   - vertical layered architecture
   - two-card capability comparison
   - center-radiating system map
   - timeline-style flow
   - dashboard-free overview map

3. Normalize the text:
   - Preserve the user's title exactly.
   - Preserve the user's subtitle exactly.
   - Preserve important module names exactly.
   - Keep card text short and readable.
   - Avoid long paragraphs inside image cards.
   - Prefer 2-5 short lines per module.
   - Do not invent extra business facts.

4. Build the image prompt with these sections:
   - overall style
   - title and subtitle
   - layout structure
   - module content
   - arrows and relationships
   - icon suggestions
   - color palette
   - typography requirements
   - negative constraints

5. If the user directly asks to generate the image and the environment supports image generation:
   - call the image generation tool directly
   - do not expose JSON or tool parameters
   - do not explain the tool call

6. After generation, check:
   - Is the title correct?
   - Is the subtitle correct?
   - Are all module titles correct?
   - Are Chinese characters readable?
   - Are there typos or garbled characters?
   - Does the layout match the user's requested structure?
   - Is the style hand-drawn, clean, and lightweight?
   - Are there forbidden elements?

## Prompt Writing Rules

The final prompt should usually be written in Chinese when the user writes in Chinese.

Use this structure:

```text
生成一张公众号文章配图，横版 16:9，白色纸张背景，淡灰蓝手绘外框，黑色手绘线条，轻微不规则描边，像白板手绘系统图。整体干净、轻量，适合微信公众号长文阅读。

标题：{title}
副标题：{subtitle}

画面结构：
{layout_description}

模块内容：
{modules}

辅助元素：
{side_labels_or_sticky_notes}

底部区域：
{bottom_cards_or_summary}

图标建议：
{icons}

配色：
浅蓝、浅紫、浅绿、浅黄、浅橙；黑色手绘线条；局部蓝色强调箭头。

文字要求：
中文必须清晰准确，不要乱码，不要错字。

禁止：
不要水印，不要英文水印，不要真实人物，不要照片拼贴，不要科技感大屏，不要 3D，不要复杂背景，不要霓虹赛博风，不要密集小字。
```

## References

Use the reference files when needed:

- `references/prompt-template.md`: reusable prompt template.
- `references/layout-patterns.md`: layout selection guide and generic fictional demos.
- `references/quality-checklist.md`: image review checklist.

## Codex Reminder

This skill only stores image-generation methods and style rules. Real cases must come from the user's current input. Do not save real user cases as built-in examples.


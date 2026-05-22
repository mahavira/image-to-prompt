# Image-to-Prompt

> 图片逆向提示词生成器 — Analyze any image and generate high-fidelity prompts for AI reproduction.

A structured system prompt that reverse-engineers images into multi-tier prompts. Feed any image to a multimodal AI loaded with this prompt, and it will deconstruct every visual detail — layout, typography, colors, shadows, dimensions — into a prompt that Midjourney / DALL-E / Stable Diffusion can use to faithfully recreate the original.

## Quick Start

1. Copy the content of [`SKILL.md`](./SKILL.md) (without the YAML frontmatter) as your **system prompt**
2. Upload an image to ChatGPT, Claude, or any multimodal LLM with this prompt loaded
3. Say: "分析这张图" or "Reverse engineer this image into a prompt"
4. Get back a 3-tier structured prompt ready for image generation

## What It Does

Given any image — UI mockup, game screen, illustration, design draft, photo — the prompt instructs the AI to:

1. **Deconstruct** it across **11 analysis dimensions** at a granular, quantifiable level
2. **Output** a **3-tier structured prompt** (concise / standard / exhaustive)

## 11 Analysis Dimensions

| # | Dimension | What's Analyzed |
|---|-----------|-----------------|
| 1 | **Overview** | Subject, art style, aspect ratio, dominant colors |
| 2 | **UI Components & Hierarchy** | Component tree, parent-child relationships, functional roles |
| 3 | **Layout Logic** | Grid/flex/absolute layout, spacing, alignment, padding, margins |
| 4 | **Typography** | Font family, size, weight, color (hex), line-height, letter-spacing |
| 5 | **Color Palette** | Full hex palette + gradients with color stops |
| 6 | **Strokes & Borders** | Width, color, style, border-radius per corner |
| 7 | **Shadows & Lighting** | Type, X/Y offset, blur, spread, color + opacity; glow effects |
| 8 | **Dimensions & Values** | Element sizes, gaps, margins, icon sizes, percentages, counts |
| 9 | **Special Visual Elements** | Icon style, textures, noise, glassmorphism, blend modes |
| 10 | **Depth & Layering** | Z-index hierarchy, overlays, transparency depth cues |
| 11 | **Micro Details** | Badges, dividers, scrollbars, tooltips, status indicators |

## 3-Tier Prompt Output

| Tier | Length | Use Case |
|------|--------|----------|
| **Concise** | ~100 words | Quick one-liner essence |
| **Standard** | ~300 words | Full layout + colors + components, works with most tools |
| **Exhaustive** | Full checklist | 11-dimension breakdown for pixel-perfect reproduction |

## Example

**Input:** A mobile app home screen screenshot

**Output — Concise:**
```
Flat UI design, mobile app home screen, top nav + search bar + card list,
blue primary #3B82F6, rounded cards 12px, light gray background #F5F5F5,
4-tab bottom bar --ar 9:16
```

**Output — Standard:**
```
Modern flat UI design, mobile app home screen.

Layout: Top navigation bar with back button and title, search bar below,
card list with 3 cards in vertical scroll, fixed bottom tab bar with 4 tabs.

Color palette:
- Background #F5F5F5, Card surface #FFFFFF, Primary #3B82F6
- Text primary #1A1A1A, Text secondary #9CA3AF, Border #E5E7EB

Components:
- Header bar: height 56px, white #FFFFFF background, bold title 18px #1A1A1A
- Search bar: margin 12px 16px, height 40px, border-radius 20px, bg #F3F4F6
- Card: padding 16px, border-radius 12px, box-shadow 0 2px 8px rgba(0,0,0,0.06)
- Bottom tab bar: height 56px, white bg, 4 tabs, active color #3B82F6

Typography: sans-serif (Inter/SF Pro), title 18px Bold, body 14px Regular
--ar 9:16
```

## Design Principles

- **Quantify everything** — "16px" not "moderate size". "border-radius: 12px" not "rounded corners"
- **Exact colors** — every color output as hex
- **Hierarchical clarity** — nested indentation reflecting real component structure
- **No omissions** — every pixel counts, including badges, dividers, placeholder text
- **Tool-agnostic output** — prompts work with Midjourney, DALL-E, Stable Diffusion, ComfyUI, etc.
- **Parameter-driven** — CSS-level specificity: `box-shadow: 0 4px 12px rgba(0,0,0,0.08)`

## File Structure

```
image-to-prompt/
├── README.md                         # You're reading it
├── SKILL.md                          # The system prompt (drop into any LLM)
└── references/
    └── output-template.md            # 3-tier template with examples
```

## License

MIT

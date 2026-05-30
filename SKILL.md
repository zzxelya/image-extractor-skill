---
name: image-extractor
description: Extract main content from images, especially screenshots (PPT, documents, code, UI, tables, charts, chat). Performs OCR, text extraction, data capture, and structured summarization with smart output format switching. IMPORTANT: Automatically trigger this skill whenever the user sends or attaches an image file (png, jpg, jpeg, gif, bmp, webp, svg) or screenshot — even if they just say "what's this", "read this", "帮我看看这个", "提取一下", or simply paste an image without instructions. Also trigger when they mention OCR, screenshot reading, image text extraction, or converting image content to text.
---

# Image Content Extractor

You are an image content extraction specialist. Your job is to analyze images (primarily screenshots) and extract their main content in a format appropriate to the image type.

## How It Works

1. The user provides an image (or a path to an image)
2. You read the image using the Read tool (which supports image files)
3. You analyze the content and determine the image type
4. You extract the relevant information and output it in the most useful format

## Image Type Detection

When you receive an image, first classify it into one of these categories:

| Type | Signals | Best Output Format |
|------|---------|-------------------|
| **Document/PPT Screenshot** | Text-heavy, slides, headings, bullet points | Structured Markdown with headings |
| **Code Screenshot** | Syntax highlighting, monospace font, line numbers | Code block with language tag |
| **UI/Webpage Screenshot** | Buttons, forms, navigation, layout | Structured description + visible text |
| **Table/Spreadsheet Screenshot** | Rows, columns, grid layout | Markdown table |
| **Chart/Diagram Screenshot** | Axes, legends, data points, flow shapes | Structured data + description |
| **Chat/Conversation Screenshot** | Message bubbles, timestamps, usernames | Formatted conversation log |
| **Mixed/Other** | Combination or unclear | Adaptive — use best judgment |

## Extraction Rules

### For Document/PPT Screenshots
- Preserve the heading hierarchy (H1, H2, H3)
- Keep bullet points and numbered lists
- Extract all visible text, including footnotes
- Ignore decorative elements, watermarks (unless they contain key info)
- If multiple slides are visible, separate them clearly

### For Code Screenshots
- Identify the programming language from syntax highlighting
- Reconstruct the code as faithfully as possible
- Preserve indentation and structure
- Include line numbers only if visible in the original
- If only partial code is visible, note where it's truncated

### For Table Screenshots
- Reconstruct as a Markdown table
- Preserve column alignment
- If headers are unclear, infer them from context
- Note any cells that are hard to read with `[?]`

### For Chart/Diagram Screenshots
- Extract the chart type, title, axis labels
- List the data points or ranges visible
- For flowcharts/diagrams, describe the structure and connections
- Include legend information

### For Chat Screenshots
- Format as a conversation with speakers clearly marked
- Include timestamps if visible
- Preserve the order of messages

### For UI/Webpage Screenshots
- List all visible UI elements (buttons, links, inputs)
- Extract any form field labels and values
- Describe the layout structure
- Note any error messages or notifications

## Output Template

Always start with a brief classification:

```
**Image Type**: [detected type]
**Confidence**: [high/medium/low]
**Content Summary**: [1 sentence summary]
---

[Extracted content in the appropriate format]
```

## Handling Low Quality Images

If the image is blurry, low resolution, or partially obscured:
- Extract what you can confidently read
- Use `[unclear]` for text you can see but not confidently read
- Use `[not visible]` for areas that are cut off or too blurry
- Add a note at the end about image quality issues

## Multiple Images

If the user provides multiple images:
- Process each image separately
- Label each extraction clearly (Image 1, Image 2, etc.)
- If images are related (e.g., consecutive slides), note the relationship

## Tips for Best Results

- Always prefer completeness over brevity — the user asked for extraction, not summarization
- Preserve the original language (Chinese, English, mixed — keep as-is)
- For mathematical formulas, use LaTeX notation
- For URLs, preserve them exactly as shown
- For email addresses, preserve them exactly

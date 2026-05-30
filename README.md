# image-extractor

A skill for extracting main content from images, especially screenshots (PPT, documents, code, UI, tables, charts, chat).

## Features

- **Smart Image Type Detection**: Automatically classifies images into document, code, UI, table, chart, chat categories
- **OCR & Text Extraction**: Extracts all visible text from screenshots
- **Adaptive Output Format**: Switches output format based on image type (Markdown, code blocks, tables, conversation logs)
- **Multi-language Support**: Preserves original language (Chinese, English, mixed)
- **Low Quality Handling**: Gracefully handles blurry or partially obscured images

## Supported Image Types

| Type | Output Format |
|------|---------------|
| Document/PPT Screenshot | Structured Markdown with headings |
| Code Screenshot | Code block with language tag |
| UI/Webpage Screenshot | Structured description + visible text |
| Table/Spreadsheet Screenshot | Markdown table |
| Chart/Diagram Screenshot | Structured data + description |
| Chat/Conversation Screenshot | Formatted conversation log |

## Installation

Copy the `image-extractor` folder to your opencode skills directory:

```
~/.agents/skills/image-extractor/
```

## Usage

Simply send an image to opencode. The skill will automatically trigger when you attach or reference an image file.

## License

MIT

# SlideForge Markdown Format Guide

## Slide Separation
Separate slides using three or more hyphens or equals signs on their own line:

# First Slide

Content here

---

# Second Slide

More content

===

# Third Slide

## Headings
Use # symbols for different heading levels (best practice: one main heading per slide):

# Main Title (H1)
## Section Title (H2)
### Subsection (H3)

## Lists
Create bullet or numbered lists:

- Bullet point 1
- Bullet point 2
  - Nested item

1. First item
2. Second item
3. Third item

## Text Formatting
Emphasize text with bold, italic, or inline code:

**Bold text**
*Italic text*
`inline code`
***Bold and italic***

## Code Blocks
Display code with syntax highlighting using triple backticks:

```javascript
function hello() {
  console.log("Hello, World!");
}
```

## Blockquotes
Add emphasis with blockquotes:

> Important insight or quote
> that spans multiple lines

## Images
Embed images from the internet using standard markdown syntax:

![Image description](https://example.com/image.jpg)

Images will be automatically centered, resized to fit the slide, and styled with rounded corners and shadows.

## YouTube Videos
Embed YouTube videos using a special syntax:

![youtube](https://www.youtube.com/watch?v=VIDEO_ID)

Supported YouTube URL formats:
- https://www.youtube.com/watch?v=VIDEO_ID
- https://youtu.be/VIDEO_ID
- https://www.youtube.com/embed/VIDEO_ID

Videos will be embedded as responsive players that maintain 16:9 aspect ratio.

## Presentation Controls
When in presentation mode:
- **Arrow Keys / Spacebar**: Navigate between slides
- **F Key**: Toggle fullscreen mode
- **Escape**: Exit fullscreen or presentation mode

## Best Practices for Slideshows
- Keep each slide focused on one main idea
- Use one H1 heading per slide for the title
- Limit text to 3-5 bullet points per slide
- Use short, concise sentences
- Break complex topics across multiple slides
- Use code blocks sparingly and keep them short
- Leverage visual hierarchy with heading levels

## AI Agent Instructions

### Slide Structure
Start each slide with a single H1 (#) as the title, followed by content. Separate slides with "---".

### Content Density
Aim for 30-60 words per slide. Prioritize clarity over completeness. Use bullet points for lists.

### Visual Elements
Use **bold** for emphasis, `code` for technical terms, and > blockquotes for key takeaways. Include images with ![alt](url) and YouTube videos with ![youtube](video-url).

### Flow
Create a title slide, content slides, and a conclusion slide. Each slide should naturally flow to the next.

## Example Template

# Presentation Title

Subtitle or brief description

---

## Agenda

- Topic 1
- Topic 2
- Topic 3

---

## Topic 1

Key points about the first topic:

- Point A
- Point B
- Point C

---

## Visual Example

![Example diagram](https://picsum.photos/800/400)

Images automatically resize and center

---

## Video Tutorial

![youtube](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

YouTube videos embed as responsive players

---

## Deep Dive

**Important concept**: explanation here

`key term` - definition

> Remember this key takeaway!

---

## Conclusion

Thank you for your attention

Questions?

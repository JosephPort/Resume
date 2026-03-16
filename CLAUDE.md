# CLAUDE.md — AI Assistant Guide for JosephPort/Resume

## Repository Overview

This is a **Markdown-based resume** for Joseph Porter. It contains two source files:

| File | Purpose |
|------|---------|
| `resume.md` | Resume content in Markdown with YAML frontmatter |
| `resume.css` | CSS styling for the rendered resume preview |

The resume is designed to be rendered by a **vue-smart-pages**-compatible resume builder (e.g., [RxResume](https://rxresu.me/) or similar tools that use `#vue-smart-pages-preview` as the root container selector).

---

## File Structure

```
Resume/
├── resume.md       # Resume content (edit this to update resume)
├── resume.css      # Styling (edit this to change appearance)
└── CLAUDE.md       # This file
```

---

## resume.md — Format & Conventions

### YAML Frontmatter

The file begins with a YAML block between `---` delimiters that defines metadata:

```yaml
---
name: Joseph Porter
header:
  - text: <span class="iconify" data-icon="tabler:phone"></span> (+1) 706-505-6851
  - text: <span class="iconify" data-icon="tabler:mail"></span> email@example.com
    link: mailto:email@example.com
  - text: <span class="iconify" data-icon="tabler:brand-github"></span> GitHubUsername
    link: https://github.com/GitHubUsername
---
```

- `name`: Renders as the `<h1>` heading at the top of the resume.
- `header`: A list of contact/link items displayed in a centered row, separated by `|`.
  - `text`: The display text (supports inline HTML for icons via [Iconify](https://iconify.design/)).
  - `link` (optional): Makes the item a hyperlink.

### Markdown Body Sections

Sections use `##` headings. Standard sections in this resume:

- **Education** — Institution, degree, dates, GPA/honors using definition list (`~`) syntax.
- **Skills** — Grouped by category (Languages, Frameworks, Tools, Databases).
- **Projects** — Project name with tech stack, followed by bullet points describing contributions.

### Definition List Syntax

The `~` character is used to create two-column definition lists (left-aligned label, right-aligned value):

```markdown
**Institution Name**
  ~ **City, State**

Degree Name
  ~ Start Year - End Year
```

This renders as a flex row with the left and right items filling equal space.

### Project Entry Format

```markdown
**Project Name** | Technology1, Technology2, ...

- Bullet point describing contribution or impact
- Another bullet point
```

---

## resume.css — Styling Conventions

All styles are scoped under `#vue-smart-pages-preview` to avoid conflicts with the host application.

Key style rules:
- **Typography**: Justified text with auto-hyphenation; `h2` sections have a bottom border.
- **Layout**: Definition lists (`dl`) use `display: flex` for the two-column effect.
- **Icons**: Iconify SVGs are nudged down slightly (`vertical-align: -0.2em`).
- **Dark mode**: Handled via `.dark #vue-smart-pages-preview` selector (dark slate background, light text).
- **Print**: Forces white background and black text regardless of theme.

Do not remove the `#vue-smart-pages-preview` scope prefix — it is required for the rendering environment.

---

## Development Workflow

### Making Content Changes

1. Edit `resume.md` directly — no build step is required.
2. Preview using a Markdown renderer that supports the vue-smart-pages format, or paste into the target resume builder tool.
3. Commit and push changes.

### Making Style Changes

1. Edit `resume.css`.
2. Keep all selectors scoped under `#vue-smart-pages-preview`.
3. Test in both light and dark mode, and print preview.

### Git Workflow

```bash
git checkout -b feature/your-change
# make changes
git add resume.md resume.css
git commit -m "Brief description of change"
git push -u origin feature/your-change
```

There are no build tools, package managers, linters, or test suites — this is a plain Markdown + CSS project.

---

## Key Conventions for AI Assistants

1. **Do not add new sections** unless explicitly requested. The resume structure is intentional.
2. **Preserve the YAML frontmatter format** — the renderer depends on it. Do not convert it to plain Markdown.
3. **Maintain the definition list (`~`) syntax** for date/location pairs — this is not standard Markdown; it is a custom extension used by the renderer.
4. **Keep icon HTML inline** in the frontmatter header items — these are `<span class="iconify">` elements, not Markdown links.
5. **Do not add a build system or package.json** — this is intentionally a zero-dependency project.
6. **CSS scope must be preserved** — all selectors must remain under `#vue-smart-pages-preview`.
7. **Contact information is real PII** — do not log, echo, or expose it unnecessarily in tool outputs or commit messages.
8. **Bullet points should be achievement-oriented** — use action verbs and quantify impact where possible. Follow existing tone and style.

---

## Contact / Owner

- **Name**: Joseph Porter
- **GitHub**: [JosephPort](https://github.com/JosephPort)
- **LinkedIn**: [joseph-porter-87b6742b9](https://www.linkedin.com/in/joseph-porter-87b6742b9/)

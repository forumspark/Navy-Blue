# Navy Blue Theme for ForumSpark

A refined navy blue theme with full light & dark mode support for ForumSpark forums.

## Features

- **Navy blue colour palette** — A cohesive navy-based design for both light and dark modes
- **Dark mode with toggle** — Built-in Alpine.js dark mode toggle injected into the user menu bar
- **Full component coverage** — Every ForumSpark component is styled, including forums, topics, posts, profiles, conversations, moderation panels, and more
- **Guest layout** — Dedicated dark-mode-aware layout for login/register pages

## Installation

1. Create a new theme in your admin area
2. Untoggle the option to inherit from the default theme
3. Edit the stylesheet and copy `build/theme.css` over — Admin CP / Themes / Edit Stylesheet
4. Copy `build/guest.html` into the Guest Layout section — Admin CP / Themes / Edit Layout
5. Copy `build/layout.html` into the Layout section — Admin CP / Themes / Edit Layout

## Theme Images

Theme images can be uploaded via **Admin CP / Themes / Edit Images**. Place your custom images in the `assets/` directory for reference.

To change the header logo, edit the theme layout and replace the logo area in the `<!-- HEADER -->` section with your own image tags:

```html
<img src="LIGHT_LOGO_URL" class="h-8 block dark:hidden" />
<img src="DARK_LOGO_URL" class="h-8 dark:block hidden" />
```

## Colour Palette

### Light Mode

| Token     | Hex       | Usage                    |
|-----------|-----------|--------------------------|
| Navy 950  | `#0d1b2a` | Deepest navy             |
| Navy 900  | `#1b2838` | Dark navy                |
| Navy 800  | `#1f3044` | User menu bar            |
| Navy 700  | `#274060` | Panel title gradients    |
| Navy 600  | `#2f5078` | Navigation, headers      |
| Navy 500  | `#3b6491` | Primary brand            |
| Body BG   | `#eef2f7` | Page background          |
| Panel BG  | `#f1f5fb` | Panel backgrounds        |
| Border    | `#d4e3f2` | Borders & dividers       |
| Accent    | `#3b82f6` | Links, focus states      |
| Gold      | `#f59e0b` | CTA buttons              |

### Dark Mode

| Token     | Hex       | Usage                    |
|-----------|-----------|--------------------------|
| Navy 950  | `#0a1628` | Body background          |
| Navy 900  | `#0f1d32` | Panel backgrounds        |
| Navy 800  | `#152238` | Card/section backgrounds |
| Navy 700  | `#1b2d4a` | Borders & dividers       |
| Navy 600  | `#243b5e` | Hover states             |
| Accent    | `#60a5fa` | Links, focus states      |
| Gold      | `#fbbf24` | CTA buttons              |
| Text      | `#cbd5e1` | Body text                |
| Text Muted| `#7a8ba3` | Secondary text           |

## File Structure

```
build/
  theme.css         — Complete theme stylesheet (light + dark)
  layout.html       — Main layout with dark mode toggle
  guest.html        — Guest/auth layout with dark mode support
assets/             — Theme images (upload manually)
```

## License

MIT

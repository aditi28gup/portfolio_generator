# portfolio_generator

A zero-build, browser-based **Portfolio Generator** that lets you design, customize, preview, and export a standalone developer portfolio in minutes — built with pure HTML, CSS, and JavaScript.

## Features

- **Real-Time Split-Screen Editor** — Instant live preview as you type across every section.
- **Pre-loaded Demo Profile** — Launches with sample identity, skills, projects, and work experience so you can explore immediately.
- **4 Built-in Themes**
  - **Dark** — Sleek dark purple default palette
  - **Light** — Clean, high-contrast light mode
  - **Gradient** — Vibrant neon violet & magenta accents
  - **Dev** — GitHub-inspired terminal palette with green & blue highlights
- **3 Layout Modes**
  - **Card** — Skill pills, 2-column project card grid, and experience cards
  - **Timeline** — Skill pills with a vertical timeline for both projects and experience
  - **Skill Bars** — Animated proficiency progress bars (`Expert` 95%, `Advanced` 80%, `Intermediate` 60%, `Beginner` 35%), project cards, and experience timeline
- **Custom Color Palette** — Interactive color pickers for Primary, Accent, Background, and Text with a one-click reset button.
- **Avatar Upload** — Upload a profile photo (`JPG`, `PNG`, or `WebP`) converted client-side to a Base64 data URL (falls back to your name's initial).
- **Rich Content Sections**
  - **Identity** — Full name, role/title, email, bio, and location
  - **Skills** — Add/remove skills with proficiency badges (`Expert`, `Advanced`, `Intermediate`, `Beginner`) — supports pressing `Enter` to add
  - **Projects** — Dynamic cards with emoji/icon, **Markdown-formatted descriptions** (powered by Marked.js), comma-separated tech stack tags, Live URL, and GitHub URL
  - **Experience** — Dynamic career entries with job title, company, duration, and description
  - **Social & Contact Links** — GitHub, LinkedIn, Twitter, and personal website links
- **Export Options**
  - **Download HTML** (`<name>-portfolio.html`) — Single self-contained, responsive HTML file with embedded CSS ready for GitHub Pages, Netlify, or Vercel
  - **Export JSON** (`<name>-data.json`) — Full portfolio state exported as formatted JSON
  - **Copy Data Link** — Encodes the current portfolio state into a Base64 `#data=` URL copied to your clipboard
- **Polish & Feedback** — Smooth CSS animations, custom scrollbars, toast notifications, and click-outside dropdown handling.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 (Custom Properties, Grid, Flexbox, Keyframe Animations) |
| Logic | Vanilla JavaScript (ES6+, `FileReader`, `Blob`, Clipboard API) |
| Markdown | [Marked.js 9.1.6](https://marked.js.org/) (CDN) |
| Icons | [Font Awesome 6.5.0](https://fontawesome.com/) (CDN) |
| Fonts | Google Fonts — `Syne`, `DM Sans`, `JetBrains Mono` |

No build tools, package managers, or backend servers required.

---

## Getting Started

### Option 1: Open Directly
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Open `index.html` in any modern web browser.

### Option 2: Run with a Local Server (Recommended for Clipboard API)
Some browsers restrict `navigator.clipboard` on `file://` URLs. Serving locally ensures **Copy Data Link** works smoothly:

```bash
# Using Python 3
python3 -m http.server 8080

# Or using Node.js
npx serve .
```

Then visit `http://localhost:8080`.

---

## Usage

1. **Choose a Theme & Layout** — Use the top toolbar pills to switch between `Dark`, `Light`, `Gradient`, and `Dev` themes, and between `Card`, `Timeline`, and `Skill Bars` layouts.
2. **Fill Out Your Profile** — Update your Identity, upload an optional photo, and tweak your Color Palette.
3. **Add Skills, Projects & Experience** — Type a skill and press `Enter` (or click **Add Skill**), and use **Add Project** / **Add Experience** to build out your entries. Project descriptions support Markdown (e.g., `**bold**`, `*italic*`, `` `code` ``, links).
4. **Add Social Links** — Paste your GitHub, LinkedIn, Twitter, and website URLs.
5. **Export & Deploy** — Click **Launch** (or **Export → Download HTML**) to save your standalone `<name>-portfolio.html` file. Rename it to `index.html` and drop it onto GitHub Pages, Netlify, or Vercel.

---

## Project Structure

```text
.
├── index.html   # Topbar controls, split editor forms, preview container, and CDN imports
├── style.css    # Theme variables, editor/preview UI styling, animations, and responsive rules
├── script.js    # App state, demo data, live preview renderer, Markdown parser, and exporters
└── README.md    # Project documentation
```

---

## Known Limitations & Roadmap

- [ ] **Decode `#data=` links on load** — `copyEmbed()` generates a Base64-encoded share URL, and decoding it in `init()` will enable one-click sharing.
- [ ] **JSON Import** — Pair with the existing **Export JSON** feature to reload saved portfolios.
- [ ] **Live Background & Text Color Preview** — Currently `updateColors()` updates `--accent` and `--accent2` live in the editor, while `--bg` and `--text` are applied in the exported HTML file.
- [ ] **Theme-matched Exported Surfaces** — Ensure exported HTML adjusts `--surface`, `--surface2`, `--border`, and text tokens for the `Light`, `Gradient`, and `Dev` themes.
- [ ] **Avatar Size Validation** — Enforce the `5MB` upload limit in `handleAvatar()`.
- [ ] **Mobile Preview Toggle** — Below `900px`, the preview panel is hidden; adding an Editor/Preview tab toggle will improve mobile editing.
- [ ] **HTML Sanitization** — Escape user-supplied text before interpolating into template strings and sanitize Markdown output (e.g., with DOMPurify).

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is open source. Add a `LICENSE` file (e.g., MIT) to specify how others may use and distribute it.

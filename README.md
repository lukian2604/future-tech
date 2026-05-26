# Future Tech — AI News & Resources

🔗 **Live Site:** [lukian2604.github.io/future-tech](https://lukian2604.github.io/future-tech)

Future Tech is a responsive multi-page website for an AI news and resources platform. The UI follows a dark theme with yellow accent colors and a clean typographic hierarchy using Inter and Kumbh Sans. The project is built entirely with HTML, SCSS, and vanilla JavaScript ES modules — no UI frameworks, no bundlers, no external dependencies beyond the SCSS compiler.

The goal was to create a polished, production-quality frontend that works directly in the browser without a build pipeline, while keeping the codebase modular and easy to maintain through a BEM class naming convention and a component-per-file SCSS architecture.

---

## Pages

| Page | Description |
|---|---|
| `index.html` | **Home** — hero section with key metrics, features overview, tabbed blog post listing, downloadable resources, testimonials grid, and about CTA |
| `news.html` | **News** — trending stories with category tags, featured video section, and a paginated article feed |
| `podcasts.html` | **Podcasts** — episode grid with poster images, a built-in video player, episode metadata, and a table of contents |
| `blog.html` | **Blog** — full article listing with tag filters, author cards, like/comment/share actions |
| `resources.html` | **Resources** — categorised downloads (ebooks, whitepapers, reports, research papers) with download counters |
| `contacts.html` | **Contacts** — contact form with input masking, contact info cards, and office details |

---

## Sections (Home)

| Section | Description |
|---|---|
| **Header** | Fixed navigation with logo, page links, "Contact Us" CTA button, and a full-screen hamburger overlay for mobile |
| **Hero** | Main headline, subtitle, three animated metric counters (resources, downloads, active users), and a team avatar strip |
| **Features** | Two-card layout highlighting the blog and research sections, each with a 2×2 stats grid |
| **Blog Posts** | Tabbed interface filtering articles by category — each card shows author, date, title, description, and social actions |
| **Resources** | Ebook and whitepaper cards with topic breakdowns, download stats, and preview buttons |
| **Testimonials** | Six-card review grid with star ratings, quoted feedback, and author location |
| **About** | Full-width CTA banner with three feature cards encouraging community participation |
| **Footer** | Five-column navigation, social icon links (Twitter, Medium, LinkedIn), and copyright |

---

## Tech Stack

| | |
|---|---|
| **Markup** | HTML5 — semantic elements, ARIA roles and labels, 6 separate pages |
| **Styles** | SCSS compiled to CSS — CSS custom properties, Flexbox, Grid, mobile-first media queries, BEM naming |
| **Scripts** | Vanilla JS ES modules — component-based architecture with a shared `BaseComponent` class |
| **Fonts** | Inter (Regular, Medium, SemiBold, Bold) + Kumbh Sans (Regular, Medium) — self-hosted `.woff2`, no Google Fonts request |
| **Assets** | SVG and JPG — no external icon libraries, all assets served locally |

### JavaScript Components

| Component | Responsibility |
|---|---|
| `Header.js` | Mobile menu open/close, scroll behaviour |
| `Tabs.js` | Accessible tab panel switching with keyboard support |
| `VideoPlayer.js` | Custom play/pause controls over native `<video>` |
| `Select.js` | Styled dropdown replacing the native `<select>` |
| `InputMask.js` | Phone number formatting on contact form inputs |
| `ExpandableContent.js` | Accordion-style show/hide for long content blocks |
| `MatchMedia.js` | Responds to breakpoint changes and notifies components |

---

## Project Structure

```
future-tech/
├── index.html
├── news.html
├── podcasts.html
├── blog.html
├── resources.html
├── contacts.html
│
├── fonts/                  # self-hosted .woff2 — Inter & Kumbh Sans
├── images/                 # SVG & JPG assets organised by section
├── icons/
├── videos/
│
├── scripts/
│   ├── main.js             # entry point — queries the DOM and registers components
│   ├── BaseComponent.js    # shared base class for all JS components
│   ├── Header.js
│   ├── Tabs.js
│   ├── VideoPlayer.js
│   ├── Select.js
│   ├── InputMask.js
│   ├── ExpandableContent.js
│   ├── MatchMedia.js
│   └── utils/
│       ├── pxToRem.js
│       └── defineScrollBarWidthCSSVar.js
│
└── styles/
    ├── main.scss           # SCSS entry point — imports all partials
    ├── main.css            # compiled output — checked in, ready to use
    ├── _variables.scss     # design tokens: colors, spacing, breakpoints
    ├── _globals.scss       # base element styles
    ├── _fonts.scss         # @font-face declarations
    ├── _normalize.scss     # CSS reset
    ├── _utils.scss         # utility classes
    ├── helpers/
    │   ├── _mixins.scss    # responsive helpers, flex/grid shortcuts
    │   ├── _functions.scss
    │   ├── _media.scss     # breakpoint definitions
    │   └── _index.scss     # barrel export for helpers
    └── blocks/             # one partial per BEM block/component
        ├── _header.scss
        ├── _hero.scss
        ├── _card.scss
        ├── _tabs.scss
        ├── _footer.scss
        └── ...             # ~30 component partials total
```

---

## Getting Started

The compiled `main.css` is already included in the repo — no build step is needed to run the site. Open `index.html` directly in a browser or spin up a local server:

```bash
# Using Node.js serve
npx serve .

# Or with VS Code Live Server — right-click index.html → Open with Live Server
```

To modify styles, install the SCSS compiler and start the watcher:

```bash
# Install dev dependency (sass)
npm install

# Compile and watch for changes
npm run sass-watch
```

Changes to any `.scss` file will automatically recompile `styles/main.css`.

---

## Deployment

Hosted on **GitHub Pages** from the `main` branch root. All asset paths use relative URLs (`./`) so the site resolves correctly under the `/future-tech/` sub-path. Every push to `main` triggers a redeploy and updates the live site automatically — no CI configuration needed.

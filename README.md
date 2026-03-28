# Harshil Gupta - Portfolio

Graphics Software Developer @ Intel | C++, Embedded, FPGA, Graphics Programming

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
portfolio/
├── src/
│   ├── components/       # Reusable components (Header, Footer)
│   ├── content/          # Markdown content
│   │   ├── blog/         # Learning log posts
│   │   └── projects/     # Project descriptions
│   ├── layouts/          # Page layouts
│   └── pages/            # Route pages
├── public/               # Static assets
└── astro.config.mjs      # Astro configuration
```

## ✏️ Adding Content

### New Blog Post

Create a file in `src/content/blog/`:

```markdown
---
title: "Your Post Title"
description: "Brief description"
pubDate: 2026-03-28
tags: ["cpp", "learning"]
draft: false
---

Your content here...
```

### New Project

Create a file in `src/content/projects/`:

```markdown
---
title: "Project Name"
description: "What it does"
pubDate: 2026-03-28
tags: ["cpp", "graphics"]
github: "https://github.com/..."
featured: true
---
```

## 🛠️ Tech Stack

- **Astro** - Static site generator
- **Tailwind CSS** - Styling
- **Content Collections** - Type-safe content management
- **TypeScript** - Type safety

## 📝 AI-Leveraged Workflow

This portfolio is designed to be updated with AI assistance:

1. **Brain dump** → Paste raw notes/thoughts
2. **AI polish** → I convert them into formatted posts
3. **Deploy** → Push to GitHub Pages

Example prompt for AI:
> "Turn this brain dump into a blog post: [your notes about vtables]"

## 🌐 Deployment

Deployed on GitHub Pages:

```bash
npm run build
# Push dist/ to gh-pages branch
```

## 📄 License

MIT

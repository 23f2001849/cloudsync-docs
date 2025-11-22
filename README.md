# CloudSync API Documentation - Marp Presentation

A professional technical documentation presentation built with Marp (Markdown Presentation Ecosystem) for CloudSync REST API v2.0.

## 📋 Features

✅ **Email Contact**: 23f2001849@ds.study.iitm.ac.in  
✅ **Custom Theme**: Professional CloudSync branded theme  
✅ **Page Numbers**: Automatic pagination on all content slides  
✅ **Background Images**: Hero slides with gradient/image backgrounds  
✅ **Custom Styling**: Marp directives for layout and styling  
✅ **Math Equations**: Algorithm complexity formulas with MathJax  
✅ **Version Control**: Pure Markdown, Git-friendly format  
✅ **Multi-format Export**: HTML, PDF, PPTX, and PNG  

## 🔗 GitHub Raw URL

```
https://raw.githubusercontent.com/23f2001849/cloudsync-docs/main/slides.md
```

## 🚀 Quick Start

### Option 1: Using Marp CLI

```bash
# Install Marp CLI globally
npm install -g @marp-team/marp-cli

# Preview presentation
marp --server slides.md

# Build HTML
marp slides.md --html --theme-set cloudsync-theme.css -o index.html

# Build PDF
marp slides.md --pdf --theme-set cloudsync-theme.css -o presentation.pdf

# Build PPTX
marp slides.md --pptx --theme-set cloudsync-theme.css -o presentation.pptx
```

### Option 2: Using NPM Scripts

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build all formats
npm run build

# Build specific format
npm run build:html
npm run build:pdf
npm run build:pptx
npm run build:images
```

### Option 3: Using Docker

```bash
# Run Marp CLI in Docker
docker run --rm -v $PWD:/home/marp/app/ marpteam/marp-cli slides.md --html
```

### Option 4: VS Code Extension

1. Install "Marp for VS Code" extension
2. Open `slides.md`
3. Press `Cmd/Ctrl + Shift + P` → "Marp: Open Preview"

## 📁 Project Structure

```
cloudsync-docs/
├── slides.md              # Main presentation content
├── cloudsync-theme.css    # Custom theme definition
├── .marprc.yml           # Marp configuration
├── package.json          # Dependencies and scripts
├── README.md            # Documentation
├── .gitignore           # Git ignore rules
└── dist/                # Build output (git-ignored)
    ├── index.html       # HTML presentation
    ├── cloudsync-api-docs.pdf    # PDF export
    ├── cloudsync-api-docs.pptx   # PowerPoint export
    └── images/          # PNG slide images
```

## 🎨 Custom Theme

The `cloudsync-theme.css` includes:
- Brand colors and typography
- Custom layouts (lead, split, hero, etc.)
- Enhanced code highlighting
- Professional table styling
- Math equation formatting
- Responsive page numbers

## 📊 Presentation Contents

1. **Title & Introduction**
   - Contact: 23f2001849@ds.study.iitm.ac.in
   
2. **Table of Contents**
   - Overview of all sections

3. **Authentication & Security**
   - OAuth 2.0 flow
   - API key management
   - Rate limiting

4. **Core Endpoints**
   - File operations
   - Synchronization APIs

5. **Data Models**
   - TypeScript interfaces
   - Schema definitions

6. **Performance & Complexity**
   - Big O notation: O(n log n + m)
   - Mathematical formulas for sync algorithms

7. **Error Handling**
   - Standard error responses
   - HTTP status codes

8. **Code Examples**
   - Python SDK
   - Node.js implementation
   - SQL queries

9. **Migration Guide**
   - v1 to v2 breaking changes

10. **Best Practices**
    - Performance optimization
    - Monitoring guidelines

## 🚀 Deployment

### GitHub Pages

1. Push to GitHub repository:
```bash
git init
git add .
git commit -m "Add CloudSync API documentation"
git remote add origin https://github.com/23f2001849/cloudsync-docs.git
git push -u origin main
```

2. Build HTML version:
```bash
npm run build:html
```

3. Deploy to GitHub Pages:
```bash
# Create gh-pages branch
git checkout -b gh-pages

# Copy built files
cp dist/index.html .
cp cloudsync-theme.css .

# Commit and push
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

4. Enable GitHub Pages:
   - Settings → Pages → Source: gh-pages branch

### Netlify/Vercel

```bash
# Build command
npm run build:html

# Publish directory
dist/

# Site will be available at your deployment URL
```

## ⚙️ Marp Directives Used

### Page-level directives:
```markdown
---
marp: true
theme: cloudsync
paginate: true
backgroundColor: #fefefe
math: mathjax
---
```

### Slide-level directives:
```markdown
<!-- _class: lead -->
<!-- _backgroundColor: #1e293b -->
<!-- _backgroundImage: url('...') -->
<!-- _paginate: false -->
<!-- _color: white -->
```

## 🔢 Mathematical Equations

Example complexity notation:
```markdown
$$T(n) = O(n \log n + m)$$
$$P(conflict) = 1 - e^{-\lambda t}$$
```

## 📤 Export Formats

### HTML (Web presentation)
```bash
marp slides.md --html -o index.html
```

### PDF (Print/Share)
```bash
marp slides.md --pdf --allow-local-files -o presentation.pdf
```

### PPTX (PowerPoint)
```bash
marp slides.md --pptx -o presentation.pptx
```

### PNG Images (Thumbnails)
```bash
marp slides.md --images png -o images/
```

## 🔄 Version Control

Marp presentations are perfect for Git:
- Plain text Markdown files
- Diffable and mergeable
- Branch-based workflows
- Pull request reviews
- Automated CI/CD builds

## 🛠️ Customization

### Change theme colors:
Edit `cloudsync-theme.css`:
```css
:root {
  --color-primary: #667eea;
  --color-secondary: #764ba2;
}
```

### Add new slide layouts:
```css
section.custom-layout {
  /* Your styles */
}
```

### Modify page numbers:
```css
section::after {
  /* Page number styling */
}
```

## 📧 Support

**Technical Writer:** 23f2001849@ds.study.iitm.ac.in  
**Repository:** https://github.com/23f2001849/cloudsync-docs  
**Documentation:** https://marp.app

## 📝 License

MIT License - See LICENSE file for details

---

**Built with [Marp](https://marp.app) - The Markdown Presentation Ecosystem**

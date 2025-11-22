# Marp Presentation Deployment Guide

## CloudSync API Documentation v2.0
**Contact:** 23f2001849@ds.study.iitm.ac.in

## 📋 Pre-Deployment Checklist

✅ All required features implemented:
- [x] Email address included (23f2001849@ds.study.iitm.ac.in)
- [x] Custom theme specification (cloudsync-theme.css)
- [x] Page numbers on all content slides
- [x] Background images (gradients and URLs)
- [x] Custom styling with Marp directives
- [x] Mathematical equations (O(n log n), NPV formulas, etc.)
- [x] Version control ready (pure Markdown)

## 🚀 Quick Deployment Steps

### 1. GitHub Repository Setup

```bash
# Initialize repository
git init
git add .
git commit -m "Add CloudSync API documentation with Marp"

# Create GitHub repository
# Go to: https://github.com/new
# Repository name: cloudsync-docs
# Make it public

# Push to GitHub
git remote add origin https://github.com/23f2001849/cloudsync-docs.git
git branch -M main
git push -u origin main
```

### 2. GitHub Raw URL

After pushing, your raw Markdown file will be available at:
```
https://raw.githubusercontent.com/23f2001849/cloudsync-docs/main/slides.md
```

### 3. Build Presentation Formats

```bash
# Install dependencies
npm install

# Build all formats
npm run build

# Or build individually:
npm run build:html  # For web presentation
npm run build:pdf   # For PDF export
npm run build:pptx  # For PowerPoint
```

### 4. GitHub Pages Deployment

#### Option A: Using GitHub Actions (Automated)
1. The `.github/workflows/deploy.yml` is already configured
2. Push to main branch triggers automatic build and deploy
3. Go to Settings → Pages → Select "GitHub Actions" as source

#### Option B: Manual Deployment
```bash
# Build HTML version
npm run build:html

# Create gh-pages branch
git checkout --orphan gh-pages
git rm -rf .

# Copy built files
cp dist/index.html .
cp cloudsync-theme.css .

# Commit and push
git add index.html cloudsync-theme.css
git commit -m "Deploy Marp presentation"
git push origin gh-pages

# Return to main branch
git checkout main
```

### 5. Verify Deployment

Your presentation will be available at:
- **GitHub Pages:** https://23f2001849.github.io/cloudsync-docs/
- **Raw Markdown:** https://raw.githubusercontent.com/23f2001849/cloudsync-docs/main/slides.md

## 📦 Alternative Deployment Options

### Netlify
```toml
# netlify.toml
[build]
  command = "npm run build:html"
  publish = "dist/"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Vercel
```json
// vercel.json
{
  "buildCommand": "npm run build:html",
  "outputDirectory": "dist",
  "framework": null
}
```

### GitLab Pages
```yaml
# .gitlab-ci.yml
pages:
  stage: deploy
  script:
    - npm ci
    - npm run build:html
    - mkdir public
    - cp -r dist/* public/
  artifacts:
    paths:
      - public
  only:
    - main
```

### Docker Deployment
```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build:html
FROM nginx:alpine
COPY --from=0 /app/dist /usr/share/nginx/html
EXPOSE 80
```

```bash
# Build and run
docker build -t cloudsync-docs .
docker run -p 8080:80 cloudsync-docs
```

## 🔧 Local Development

### VS Code Setup
1. Install "Marp for VS Code" extension
2. Open `slides.md`
3. Press `Ctrl/Cmd + Shift + P` → "Marp: Open Preview"
4. Edit with live preview

### Marp CLI Server
```bash
# Start development server
npm start
# or
marp --server --watch slides.md

# Opens at http://localhost:8080
```

## 📊 Export Options

### High-Quality PDF
```bash
marp slides.md \
  --pdf \
  --pdf-notes \
  --allow-local-files \
  --theme-set cloudsync-theme.css \
  -o cloudsync-api-v2.pdf
```

### PowerPoint with Notes
```bash
marp slides.md \
  --pptx \
  --theme-set cloudsync-theme.css \
  -o cloudsync-api-v2.pptx
```

### PNG Slides (for thumbnails)
```bash
marp slides.md \
  --images png \
  --image-scale 2 \
  --theme-set cloudsync-theme.css \
  -o images/
```

## 🎯 Performance Optimization

### For Web Hosting
1. Enable Gzip compression
2. Use CDN for assets
3. Minify HTML output
4. Cache static assets

### nginx Configuration
```nginx
server {
    listen 80;
    server_name docs.cloudsync.io;
    
    root /var/www/cloudsync-docs;
    index index.html;
    
    # Gzip compression
    gzip on;
    gzip_types text/html text/css application/javascript;
    
    # Cache static assets
    location ~* \.(css|js|png|jpg|jpeg|gif|ico)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # SPA fallback
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 📝 Version Control Best Practices

### Branching Strategy
```bash
# Feature branch
git checkout -b feature/update-api-v2.1

# Make changes to slides.md
# Commit
git add slides.md
git commit -m "docs: Update API endpoints for v2.1"

# Push and create PR
git push origin feature/update-api-v2.1
```

### Semantic Versioning
Tag releases for documentation versions:
```bash
git tag -a v2.0.0 -m "CloudSync API Documentation v2.0.0"
git push origin v2.0.0
```

## 🔍 Validation

### Check Markdown
```bash
npm run lint
```

### Preview all formats
```bash
# HTML preview
npm run build:html && open dist/index.html

# PDF preview
npm run build:pdf && open dist/cloudsync-api-docs.pdf

# PPTX preview
npm run build:pptx && open dist/cloudsync-api-docs.pptx
```

## 📧 Support & Contact

**Technical Writer:** 23f2001849@ds.study.iitm.ac.in  
**GitHub Repository:** https://github.com/23f2001849/cloudsync-docs  
**Documentation Site:** https://23f2001849.github.io/cloudsync-docs/

## 🎉 Success Indicators

When successfully deployed, you should have:
1. ✅ GitHub repository with all files
2. ✅ Raw URL accessible for slides.md
3. ✅ GitHub Pages site live
4. ✅ Automated builds via GitHub Actions
5. ✅ Multiple export formats available

---

**Built with Marp - The Markdown Presentation Ecosystem**

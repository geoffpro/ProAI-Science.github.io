# How to Update Your ProAI.science Website

This guide shows you how to make common updates to your website. No coding experience required!

---

## 🎨 Changing Colors

Want to change the site's color scheme? Easy!

1. Open `style.css`
2. Find the `:root` section at the top (lines 7-20)
3. Change these values:

```css
--primary-color: #2E86AB;      /* Main blue color */
--secondary-color: #A23B72;    /* Purple accent */
--accent-color: #F18F01;       /* Orange accent */
```

**Try these color combinations:**
- **Blue & Green:** `--primary-color: #0066CC;` and `--secondary-color: #00AA66;`
- **Purple & Pink:** `--primary-color: #6B5B95;` and `--secondary-color: #D4A5A5;`
- **Teal & Orange:** `--primary-color: #008B8B;` and `--secondary-color: #FF6347;`

---

## ➕ Adding a New Tool

When you release a new tool, follow these steps:

### Step 1: Find the Tools Section

1. Open `index.html`
2. Search for `<!-- FUTURE TOOLS GO HERE -->` (around line 169)

### Step 2: Copy the Tool Card Template

Copy this entire block and paste it below the comment:

```html
<!-- TOOL CARD: [YOUR TOOL NAME] -->
<div class="tool-card">
    <div class="tool-image">
        <img src="https://raw.githubusercontent.com/ProAI-Science/[REPO-NAME]/main/images/[IMAGE-NAME].png" 
             alt="[Tool Name] Example">
    </div>
    <div class="tool-content">
        <h3 class="tool-title">[Tool Name]</h3>
        <p class="tool-version">v1.0.0 | Released [Month Year]</p>
        <p class="tool-description">
            [Brief description of what your tool does and why it's useful]
        </p>
        
        <div class="tool-features">
            <h4>Key Features:</h4>
            <ul>
                <li>✅ [Feature 1]</li>
                <li>✅ [Feature 2]</li>
                <li>✅ [Feature 3]</li>
                <li>✅ [Feature 4]</li>
            </ul>
        </div>

        <div class="tool-stats">
            <div class="stat">
                <span class="stat-value">[Number]</span>
                <span class="stat-label">[Metric]</span>
            </div>
            <div class="stat">
                <span class="stat-value">[Number]</span>
                <span class="stat-label">[Metric]</span>
            </div>
            <div class="stat">
                <span class="stat-value">[Number]</span>
                <span class="stat-label">[Metric]</span>
            </div>
        </div>

        <div class="tool-buttons">
            <a href="https://github.com/ProAI-Science/[REPO-NAME]" class="btn btn-primary" target="_blank">
                View on GitHub →
            </a>
            <a href="https://github.com/ProAI-Science/[REPO-NAME]/releases" class="btn btn-secondary" target="_blank">
                Download Latest
            </a>
        </div>

        <div class="tool-tech">
            <span class="tech-badge">[Tech 1]</span>
            <span class="tech-badge">[Tech 2]</span>
            <span class="tech-badge">[Tech 3]</span>
        </div>
    </div>
</div>
```

### Step 3: Fill in Your Tool's Information

Replace everything in `[brackets]` with your tool's actual information:
- `[YOUR TOOL NAME]` → e.g., "ProAI-Western"
- `[REPO-NAME]` → Your GitHub repository name
- `[IMAGE-NAME]` → Your screenshot filename
- `[Tool Name]` → Tool display name
- `[Month Year]` → Release date
- `[Brief description...]` → Your tool's description
- `[Feature 1]` → List your features
- `[Number]` and `[Metric]` → Your stats (like "95%" and "Accuracy")
- `[Tech 1]` → Technologies used

---

## ✏️ Editing Text Content

### Changing the Hero Section

1. Open `index.html`
2. Find `<!-- ========== HERO SECTION ========== -->` (around line 15)
3. Edit these lines:
   - `<h1 class="hero-title">` - Main title
   - `<p class="hero-subtitle">` - Subtitle
   - `<p class="hero-description">` - Description text

### Updating the Mission Statement

1. Find `<!-- ========== ABOUT SECTION ========== -->` (around line 30)
2. Edit the `<p>` paragraphs under `<div class="about-content">`

### Changing Your Bio

1. Find `<!-- ========== ABOUT ME SECTION ========== -->` (around line 190)
2. Edit the paragraphs in `<div class="about-me-text">`

---

## 🔗 Updating Links

### Your Social/Professional Links

Find these sections and update the `href=""` parts:

**LinkedIn:**
```html
<a href="https://www.linkedin.com/in/[YOUR-LINKEDIN]/" target="_blank">
```

**GitHub:**
```html
<a href="https://github.com/[YOUR-USERNAME]" target="_blank">
```

**Email:**
```html
<a href="mailto:[your-email]@[domain].com">
```

---

## 📸 Changing Images

### Tool Screenshots

1. Upload your image to the GitHub repository (in `/images/` folder)
2. Get the raw URL from GitHub
3. Update the `src=""` in the tool card:

```html
<img src="https://raw.githubusercontent.com/ProAI-Science/[REPO]/main/images/[IMAGE].png">
```

---

## 🚀 Publishing Updates

After making changes:

1. **Save your files**
2. **Commit to GitHub:**
   ```bash
   git add .
   git commit -m "Update website"
   git push
   ```
3. **Wait 1-2 minutes** for GitHub Pages to rebuild

Your changes will be live at https://proai.science!

---

## 💡 Common Tasks Quick Reference

| Task | File | Line/Section |
|------|------|--------------|
| Change colors | `style.css` | Lines 7-20 (`:root` section) |
| Add new tool | `index.html` | After line 169 (`FUTURE TOOLS` comment) |
| Update hero text | `index.html` | Lines 15-29 (Hero section) |
| Edit mission | `index.html` | Lines 30-65 (About section) |
| Update bio | `index.html` | Lines 190-230 (About Me section) |
| Change links | `index.html` | Search for `href="https://` |

---

## 🆘 Need Help?

- **Ask Claude (or any AI assistant)** - Just share this file and ask for help!
- **Open an issue on GitHub** - Community might help
- **Email yourself notes** - Document what you changed for next time

---

## 🎓 Want to Learn More?

If you want to learn HTML/CSS basics:
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn)
- [W3Schools](https://www.w3schools.com/)
- [freeCodeCamp](https://www.freecodecamp.org/)

But remember: **You don't need to learn coding to maintain this site!** Just follow this guide. 😊

---

**Happy updating!** 🎉

# Prairie Crypto Website

A modern, fast static website for Prairie Crypto — your Saskatchewan Bitcoin and cryptocurrency community.

**Last updated:** February 2, 2026

## 🚀 Features

- **Blazing Fast** — Static HTML/CSS, no databases or slow loading
- **Mobile Responsive** — Looks great on all devices
- **Blog Ready** — Easy blog post creation and management
- **Comments Enabled** — Giscus comments for community discussion
- **SEO Optimized** — Built-in best practices for search engines
- **CMS Included** — Netlify CMS for easy content editing
- **Custom Domain** — Ready for prairiecrypto.ca

## 📁 Project Structure

```
prairiecrypto-website/
├── content/              # Website content
│   ├── posts/           # Blog posts
│   ├── about.md         # About page
│   └── contact.md       # Contact page
├── static/              # Static assets
│   ├── css/            # Stylesheets
│   ├── images/         # Images
│   └── admin/          # CMS interface
├── themes/prairiecrypto/ # Theme files
│   ├── layouts/        # HTML templates
│   └── static/         # Theme assets
└── hugo.toml          # Site configuration
```

## 🛠️ Local Development

### Prerequisites

1. Install Hugo (extended version):
   ```bash
   # macOS
   brew install hugo

   # Windows (with Chocolatey)
   choco install hugo-extended

   # Linux
   sudo apt install hugo
   ```

2. Clone this repository (or navigate to the folder)

### Running Locally

```bash
cd prairiecrypto-website
hugo server -D
```

Visit `http://localhost:1313` to see your site.

## 🌐 Deployment Options

### Option 1: Netlify (Recommended - Free)

1. Push this folder to a GitHub repository
2. Go to [netlify.com](https://netlify.com) and sign up
3. Click "Add new site" → "Import an existing project"
4. Connect your GitHub repository
5. Build settings:
   - Build command: `hugo --gc --minify`
   - Publish directory: `public`
6. Click "Deploy"
7. Add your custom domain (prairiecrypto.ca)
8. Enable Netlify Identity for the CMS (see below)

### Option 2: GitHub Pages (Free)

1. Push to a GitHub repository named `prairiecrypto-website`
2. Go to Settings → Pages
3. Source: GitHub Actions
4. Use the Hugo starter workflow
5. Add your custom domain in settings

### Option 3: Any Web Host

1. Build the site:
   ```bash
   hugo --gc --minify
   ```
2. Upload the `public/` folder contents to your web host

## 📝 Content Management (CMS)

### Setting Up Netlify CMS

1. After deploying to Netlify, go to your site dashboard
2. Click "Identity" → "Enable Identity"
3. Click "Services" → "Git Gateway" → "Enable Git Gateway"
4. Invite yourself as a user
5. Visit `yoursite.com/admin/` to access the CMS

### Adding Blog Posts

**Via CMS:**
1. Go to `yoursite.com/admin/`
2. Click "Blog Posts"
3. Click "New Blog Post"
4. Fill in title, date, categories, and content
5. Save (this commits to your GitHub repo)

**Via Files:**
1. Create a new `.md` file in `content/posts/`
2. Add frontmatter:
   ```yaml
   ---
   title: "Your Post Title"
   date: 2026-01-01T10:00:00Z
   draft: false
   categories: ["Knowledge"]
   author: "John"
   ---
   ```
3. Write your content in Markdown below

## 🎨 Customization

### Site Config

Edit `hugo.toml` to change:
- Site title and description
- Navigation menu
- Social media links
- Author information

### Styling

Edit `themes/prairiecrypto/static/css/style.css` to customize:
- Colors (look for `:root` variables)
- Fonts
- Spacing
- Layouts

### Adding Pages

1. Create a new `.md` file in `content/`
2. Add frontmatter with title
3. Write content in Markdown
4. Add to navigation in `hugo.toml`

## 📄 Content Format

Blog posts use Markdown:

```markdown
---
title: "Post Title"
date: 2026-01-01T10:00:00Z
categories: ["Knowledge"]
---

## Heading

Regular paragraph text.

- Bullet points
- More items

**Bold text** and *italic text*.

[Link text](https://example.com)
```

## 🔧 Available Shortcodes

The theme includes these custom shortcodes:

- `{{</* youtube id="VIDEO_ID" */>}}` - Embed YouTube videos
- `{{</* tweet user="username" id="tweet_id" */>}}` - Embed tweets

## 📧 Contact Form

The contact page includes a mailto link. For a real contact form:

1. Sign up for [Formspree](https://formspree.io) (free tier available)
2. Replace the email link with their form code
3. Or use Netlify Forms (built-in with Netlify hosting)

## 🔒 Security

- No database to hack
- No PHP or server-side code
- Static HTML is inherently secure
- Regular backups via Git

## 📊 Analytics

Add analytics by:

1. **Google Analytics:** Add tracking ID to `hugo.toml`
2. **Plausible:** Privacy-friendly alternative
3. **Cloudflare:** Built-in analytics if using their DNS

## 💡 Tips

- Run `hugo server -D` locally to preview drafts
- Use `draft: true` in frontmatter for work-in-progress posts
- Images go in `static/images/` folder
- The `₿` symbol is used as a default blog post icon

## 💬 Comments Setup (Giscus)

Comments are enabled using [Giscus](https://giscus.app) — a free, open-source commenting system powered by GitHub Discussions.

### Setup Steps:

1. **Create GitHub Repository:**
   - Go to github.com and create a new public repository
   - Name it something like `prairiecrypto-discussions`
   - Go to Settings → Features → Enable Discussions

2. **Install Giscus App:**
   - Visit https://github.com/apps/giscus
   - Click "Configure" and select your new repository
   - Click "Save"

3. **Get Configuration:**
   - Go to https://giscus.app
   - Enter your repository name
   - Select "Discussion title contains page pathname"
   - Choose "Light" theme
   - Copy the generated `data-repo`, `data-repo-id`, and `data-category-id` values

4. **Update Template:**
   - Edit `themes/prairiecrypto/layouts/_default/single.html`
   - Replace the placeholder values in the Giscus script with your actual values

5. **Rebuild & Deploy:**
   ```bash
   hugo --gc --minify
   ```
   - Re-upload the `public` folder to Netlify

Now visitors can comment on your blog posts using their GitHub accounts!

## 🆘 Need Help?

Contact Noah or reach out to the Prairie Crypto community!

---

Built with ❤️ for the Saskatchewan Bitcoin community.

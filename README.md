# Uday Venkatesha - Data Analyst Portfolio

A modern, professional portfolio website showcasing data science and analytics expertise.

## 🚀 Features

- **Dark Theme Design**: Data-visualization inspired aesthetic with glowing accents
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile
- **Smooth Animations**: Scroll-triggered animations and interactive elements
- **Performance Optimized**: Fast loading and smooth scrolling

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript for animations
├── vercel.json         # Vercel deployment config
└── README.md           # This file
```

## 🛠️ Local Development

1. Simply open `index.html` in your browser
2. No build process required - it's pure HTML, CSS, and JavaScript

## 🌐 Deploy to Vercel

### Method 1: Using Vercel CLI (Recommended)

1. **Install Vercel CLI** (if you haven't already):
   ```bash
   npm install -g vercel
   ```

2. **Navigate to your project folder**:
   ```bash
   cd path/to/your/portfolio
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Follow the prompts**:
   - Login to your Vercel account
   - Select "yes" when asked if you want to deploy
   - Accept the default settings
   - Your site will be live in seconds!

5. **For production deployment**:
   ```bash
   vercel --prod
   ```

### Method 2: Using Vercel Web Dashboard

1. **Go to** [vercel.com](https://vercel.com)
2. **Sign up/Login** with GitHub, GitLab, or Bitbucket
3. **Click "Add New Project"**
4. **Import from Git** or **Upload files directly**:
   - If using Git: Connect your repository
   - If uploading: Drag and drop all files
5. **Deploy** - Vercel will automatically detect it's a static site
6. **Done!** Your site is live

### Method 3: Deploy via GitHub (Easiest)

1. **Create a GitHub repository**
2. **Push your code**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```
3. **Import to Vercel**:
   - Go to vercel.com
   - Click "Add New Project"
   - Import from GitHub
   - Select your repository
   - Click Deploy

## 📝 Customization

### Update Content
- Edit `index.html` to change text, links, and structure
- Update contact information in the Contact section

### Change Colors
- Open `styles.css`
- Modify CSS variables in `:root` section:
  ```css
  --accent-primary: #00f0ff;  /* Main accent color */
  --accent-secondary: #ff006e; /* Secondary accent */
  --bg-primary: #0a0e1a;      /* Background color */
  ```

### Modify Fonts
- Change Google Fonts link in `index.html`
- Update font variables in `styles.css`

## 🎨 Design Features

- **Typography**: Syne (Display) + JetBrains Mono (Code)
- **Color Scheme**: Cyan (#00f0ff) and Magenta (#ff006e) accents on dark navy
- **Animations**: Scroll-triggered reveals, hover effects, glowing elements
- **Layout**: Responsive grid system with mobile-first approach

## 📱 Responsive Breakpoints

- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

## ⚡ Performance Tips

- All fonts are preloaded
- CSS animations use GPU acceleration
- Intersection Observer for efficient scroll animations
- Optimized for Core Web Vitals

## 🔗 Links to Update

Before deploying, update these in `index.html`:
- LinkedIn URL (currently placeholder)
- Email address (already set)
- Phone number (already set)

## 🐛 Troubleshooting

**Site not loading?**
- Check all files are in the same directory
- Ensure file names match exactly (case-sensitive)

**Animations not working?**
- Check browser console for errors
- Ensure JavaScript is enabled

**Deployment issues?**
- Verify all files are uploaded
- Check vercel.json is present
- Try redeploying

## 📄 License

This portfolio template is free to use and modify for personal use.

## 🤝 Support

For questions about deployment or customization:
- Email: uday.v@jobstechmails.com
- Check Vercel docs: https://vercel.com/docs

---

Built with ❤️ using HTML, CSS, and JavaScript

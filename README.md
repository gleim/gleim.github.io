# William Gleim - Professional Portfolio Website

A modern, responsive personal portfolio website showcasing professional experience, skills, education, and patents.

## 🚀 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations and transitions
- **Interactive Navigation**: Sticky navigation with smooth scrolling and active section highlighting
- **Sections**:
  - Hero/Landing with call-to-action
  - About Me
  - Professional Experience (Timeline view)
  - Education (including both Master's degrees)
  - Skills & Expertise
  - Patents
  - Contact Information

## 📁 Files

- `index.html` - Main HTML structure
- `styles.css` - Complete styling with responsive design
- `script.js` - Interactive features and animations

## 🌐 Deploying to GitHub Pages

### Option 1: Deploy from Repository Root

1. **Create a new GitHub repository** (if you haven't already):
   - Go to [GitHub](https://github.com)
   - Click the "+" icon in the top right and select "New repository"
   - Name it: `yourusername.github.io` (replace `yourusername` with your actual GitHub username)
   - Make it public
   - Don't initialize with README (we have our own files)

2. **Initialize and push your code**:
   ```bash
   cd /Users/williamgleim/Development/07.08.25/dfai-freqtrade/freqtrade/user_data/versions
   git init
   git add index.html styles.css script.js README.md
   git commit -m "Initial commit: Add professional portfolio website"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repository on GitHub
   - Click "Settings"
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"

4. **Access your site**:
   - Your site will be live at: `https://yourusername.github.io`
   - It may take a few minutes for the site to be published

### Option 2: Deploy from a Different Repository Name

If you want to use a different repository name (not yourusername.github.io):

1. **Create repository** with any name (e.g., `portfolio`, `personal-site`, etc.)

2. **Push your code** (same as above, but use your repo name):
   ```bash
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```

3. **Enable GitHub Pages** (same as above)

4. **Access your site**:
   - Your site will be live at: `https://yourusername.github.io/repository-name`

## 🎨 Customization

### Colors
Edit the CSS variables in `styles.css` at the top of the file:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    /* ... other colors */
}
```

### Content
Edit the content directly in `index.html`:
- Update text in the sections
- Add/remove experience items
- Modify skills and education

### Images (Optional)
To add a profile picture:
1. Add an `<img>` tag in the hero section
2. Upload the image to your repository
3. Reference it in the src attribute

## 🔧 Local Development

To view your site locally before deploying:

1. **Simple method**: Open `index.html` directly in your browser

2. **Better method** (recommended for testing): Use a local server:
   ```bash
   # Using Python 3
   python3 -m http.server 8000
   
   # Using Node.js
   npx serve
   ```
   Then open `http://localhost:8000` in your browser

## 📱 Testing

Test your site on:
- Desktop browsers (Chrome, Firefox, Safari, Edge)
- Mobile devices (iOS Safari, Chrome Mobile)
- Different screen sizes using browser developer tools

## 🔄 Updating Your Site

After making changes:
```bash
git add .
git commit -m "Description of your changes"
git push origin main
```

Changes will be live in a few minutes.

## 🎯 SEO & Performance Tips

1. **Custom Domain** (Optional):
   - Add a `CNAME` file with your custom domain
   - Configure DNS settings with your domain provider

2. **Meta Tags**: Already included in the HTML for better SEO

3. **Performance**: 
   - Site uses vanilla JavaScript (no heavy frameworks)
   - CSS and JS are optimized
   - Uses system fonts with Google Fonts as fallback

## 📝 Contact Information

The site includes:
- Phone: (858) 205-3039
- Location: San Diego, CA
- LinkedIn: linkedin.com/in/williamgleim
- X (Twitter): @billgleim

## 📚 Education Highlighted

- Master of Science in Computer Science - University of Colorado, Boulder
- Master of Science in Computational Neuroscience & Cognitive Science - UC San Diego
- Bachelor of Science in Cognitive Science - UC San Diego

## 🙋‍♂️ Questions?

If you need to modify or customize anything, the code is well-commented and organized for easy updates.

---

**Note**: Replace `yourusername` with your actual GitHub username throughout this guide.

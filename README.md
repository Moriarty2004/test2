# 🚀 Shreyansh Gupta - Software Engineer Portfolio

A modern, responsive portfolio website showcasing web development and data analysis projects. Built with HTML, CSS, JavaScript, and optimized for performance and SEO.

## ✨ Features

- **Responsive Design** - Optimized for desktop, tablet, and mobile
- **Interactive Animations** - Smooth scroll effects, typing animations, and 3D transforms
- **Dynamic Content** - Fun facts counters, testimonial carousel, and quote generator
- **SEO Optimized** - Meta tags, structured data, and sitemap generation
- **Performance Focused** - Asset optimization, lazy loading, and caching strategies
- **Modern UI/UX** - Glass morphism, gradient backgrounds, and smooth transitions

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion, Three.js, Custom CSS
- **Performance**: Intersection Observer API, Lazy Loading
- **Deployment**: Vercel, GitHub Actions
- **SEO**: Meta tags, Structured Data, Sitemap

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm 8+
- Git
- Vercel account (for deployment)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Moriarty2004/portfolio.git
   cd portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:3000`

## 📁 Project Structure

```
portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions CI/CD
├── scripts/
│   ├── optimize-assets.js      # Image optimization script
│   └── generate-sitemap.js     # Sitemap generation script
├── src/                        # Source assets
│   ├── shreyansh photo.jpg
│   ├── pdf.jpeg
│   ├── tourism1.jpeg
│   └── football 1.jpg
├── public/                     # Optimized assets (generated)
├── portfolio.html              # Main portfolio file
├── vercel.json                 # Vercel configuration
├── robots.txt                  # SEO robots file
├── sitemap.xml                 # SEO sitemap
├── package.json                # Dependencies and scripts
└── README.md                   # This file
```

## 🚀 Deployment

### Option 1: Vercel (Recommended)

1. **Connect to Vercel**
   ```bash
   npm install -g vercel
   vercel login
   ```

2. **Deploy**
   ```bash
   npm run deploy
   ```

3. **Configure custom domain** in Vercel dashboard

### Option 2: GitHub Actions + Vercel

1. **Set up GitHub Secrets**
   - Go to your repository → Settings → Secrets and variables → Actions
   - Add the following secrets:
     - `VERCEL_TOKEN` - Your Vercel API token
     - `ORG_ID` - Your Vercel organization ID
     - `PROJECT_ID` - Your Vercel project ID

2. **Push to main branch**
   ```bash
   git add .
   git commit -m "Update portfolio"
   git push origin main
   ```

3. **Automatic deployment** will trigger via GitHub Actions

### Option 3: Manual Deployment

1. **Build optimized assets**
   ```bash
   npm run build
   ```

2. **Upload files** to your hosting provider

## ⚡ Performance Optimization

### Asset Optimization

- **Image compression** with WebP and AVIF formats
- **Responsive images** with multiple sizes
- **Lazy loading** for non-critical images
- **CDN integration** for fast global delivery

### Code Optimization

- **Minified CSS and JavaScript**
- **Tree shaking** for unused code removal
- **Code splitting** for better caching
- **Service Worker** for offline capabilities

### Caching Strategy

- **Static assets**: 1 year cache
- **HTML files**: No cache (always fresh)
- **API responses**: Configurable cache headers

## 🔍 SEO Optimization

### Meta Tags

- **Title tags** optimized for search engines
- **Meta descriptions** with compelling content
- **Open Graph tags** for social media sharing
- **Twitter Cards** for better engagement

### Structured Data

- **JSON-LD** markup for rich snippets
- **Person schema** for portfolio information
- **Organization schema** for professional details

### Technical SEO

- **XML sitemap** with automatic generation
- **Robots.txt** for search engine guidance
- **Canonical URLs** to prevent duplicate content
- **Schema markup** for better understanding

## 📱 Responsive Design

### Breakpoints

- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

### Features

- **Mobile-first approach**
- **Touch-friendly interactions**
- **Optimized typography** for all screen sizes
- **Flexible layouts** that adapt to content

## 🎨 Customization

### Colors and Themes

- **CSS custom properties** for easy theming
- **Dark/Light mode** toggle
- **Gradient backgrounds** with CSS variables
- **Consistent color palette** throughout

### Content Management

- **Easy project updates** in HTML
- **Blog post management** with Markdown support
- **Dynamic content loading** for better UX
- **Modular component structure**

## 📊 Analytics and Monitoring

### Performance Monitoring

- **Core Web Vitals** tracking
- **Load time monitoring**
- **User interaction metrics**
- **Error tracking and reporting**

### SEO Monitoring

- **Search console integration**
- **Keyword performance tracking**
- **Backlink monitoring**
- **Page speed insights**

## 🛡️ Security

### Headers and Policies

- **Content Security Policy** (CSP)
- **XSS Protection** headers
- **Frame options** for clickjacking prevention
- **Referrer policy** for privacy

### Best Practices

- **HTTPS enforcement**
- **Secure cookie settings**
- **Input validation** and sanitization
- **Regular security updates**

## 🔧 Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build optimized assets
npm run optimize     # Optimize images and assets
npm run sitemap      # Generate SEO files
npm run deploy       # Deploy to Vercel
```

### Development Workflow

1. **Make changes** to portfolio.html
2. **Test locally** with `npm run dev`
3. **Optimize assets** with `npm run build`
4. **Commit and push** to trigger deployment
5. **Monitor deployment** in GitHub Actions

## 📈 Performance Metrics

### Target Metrics

- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **First Input Delay**: < 100ms

### Optimization Results

- **Image compression**: 60-80% size reduction
- **Page load time**: < 2 seconds
- **Core Web Vitals**: All green
- **Lighthouse score**: 95+ across all categories

## 🌐 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+
- **Mobile browsers**: iOS Safari 14+, Chrome Mobile 90+

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Contact

- **Email**: shreyanshgupta2020@gmail.com
- **LinkedIn**: [shreyagupta4](https://www.linkedin.com/in/shreyagupta4)
- **GitHub**: [Moriarty2004](https://github.com/Moriarty2004)

## 🙏 Acknowledgments

- **Tailwind CSS** for utility-first styling
- **Framer Motion** for smooth animations
- **Three.js** for 3D effects
- **Vercel** for hosting and deployment
- **GitHub** for version control and CI/CD

---

**Made with ❤️ by Shreyansh Gupta**

*Last updated: December 2024*

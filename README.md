# SM DIGITAL STUDIO

> **Design • Develop • Analyze**

SM Digital Studio is a professional digital studio focused on **creative poster design, data dashboards, and modern website development**.

## Project Status

**Current release:** `v1.0.0`

### Completed
- [x] Professional agency website
- [x] Responsive navigation and layouts
- [x] Home, About, Services, Portfolio, Pricing, Process, FAQ, Contact, Quote and 404 pages
- [x] Framer Motion animations and page transitions
- [x] Portfolio filtering and project previews
- [x] Real dashboard portfolio integration
- [x] Four original Excel dashboard projects added
- [x] Placeholder website projects removed
- [x] Fake website/demo links removed
- [x] SEO implementation
- [x] Accessibility-oriented UI
- [x] Error boundaries
- [x] Form validation/submission handling
- [x] Security configuration
- [x] Project documentation

### Real Dashboard Portfolio

1. **Supermarket Sales Dashboard**
2. **Student Performance Dashboard**
3. **Restaurant Sales Dashboard**
4. **Personal Expense Tracker Dashboard**

These projects are based on the original Excel workbooks supplied for the portfolio.

### Pending
- [ ] Add remaining real poster designs
- [ ] Replace remaining poster placeholders
- [ ] Add real website projects when available
- [ ] Replace placeholder contact/social details
- [ ] Replace placeholder production domain
- [ ] Add real testimonials when available
- [ ] Run final live Lighthouse/browser QA

---

## Features

### Website
- Premium digital-agency presentation
- Responsive desktop/tablet/mobile layouts
- Animated navigation and page transitions
- Scroll progress indicator
- Back-to-top control
- Reusable UI components
- Accessible interactive components
- Loading states
- Toast notifications
- Modal/image preview
- Quote and contact forms
- Error boundaries

### Portfolio
- Category filtering
- Dashboard projects
- Poster portfolio structure
- Project cards
- Image previews
- Responsive gallery
- Featured project sections
- Graceful image-error handling

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | UI development |
| Vite 8 | Development and production build |
| Tailwind CSS 4 | Styling |
| React Router 7 | Client-side routing |
| Framer Motion | Animations |
| React Icons | Icons |
| React Helmet Async | SEO metadata |
| EmailJS | Contact/quote forms |
| Oxlint | Linting |

---

## Project Structure

```text
sm-digital-studio/
├── public/
│   ├── projects/
│   ├── favicon.svg
│   ├── favicon-16.png
│   ├── favicon-32.png
│   ├── apple-touch-icon.png
│   ├── icon-512.png
│   ├── og-image.jpg
│   ├── manifest.webmanifest
│   ├── robots.txt
│   ├── sitemap.xml
│   ├── _headers
│   └── _redirects
├── src/
│   ├── components/
│   │   ├── layout/
│   │   ├── sections/
│   │   └── ui/
│   ├── constants/
│   │   └── site.js
│   ├── data/
│   │   ├── projects.js
│   │   ├── services.js
│   │   ├── pricing.js
│   │   └── content.js
│   ├── hooks/
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   ├── Services.jsx
│   │   ├── Portfolio.jsx
│   │   ├── Pricing.jsx
│   │   ├── Process.jsx
│   │   ├── Faq.jsx
│   │   ├── Contact.jsx
│   │   ├── Quote.jsx
│   │   └── NotFound.jsx
│   ├── utils/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── index.html
├── package.json
└── vite.config.js
```

---

## Installation

### Requirements
- Node.js
- npm
- Git

Check versions:

```bash
node --version
npm --version
```

### Install

```bash
npm install
```

### Development

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

---

## Environment Variables

Create `.env` in the project root using `.env.example`.

```env
VITE_SITE_URL=https://your-production-domain.com

VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_TEMPLATE_ID=
VITE_EMAILJS_PUBLIC_KEY=
```

Never commit real credentials.

---

## Routes

| Route | Page |
|---|---|
| `/` | Home |
| `/about` | About |
| `/services` | Services |
| `/portfolio` | Portfolio |
| `/pricing` | Pricing |
| `/process` | Process |
| `/faq` | FAQ |
| `/contact` | Contact |
| `/quote` | Quote |
| `*` | Not Found |

---

## Dashboard Portfolio

The current portfolio contains four original Excel dashboard projects.

### 1. Supermarket Sales Dashboard
A real Excel dashboard project based on the supplied supermarket sales workbook.

### 2. Student Performance Dashboard
A real Excel dashboard project based on the supplied student performance workbook.

### 3. Restaurant Sales Dashboard
A real Excel dashboard project based on the supplied restaurant sales workbook.

### 4. Personal Expense Tracker Dashboard
A real Excel dashboard project based on the supplied personal expense tracker workbook.

> Portfolio descriptions and visuals must remain based on the actual project files. Do not add fictional client claims, results, or technologies.

---

## Poster Portfolio

Poster design is a core studio service.

The poster section is being populated with real poster designs. Placeholder poster items must be replaced only with actual designs supplied by SM Digital Studio.

Do not add:
- Fake clients
- Fake campaign names
- Fake brands
- Invented results
- AI-generated project history presented as real work

---

## Website Development

Website development remains a service offered by SM Digital Studio.

Until real website projects are available:
- No fictional website projects are displayed.
- No fake GitHub/demo links are used.
- Website portfolio examples should be marked as coming soon where appropriate.

---

## Portfolio Content Rule

> **Only real work should be presented as completed work.**

Every portfolio project should use:
- Real project name
- Real image/screenshot
- Accurate description
- Actual tools/technologies
- Real URL where applicable

---

## SEO

Implemented:
- Page titles
- Meta descriptions
- Canonical URLs
- Open Graph metadata
- Twitter Cards
- JSON-LD structured data
- `robots.txt`
- `sitemap.xml`
- Web manifest
- Semantic page structure

Before launch, update domain-dependent values to the final production domain.

---

## Accessibility

The interface includes:
- Semantic HTML
- Keyboard-friendly controls
- ARIA attributes where appropriate
- Focus management
- Modal focus trapping
- Accessible accordion controls
- Reduced-motion support
- Appropriate touch targets
- Toast/live-region support
- Responsive layouts

A final Lighthouse/axe audit should be performed after deployment.

---

## Performance

Implemented optimizations include:
- Route-level lazy loading
- Component-level lazy loading
- Vendor chunk splitting
- Lazy-loaded images
- Fixed image aspect ratios
- Memoized repeated components
- Font preconnect/preload
- Production sourcemaps disabled

Run Lighthouse against the deployed site before final launch.

---

## Security

Implemented:
- Environment-variable configuration
- No real secrets committed
- Form validation
- Input sanitization
- Submission timeout
- Duplicate-submission protection
- Error boundaries
- Security headers
- Dependency auditing

Run:

```bash
npm audit
```

before major releases.

---

## Deployment

### Vercel

Recommended deployment platform.

Build command:

```bash
npm run build
```

Output:

```text
dist
```

Add all required environment variables in the Vercel dashboard.

### Netlify

Build command:

```bash
npm run build
```

Publish directory:

```text
dist
```

### GitHub Pages

The application can be deployed as a static build, but SPA history routing requires additional fallback handling. Vercel or Netlify is recommended for this project.

---

## Pre-Launch Checklist

### Branding
- [ ] Confirm final logo
- [ ] Confirm brand identity
- [ ] Confirm favicon/app icons

### Contact
- [ ] Replace placeholder email
- [ ] Replace phone number
- [ ] Replace WhatsApp URL
- [ ] Replace Instagram URL
- [ ] Replace LinkedIn URL
- [ ] Replace GitHub URL

### Domain
- [ ] Set `VITE_SITE_URL`
- [ ] Update canonical URL
- [ ] Update Open Graph URLs
- [ ] Update JSON-LD URLs
- [ ] Update sitemap
- [ ] Verify robots.txt

### Portfolio
- [x] Add four real dashboards
- [x] Remove fake website projects
- [x] Remove fake website links
- [ ] Add real poster designs
- [ ] Replace remaining poster placeholders
- [ ] Add real website projects when available

### Forms
- [ ] Configure EmailJS
- [ ] Test contact form
- [ ] Test quote form
- [ ] Verify success handling
- [ ] Verify error handling

### QA
- [ ] `npm install`
- [ ] `npm run lint`
- [ ] `npm run build`
- [ ] `npm run preview`
- [ ] Test all routes
- [ ] Test mobile navigation
- [ ] Test portfolio filtering
- [ ] Test image previews
- [ ] Test forms
- [ ] Test keyboard navigation
- [ ] Run Lighthouse
- [ ] Run accessibility audit
- [ ] Cross-browser testing

---

## Versioning

Current version:

```text
v1.0.0
```

Use:

- `v1.0.x` for bug fixes and small corrections
- `v1.x.0` for new features/content additions
- `v2.0.0` for major redesigns or architecture changes

---

## Roadmap

### Phase 1 — Website Foundation
- [x] Agency website
- [x] Responsive layout
- [x] Navigation
- [x] Core pages

### Phase 2 — Production Engineering
- [x] Performance optimization
- [x] Accessibility improvements
- [x] SEO
- [x] Security hardening
- [x] Error handling

### Phase 3 — Portfolio Cleanup
- [x] Remove fictional website projects
- [x] Remove fake project URLs
- [x] Mark website service as coming soon

### Phase 4 — Real Dashboard Portfolio
- [x] Supermarket Sales Dashboard
- [x] Student Performance Dashboard
- [x] Restaurant Sales Dashboard
- [x] Personal Expense Tracker Dashboard

### Phase 5 — Real Poster Portfolio
- [ ] Add real poster designs
- [ ] Replace poster placeholders
- [ ] Verify all poster images
- [ ] Update poster metadata

### Phase 6 — Final Launch
- [ ] Final contact information
- [ ] Final social links
- [ ] Final domain
- [ ] EmailJS production configuration
- [ ] Live Lighthouse audit
- [ ] Cross-browser QA
- [ ] Production deployment

---

## Contributing

See `CONTRIBUTING.md` for coding standards, commit conventions, and pull-request guidelines.

## Changelog

See `CHANGELOG.md` for release history.

## License

This project is licensed under the MIT License. See `LICENSE`.

---

## Credits

**SM DIGITAL STUDIO**

**Design • Develop • Analyze**

---

> **Important:** This repository represents genuine portfolio work. Projects that have not actually been completed should never be presented as completed client work.

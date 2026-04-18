# ZoomFly — Tour Package Website

Premium static travel website, ready for Vercel deployment.

## 📁 Project Structure

```
zoomfly/
├── index.html              ← Homepage
├── vercel.json             ← Vercel configuration
├── css/
│   └── style.css           ← Global stylesheet (all pages share this)
├── js/
│   └── main.js             ← Global JavaScript
└── pages/
    ├── packages.html       ← All Packages (with filter tabs)
    ├── destinations.html   ← Destinations grid
    ├── about.html          ← About Us + Team + Values
    ├── contact.html        ← Contact form + enquiry
    ├── blog.html           ← Blog posts
    ├── reviews.html        ← Traveller reviews + rating bar
    ├── faq.html            ← Accordion FAQ
    ├── terms.html          ← Terms & Conditions
    ├── refund.html         ← Refund & Cancellation Policy
    └── privacy.html        ← Privacy Policy
```

## 🚀 Deploy to Vercel

### Option 1: Vercel CLI (recommended)
```bash
npm install -g vercel
cd zoomfly
vercel
```
Follow the prompts. Vercel will auto-detect the static site.

### Option 2: Vercel Dashboard (drag & drop)
1. Go to https://vercel.com/new
2. Click "Browse" or drag the `zoomfly` folder
3. Click Deploy → Done!

### Option 3: GitHub → Vercel
1. Push the `zoomfly` folder to a GitHub repo
2. Import the repo at https://vercel.com/new
3. Vercel auto-deploys on every push

## ✏️ Customisation Checklist

- [ ] Replace phone number `+91 99999 99999` with your actual number
- [ ] Replace `hello@zoomfly.in` with your actual email
- [ ] Update office address in `contact.html`
- [ ] Add a real Google Maps embed in `contact.html`
- [ ] Add real package images (replace CSS gradient backgrounds with `background-image: url(...)`)
- [ ] Update team names and photos in `about.html`
- [ ] Connect contact form to a backend (Formspree, EmailJS, or Vercel serverless function)
- [ ] Add Google Analytics or Clarity tracking script to all pages

## 🎨 Design Tokens (css/style.css)
All colours are defined as CSS variables at the top of `style.css`:
- `--gold: #c8934a` — primary accent
- `--ink: #09090e` — dark background
- `--cream: #f4efe6` — light background
- Change these to rebrand the entire site instantly.

## 📞 Adding a Real Contact Form Backend
The form in `contact.html` is wired with a `submit` handler in `js/main.js`.
To send real emails, replace the handler with:

**Formspree (free tier available):**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**EmailJS:**
```js
emailjs.sendForm('SERVICE_ID', 'TEMPLATE_ID', form);
```

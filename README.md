# 🚀 e-acte.ro - Logo Package Complete
## Avion de Hârtie Digital - Ghid de Utilizare

---

## 📦 Conținut Pachet

Acest pachet conține toate variantele necesare ale logo-ului e-acte.ro pentru utilizare pe web, mobile, documente și materiale de marketing.

### Structura Fișierelor

```
logo_package/
├── full/                          # Logo-uri complete cu text
│   ├── logo_full_horizontal_color.svg
│   ├── logo_full_horizontal_white.svg
│   ├── logo_compact_mobile.svg
│   └── logo_vertical_stacked.svg
│
├── icon/                          # Icon-uri fără text
│   ├── icon_square_color.svg
│   ├── icon_circle_color.svg
│   ├── icon_minimal_plane.svg
│   └── PNG exports/
│
├── document/                      # Pentru documente oficiale
│   ├── logo_document_header.svg
│   ├── logo_document_footer_mono.svg
│   └── logo_email_signature.svg (+ PNG)
│
└── special/                       # Variante speciale
    ├── logo_monochrome_black.svg
    ├── logo_simplified_extrasmall.svg
    └── logo_animated.svg (opțional)
```

---

## 🎯 Ghid Rapid de Utilizare

### Pentru Web

**Header Desktop:**
```html
<img src="logo_full_horizontal_color.svg" alt="e-acte.ro" width="180">
```
- Dimensiune recomandată: 160-200px lățime
- Fundal: Alb sau deschis
- Fișier: `full/logo_full_horizontal_color.svg`

**Header Mobile:**
```html
<img src="icon_square_color.svg" alt="e-acte.ro" width="40">
<span style="font-weight: 700;">e-acte.ro</span>
```
- Dimensiune: 36-48px
- Combină cu text pentru claritate
- Fișier: `icon/icon_square_color.svg`

**Footer Dark:**
```html
<img src="logo_full_horizontal_white.svg" alt="e-acte.ro" width="160">
```
- Pentru fundal întunecat (#1e293b sau similar)
- Fișier: `full/logo_full_horizontal_white.svg`

### Pentru Favicon și App Icons

**Favicon (Browser Tab):**
- Fișier sursă: `icon/icon_minimal_plane.svg`
- Dimensiuni necesare: 16×16px, 32×32px, 64×64px
- Format: PNG + ICO
- Background: Transparent

**iOS App Icon:**
- Fișier sursă: `icon/icon_square_color.svg`
- Dimensiune: 180×180px
- Format: PNG (fără transparență, background solid sau gradient)
- Padding: 10% pentru iOS mask

**Android App Icon:**
- Fișier sursă: `icon/icon_square_color.svg`
- Dimensiuni: 192×192px (main), 512×512px (Google Play)
- Format: PNG cu transparență
- Adaptive icon: Consideră layer-based approach

### Pentru Social Media

**Profile Picture (FB, LinkedIn, Twitter):**
- Fișier: `icon/icon_circle_color.svg`
- Dimensiune: 400×400px
- Format: PNG sau JPG
- Background: Alb sau gradient subtil

**Cover Photo:**
- Fișier: `full/logo_full_horizontal_color.svg`
- Dimensiuni specifice platformă:
  - Facebook: 820×312px
  - LinkedIn: 1584×396px
  - Twitter: 1500×500px
- Plasare: Centrat sau stânga
- Background: Gradient brand sau imagine relevantă

**Instagram/Stories:**
- Fișier: `icon/icon_square_color.svg`
- Plasare: Colț (stânga jos sau dreapta jos)
- Dimensiune: 80-120px
- Padding: 20px de la margini

### Pentru Documente Oficiale

**Header Document Word/PDF:**
- Fișier: `document/logo_document_header.svg`
- Dimensiune print: 40mm × 14mm
- Poziție: Dreapta sus
- Margin: 10mm de la marginile paginii

**Footer Document:**
- Fișier: `document/logo_document_footer_mono.svg`
- Dimensiune print: 30mm × 9mm
- Poziție: Centrat în footer
- Culoare: Gri (#64748b) pentru subtilitate

**Email Signature:**
- Fișier: `document/logo_email_signature.png` (120×40px)
- Format: PNG pentru compatibility maximă
- În HTML email: width="120"

---

## 📐 Specificații Tehnice

### Culori Brand

**Gradient Document (Analog):**
```
Start: #3b82f6 (Blue 500)
End:   #8b5cf6 (Violet 500)
```

**Gradient Avion (Digital):**
```
Start: #06b6d4 (Cyan 500)
End:   #3b82f6 (Blue 500)
```

**Culori Text:**
```
Primary text:   #1e293b (Slate 800)
Secondary text: #64748b (Slate 500)
```

### Dimensiuni Minime

**Web/Digital:**
- Logo complet: 120px lățime minimum
- Icon only: 24px × 24px minimum
- Mobile header: 36px lățime minimum

**Print:**
- Logo complet: 25mm lățime minimum
- Icon only: 8mm × 8mm minimum

**Spacing (Clear Space):**
- Minim echivalent cu înălțimea literei 'e' în jur

### Exporturi PNG

Pentru toate fișierele SVG, generează PNG la următoarele scale factors:
- **1x** (dimensiune normală)
- **2x** (retina displays)
- **3x** (high-density displays)

Exemplu pentru logo 180px:
```
logo_180px.png   (180×62px)
logo_180px@2x.png (360×124px)
logo_180px@3x.png (540×186px)
```

---

## 🎨 Cum să Folosești Logo-ul

### DO (Faceți)

✅ Folosiți versiunea color pe fundal alb/deschis
✅ Folosiți versiunea white pe fundal întunecat
✅ Păstrați proporțiile originale (aspect ratio)
✅ Păstrați spațiul liber (clear space) în jur
✅ Folosiți gradient-urile originale
✅ Scalați uniform
✅ Respectați dimensiunile minime

### DON'T (Nu faceți)

❌ Nu întindeți sau comprimați logo-ul
❌ Nu schimbați culorile gradient-urilor
❌ Nu adăugați efecte (shadow, glow, outline)
❌ Nu rotați logo-ul
❌ Nu plasați pe fundal cu contrast slab
❌ Nu modificați spațierea între elemente
❌ Nu recreați logo-ul în alte programe

---

## 💻 Integrare Web

### HTML Simplu

```html
<!-- Header -->
<header>
  <a href="/">
    <img src="/assets/logo_full_horizontal_color.svg" 
         alt="e-acte.ro - Documentele tale zboară direct la destinație" 
         width="180" 
         height="62">
  </a>
</header>
```

### React Component

```jsx
import Logo from './assets/logo_full_horizontal_color.svg';

function Header() {
  return (
    <header className="bg-white shadow">
      <div className="container mx-auto px-4 py-4">
        <a href="/" className="inline-block">
          <img 
            src={Logo} 
            alt="e-acte.ro" 
            className="h-12 w-auto"
          />
        </a>
      </div>
    </header>
  );
}
```

### CSS Background

```css
.logo {
  width: 180px;
  height: 62px;
  background: url('/assets/logo_full_horizontal_color.svg') no-repeat center;
  background-size: contain;
}
```

---

## 📧 Email Signature Template

### HTML Email Signature

```html
<table cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td style="padding-right: 15px; vertical-align: middle;">
      <img src="https://e-acte.ro/assets/logo_email_signature.png" 
           alt="e-acte.ro" 
           width="120" 
           height="40" 
           style="display: block; border: none;">
    </td>
    <td style="border-left: 2px solid #e2e8f0; padding-left: 15px;">
      <div style="font-family: Arial, sans-serif;">
        <strong style="font-size: 16px; color: #1e293b;">Nume Prenume</strong><br>
        <span style="font-size: 14px; color: #64748b;">Poziție | e-acte.ro</span><br>
        <a href="mailto:email@e-acte.ro" style="font-size: 14px; color: #3b82f6; text-decoration: none;">email@e-acte.ro</a><br>
        <span style="font-size: 13px; color: #94a3b8;">Tel: +40 XXX XXX XXX</span>
      </div>
    </td>
  </tr>
</table>
```

---

## 🎬 Animație Logo (Opțional)

### CSS Animation

```css
@keyframes planeTransform {
  0% {
    /* Document static */
    opacity: 0;
    transform: translateX(-20px);
  }
  30% {
    /* Document apare */
    opacity: 1;
    transform: translateX(0);
  }
  60% {
    /* Particule apar */
  }
  100% {
    /* Avion complet format */
  }
}

.logo-animated {
  animation: planeTransform 2s ease-out;
}
```

### Loading Screen

```html
<div class="loading-screen">
  <svg class="logo-animated" width="320" height="110">
    <!-- Include logo SVG -->
  </svg>
  <p>Se încarcă...</p>
</div>
```

---

## 📱 Favicon Implementation

### HTML Head

```html
<!-- Standard favicon -->
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">

<!-- Apple Touch Icon -->
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">

<!-- Android Chrome -->
<link rel="icon" type="image/png" sizes="192x192" href="/android-chrome-192x192.png">
<link rel="icon" type="image/png" sizes="512x512" href="/android-chrome-512x512.png">

<!-- Manifest -->
<link rel="manifest" href="/site.webmanifest">
```

### site.webmanifest

```json
{
  "name": "e-acte.ro",
  "short_name": "e-acte",
  "icons": [
    {
      "src": "/android-chrome-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/android-chrome-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ],
  "theme_color": "#3b82f6",
  "background_color": "#ffffff",
  "display": "standalone"
}
```

---

## 🖨️ Print Guidelines

### Business Card
- Logo: 25mm × 9mm
- Poziție: Față (sus stânga) sau Spate (centrat)
- Format: Vector (PDF sau EPS) pentru print profesional

### Letterhead
- Header: 40mm × 14mm (dreapta sus)
- Footer: Icon only 12mm × 12mm (centrat)
- Margin: 10mm de la marginile paginii

### Brochure/Flyer
- Cover: 50mm × 17mm
- Interior: 30mm × 10mm sau icon only
- Rezoluție: Vector sau 300 DPI minimum

---

## ✅ Checklist Pre-Launch

### Files Prepared
- [ ] SVG files optimized (clean code)
- [ ] PNG exports at 1x, 2x, 3x
- [ ] Favicon package complete (.ico, multiple sizes)
- [ ] App icons (iOS 180×180, Android 192×192, 512×512)
- [ ] Email signature PNG (120×40)
- [ ] Document templates with logo

### Testing
- [ ] Logo testat pe fundal alb
- [ ] Logo testat pe fundal negru
- [ ] Logo testat pe fundal colorat
- [ ] Logo testat pe imagine photo
- [ ] Scalare testată (16px to 2000px)
- [ ] Print test la dimensiuni reale
- [ ] Mobile devices (5+ different phones)
- [ ] Cross-browser (Chrome, Safari, Firefox, Edge)

### Implementation
- [ ] Favicon installed și functional
- [ ] Header logo on all pages
- [ ] Footer logo on all pages
- [ ] Email signatures updated
- [ ] Social media profiles updated
- [ ] Google My Business logo updated

---

## 🆘 Troubleshooting

**Q: Logo-ul apare pixelat pe retina displays**
A: Asigură-te că folosești SVG sau PNG @2x/@3x scale

**Q: Culorile arată diferit în print**
A: Folosește CMYK conversion pentru print profesional:
- Blue #3b82f6: C=84 M=58 Y=0 K=8
- Cyan #06b6d4: C=94 M=29 Y=0 K=9

**Q: Logo-ul e prea mare pentru header mobile**
A: Folosește `icon_square_color.svg` (40px) + text

**Q: Cum export SVG la PNG?**
A: Folosește tool-uri online (CloudConvert) sau:
```bash
# Cu Inkscape
inkscape logo.svg --export-png=logo.png --export-width=360

# Cu ImageMagick
convert -density 300 -background none logo.svg logo.png
```

---

## 📞 Support

Pentru întrebări despre utilizarea logo-ului:
- Email: brand@e-acte.ro
- Documentație: e-acte.ro/brand-assets

---

## 📄 Licență

© 2026 e-acte.ro. Toate drepturile rezervate.

Logo-ul și identitatea vizuală e-acte.ro sunt protejate prin lege. Utilizarea neautorizată sau modificarea logo-ului fără permisiune este interzisă.

---

**Versiune:** 1.0  
**Data:** Ianuarie 2026  
**Ultima actualizare:** 28.01.2026

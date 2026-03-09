# ALL GAS Solutions - Website

Website pentru ALL GAS Solutions SRL - Instalatii gaze naturale

## Deploy pe Netlify

1. **Conectați repo-ul Git la Netlify**
   - Accesați [Netlify](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Conectați-vă la GitHub/GitLab și selectați acest repo

2. **Setări automate**
   - Build command: (gol - nu e necesar)
   - Publish directory: `.`
   - Netlify va detecta automat că e un site static

3. **Deploy**
   - Site-ul va fi live instantaneu

## Comenzi locale

```bash
# Pornire server local
python -m http.server 3000
```

## Structura fișierelor

- `index.html` - Pagina principală
- `hero.jpg` - Imagine hero
- `desprenoi.jpg` - Imagine despre noi
- `decesanealegi.jpg` - Imagine de ce să ne alegi
- `racordare.jpg`, `verificari.jpg`, `interventii.jpg` - Imagini servicii
- `logo.png`, `skyro.png` - Logo-uri

## Tech Stack

- HTML5, CSS3 (variabile CSS, Flexbox, Media Queries)
- JavaScript (minimal)
- Fonturi: Barlow, Barlow Condensed (Google Fonts)

# Figma Export Guide

Deze HTML wireframes zijn geoptimaliseerd voor export naar Figma met plugins zoals **html.to.design** of **Anima**.

## Stappen om te exporteren naar Figma

### Optie 1: html.to.design (Aanbevolen)

1. **Open je browser** en ga naar een van de HTML-pagina's (bijv. `auth_login.html`, `klant_detail.html`)
2. **Ga naar** [https://html.to.design/](https://html.to.design/)
3. **Upload HTML-bestand** of **plak de URL** (als je de pagina lokaal host via Laragon)
4. De plugin converteert automatisch naar Figma-frames
5. **Importeer** het gegenereerde Figma-bestand in je workspace

**Tip:** Voor beste resultaten, host de pagina's via Laragon zodat CSS correct wordt geladen:
```powershell
# Start Laragon en open in browser:
http://localhost/lol/auth_login.html
```

### Optie 2: Figma Plugin "Anima"

1. Open Figma
2. Ga naar **Plugins** → **Find more plugins** → zoek **Anima**
3. Installeer de plugin
4. Upload HTML-bestanden of verwijs naar hosted URL
5. De plugin genereert automatisch Figma-componenten

### Optie 3: Handmatig kopiëren

1. Open HTML-pagina in Chrome/Edge
2. Gebruik browser developer tools om elementen te inspecteren
3. Screenshot maken en importeren in Figma als referentie
4. Handmatig frames en componenten opbouwen

## HTML-structuur voor Figma

Alle pagina's gebruiken:
- **Semantische HTML5** (header, main, section, nav)
- **CSS classes** voor consistente styling (`panel`, `card`, `placeholder`, `form`)
- **Data attributes** voor metadata (waar nodig)
- **Unieke IDs** op belangrijke secties

## Belangrijke bestanden

- `sitemap-wireframe.html` — Master overzicht van alle pagina's
- `assets/styles.css` — Globale stylesheet (wordt automatisch meegeïmporteerd)
- Individuele pagina's — elk met eigen header en layout

## Aanbevolen workflow

1. **Start met belangrijkste pagina's:**
   - `klant_detail.html`
   - `offerte_create.html`
   - `dashboard_sales.html`
   
2. **Export naar Figma** via html.to.design

3. **Creëer Figma components** van herbruikbare elementen (panels, cards, forms)

4. **Verfijn in Figma** met branding, kleuren, typografie

5. **Prototype flows** tussen pagina's bouwen

## Tips voor beste resultaten

- Zorg dat CSS correct laadt (gebruik lokale server via Laragon)
- Exporteer pagina's één voor één voor meer controle
- Gebruik de Figma Auto Layout feature om responsive gedrag te behouden
- Groepeer gerelateerde pagina's in Figma frames (bijv. alle "Offerte" pagina's samen)

## Problemen oplossen

**CSS laadt niet:** Zorg dat je via http://localhost toegang hebt (niet file://)

**Elementen missen:** Controleer of alle `assets/styles.css` correct is gelinkt

**Layout klopt niet:** Sommige plugins hebben moeite met CSS Grid/Flexbox—pas handmatig aan in Figma

---

Vragen? Zie [html.to.design documentatie](https://html.to.design/docs) voor meer details.

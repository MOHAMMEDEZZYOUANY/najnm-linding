# NAJM Landing — React Fundamentals

Landing page responsive réalisée avec React et Vite pour le Task 01 de React Fundamentals.

## Auteur et groupe

- Auteur : Haj Ezzyouany
- Groupe : G1 / G2 (à préciser)

## Aperçu

La page présente le sprint de formation NAJM : un hero, le programme en trois étapes, le projet React, un appel à l'action et un footer.

## Captures d'écran

Ajoutez vos captures après avoir lancé le projet :
- `docs/desktop.png` — capture à 1440 px de largeur.
- `docs/mobile.png` — capture à 390 px de largeur.

## Installation et lancement

```bash
npm install
npm run dev
```

## Vérification de production

```bash
npm run build
npm run preview
```

## Structure

```text
najm-landing/
├── docs/
│   ├── desktop.png
│   └── mobile.png
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── Program.jsx
│   │   ├── SectionTitle.jsx
│   │   ├── FeatureCard.jsx
│   │   ├── Project.jsx
│   │   ├── CTA.jsx
│   │   └── Footer.jsx
│   ├── data/
│   │   └── program.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Publication GitHub

Créez un dépôt public nommé `najm-landing`, puis :

```bash
git init
git add .
git commit -m "Initial NAJM landing page"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/najm-landing.git
git push -u origin main
```

Ne publiez pas `node_modules/` ni `dist/`. Vite les ignore via `.gitignore`.

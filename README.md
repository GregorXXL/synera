# SYNERA — PWA

## Comment déployer sur ton téléphone

### Option la plus simple — Netlify Drop (gratuit, 2 minutes)
1. Va sur https://app.netlify.com/drop
2. Glisse-dépose le dossier `synera_pwa` entier
3. Netlify te donne une URL https:// instantanément
4. Sur ton téléphone : ouvre l'URL → installe via le banner ou menu partage

### Option GitHub Pages (gratuit)
1. Crée un repo GitHub
2. Upload les fichiers du dossier
3. Active GitHub Pages dans Settings → Pages
4. URL: https://[tonuser].github.io/[repo]

### Pourquoi HTTPS est obligatoire
La caméra, le micro et le service worker nécessitent HTTPS.
Localhost fonctionne aussi pour les tests.

## Fichiers
- `index.html` — app complète (visage + corps + voix)
- `manifest.json` — config PWA (nom, icône, couleurs)
- `sw.js` — service worker (cache offline)
- `icon-192.png` / `icon-512.png` — icônes app

## Clé API
Entre ta clé Anthropic (sk-ant-...) dans le champ en haut.
Elle n'est jamais envoyée ailleurs qu'à api.anthropic.com.

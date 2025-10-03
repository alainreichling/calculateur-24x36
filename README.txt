# Calculateur 24x36 — PWA (Android WebAPK)

Cette archive contient une **appli web installable** (PWA). Sur Android/Chrome, elle peut s'installer comme une app et créer un **WebAPK** (icône + plein écran, offline).

## Utilisation
1. Déposez tous les fichiers **sur un hébergement** (GitHub Pages, Netlify, Vercel, OVH, etc.).
   - À défaut, ouvrez `index.html` en local (l'installation PWA complète nécessite un hébergement https).
2. Ouvrez l’URL dans **Chrome sur Android**.
3. Menu ⋮ → **Ajouter à l’écran d’accueil** → **Installer**.
   - Chrome créera un WebAPK. L’app sera disponible hors-ligne grâce au service worker.

### Orientation
Le manifeste est réglé sur **orientation: any** (mode libre).

## Fichiers
- `index.html` : l’application (v8)
- `manifest.webmanifest` : métadonnées PWA
- `service-worker.js` : cache offline
- `icons/` : icônes SVG

## Remarque
Pour une APK “native” hors Play Store, vous pouvez aussi utiliser le projet Android Studio fourni précédemment ou une chaîne CI (GitHub Actions) qui produit une APK signée. 

# Suivi Budget Mensuel

Application web (PWA) installable sur iPhone. Vos données de septembre et décembre 2026 sont déjà dedans.

## 1. Mettre sur GitHub
1. Sur github.com : **New repository** → nom `budget` → **Public** → Create.
2. **uploading an existing file** → glissez TOUS les fichiers de ce dossier (index.html, manifest.webmanifest, sw.js, icon-*.png, .nojekyll) → **Commit changes**.
3. **Settings → Pages** → Source : *Deploy from a branch* → Branch `main` / `(root)` → Save.
4. Après ~1 minute, l'adresse est : `https://VOTRE-PSEUDO.github.io/budget/`

## 2. Installer sur iPhone
1. Ouvrez l'adresse dans **Safari**.
2. Bouton **Partager** → **Sur l'écran d'accueil** → Ajouter.

## Données
Elles restent dans l'iPhone (aucun serveur). Safari et l'icône de l'écran d'accueil ont chacun leur stockage : saisissez vos données depuis l'icône.
Faites une sauvegarde régulière : touchez le nom du mois → **Exporter** (à enregistrer dans Fichiers ou iCloud). **Importer** la restaure.

## Mise à jour
Remplacez index.html sur GitHub ; l'app se met à jour au lancement suivant (avec réseau).

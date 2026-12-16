# MIRALE KIDS — gestion de magasin (PWA hors ligne)

Contenu : `index.html` (toute l'application), `sw.js` (hors ligne), `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
Données : stockées uniquement dans l'iPhone (IndexedDB). Aucun compte, aucun cloud.

## Installation (une seule fois, avec Internet)
Safari n'installe une PWA que depuis une adresse HTTPS. Il faut donc mettre ces fichiers en ligne UNE fois, sur un hébergement statique gratuit :
- Netlify Drop (app.netlify.com/drop) : glissez le dossier `mirale-kids` ; ou
- GitHub Pages / Cloudflare Pages.

Ensuite, sur l'iPhone :
1. Ouvrez l'adresse obtenue dans **Safari**.
2. Touchez **Partager** (carré avec flèche) → **Sur l'écran d'accueil** → **Ajouter**.
3. Ouvrez l'application **depuis l'icône** de l'écran d'accueil (pas depuis Safari) et attendez le chargement complet.
4. Test : mode avion, relancez l'icône : l'application doit fonctionner.

⚠️ Safari et l'icône de l'écran d'accueil ont des stockages séparés : saisissez vos données uniquement depuis l'icône.

## Règles de stock
- Stock unique ; toutes les opérations passent par un seul point de contrôle (pas de stock négatif).
- Commande « Nouvelle » ou « Confirmée » : stock inchangé. Passage à « En préparation » (ou Expédiée / Livrée / Pas encore livrée) : stock déduit une seule fois.
- « Annulée » après déduction : stock restitué. Une commande annulée n'est plus modifiable.
- Retour client et correction manuelle : via la fiche produit → « Ajuster » (motif obligatoire).

## Sauvegarde
Plus → Sauvegarde : exporte un fichier JSON (photos incluses). Enregistrez-le dans Fichiers/iCloud ou envoyez-le par e-mail. La restauration remplace toutes les données après confirmation. Sauvegardez au moins chaque semaine.

## Connexion (verrouillage local)
Au premier lancement, créez votre identifiant et votre mot de passe (stockés uniquement sur l'iPhone, mot de passe haché PBKDF2 + sel). Réglages : changer le mot de passe, verrouiller, verrouillage automatique. Il s'agit d'un verrou local, pas d'une authentification serveur. Si vous oubliez le mot de passe : « Mot de passe oublié ? » efface les données, puis restaurez votre sauvegarde.

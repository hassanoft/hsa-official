# HSA – Site vitrine

Site vitrine de **HSA**, une entreprise basée à Abidjan (Côte d’Ivoire) qui crée des logiciels en ligne (SaaS) et vend des produits digitaux pour l’Afrique francophone.

## Ce que contient le site

- **Accueil** : présentation de HSA et accès rapide aux deux offres.
- **Logiciel** : HSA PREDIC BOT, un bot de pronostics qui calcule les scores exacts de la mi-temps avec la méthode de Poisson, à partir des cotes.
- **Produits digitaux** : des guides PDF vendus par WhatsApp.
  - Vendre sur WhatsApp : 7 jours
  - Sortir de la mentalité de pauvreté : 21 jours
  - Mentalité de champion
- **À propos** : l’histoire et les infos clés de l’entreprise.
- **Contact** : bouton WhatsApp et lien GitHub.

## Technologies

- HTML, CSS et JavaScript simples, dans un seul fichier
- Aucune librairie à installer
- Polices Google Fonts : Bricolage Grotesque et Instrument Sans
- Affichage adapté au téléphone, avec mode clair et mode sombre automatiques

## Structure

```
.
├── index.html    # tout le site (HTML + CSS)
└── README.md
```

> Le fichier généré s’appelle `hsa-site-vitrine.html`. Renomme-le en `index.html` avant de le mettre en ligne.

## Lancer le site en local

1. Télécharge le fichier `index.html`.
2. Ouvre-le dans ton navigateur. Il n’y a rien d’autre à faire.

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt GitHub et ajoute `index.html` à la racine.
2. Va dans **Settings → Pages**.
3. Choisis la branche `main` et le dossier `/ (root)`, puis enregistre.
4. Après une ou deux minutes, le site est disponible sur `https://<ton-utilisateur>.github.io/<nom-du-depot>/`.

Le site marche aussi sur Render (Static Site), Vercel ou Netlify.

## À personnaliser

| Élément | Où le changer |
| --- | --- |
| Numéro WhatsApp | Lien `https://wa.me/225XXXXXXXXXX` dans la section `#contact` |
| Couleurs | Variables CSS au début du fichier (`--accent`, `--brand`, `--bg`…) |
| Textes et produits | Les sections `#logiciels` et `#produits` |
| Prix des guides | À ajouter dans les cartes de la section `#produits` |

## Contact

- WhatsApp : à renseigner
- GitHub : [hassanoft](https://github.com/hassanoft)

© 2026 HSA, Abidjan

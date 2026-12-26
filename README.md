# Velpera — site de l'agence

Site vitrine de **Velpera**, studio web à Ouagadougou (Burkina Faso) : sites vitrines, boutiques en ligne, réservation et applications sur mesure.

- Site en ligne : https://hyffrakabore08-ctrl.github.io/velpera/
- WhatsApp : +226 46 87 24 00 — https://wa.me/22646872400
- E-mail : velpera.contact@gmail.com

## Structure

```
index.html              Site de l'agence (page unique, sans dépendance de build)
assets/                 Logo (lockup, monogramme), favicon
demos/
  hotel/index.html      Maquette « Résidence Sya » — chambres + réservation calculée → WhatsApp
  restaurant/index.html Maquette « Maquis Le Baobab » — menu, panier → commande WhatsApp, réservation
  boutique/index.html   Maquette « Nafa Store » — catalogue filtrable, panier → commande WhatsApp
```

## Maquettes prospects (Vague 1, non listées sur le site)

```
prospects/
  p001-hotel-sana/       Hôtel Sana — Cissin, Ouagadougou
  p002-hotel-azur/       Hôtel Azur — Sandogo, Ouagadougou
  p013-le-fromager/      Le Fromager — Zogona, Ouagadougou
  p014-aboussouan/       Aboussouan — Ouaga 2000
  p024-liza-food/        Liza Food — Liza Mall, Koulouba

# Vague 2 (13 pages, générées par tools/build_vague2.py)
  p004-la-rose-des-sables/  p015-la-perle/       p016-terra-nostra/
  p017-new-monopol/         p018-iroko/          p019-chez-mme-sall/
  p020-eldorado/            p021-cafe-du-bois/   p022-cafe-safir/
  p023-amicha-tacos/        p025-naama-grill/    p026-delicity/
  p027-bistrot-ouagalais/
```

Pages `noindex`, sans lien depuis l'accueil : elles sont envoyées uniquement aux prospects concernés.

## Principes

- **Aucune étape de build** : HTML, CSS et JavaScript natifs. Un fichier = une page.
- **Léger par choix** : pas de bibliothèque CSS/JS externe, images en SVG ou PNG optimisés, pensé pour la 3G.
- **Fonctions réelles** : chaque bouton fait ce qu'il annonce (liens `wa.me`, formulaires qui composent un message WhatsApp, panier avec `localStorage`, calcul de séjour).
- **Honnête** : les trois maquettes sont des commerces fictifs, signalées comme telles. Les prix affichés sont ceux de la grille Velpera.

## Prévisualiser en local

Ouvrir `index.html` dans un navigateur, ou :

```bash
python -m http.server 8080
# http://localhost:8080
```

## Déploiement

GitHub Pages, branche `main`, racine du dépôt. Aucune action GitHub nécessaire : le site est statique.

## Ancien site

L'ancien site « Hammer » (dépôt `DevStudio`) est remplacé par cette version. L'historique Git est conservé.

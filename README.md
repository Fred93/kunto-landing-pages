# Kunto — Landing pages

> Une série de **6 landing pages** conçues et développées pour [Kunto](https://kunto.fr), plateforme française de **sport-santé et nutrition adaptée** (activité physique adaptée, nutrition, accompagnement humain). Toutes sont **en production**, intégrées dans un WordPress + Salient + WPBakery, et servies dans le cadre de campagnes B2B (hôpitaux, laboratoires, associations, entreprises) et B2C.

---

## Aperçu

| # | Landing page | Cible | URL en production |
|---|---|---|---|
| 1 | **SEEPH / Mois du Handicap** | Entreprises · politique inclusion | [kunto.fr/mois-du-handicap](https://kunto.fr/mois-du-handicap/) |
| 2 | **Octobre Rose** | Entreprises · prévention cancer du sein | [kunto.fr/octobre-rose](https://kunto.fr/octobre-rose/) |
| 3 | **Oncologie · Hôpitaux, CHU & Cliniques** | Directions médicales et soignantes | [kunto.fr/oncologie-hopitaux](https://kunto.fr/oncologie-hopitaux/) |
| 4 | **Oncologie · Laboratoires pharmaceutiques** | Patient Support Programs (PSP) | [kunto.fr/oncologie-laboratoires](https://kunto.fr/oncologie-laboratoires/) |
| 5 | **Oncologie · Associations de patients** | Associations et partenaires | [kunto.fr/oncologie-associations](https://kunto.fr/oncologie-associations/) |
| 6 | **BtoC · Grand public** | Particuliers (application mobile) | *En pré-production (draft privé)* |

---

## Captures

### 1. SEEPH · Mois du Handicap

![LP SEEPH](screenshots/01-lp-seeph.png)

### 2. Octobre Rose

![LP Octobre Rose](screenshots/02-lp-octobre-rose.png)

### 3. Oncologie · Hôpitaux

![LP Hôpitaux](screenshots/03-lp-hopitaux.png)

### 4. Oncologie · Laboratoires

![LP Laboratoires](screenshots/04-lp-laboratoire.png)

### 5. Oncologie · Associations

![LP Associations](screenshots/05-lp-associations.png)

### 6. BtoC · Grand public *(draft)*

![LP BtoC](screenshots/06-lp-btoc.png)

---

## Ce qu'on trouve dans chaque LP

Toutes les landing pages sont construites en **HTML/CSS vanilla + JavaScript vanilla**, sans framework front, avec une attention particulière à la performance, l'accessibilité, la sobriété visuelle et le respect de la charte Kunto.

Éléments récurrents :

- **Hero** avec H1 éditorial, sous-titre pédagogique, CTA principal et mockup produit détouré
- **Bandeau de logos partenaires** (`marquee` CSS infinie, format standardisé 60×40 px)
- **Section « bénéfices »** avec 4 icônes SVG codées à la main
- **Friction pédagogique** (« Même patient, pas le même jour ») pour illustrer l'adaptativité
- **Section solution** (4 cartes) : rigueur médicale · personnalisation · accompagnement · suivi
- **Preuve patient** : vidéo témoignage réel + citation verbatim
- **Contact bimodal** : agenda Microsoft Bookings (prise de RDV directe) + formulaire de lead
- **Footer sombre unifié** (logo, mentions légales, copyright)

Chaque LP est **autonome** : un seul fichier HTML avec le CSS et le JS inline, prêt à être injecté dans WordPress via le shortcode `[vc_raw_html]` de WPBakery.

---

## Stack technique

| Domaine | Outil |
|---|---|
| Front | HTML5, CSS3 (variables, `clamp()`, `grid`, `flex`), JavaScript ES6+ vanilla |
| Design system | Charte Kunto (palette encre `#152050`, orange `#EF7454`, rose `#E24C89`), Open Sans + Georgia serif pour les citations |
| CMS | WordPress (kunto.fr), thème parent Salient, page builder WPBakery |
| Formulaires | Endpoint REST WordPress custom (`POST /wp-json/kunto/v1/lead`) |
| CRM & emailing | Brevo (ex-Sendinblue) — listes dédiées par LP, attributs contact personnalisés |
| Analytics | Brevo tracker (client_key public), event tracking sur clics CTA et prises de RDV |
| Prise de RDV | Microsoft Bookings (agenda embarqué + lien externe) |
| Performance | LiteSpeed Cache (Hostinger), images optimisées, aucun JS bloquant |

---

## Points d'attention et bonnes pratiques appliquées

**Accessibilité**
- Contraste AA/AAA sur tous les textes
- `<label>` liés à chaque input, `aria-required`, `aria-label`
- Focus visible sur tous les éléments interactifs
- Structure sémantique (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`)
- Skip-link « Passer au contenu principal »

**Performance**
- Un seul fichier HTML par LP (pas de dépendance externe front)
- Aucun framework CSS (pas de Tailwind/Bootstrap → payload minimal)
- Images `loading="lazy"` sur tout ce qui est sous la ligne de flottaison
- Fonts système + Georgia (aucun chargement Google Fonts qui bloque le render)

**SEO**
- H1 unique et éditorial, hiérarchie H2/H3 propre
- `<title>` et `<meta description>` optimisés par LP
- Alt text sur toutes les images significatives
- URLs propres (`/oncologie-hopitaux/`, `/octobre-rose/`, etc.)

**Conversion**
- CTA principal dupliqué (hero + mid-page + section contact)
- Ancres internes (`#form`) avec `scroll-margin-top` pour compenser la sticky nav
- Prise de RDV directe (calendly-like) + formulaire — la conversion la plus haute (RDV) est mise en avant
- Honeypot antispam sur tous les formulaires (pas de reCAPTCHA → 0 friction utilisateur)
- Téléphone obligatoire avec validation côté serveur (HTTP 422 si vide)

**Routage lead multi-LP**
- Un seul endpoint `/kunto/v1/lead` pour toutes les LP
- Table de routage côté serveur (WordPress snippet) qui aiguille chaque lead vers la bonne liste Brevo, ajoute les bons attributs contact, et envoie une notif interne + un accusé de réception branded au visiteur

---

## Structure du dépôt

```
kunto-landing-pages/
├── 01-lp-seeph.html            # LP #1 · SEEPH / Mois du Handicap
├── 02-lp-octobre-rose.html     # LP #2 · Octobre Rose
├── 03-lp-hopitaux.html         # LP #3 · Oncologie / Hôpitaux
├── 04-lp-laboratoire.html      # LP #4 · Oncologie / Laboratoires
├── 05-lp-associations.html     # LP #5 · Oncologie / Associations
├── 06-lp-btoc.html             # LP #6 · BtoC / Grand public
├── assets/
│   ├── logos/                  # Logos partenaires (Institut Curie, Léon Bérard, Unicancer…)
│   └── mockup-oncologie-hero.png
├── screenshots/                # Captures d'écran des LP en production
└── README.md
```

---

## À propos

Landing pages conçues, développées et livrées par **Frédéric Tétard** — Product Manager & Growth chez Kunto — en collaboration avec l'équipe éditoriale et médicale.

Les LP sont pensées pour être :
- **Rapides à livrer** (base HTML autonome, on itère sur un fichier unique)
- **Simples à maintenir** (aucun framework, aucun build)
- **Faciles à dupliquer** (structure standardisée, on décline en 3-4 heures)
- **Robustes en prod** (fallback local des assets, honeypot antispam, validation serveur)

---

## Licence

Le code est publié à des fins de **portfolio** et de démonstration.

Les marques, logos, contenus éditoriaux, photos et vidéos de témoignages sont **© Kunto SAS et leurs ayants droit respectifs** (Centre Léon Bérard, Institut Curie, Unicancer, Patients en réseau, AF3M, IUCT Oncopole, GEFLUC France, Maison Sport-Santé, etc.). Aucune réutilisation commerciale ne peut être faite sans autorisation écrite préalable.

Le code HTML/CSS/JavaScript, la structure et les patterns d'intégration peuvent être **réutilisés librement** à des fins d'apprentissage, d'inspiration ou de portfolio.

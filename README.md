JAMstack E-commerce (VAR-X)

Boutique en ligne de vêtements pour développeurs (t-shirts, casquettes, sweats), construite avec l'architecture JAMstack :

un frontend statique React / Gatsby,
un backend headless Strapi (API REST et GraphQL),
des services externes : Stripe (paiement), SendGrid (e-mails), AWS S3 (images).

Le projet s'inspire du cours Udemy de Zachary Reece (jamstack-course).

Fonctionnalités
Catalogue : pages générées statiquement par catégorie et par produit, avec variantes (taille, couleur, style, prix, images).
Filtres, tri et vues : filtres par taille, style et couleur, tri, affichage en liste ou en grille, aperçu rapide.
Fiche produit : galerie d'images, avis et notes, produits récemment consultés.
Authentification : inscription, connexion, réinitialisation du mot de passe, connexion Facebook.
Panier et paiement : tunnel de commande (informations, livraison, facturation, confirmation) avec Stripe, puis page de remerciement.
Espace compte : détails du profil, adresses, moyens de paiement, historique et détail des commandes, favoris.
Abonnements : livraison récurrente d'un produit, avec une tâche planifiée (cron) quotidienne à 8 h côté backend.
SEO et PWA : sitemap, robots.txt, manifest et mode hors ligne.
Technologies
Partie	Outils
Frontend	React 16, Gatsby 2, Material-UI 4, Apollo Client (GraphQL), react-spring, Stripe.js, Axios
Backend	Strapi 3.1.4, MongoDB (Mongoose), GraphQL, Stripe, SendGrid, AWS S3
Structure du projet
jamstack-ecommerce/
├── backend/                 # API Strapi
│   ├── api/                 # category, product, variant, review, favorite, order, subscription
│   ├── config/              # base de données, serveur, plugins, cron
│   └── extensions/          # extension du plugin users-permissions
└── frontend/                # Site Gatsby
    ├── gatsby-config.js     # Plugins et métadonnées
    ├── gatsby-node.js       # Création des pages de catégories et de produits
    └── src/
        ├── apollo/          # Client et requêtes GraphQL
        ├── components/      # auth, cart, product-list, product-detail, settings, ui, home
        ├── contexts/        # États partagés (utilisateur, panier, favoris...)
        ├── pages/           # index, cart, account, contact, 404
        └── templates/       # ProductList, ProductDetail
Prérequis
Node.js (version compatible avec Gatsby 2 et Strapi 3, par exemple Node 12 ou 14)
Une base MongoDB (par exemple MongoDB Atlas)
Un compte Stripe (clés de test)
Optionnel : un compte SendGrid et un bucket AWS S3
Installation
bash
git clone https://github.com/alaeddinebelhadjamor/jamstack-ecommerce.git
cd jamstack-ecommerce/jamstack-ecommerce
1. Backend (Strapi)

Créez un fichier backend/.env :

env
DATABASE_URI=mongodb+srv://<utilisateur>:<mot_de_passe>@<cluster>/<base>
JWT_SECRET=<une_chaine_aleatoire>
ADMIN_JWT_SECRET=<une_autre_chaine_aleatoire>
STRIPE_SK=<cle_secrete_stripe>
SENDGRID_API_KEY=<cle_sendgrid>
AWS_ACCESS_KEY_ID=<...>
AWS_ACCESS_SECRET=<...>
AWS_REGION=<...>
AWS_BUCKET_NAME=<...>

Puis :

bash
cd backend
npm install
npm run develop

L'administration Strapi est disponible sur http://localhost:1337/admin. Créez le premier administrateur, puis ajoutez des catégories, produits et variantes, et configurez les permissions du rôle « Public » (lecture des produits, catégories et variantes).

2. Frontend (Gatsby)

Créez un fichier frontend/.env (ou .env.development) :

env
GATSBY_STRAPI_URL=http://localhost:1337
GATSBY_STRIPE_PK=<cle_publique_stripe>

Puis :

bash
cd frontend
npm install
npm run develop

Le site est disponible sur http://localhost:8000. Le backend doit être lancé avant, car Gatsby récupère les produits et les catégories au démarrage.

Scripts

Backend

Commande	Rôle
npm run develop	Lance Strapi avec rechargement automatique
npm run start	Lance Strapi en production
npm run build	Construit l'interface d'administration

Frontend

Commande	Rôle
npm run develop	Serveur de développement
npm run build	Génère le site statique
npm run serve	Sert le site construit
npm run clean	Vide le cache Gatsby
npm run format	Formate le code avec Prettier
Variables d'environnement
Variable	Où	Usage
GATSBY_STRAPI_URL	Frontend	Adresse de l'API Strapi
GATSBY_STRIPE_PK	Frontend	Clé publique Stripe
DATABASE_URI	Backend	Connexion MongoDB
JWT_SECRET, ADMIN_JWT_SECRET	Backend	Secrets d'authentification
STRIPE_SK	Backend	Clé secrète Stripe
SENDGRID_API_KEY	Backend	Envoi d'e-mails
AWS_*	Backend	Stockage des images sur S3
HOST, PORT, URL	Backend	Réseau (valeurs par défaut : 0.0.0.0, 1337, http://localhost)
Points d'attention
Ne publiez jamais vos clés (Stripe, AWS, SendGrid) ni votre fichier .env.
backend/config/server.js contient une valeur par défaut pour ADMIN_JWT_SECRET : définissez toujours votre propre secret en production.
gatsby-config.js et gatsby-plugin-manifest utilisent encore l'adresse formstorm.design, le nom « VAR-X » et l'e-mail du cours : à adapter à votre projet.
Les fichiers README.md du frontend et du backend sont ceux générés par défaut par Gatsby et Strapi.
Le script npm test du frontend n'est pas configuré : aucun test n'est fourni.
Les dépendances (Gatsby 2, Strapi 3.1) sont anciennes : prévoyez une mise à jour avant une mise en production.
Licence

Le frontend est sous licence 0BSD et le backend sous licence MIT. Projet à but pédagogique, basé sur le cours de Zachary Reece.

# Le Hub des Prospectus - Blog Statique

## Description

Ceci est un blog statique propre, réactif et optimisé pour le SEO, construit avec du HTML et CSS purs. Le blog sert de centre de contenu pour le site web principal, [cataloguethisweek.com](https://cataloguethisweek.com/), fournissant des conseils d'achat, des stratégies d'économie et des guides approfondis liés aux prospectus hebdomadaires des supermarchés du monde entier.

Le projet est conçu pour être léger, rapide et facile à maintenir, sans dépendre de JavaScript ou de frameworks externes. Le thème actuel est "Tech / Futuristic" avec un ton de voix et un contenu en français.

## Fonctionnalités

-   **Entièrement Réactif :** Conception mobile-first qui s'affiche parfaitement sur tous les appareils.
-   **Tech & Futuriste :** Un design sombre et moderne avec des accents néon qui se concentre sur la lisibilité du contenu.
-   **Optimisé pour le SEO :** Utilise des balises HTML sémantiques (`<article>`, `<nav>`, `<aside>`), une structure de titres appropriée et des balises méta pour chaque page afin d'assurer une bonne visibilité sur les moteurs de recherche.
-   **HTML & CSS Purs :** Pas de JavaScript, garantissant des temps de chargement rapides et de la simplicité.
-   **Interface Utilisateur Cohérente :** Une navigation, une mise en page et un pied de page unifiés sur toutes les pages.

## Structure des Fichiers

-   `index.html`: La page d'accueil principale du blog.
-   `styles.css`: Un seul fichier CSS contenant tous les styles pour l'ensemble du site.
-   `offers.html`: Une sous-page qui donne un aperçu des offres disponibles sur le site principal.
-   `about.html`: Une sous-page décrivant la mission de cataloguethisweek.com.
-   `contact.html`: Une sous-page avec les informations de contact.
-   `*.html` (par exemple, `us-aldi-ad.html`): Pages d'articles individuelles. Chaque page est un fichier HTML autonome.

## Comment Ajouter un Nouvel Article

1.  **Créer un Nouveau Fichier HTML :** Copiez un fichier d'article existant (par exemple, `us-aldi-ad.html`) pour l'utiliser comme modèle. Nommez-le de manière descriptive (par exemple, `pays-magasin-sujet.html`).
2.  **Mettre à Jour les Métadonnées :** Modifiez le `<title>`, `<meta name="description">` et `<meta name="keywords">` dans la section `<head>` pour qu'ils correspondent au contenu du nouvel article.
3.  **Mettre à Jour l'En-tête de l'Article :** Changez le titre `<h1>` et le paragraphe `.article-meta` (date de publication, lien de catégorie).
4.  **Rédiger le Contenu :** Remplacez le contenu dans la div `.article-content` par votre nouvel article. Utilisez les balises `<h2>`, `<h3>`, `<p>`, `<ul>`, et `<ol>` pour la structure.
5.  **Mettre à Jour le CTA :** Modifiez le lien et le texte dans la section `.cta-section` pour pointer vers la page pertinente sur cataloguethisweek.com.
6.  **Mettre à Jour les Barres Latérales :** Pour améliorer le maillage interne, ouvrez toutes les autres pages d'articles et ajoutez un lien vers votre nouvel article dans le widget "Analyses Connexes" de la barre latérale (`<aside>`).
7.  **Lien depuis la Page d'Accueil :** Ouvrez `index.html` et ajoutez un nouveau bloc `<article class="article-card">` dans la section `.articles-grid`, en le liant à votre nouveau fichier HTML.

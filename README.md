# Publier la page Trapped Client

Ce dossier est indépendant du projet et fonctionne avec GitHub Pages gratuit. Le site et la politique de confidentialité sont en anglais. La page présente une RC 1.0 privée, gratuite et non commerciale. Les captures sont des images de recette. Les fichiers d’origine du jeu, le code du client, les binaires et les clés restent en dehors de ce dossier.

## Aperçu local

Ouvre `index.html` dans le navigateur. La politique de confidentialité se trouve dans `privacy/index.html`. Pour prévisualiser les URL de dossiers comme sur GitHub Pages, utilise un serveur HTTP local. Depuis ce dossier, avec Python déjà installé, exécute `python -m http.server 8080 --bind 127.0.0.1`, puis ouvre `http://127.0.0.1:8080/`.

## GitHub Pages

1. Crée un **nouveau dépôt public distinct** nommé `trapped-client-site`. Laisse le dépôt principal et le code du client dans leurs emplacements habituels.
2. Dépose `index.html`, `styles.css`, `.nojekyll`, `assets/` et `privacy/` **à la racine** de la branche `main`. Garde la structure des dossiers. Ce README est facultatif. Si le formulaire de téléversement masque le fichier `.nojekyll`, crée-le directement à la racine avec **Add file → Create new file**. Si tu utilises Git en local et souhaites masquer ton e-mail privé de commit, utilise l’adresse `noreply` fournie par GitHub pour ce dépôt.
3. Dans **Settings → Pages**, sous **Build and deployment**, sélectionne **Deploy from a branch**, puis **main** et **/(root)**. Enregistre. Le dépôt public permet d’utiliser GitHub Pages avec GitHub Free. Aucun domaine personnalisé n’est requis.
4. Recopie l’URL HTTPS affichée dans **Settings → Pages**. Pour un dépôt projet, elle ressemble à `https://TON-COMPTE.github.io/trapped-client-site/`. Ouvre-la dans une fenêtre privée, vérifie les captures et le lien **Privacy**, puis contrôle que le contact ouvre bien l’adresse du projet. Utilise cette URL HTTPS publique dans le champ **Associated website or domain** de la demande Mojang.

[Documentation GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Directives Minecraft](https://www.minecraft.net/en-us/usage-guidelines)

## Ajouter le trailer

Dans `index.html`, remplace le contenu du bloc `.trailer` par un lecteur vidéo HTML. Garde `poster="./assets/trailer-poster.webp"`, ajoute `controls` et `preload="none"`, puis référence un MP4 publié avec l’autorisation requise. Ajoute des sous-titres WebVTT si la vidéo comporte une voix. Vérifie le poids du fichier avant de publier. Si tu choisis un hébergeur vidéo tiers, utilise un lien explicite ou mets à jour la politique de confidentialité avant d’intégrer un lecteur qui contacte cet hébergeur.

## Captures et identité

- Les deux paysages et le menu des modules ont été capturés sur le moteur natif RC1 dans un monde de recette sur boucle locale.
- La capture launcher montre une version d’essai antérieure, avec des données de démonstration fictives. Les textes de la page décrivent la RC1.
- Les captures ont seulement été encodées en WebP pour le site. Aucun visuel généré n’a été ajouté.
- Le logo Trapped et la palette Eclipse proviennent de l’identité existante du projet. La police Manrope est fournie localement sous SIL Open Font License.

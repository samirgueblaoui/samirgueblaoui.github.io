# Page personnelle — Samir Gueblaoui

Page statique consacrée aux projets et travaux mathématiques de Samir Gueblaoui.
HTML et CSS uniquement : aucune dépendance, aucun JavaScript, aucune étape de compilation.

## Aperçu local

Ouvrir `index.html` dans un navigateur, ou lancer depuis ce dossier :

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Puis ouvrir <http://127.0.0.1:8000>.

## Contenu

- `index.html` : présentation, liste des cinq projets et coordonnées.
- `style.css` : typographie, mise en page, styles mobiles et impression.
- `fonts/` : polices Latin Modern au format WOFF2, provenance et licences.
- `favicon.svg` : icône du site.
- `sitemap.xml` et `robots.txt` : référencement de la page principale.
- `CNAME` et `.nojekyll` : configuration de l’hébergement GitHub Pages.

Les liens GitHub reprennent ceux des projets existants. La formule est écrite en
MathML natif, sans bibliothèque distante. Le texte utilise Latin Modern Roman,
issue de Computer Modern, et la formule utilise Latin Modern Math. Les polices
sont servies par le site, sans service tiers. Leurs fichiers WOFF2 sont déjà
fournis : aucune conversion ni installation n’est nécessaire pour publier.

Pour ajouter un projet, insérer un élément `li` contenant un `article` dans la
liste `.projects`, avec un titre, une description des méthodes et le lien du dépôt.
N’ajouter un lien de rapport ou de démonstration que si le document existe.

## Publication

L’hébergement existant utilise GitHub Pages, depuis la branche `main` à la racine
du dépôt `samirgueblaoui.github.io`. Le domaine `samirgueblaoui.fr` est conservé
via le fichier `CNAME`. Les fichiers sont servis directement, sans build.

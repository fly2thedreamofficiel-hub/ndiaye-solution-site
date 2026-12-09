# Pages publiques pour Google

Pages publiées sur GitHub Pages (dépôt public séparé `fly2thedreamofficiel-hub/ndiaye-solution-site`) :
https://fly2thedreamofficiel-hub.github.io/ndiaye-solution-site/

Elles sont exigées par Google pour passer l'app OAuth « en production » (page d'accueil, règles de
confidentialité, conditions d'utilisation, domaine autorisé `fly2thedreamofficiel-hub.github.io`).

Publier une modification (depuis la racine du dépôt principal) :

    git subtree split --prefix site-google -b site-pages
    git push site site-pages:main

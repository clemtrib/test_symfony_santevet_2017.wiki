_Technologies acceptées : Framework Symfony2 ou 3, Doctrine, MySQL/MariaDB_

_Technologies recommandées : PHP5 ou 7._

Récupérer dynamiquement la liste des 100 premiers résultats de la catégorie "Animaux" en "Rhône-Alpes"
sur leboncoin.fr, avec les informations suivantes : titre, lieu, prix. Affichage "brut" (shell) ou page html simple.

Stocker cette liste dans une base de données et les mapper via un ORM.

Depuis cette base de données :
 * Afficher cette liste par ordre de prix, avec ceux sans tarif spécifié à la fin.
 * Permet une recherche par titre.
 * Permettre de filtrer par prix minimum & maximum.
Utiliser la gestion des formulaires proposés par Symfony.

A partir de ce qui a été fait précédemment, développer une interface html user-friendly permettant
d'exploiter les différentes données.
Possibilité d'utiliser JS/jQuery, pas de thème html/css, à part Bootstrap si besoin.

Mettre en place un système de redirection vers la fiche sur leboncoin.fr en comptabilisant le
nombre de clics uniques (si un visiteur clique plusieurs fois sur la même fiche, ce même visiteur ne
sera comptabilisé qu'une seule fois).
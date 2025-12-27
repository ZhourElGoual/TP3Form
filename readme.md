Dans ce TP:
j’ai adapté une page HTML fournie pour la transformer en page Symfony en utilisant Twig et les Form Types.

J’ai d’abord configuré un layout global (base.html.twig) et intégré Bootstrap 5.3 via CDN pour le style.

La page produit a été recréée sous forme de vue Twig (product/show.html.twig) en suivant fidèlement la structure HTML et les classes Bootstrap.

Le formulaire HTML a été converti en formulaire Symfony via un Form Type (ProductType), avec les champs quantité et couleur, ainsi qu’un bouton de soumission.

Enfin, j’ai un contrôleur (ProductController) qui affiche la page produit et prend en charge la gestion du formulaire.

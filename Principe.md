# Principe

## Qu’est-ce que c’est ?
Le Décorateur est un patron de conception structurel qui permet d’enrichir dynamiquement un objet avec de nouvelles fonctionnalités sans modifier son code source ni celui de ses classes parentes.
Au lieu d’étendre une classe existante par héritage, ce modèle repose sur une approche de composition : on entoure l’objet initial d’un ou plusieurs « décorateurs » qui implémentent la même interface et interceptent les appels pour y ajouter du comportement supplémentaire.

Cette approche permet donc de personnaliser le fonctionnement d’un objet de manière flexible, en empilant plusieurs couches de décorateurs qui coopèrent entre elles.

## Pourquoi l’utiliser ?
1. Flexibilité : Les comportements peuvent être ajoutés, retirés ou combinés à la volée, sans impacter la structure du code existant.
2. Respect du principe Ouvert / Fermé : Le code du composant reste fermé à la modification mais ouvert à l’extension, ce qui améliore la maintenabilité.
3. Réduction de la complexité hiérarchique : En remplaçant une prolifération de sous-classes spécialisées, le Décorateur limite la taille et la rigidité de l’arborescence de classes.

## En résumé
Le Décorateur introduit une manière élégante de faire évoluer un objet sans le réécrire. Il favorise la modularité, la réutilisation et la combinaison fluide de comportements, tout en conservant une structure orientée objet claire et cohérente.

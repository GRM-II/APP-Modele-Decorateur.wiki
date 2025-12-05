## Qui a Inventé le modèle de conception Décorateur ?

Ce modèle n'a pas été inventé par une seule personne, mais il a été popularisé et mis en forme par quatre experts en programmation mondialement reconnus sous le nom de **Gang of Four (GoF)** :

* **Erich Gamma**
* **Richard Helm**
* **Ralph Johnson**
* **John Vlissides**

En **1994**, ils ont publié le livre **"Design Patterns: Elements of Reusable Object-Oriented Software"**. Ce livre est devenu le **catalogue des meilleures solutions** aux problèmes de conception logicielle récurrents. Le Décorateur en faisait partie.

---

## Quel était le Problème Résolu ?

Avant le Décorateur, l'ajout de fonctionnalités à un objet se faisait principalement par l'**héritage** (créer une sous-classe). Cette approche avait deux gros défauts :

### Le Problème de l'Héritage Statique (La "Mauvaise" Solution) :

* **L'Explosion des Classes :** Si vous vouliez toutes les combinaisons possibles (par exemple, un sandwich avec fromage, puis un sandwich avec jambon, puis un sandwich avec fromage *et* jambon), vous deviez créer des **centaines de sous-classes**. C'était un cauchemar à gérer.
* **C'était Statique :** Les fonctionnalités étaient fixées dès le début. Vous ne pouviez pas ajouter un accessoire *après* que l'objet ait été construit.

### La Solution du Décorateur (La "Bonne" Solution) :

Le Décorateur dit : **"Arrêtez de créer de nouvelles classes ! Nous allons plutôt envelopper l'objet de base."**

* **Comment ça Marche ?** Au lieu d'hériter, vous **enveloppez** l'objet initial (le "noyau") dans un ou plusieurs petits objets *Décorateurs* (les "accessoires").
* C'est comme s'habiller par couches : vous commencez avec le T-shirt (l'objet de base), puis vous mettez un pull (le premier Décorateur), puis un manteau (le deuxième Décorateur). Chaque couche ajoute une nouvelle responsabilité (une nouvelle fonctionnalité) **dynamiquement**, sans modifier le T-shirt original.

C'est le principe de la **Composition** (assembler des objets) sur l'Héritage, offrant une **flexibilité** totale !

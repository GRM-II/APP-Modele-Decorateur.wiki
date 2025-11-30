# Pour mieux comprendre voici un exemple concret 

Nous allons concevoir une application qui permet de gérer la vente de desserts. Celle-ci doit permettre d’afficher dans la console le nom complet du dessert choisi et son prix. Les clients ont le choix entre deux desserts : crêpe ou gaufre. Sur chaque dessert ils peuvent ajouter un nombre quelconque d’ingrédients afin de faire leurs propres assortiments. 

Voila comment grâce au modèle Décorateur, on pourrait organiser notre code : 

<div align="center">
<img width="354" height="320" alt="image" src="https://github.com/user-attachments/assets/3ba3c495-8b15-4a10-933e-2996aa7f1e53" />
</div>

Dans cette exemple précis, le modèle Décorateur a comme avantages : 

* Avoir peut de class 
* A une composition facile a mettre 
* Possibilité d'evolutions du code sans problème (ajout de nouvelle fonction, ect....) 

Par contre, il a égalements des points négatifs a utiliser ce modèle pour cette exemle, comme par exemple : 

* La multiplicité des objets qu’il faut créer pour l’utiliser.

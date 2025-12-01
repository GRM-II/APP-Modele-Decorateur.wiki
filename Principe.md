# Principe du Modèle Décorateur

Le modèle Décorateur est un patron de conception structurel qui permet d'ajouter des responsabilités à un objet de manière dynamique, sans modifier sa structure de classes existantes. Il suit le principe ouvert/fermé d'OOP, favorisant l'extension sans altération du code original. Ce pattern est particulièrement utile en programmation orientée objet pour éviter la prolifération de sous-classes.

## Définition et Objectif

Le Décorateur étend les fonctionnalités d'un objet en l'enveloppant dans une classe qui implémente la même interface, ajoutant ainsi des comportements supplémentaires de façon transparente. Contrairement à l'héritage, qui est statique, le Décorateur permet une composition flexible au runtime. Par exemple, en Java ou C++, il sert à ajouter des features comme la journalisation ou la compression sans recoder la classe de base.

## Structure du Pattern

Le pattern repose sur quatre composants principaux :
- **Composant** : Une interface ou classe abstraite définissant les méthodes à décorer.
- **Implémentation concrète** : La classe de base qui fournit le comportement initial.
- **Décorateur abstrait** : Une classe qui implémente le Composant et maintient une référence à un objet Composant.
- **Décorateur concret** : Des classes spécifiques qui ajoutent des fonctionnalités avant ou après l'appel au composant sous-jacent.

Cette structure forme une chaîne de décorateurs, où chaque niveau appelle le suivant, permettant une superposition modulaire de comportements.

## Exemple d'Implémentation

Considérons un exemple simple en Java pour une interface `Boisson` avec une méthode `getDescription()` et `cout()`. Une implémentation de base comme `Cafe` retourne "Café" pour 2€. Un décorateur `Lait` ajoute " avec lait" et 0.5€ au coût en enveloppant l'objet original. Cela évite d'avoir des sous-classes comme `CafeAvecLait` ou `CafeAvecLaitEtSucre`, rendant le code plus scalable.

```java
public interface Boisson {
    String getDescription();
    double cout();
}

public class Cafe implements Boisson {
    public String getDescription() { return "Café"; }
    public double cout() { return 2.0; }
}

public abstract class DecorateurBoisson implements Boisson {
    protected Boisson boisson;
    public DecorateurBoisson(Boisson boisson) { this.boisson = boisson; }
}

public class Lait extends DecorateurBoisson {
    public Lait(Boisson boisson) { super(boisson); }
    public String getDescription() { return boisson.getDescription() + ", Lait"; }
    public double cout() { return boisson.cout() + 0.5; }
}
```

## Avantages et Inconvénients

Le Décorateur favorise la flexibilité et le respect du principe SOLID, en rendant les classes ouvertes à l'extension. Il est idéal pour des ajouts optionnels comme des bordures graphiques ou des filtres de données. Cependant, une chaîne trop longue peut compliquer le débogage, et il nécessite une interface claire pour éviter la confusion avec d'autres patterns comme l'Adaptateur. En cybersécurité, il peut sécuriser dynamiquement des flux de données sans altérer les implémentations core.
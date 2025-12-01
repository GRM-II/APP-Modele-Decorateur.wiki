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

### Diagramme de Classes UML

```
+-------------------+
|   <<interface>>   |
|    Composant      |
+-------------------+
| + operation()     |
+-------------------+
         ▲
         |
    +---------+---------+
    |                   |
+-------------------+  +------------------------+
|  ComposantConcret |  | DecorateurAbstrait     |
+-------------------+  +------------------------+
| + operation()     |  | - composant: Composant |
+-------------------+  | + operation()          |
                       +------------------------+
                                 ▲
                                 |
                   +-------------+-------------+
                   |                           |
          +-------------------+       +-------------------+
          | DecorateurConcretA|       | DecorateurConcretB|
          +-------------------+       +-------------------+
          | + operation()     |       | + operation()     |
          | + comportementA() |       | + comportementB() |
          +-------------------+       +-------------------+
```

## Diagramme de Séquence

Le diagramme ci-dessous montre comment les appels se propagent à travers la chaîne de décorateurs :

```
Client          DecorateurA      DecorateurB      Composant
  |                  |                |              |
  |  operation()     |                |              |
  |----------------->|                |              |
  |                  |  operation()   |              |
  |                  |--------------->|              |
  |                  |                | operation()  |
  |                  |                |------------->|
  |                  |                |              |
  |                  |                |<-------------|
  |                  |                | result       |
  |                  |<---------------|
  |                  | + ajoutB       |
  |<-----------------|
  | + ajoutA         |
```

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

## Le Pattern et le Linter

Le pattern Décorateur est particulièrement utile dans le contexte des linters et outils d'analyse de code. Un linter peut être vu comme un composant de base qui analyse du code, et différents décorateurs peuvent ajouter des règles spécifiques :

### Architecture d'un Linter avec Décorateurs

```java
public interface Linter {
    List<Issue> analyser(Code code);
}

public class LinterDeBase implements Linter {
    public List<Issue> analyser(Code code) {
        // Analyse syntaxique de base
        return new ArrayList<>();
    }
}

public abstract class RegleLinter implements Linter {
    protected Linter linter;
    public RegleLinter(Linter linter) { this.linter = linter; }
}

public class RegleComplexiteCyclomatique extends RegleLinter {
    public RegleComplexiteCyclomatique(Linter linter) { super(linter); }
    
    public List<Issue> analyser(Code code) {
        List<Issue> issues = linter.analyser(code);
        // Ajoute les vérifications de complexité
        issues.addAll(verifierComplexite(code));
        return issues;
    }
}

public class RegleNommage extends RegleLinter {
    public RegleNommage(Linter linter) { super(linter); }
    
    public List<Issue> analyser(Code code) {
        List<Issue> issues = linter.analyser(code);
        // Ajoute les vérifications de nommage
        issues.addAll(verifierNommage(code));
        return issues;
    }
}
```

### Utilisation

```java
// Configuration du linter avec plusieurs règles
Linter linter = new LinterDeBase();
linter = new RegleComplexiteCyclomatique(linter);
linter = new RegleNommage(linter);
linter = new RegleSecurite(linter);

// Analyse du code avec toutes les règles activées
List<Issue> problemes = linter.analyser(monCode);
```

Cette approche permet d'activer/désactiver dynamiquement des règles sans modifier le code du linter de base, et de composer facilement différentes configurations d'analyse.

## Avantages et Inconvénients

Le Décorateur favorise la flexibilité et le respect du principe SOLID, en rendant les classes ouvertes à l'extension. Il est idéal pour des ajouts optionnels comme des bordures graphiques ou des filtres de données. Cependant, une chaîne trop longue peut compliquer le débogage, et il nécessite une interface claire pour éviter la confusion avec d'autres patterns comme l'Adaptateur. En cybersécurité, il peut sécuriser dynamiquement des flux de données sans altérer les implémentations core.
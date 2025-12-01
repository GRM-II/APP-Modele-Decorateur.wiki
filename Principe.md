# Principe du Décorateur

## C'est quoi ?

Le Décorateur est un design pattern qui permet d'ajouter des fonctionnalités à un objet **dynamiquement**, sans toucher à son code original.

Plutôt que de créer 50 sous-classes différentes, tu "emballes" ton objet dans des décorateurs qui ajoutent ce dont tu as besoin.

## Comment ça marche ?

### Structure de base

1. **Une interface commune** - Définit les méthodes partagées
2. **Un objet de base** - L'implémentation initiale  
3. **Des décorateurs** - Ajoutent des features en enveloppant l'objet

### Exemple concret : Un café

```java
// Interface commune
interface Boisson {
    String getDescription();
    double prix();
}

// Objet de base
class Cafe implements Boisson {
    public String getDescription() { return "Café"; }
    public double prix() { return 2.0; }
}

// Décorateur abstrait
abstract class IngredientDecorator implements Boisson {
    protected Boisson boisson;
    public IngredientDecorator(Boisson boisson) {
        this.boisson = boisson;
    }
}

// Décorateurs concrets
class Lait extends IngredientDecorator {
    public Lait(Boisson b) { super(b); }
    public String getDescription() { return boisson.getDescription() + " + Lait"; }
    public double prix() { return boisson.prix() + 0.5; }
}

class Sucre extends IngredientDecorator {
    public Sucre(Boisson b) { super(b); }
    public String getDescription() { return boisson.getDescription() + " + Sucre"; }
    public double prix() { return boisson.prix() + 0.2; }
}
```

### Utilisation

```java
// Création à la volée
Boisson maConso = new Cafe();
maConso = new Lait(maConso);
maConso = new Sucre(maConso);

System.out.println(maConso.getDescription()); // "Café + Lait + Sucre"
System.out.println(maConso.prix());            // 2.7€
```

## Pourquoi l'utiliser ?

✅ **Flexible** - Tu composes les features à la demande  
✅ **Open/Closed** - Tu étends sans modifier le code existant  
✅ **Pas d'explosion de classes** - Évite `CafeLaitSucre`, `CafeLaitChocolat`, etc.

⚠️ **Attention** - Une longue chaîne de décorateurs peut être difficile à débugger

## En vrai, ça sert à quoi ?

- **Streams Java** : `new BufferedReader(new FileReader("file.txt"))`
- **Linters** : Ajouter des règles d'analyse dynamiquement
- **GUI** : Ajouter des bordures/scrollbars à des composants
- **Middleware web** : Ajouter authentification, logs, cache, etc.
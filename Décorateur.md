| Sommaire |
|----------|
| [Qu'est-ce que c'est ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/D%C3%A9corateur#quest-ce-que-cest-) |
| [Quels sont les problèmes ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/D%C3%A9corateur#quels-sont-les-probl%C3%A8mes-) |
| [Situation concrète](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/D%C3%A9corateur#situation-concr%C3%A8te-) |
| [Le code et explications](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/D%C3%A9corateur#le-code-et-explications-) |
|[Conclusion sur Décorateur](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/D%C3%A9corateur#conclusion-sur-d%C3%A9corateur)|
<img src="https://www.opencodez.com/wp-content/uploads/2018/06/Java-Design-Patterns-Decorator-Pattern.png" alt="drawing" width="200;"/>

* ### Qu'est-ce que c’est ?
<i>
Le design pattern, en français 'modèle de conception, Décorateur fait partie des 23 design patterns à exister, ils permettent de rendre un objet plus lisible et ainsi plus facile à tester ou même à modifier, le design pattern Décorateur va lui permettre 'd’emballer' un objet pour lui donner un comportement, mais de manière individuelle, pour ce qui concerne l’héritage, on va privilégier l’utilisation de l’implémentation qu’à l'extension pour éviter les surcharges. Il possède le nom de décorateur 'decorator' en anglais, car il va ajouter une option à une classe sans que ça ne la modifie, c’est un plus que pourra choisir le client s'il le souhaite. Si je peux prendre un exemple de comparaison, on peut prendre l’exemple d’un ordinateur qui va avoir pour objet de base sa tour et auquel on peut rajouter des haut-parleurs, un clavier, un écran donc pour globaliser, on prend un objet concret et on lui ajoute des options sans altérer dans ce cas-là l’objet général qu’est l’ordinateur.
</i>

* ### Quels sont les problèmes ?
<i>
Sans l’utilisation du design pattern décorateur pour composer un objet d’une option ou de sa composition (importante ou pas) il faut faire plusieurs objets qui sont les mêmes que l’on a déjà à laquelle on va rajouter leur option, c’est-à-dire si je reprends mon exemple précèdent que je vais devoir par exemple crée un objet combinat mon objet ordinateur à lequel je vais ajouter l’option clavier, autre exemple venant du site [refactoring guru](https://refactoring.guru/fr) avec un client qui veut recevoir des notifications de Facebook, stack et sms et qui va devoir pour cela créé des objet notification avec tous les réseaux diffèrent c’est à dire une notification avec Facebook et stack, une seulement sur Facebook etc.… Donc, sur des très gros projets, cela deviendrait difficilement gérable.



Le design pattern décorateur va permettre d’avoir un objet décorateur auquel on va ajouter toutes les méthodes de nos différentes options qui seront directement reliées par une implémentation a la classe principale à laquelle on veut rajouter l’option donc notre objet premier.
</i>
* ### Situation concrète : 
<i>
Un jeu vidéo contient des personnages méchants et héros, le méchant dans ce cas ne sera qu'un sac de PV qui encaisse des attaques du personnage héro, et le héros aura une attaque par défaut avec une certaine puissance pour essayer de battre le méchant et dans ce cas pratique le design pattern décorateur intervient dans la décoration de l’attaques des personnages c’est à dire qu’en plus de son attaque de base il aura une attaque en plus (par exemple une attaque spéciale) qui va ajouter des statistique à la puissance de l’attaque. Et donc pour cela, nous s’aurons une classe Héros qui implémente une interface Personnage contenant l’attaque et la puissance, et enfin le décorateur d'attaque que l’on peut voir comme un sac contenant différent type d’attaque (ils sont dans des classes avec bien sur des statistiques et un nom pour chaque attaque), et optionnellement un main de test de notre code. Donc, concrètement, le design pattern Décorateur permettra d'ajouter les trait d’un personnage sur toutes ses spécificités non présents par défaut.

 
<br><br>
Voici le diagramme UML associée à la situation  :
<br>
</i>
<img src="https://github.com/Wiki-design-pattern/WikiDesignPattern/blob/main/decorateur.png" width="1000" />


* ### Le Code et explications :

1 - Nous allons tout d'abord crée notre Hero:
```
public class Hero implements Personnage {

    @Override
    public void attaque()
    {
        System.out.println("-Attaque de base: coup de poing");
    }
    public int puissance(){
        int p = 6;
        return p;
    }
}
```
2 - Nous créons ensuite l'interface contenant nos méthodes :
```
public interface Personnage{

    void attaque();
    int puissance();
}
```
3 - Une fois que nous avons notre personnage, on peut le décorer en lui ajoutant une attaque grâce a la classe suivante :
```
public abstract class Attaque_Decorateur implements Personnage{

    protected  Hero skill;


    public Attaque_Decorateur(Hero skill) {
        this.skill = skill;
    }
    public void attaque() {
        skill.attaque();
    }

    @Override
    public int puissance() {
        return skill.puissance();
    }
}
```
4 - Nous avons le décorateur, mais il faut spécifier ce que l'on veut décorer sur notre personnage, c'est pour cela qui faut crée plusieurs classe avec diffèrent type d'attaque et statistique en voici l'exemple avec la classe d'attaque de mêlé :
```
public class Attaque_de_mélè extends  Attaque_Decorateur {
    public Attaque_de_mélè(Hero skill) {
        super(skill);
    }
    @Override public void attaque()
    {
        skill.attaque();
        setAttaque_de_mélè(skill);
    }
    @Override public int puissance()
    {
        return skill.puissance() + 94 ;

    }

    private void setAttaque_de_mélè(Personnage skill)
    {
        // Display message whenever function is called
        System.out.println("-Attaque Spéciale : Epée du witcher");
    }
}
```

5 - Maintenant on peut crée une classe mechant (pour le test) qui va encaisser les attaques et avoir un nom :
```
public class Mechant {
    public int pv ;
    public String Nom;

    public Mechant(int pv, String nom) {
        this.pv = pv;
        Nom = nom;
    }

    public int getPv() {
        return pv;
    }

    public String getNom() {
        return Nom;
    }

    public void setNom(String nom) {
        Nom = nom;
    }

    @Override
    public String toString() {
        return "Mechant{" +
                "pv=" + pv +
                ", Nom='" + Nom + '\'' +
                '}';
    }
}
```
6 - Et enfin, on peut faire un test dans un main (voici un test pour l'attaque de mêlé):
```
import java.util.concurrent.TimeUnit;
public class Decorator_main   {

    public static void main(String[] args) throws InterruptedException {
        //Test attaque de base

        //Test attaque de mélè
        Mechant Eredin = new Mechant(100,"Eredin");

       Personnage Geralt = new Attaque_de_mélè(new Hero());

        System.out.println("Personnage : Geralt ");
        TimeUnit.SECONDS.sleep(1);
        System.out.println("Liste d'attaque : \n");
        TimeUnit.SECONDS.sleep(1);
        Geralt.attaque();
        System.out.println("-Niveau de puissance :");
        System.out.println(Geralt.puissance());

        System.out.println("Geralt vs Eredin\n");
        System.out.println("Combat en cours.....");
        TimeUnit.SECONDS.sleep(7);
        int pv_after_3;
        pv_after_3 =Eredin.getPv() - Geralt.puissance();
        System.out.println("Combat terminer");
        System.out.println("il reste "+pv_after_3+" point de vie a Eredin");
        if(pv_after_3<= 0){
            System.out.println("C'est gagner\n");
        }
        else{
            System.out.println("C'est perdu\n");
        }

    }
}
```
La Sortie associée à ce code :
```
Personnage : Geralt 
Liste d'attaque : 

-Attaque de base: coup de poing
-Attaque Spéciale : Epée du witcher
-Niveau de puissance :
100
Geralt vs Eredin

Combat en cours.....
Combat terminer
il reste 0 point de vie a Eredin
C'est gagner
```
* ### Conclusion sur Décorateur :
<i>
En conclusion, le décorateur est un design pattern qui permet de modifier (en ajoutant) le comportement d’une méthode sans la modifier elle-même et sans l’hériter à outrance. Donc on crée des wrappers pour simplifier le changement de comportement de notre méthode de base.
</i>
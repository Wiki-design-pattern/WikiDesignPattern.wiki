| Sommaire |
|----------|
| [Qu'est-ce que c'est ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Fa%C3%A7ade#quest-ce-que-cest-) |
| [Quels sont les problèmes ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Fa%C3%A7ade#quels-sont-les-probl%C3%A8mes-) |
| [Comment répondre aux problèmes ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Fa%C3%A7ade#comment-r%C3%A9pondre-aux-probl%C3%A8mes-) |
| [Situation concrète](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Fa%C3%A7ade#situation-concr%C3%A8te) |
|[Conclusion sur Façade](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Fa%C3%A7ade#conclusion-sur-fa%C3%A7ade)|

<img src="https://media.discordapp.net/attachments/927636625314431059/1047983130813927495/Facade-Pattern1.png?width=548&height=411" alt="drawing" width="200;"/>

* ### Qu'est-ce que c’est ?
<i>
Le design pattern, en français ‘modèle de conception’, Façade fait partit des 23 design patterns à exister. Ils permettent de rendre un objet plus lisible et ainsi plus facile à tester ou même à modifier. Le design pattern Façade et utilisé très fréquemment dans la programmation orienté objet. Le nom de façade lui a été donné car il permet d’avoir une interface frontale qui cache le code situé en dessous qui lui est plus complexe à comprendre, ce type de conception est nommée structurel. Pour prendre un exemple concret c’est comme voir la façade d’une maison. On voit un beau mur peint mais on ne voit pas la complexité avec les câble électrique, les canalisation ... Et donc, ce modèle-là ne va inclure qu’une seule classe qui va englober toutes les méthodes et qui fera tous les appels nécessaires vers les classe systèmes incluant la méthode utilisée. Il faut donc voir la façade comme une interface qui va cacher la complexité entre nous et le système.
</i>

* ### Quels sont les problèmes ?
<i>
Si on doit initialiser dans un contexte complexifié des objets ainsi que leur dépendance entre elles (entre classes) puis faire appel aux différentes méthodes, donc cela va complexifier la compréhension de ce que l’on code parce que le système va inclure de nombreuses classes qui vont être interdépendantes.
</i>

* ### Comment répondre aux problèmes ?
<i>
Le design pattern façade dans votre code sera une classe avec une interface simpliste qui va permettre de faire la jonction entre vous et la complexité de votre sous-système, cela permettra entre autres de minimiser les dépendances qui sont dans le sous-système et donc de cacher et protéger l’utilisateur (ou client) de la complexité du sous-système.
</i>

* ### Situation concrète
<i>
Un vendeur de figurines d’animé japonais veut vendre ses différentes figurines qui ont chacune des informations que le client veut voir. Pour modéliser cela, nous allons définir des classes pour chaque animé japonais et une interface car chaque classe définit dans l’interface a le même comportement. C’est là que le design pattern façade rentre en jeux. Il va permettre de cacher au client toutes les méthodes de récupération des information de la figurine. On utilisera pour cela une classe qui contiendra toutes les méthodes et qui fera les diffèrents appels, mais aussi la classe façade appelée ici Pattern_utilisateur qui simplifiera la complexité du code.
</i>
<br><br>
Voici le diagramme UML associé à la situation :
<br>
<img src="https://github.com/Wiki-design-pattern/WikiDesignPattern/blob/main/facade.png" width="1000" />



* ### Le Code et explications :

1 - On va commencer par créer notre système complexe en commençant par créer un objet catégorie de figurine qui contient un nom, un prix et une forme: 
```
public class DragonBallZ implements Anime {
    public static final String ANSI_RED = "\u001B[31m";
    public static final String ANSI_RESET = "\u001B[0m";

    @Override
    public void nom() {
        System.out.println(ANSI_RED+"Nom : SonGoku"+ANSI_RESET);
    }
    @Override
    public void forme() {
        System.out.println(ANSI_RED+"Forme : ssj1"+ANSI_RESET);
    }
    @Override
    public void prix() {
        System.out.println(ANSI_RED+"Prix : 600 €"+ANSI_RESET);
    }

}
```
2 - On va ensuite créer une classe interface nommée animé qui est une classe qui va se faire implémenter. (donc qui contient toutes les méthodes de nos catégories de figurines) : 
```
public interface Anime {
    public void nom();
    public void prix();
    public void forme();
}
```
3 - Le but a partir de cette étape est de cacher toute la complexité pour qu'on ne la voie plus. Pour cela, on va créer une classe qui contiendra toutes nos catégories dans une variable et qui pourra les manipuler au sein d'une méthode : 
```
public class Magasin_de_figurine {
    private Anime DragonBallZ;

    private Anime attaque_des_titans;

    private Anime Naruto ;

    private Anime OnePiece ;

    public Magasin_de_figurine(){
        DragonBallZ= new DragonBallZ();
        attaque_des_titans= new Attaque_des_titans();
        Naruto= new Naruto();
        OnePiece= new OnePiece();
    }
    public void vente_figurine_DragonBallZ(){
        DragonBallZ.nom();
        DragonBallZ.prix();
        DragonBallZ.forme();
    }
    public void vente_figurine_attaque_des_titans(){
        attaque_des_titans.nom();
        attaque_des_titans.prix();
        attaque_des_titans.forme();
    }
    public void vente_figurine_Naruto(){
        Naruto.nom();
        Naruto.prix();
        Naruto.forme();
    }
    public void vente_figurine_OnePiece(){
        OnePiece.nom();
        OnePiece.prix();
        OnePiece.forme();
    }
}
```
4 - Cette dernière étape est la construction de notre façade avec une classe main qui fait des appels à une autre classe simplifiant notre système et qui va renvoyer le choix d'animé du client et ressortir les informations de la figurine de cette licence :
```
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Pattern_utilisateur{
    private static int article;

    public static void main(String args[]) throws NumberFormatException, IOException{
        do{
            Magasin_de_figurine mag=new Magasin_de_figurine();
            System.out.println("Choisir un article parmis la liste suivante pour avoir des information");
            System.out.println("1-Dragon Ball Z"+ANSI_RESET);
            System.out.println("2-Naruto"+ANSI_RESET);
            System.out.println("3-OnePiece"+ANSI_RESET);
            System.out.println("4-L'attaque des titans"+ANSI_PURPLE);

            BufferedReader br=new BufferedReader(new InputStreamReader(System.in));
            article=Integer.parseInt(br.readLine());


            if (article == 1){
                mag.vente_figurine_DragonBallZ();
            }
            else if(article == 2){
                mag.vente_figurine_Naruto();
            }
            else if(article == 3){
                mag.vente_figurine_OnePiece();
            }

            else if(article == 4){
                mag.vente_figurine_attaque_des_titans();
            }


        }while(article !=1 ||article !=2 || article !=3 || article !=4);
    }
}
```
La Sortie associée à ce code pour l'option 1:
```
1-Dragon Ball Z
2-Naruto
3-OnePiece
4-L'attaque des titans
1
Nom : SonGoku
Prix : 600 €
Forme : ssj1
```
* ### Conclusion sur Façade 
<i>
En conclusion, la façade est un design pattern qui permet de camoufler la partie compliqué d’un programme à l’utilisateur derrière une interface plus simple de compréhension et d’utilisation.
</i>
| Sommaire |
|----------|
| [Qu'est-ce que c'est ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Facade#quest-ce-que-cest-) |
| [Quels sont les problèmes ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Facade#quels-sont-les-probl%C3%A8mes-) |
| [Comment répondre aux problèmes ?](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Facade#comment-r%C3%A9pondre-aux-probl%C3%A8mes-) |
| [Situation concrète](https://github.com/Wiki-design-pattern/WikiDesignPattern/wiki/Facade#situation-concr%C3%A8te) |



* ### Qu'est-ce que c’est ?

Le design pattern, en français ‘modèle de conception’, Façade fait partit des 23 design patterns à exister. Ils permettent de rendre un objet plus lisible et ainsi plus facile à tester ou même à modifier. Le design pattern Façade et utilisé très fréquemment dans la programmation orienté objet. Le nom de façade lui a été donné car il permet d’avoir une interface frontale qui cache le code situé en dessous qui lui est plus complexe à comprendre, ce type de conception est nommée structurel. Pour prendre un exemple concret c’est comme voir la façade d’une maison. On voit un beau mur peint mais on ne voit pas la complexité avec les câble électrique, les canalisation ... Et donc, ce modèle-là ne va inclure qu’une seule classe qui va englober toutes les méthodes et qui fera tous les appels nécessaires vers les classe systèmes incluant la méthode utilisée. Il faut donc voir la façade comme une interface qui va cacher la complexité entre nous et le système.


* ### Quels sont les problèmes ?

Si on doit initialiser dans un contexte complexifié des objets ainsi que leur dépendance entre elles (entre classes) puis faire appel aux différentes méthodes, donc cela va complexifier la compréhension de ce que l’on code parce que le système va inclure de nombreuses classes qui vont être interdépendantes.


* ### Comment répondre aux problèmes ?

Le design pattern façade dans votre code sera une classe avec une interface simpliste qui va permettre de faire la jonction entre vous et la complexité de votre sous-système, cela permettra entre autres de minimiser les dépendances qui sont dans le sous-système et donc de cacher et protéger l’utilisateur (ou client) de la complexité du sous-système.


* ### Situation concrète

Un vendeur de figurines d’animé japonais veut vendre ses différentes figurines qui ont chacune des informations que le client veut voir. Pour modéliser cela, nous allons définir des classes pour chaque animé japonais et une interface car chaque classe définit dans l’interface a le même comportement. C’est là que le design pattern façade rentre en jeux. Il va permettre de cacher au client toutes les méthodes de récupération des information de la figurine. On utilisera pour cela une classe qui contiendra toutes les méthodes et qui fera les diffèrents appels, mais aussi la classe façade appelée ici Pattern_utilisateur qui simplifiera la complexité du code.

Voici le diagramme UML associée à la situation 


![diagrame uml facade](https://github.com/Wiki-design-pattern/WikiDesignPattern/blob/main/facade.png)

Conclusion façade 

En conclusion, la façade est un design pattern qui permet de camoufler la partie compliquer d’un programme a l’utilisateur derrière une interface plus simple de compréhension et d’utilisation 
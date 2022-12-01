## Façade :

### Qu'est-ce que c’est ?

Le design pattern en Français ‘modèle de conception’ Façade fait partit des 23 design pattern à exister ils permettent de rendre un objet plus lisible et ainsi plus facile à tester ou même à modifier , le design pattern Façade et utilisé très fréquemment dans la programmation orienté objet, le nom de façade ou ‘façade’ en anglais lui a était donner par qu'il permet d’avoir une interface frontale qui cache le code situé en dessous qui lui et plus complexe à comprendre ce type de conception et nommée (structurel) , pour prendre un exemple concret c’est comme voir la façade d’une maison on voit un beau mur peint mais on ne voit pas la complexité avec les câble électrique ,les canalisation ... Et donc ce modèle-là ne va inclure qu’une seule classe qui va englober toutes les méthodes et qui fera tous les appels nécessaires vers les classe systèmes incluant la méthode utilisée. Donc il faut voir la façade comme une interface qui va cacher la complexité entre nous et le système.



### Quels sont les problèmes ?

Si on doit initialiser dans un contexte complexifié des objets ainsi que leur dépendance entre elles (entre classes) puis faire appel aux différentes méthodes, donc cela va complexifier la compréhension de ce que l’on code pars que le système va inclure de nombreuses classes qui vont être interdépendantes.

### Comment il répond aux problèmes ?

Le design pattern façade dans votre code sera une classe avec une interface simpliste qui va permettre de faire la jonction entre vous et la complexité de votre sous-système, cela permettra entre autres de minimiser les dépendances qui sont dans le sous-système et donc de cacher et protéger l’utilisateur (ou client) de la complexité du sous-système

### Situation concrète :

Un vendeur de figure d’animée japonais veut vendre ces différentes figurines qui ont chacune des informations que le client veut voir pour modéliser cela nous allons définir des classe pour chaque animée japonais et une interface car chaque classe définit dans l’interface a le même comportement, et c’est là que le design pattern façade rentre en jeux car il va permettre de cacher toute les méthode (au client) de récupération des information de la figurine on utilisera pour cela une classe qui contiendra toutes les méthode et qui fera les diffèrent appel et aussi donc la classe façade appeler ici Pattern_utilisateur qui simplifiera la complexité du code.

Voici le diagramme UML associée à la situation 
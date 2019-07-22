
## Exécution du serveur avec IntelliJ IDEA
Pour tester votre travail, il est nécessaire de lancer un serveur Tomcat (inclus dans Sping) avant.
Pour cela, il est possible de créer un exécutable avec Maven avec la commande :
```
spring-boot:run
```
Pour lancer cet exécutable, il suffit de faire un clic gauche sur la flèche verte en haut à droite de votre IDE.


Votre serveur sera visible depuis la page http://localhost:8086.


Pour arreter votre serveur, il suffira de faire un clic gauche sur le carré rouge en haut à droite de votre IntelliJ IDEA.

![Config exe](../images/IntelliJ_maven_run_bouton.png)

## Execution du serveur avec une console
Pour lancer le serveur à partir d'une console, il faudra utiliser la commande suivant :  
`mvn spring-boot:run`
###
A chaque modification du code, il sera nécessaire de relance la commande.
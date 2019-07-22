### Maven
Maven est un outil d'automatisation des packets. 
Il vous permettra de télécharger l'ensemble des bibliothèques nécessaires sur projet sans à avoir à les télécharger et de générer les dépendances à la main. Tout se fait automatiquement ! 

(C'est beau la technologie <3)
### Installation des packages nécessaires avec IntelliJ IDEA
Un guide pour générer des excutables sur IntelliJ IDEA est présent dans la section [Executable sur IntelliJ](Executable-sur-IntelliJ.md)

Une fois le projet récupéré en local, vous pourrez créer un exécutable avec votre IDE pour l'exécution de Maven. Voici la commande à executer à la racine de votre projet.
 

```
clean install
```

Maven installera l'ensemble des bibliothèques nécessaire au projet tel que Hibernate et Spring par exemple.



![Config exe](../images/IntelliJ_maven_install.png)

### Installation des packages nécessaires avec une console

Avec une console, vous pouvez executer la commande ``` mvn clean install ``` à la racine de votre projet.



# 
A la fin de cette partie, vous avez tous les outils pour commencer à travailler.
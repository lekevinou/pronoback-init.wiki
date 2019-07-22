
## Cas particulier - le réseau de production d'Apside:
Le réseau Apside étant protégé, il faudra configurer votre Maven.


Dans le dossier``` .m2/ ```de votre Maven, créez un fichier ```settings.xml```.
N'oubliez pas d'y rajouter votre login et mot de passe de connexion à Internet.

Ce dossier sur Windows se trouve ```C:\Users\username\.m2```

Sur Linux : ```~/m2```

##### Contenu de .m2/settings.xml :
```
 <?xml version="1.0" encoding="UTF-8"?>
    <settings xmlns="http://Maven.apache.org/SETTINGS/1.0.0"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://Maven.apache.org/SETTINGS/1.0.0 http://Maven.apache.org/xsd/settings-1.0.0.xsd">
      <pluginGroups>
      </pluginGroups>
      <proxies>
      </proxies>
      <servers>
    	<server>
          <id>ApsideNexus</id>
          <username>USERNAME</username>
          <password>PASSWORD</password>
        </server>
      </servers>
      <mirrors>
      </mirrors>
      <profiles>
         <profile>
           <id>securecentral</id>
           <repositories>
           <repository>
             <id>spring-releases</id>
             <url>http://repo.spring.io/libs-release</url>
         </repository>
             <repository>
               <id>central</id>
               <url>http://repo1.Maven.org/Maven2</url>
               <releases>
                 <enabled>true</enabled>
               </releases>
             </repository>
         </repositories>
         <pluginRepositories>
            <pluginRepository>
              <id>spring-releases</id>
              <url>http://repo.spring.io/libs-release</url>
         </pluginRepository>
            <pluginRepository>
              <id>central</id>
              <url>http://repo1.Maven.org/Maven2</url>
              <releases>
                <enabled>true</enabled>
              </releases>
            </pluginRepository>
          </pluginRepositories>
        </profile>
      </profiles>

     <activeProfiles>
        <activeProfile>securecentral</activeProfile>
      </activeProfiles>
    </settings>
```

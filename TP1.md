Noms des auteurs : - Mickaël TALIDEC
                   - Sydney TEXIER 
                   - Charlie AUBOURG 
                   - Bogomir STOYANOV

Date de réalisation : ....................................

## 1. Premier container

### 1.1. Hello World

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande?

**Réponse :** Dans la sortie du terminal, j’ai reçu un message de confirmation sur le fait que docker est correctement installé sur ma machine. Ensuite il y a une explication sur la manière dont docker a généré ce message, il a d’abord cherché l’image “hello-world” sur Docker-Hub, puis a créé un container à partir de cette image qui génère un fichier .exe qui produit le message affiché.

### 1.2. Observer un container

Retrouvez les informations suivantes sur le container lancé précédemment :  
1. Quel est son identifiant ? 1dfe0b424281  
2. Quel est son nom ? kind_margulis  
3. Quel est son état ? Exited (0) 2 minutes ago  
4. Quel est le nom de son image? Avez-vous vu au point 1.1, d'où cette image provient ?  
   hello-world, cette image provient de : library/hello-world.  
5. Quelle commande le container a-t-il exécutée?  
   Il a exécuté la commande : “/hello”.  
6. Si vous avez installé Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique?  
   Oui je peux retrouver ces mêmes informations :  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image1.png)

### 1.3. Les images

1. Quelles informations voyez-vous? Quel est le lien avec ce que vous avez observé auparavant?  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image2.png) 
   Cette image provient du même dossier que le container.  
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image3.png)  
   La seule différence entre l’output de la commande et l’interface graphique est la précision de la date de création.

3. Essayez de trouver la commande qui vous permettra de supprimer cette image. C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque!  
   `docker rm container ID → docker rmi Image ID`

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. À quoi servent les options i et t dans la commande ci-dessus?  
   L’option “-i” signifie interactive, ça permet de garder l'entrée standard (stdin) ouverte, même si aucun terminal n'est attaché, permettant une interaction en direct avec le conteneur. L’option “-t” (tty) alloue un terminal pseudo-TTY, ce qui permet d'obtenir un affichage interactif propre.  
   `-it` permet d'obtenir un terminal interactif dans le conteneur.

2. Chaque container Docker est destiné à exécuter une commande unique. Quelle est-elle dans ce cas-ci?  
   La commande utilisée dans ce cas-ci est `bash` :  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image4.png) 

3. Dans le container, quels sont les processus présents? Et leurs PIDs?  
   Les processus présents sont `bash` et `ps aux`. Leurs PIDs respectifs sont `1` et `9`.

4. Avec quel utilisateur êtes-vous loggé?  
   Je suis connecté en étant `root`.

5. Votre container a-t-il accès à Internet? Qui est son résolveur?  
   Le container a accès au réseau et son résolveur est généré par Docker  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image5.png)

### 2.2. Inspecter un container

1. Chaque container dispose d'une interface réseau. Quelle est l'adresse **IP** de l'interface de votre container?  
   L’adresse IP de l’interface du container est : `172.17.0.2`  
   Obtenu avec la commande →  
   ```sh
   docker inspect --type=container <nom du container> | Select-String "IP"
   ```

2. Votre container a-t'il des **ports** ouverts?  
   Aucun port n’est ouvert :  
   ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image6.png)

### 2.3. Faire tourner un service dans un container

- Qu'avez-vous observé au niveau des "ports" ? Expliquez et illustrez votre réponse avec des screenshots.  
  Je lance le serveur avec la commande suivante :  
  ```sh
  docker run -p80:80 --name mon-serveur-web nginx
  ```
  Puis dans un autre terminal, j'inspecte le container “mon-serveur-web” pour observer l’état de ses “ports” avec la commande :  
  ```sh
  docker inspect --type=container mon-serveur-web | Select-String -Pattern "Ports" -Context 0,5
  ```
  J’observe que le port utilisé est bien le **80** et que ce dernier utilise le protocole **TCP**.

## 3. Construire des images

### 3.1. Figer un container  

Je lance le serveur :  
```sh
docker run -p80:80 --name mon-serveur-web nginx
```
Je lance un terminal bash :  
```sh
docker exec -it mon-serveur-web /bin/bash
```
J’installe net-tools et nano :  
```sh
apt update && apt install net-tools -y
apt update && apt install nano -y
```
Je vais dans le dossier `/html` et modifie `index.html`.  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image7.png)  
Pour enregistrer ces modifications, je crée une image sur base de mon serveur  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image8.png) 
Je relance le serveur avec un nouveau container :  
```sh
docker run -p80:80 --name mon-serveur-web2 nginx
```
Et je constate que mes modifications ont été enregistrées.

### 3.2. Créer une image sur base d'un Dockerfile  
Autre méthode plus efficace :  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/Image9.png)

## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots.  

### 4.1. Démarrer un serveur Web Apache  
Je récupère l'image apache depuis le DockerHub et je lance deux containers, un sur le port 80 et l'autre sur le port 8080 :  
```sh
docker pull httpd
docker run -d --name apache_server -p 80:80 httpd
docker run -d --name apache_server_8080 -p 8080:80 httpd
```
Aperçu sur localhost : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/)


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ?  

Tout d'abords je crée mon Dockerfile dans un dossier que j'ai nommé `configs` : 

```
FROM ubuntu/ubuntu/bind9
COPY named.conf /etc/bind/named.conf.options
```

Et ensuite, la configuration des ports effectuée est la suivante, dans un fichier named.conf : 

```
options {
    forwarders {
        8.8.8.8;
    };
};
```

Ici, on redirige les requêtes DNS vers l'adresse ip 8.8.8.8 qui est le serveur DNS principal de Google DNS, car notre "server" actuel ne possède pas de zone, donc nous utilisons le service dns public, fournit par google.

Après avoir build et lancer le conteneur : 

```
docker build -t custom_bind9 .
docker run -d --name custom_bind9 -p 53:53/udp -p 53:53/tcp custom_bind9
```

J'obtiens ça :

```
nslookup google.com 127.0.0.1
Serveur :   localhost
Address:  127.0.0.1

Réponse ne faisant pas autorité :
Nom :    google.com
Addresses:  2a00:1450:400c:c0d::8a
          2a00:1450:400c:c0d::64
          2a00:1450:400c:c0d::66
          2a00:1450:400c:c0d::8b
          142.250.110.102
          142.250.110.101
          142.250.110.138
          142.250.110.139
          142.250.110.100
          142.250.110.113
```
Ici nslookup interroge bien mon serveur Bind sur 127.0.0.1. et il agit en forwarder DNS et relaie la requête à Google (8.8.8.8).

2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte? Illustrez avec un screenshot de la capture.




### 4.3. Container avec script Python

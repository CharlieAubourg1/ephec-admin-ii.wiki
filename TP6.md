# TP6 : Sécurisation du service web public

Noms des auteurs :  AUBOURG, TEXIER, STOYANOV, TALIDEC  

# 2. Sécurisation serveur

La sécurisation du VPS a été effectuée selon la documentation du TP3. Afin de garantir que le conteneur nginx ait une version stable, nous avons dû retirer le tag 'latest' dans la ligne d'import du Dockerfile, et le remplacer par la dernière version stable de nginx : 1.27.4.  
  
Afin de s'assurer que seuls les ports strictement nécessaires sont publiés et accessibles depuis l'extérieur du VPS, nous avons lancé la commande docker ps, dont le résultat ci-après nous indique que seul le port 80 est déployé :  
  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img0.png)  

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

Pour isoler la bdd, il a fallu créer deux réseaux dans le fichier docker-compose.yml : un réseau dmz sur lequel sont connectés les conteneurs nginx et php, et un réseau db_net sur lequel sont connectés les conteneurs php et maria_db.  
  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img1.png)  
  
  
Pour valider l'isolation de la base de données nous avons dû faire des 'ping' depuis les différents conteneurs vers d'autres conteneurs. En effet il fallait vérifier la connectivité entre les conteneurs nginx et php et la non connectivité entre les conteneus nginx et maria_db, puis la connectivité entre les conteneurs php et maria_db :  
  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img2.png)  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img3.png)  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img4.png)  
  
  
## 3.2. Configuration d'un utilisateur non privilégié

Afin de mettre en place le principe du moindre privilège, nous avons dû créer deux fichiers : un fichier init.sql (première image) et un fichier my-resolve.cnf (deuxième image).  
  
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img5.png) 
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP6_img6.png)  
  
  
## 3.3.  Backup de la DB

Concernant la persistance des données un volume a été mis en place dans le le repertoire /var/lib/mysql en ajoutant ceci dans le docker compose

```bash
volumes:
  - mariadb_data:/var/lib/mysql
```   

Pour le dump de la base de donnée : 

```bash
docker exec mariadb mariadb-dump --all-databases -uroot -proot_password > /home/guestuser/backups/all-databases.sql
```

En analysant la sortie du fichier on se rend compte que cette commante permet d'exporter toutes les données de mariadb pour faire une backup en cas de probleme avec la BDD dans notre cas cela n'a pas été automatisé avec cron mais dans un cas concret il aurait été nécéssaire d'utiliser cron pour automatiser des backup tous les X temps.
## 3.4. Logs de la DB

Pour consulter les logs de démarrage ou d’erreurs du conteneur MariaDB :

```bash
docker logs <nom_du_conteneur>
```

Pour accéder au fichier de log interne au container docker on pourrait également utiliser les commandes 👍 
```
docker exec -it <nom_du_conteneur> bash
cat /var/log/mysql/error.log
```
Pour automatiser cela et récupérer tous les logs d'erreur on pourrait également créer un fichier **my_logs.cnf**

```
[mysqld]
log_error = /var/log/mysql/error.log

```

Et en ajoutant ceci au **docker-compose.yml**:
```
volumes:
  - mariadb_data:/var/lib/mysql
  - init-sql-volume:/docker-entrypoint-initdb.d
  - ./my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
  - ./my-logs.cnf:/etc/mysql/conf.d/my-logs.cnf
  - /home/guestuser/mariadb-logs:/var/log/mysql
```

Cela permettrait d'enregistrer toutes les logs d'erreurs de MariaDB sur le chemin /home/guestuser/mariadb-logs/error.log



# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

pour générer les certificats la commande OpenSSL utilisé est : 

```bash
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr
```

Une fois que cela est fait on peut afficher la clé qui se trouve dans notre cas dans un dossier appellé certificate.


Malgré que le certificat a été créé le site peut ne pas être correctement sécurisé en effet , de cette manière le certificat est signé par nous même sans passer par une autorité de certification externe comme letsencrypt.
De plus les navigateurs ne font pas confiance à ce certificat automatiquement et pourront affiché un message "certificat non reconnu"

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

Voici la configuration qui a été utilisé pour www avec nginx

![image](https://github.com/user-attachments/assets/8b11cefd-a8f2-487a-82dd-d1a2b1f6ff51)

Ici le serveur écoute désormais sur le port 443 (le port natif de HTTPS) et il va venir répondre au requête de ```www.l2-4.ephec-ti.be```
Ensuite on vient définir le fichier index du repertoire racine pour notre page donc dans notre cas index.html
Par la suite on vient ajouter le chemin des certificats SSL qui ont été généré avec openSSL

Par la suite on vient alors définir les protocoles SSL qui sont autorisés à se connecter sur le site pour avoir un chiffrement plus sécuriser donc dans notre cas 1.2 et 1.3 et ensuite on peut y rajouter la liste des chiffrements qui sont autorisés et on passe **ssl_prefer_server_ciphers** sur off pour éviter que le client puisse choisir son algorithme de chiffrement préféré


Nous avons également mis en place la redirection de http vers https pour être sur d'avoir des connexions sécurisés.

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Dans un premier temps il faut installer **certbot et python3-certbot-nginx**

Ensuite on peut utiliser la commande suivante pour générer un certificat pour www :
```bash
certbot --nginx -d www.l2-4.ephec-ti.be

```
Il faut veiller à ce que le port 80 soit libre à ce moment là sinon ça ne fonctionnera pas

Ensuite dans notre cas les certificats ont été placés dans :
```
/var/www/html/www/certificate/
```
Ensuite dans le container Nginx il faut veiller à mettre les bons chemins pour les certificats.
Une fois le nginx redémarré on pourra se connecter au site avec un certificat valide et sécuriser

![image](https://github.com/user-attachments/assets/3b8e81d8-1528-439f-b8b7-56285fb8cc5a)

A cet étape le certificat est valide uniquement pour www il faut alors demander un autre certificat pour blog

Nos certificats ayant été généré il y a longtemps ces informations ne sont plus disponible dans le fichier ```/var/log/letsencrypt/letsencrypt.log``` cependant dans ce fichier on voit bien :

```
/etc/letsencrypt/live/www.l2-4.ephec-ti.be/fullchain.pem expires on 2025-07-02 (skipped)

```
Ce qui montre bien que le fichier a bien été généré il possède 2 à 3 parties le certificat du domaine (leaf certificate) et le certificat intermédiaire cela correspond à la chaîne de confiance.

voici on sont stockés les certificats de la clé généré :

```bash
/etc/letsencrypt/live/www.l2-4.ephec-ti.be/fullchain.pem      # certificat complet (certificat + intermédiaires)
/etc/letsencrypt/live/www.l2-4.ephec-ti.be/privkey.pem        # clé privée
/etc/letsencrypt/archive/www.l2-4.ephec-ti.be/                # archives de versions successives
/etc/letsencrypt/renewal/www.l2-4.ephec-ti.be.conf            # fichier de configuration de renouvellement

```

Avant, quand on utilisait open SSl on utilisait pas listen 443 ssl ni ces directives SSL, donc pas de HTTPS fonctionnel de plus on a ajouté les chemins des clés letsencrypt.

Pour analyser le certificat avec OpenSSL on peut utiliser : 

```
openssl x509 -in ~/web/php/www/certificate/fullchain.pem -text -noout

```
ici on apprend que l'algorithme utilisé pour la signature du certificat est : ecdsa-with-SHA384

à la toute fin on a un champs Signature Value c'est ce champ qui correspond à la signature numérique du CA


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Nous n'avons pas créer de certificat pour le domaine nous avons re créer un certificats HTTPS avec lets encryp pour blog que la même manière que nous avons fait avec www

![image](https://github.com/user-attachments/assets/580bdf9e-c9fb-45f1-9a71-1853f2ee6653)

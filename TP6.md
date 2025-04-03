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

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 
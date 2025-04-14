# TP5 : Configuration du service web public

## Mise en place de l'environnement de travail

Notre infrastructure repose sur plusieurs VPS configurés selon une répartition précise des services. Le serveur web est hébergé sur un VPS dédié (nommé "VPS-WEB"), séparé du serveur DNS pour une meilleure isolation des services. 

La structure des fichiers est organisée de la manière suivante :

- `/web/html/www/` : contient les fichiers statiques et dynamiques pour le site principal (`www.l2-4.ephec-ti.be`)
- `/web/html/blog/` : contient les fichiers statiques pour le Virtual Host `blog.lx-y.ephec-ti.be`
- `/web/php/` : contient le Dockerfile et les scripts PHP
- `/web/conf/nginx.conf` : fichier de configuration principal de nginx
- `/web/docker-compose.yml` : fichier de déploiement de notre stack web

Sur le VPS, les fichiers sont placés dans le répertoire `/home/guestuser/web` 

---

# 1. Configuration de base d'un serveur web

## 1.1. Configuration de base pour le premier site

Le premier site (`www.lx-y.ephec-ti.be`) a été configuré dans nginx avec le bloc suivant :

```nginx
server {
    listen 80;
    server_name www.lx-y.ephec-ti.be;
    root /var/www/html/www/;
    index index.html;
}
```
Les record pour www ont également été ajouté au serveur DNS:

```
www     IN A     54.36.181.46
www     IN AAAA  2001:41d0:302:2200::5e97

```

Le fichier `index.html` a été personnalisé pour afficher le numéro de groupe.

📸 *Screenshot 1 : Affichage de la page d'accueil via le FQDN depuis un navigateur (preuve du bon fonctionnement DNS + nginx)*
![acceuil](https://github.com/user-attachments/assets/653fb4d6-fb55-487e-a158-d74bdd24c2b0)

📸 *Screenshot 2 : Aperçu du `index.html` dans le conteneur nginx*
![htmlfile](https://github.com/user-attachments/assets/f541cf72-2aea-44cb-a3f1-10afbd7faad9)


## 1.2. Virtual Hosting

Nous avons ajouté un second `server` block pour héberger `blog.lx-y.ephec-ti.be` :

```nginx
server {
    listen 80;
    server_name blog.lx-y.ephec-ti.be;
    root /var/www/html/blog/;
    index index.html;
}
```

Un enregistrement DNS de type **CNAME** a été ajouté pour faire pointer `blog.lx-y.ephec-ti.be` vers `www.lx-y.ephec-ti.be`.

```
blog    IN A     54.36.181.46
blog    IN AAAA  2001:41d0:302:2200::5e97

```

📸 *Screenshot 3 : Accès au blog via le navigateur*  


![Blog](https://github.com/user-attachments/assets/e1c618e7-ddc6-4024-bc6e-ac7d8c84e4d8)


## 1.3. Configuration des logs

Pour identifier les requêtes par Virtual Host, nous avons défini un format de log personnalisé :

```nginx
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
access_log /dev/stdout log_per_virtualhost;
```

📸 *Screenshot 4 : Résultat de `docker logs -f nginx-web` montrant les requêtes avec les valeurs de `$host`*

![Docker Logs container Nginx](https://github.com/user-attachments/assets/2db690e7-c15d-4bdb-ac27-3bfa5351f322)


---

# 2. Site web dynamique

## Mise en œuvre du site web dynamique

Le script PHP `products.php` affiche une table dynamique issue d'une base de données MariaDB. nginx relaie les requêtes PHP vers un conteneur séparé tournant avec PHP-FPM.

📸 *Screenshot 5 : Affichage de la page `products.php` depuis le navigateur*

![Products PHP Page](https://github.com/user-attachments/assets/db6b8cbb-5736-46ae-9f59-58e84860630d)


## Procédure de validation

**Objectif** : S'assurer que les données du catalogue sont bien extraites depuis la base de données.

### Scénarios de test :

1. Accès à la page `products.php` renvoie bien du HTML (code 200)

```
[www.l2-4.ephec-ti.be] 91.178.220.157 [14/Apr/2025:09:28:20 +0000]  200 "GET /products.php HTTP/1.1" 634

```
2. Tous les produits de la base apparaissent dans le tableau
3. L’arrêt de MariaDB provoque une erreur gérée dans `products.php`


## Déploiement Docker Compose

Notre fichier `docker-compose.yml` lance trois services :

- `web` : nginx_web
- `php` : php
- `db` : mariadbtest

Les dépendances IP ont été remplacées par des noms de services. Exemple dans la config nginx :

```nginx
location ~* \.php$ {
    fastcgi_pass php:9000;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

📸 *Screenshot 6 : Affichage du résultat de `docker ps` confirmant que tous les services tournent*  

![Doker ps](https://github.com/user-attachments/assets/6f76df1b-24e0-450c-9ed7-2450f56fbff7)


---

### Bilan fonctionnel

À ce stade, notre infrastructure offre :

- Un site statique sur `www.lx-y.ephec-ti.be`
- Un blog sur `blog.lx-y.ephec-ti.be`
- Une page dynamique listant les produits WoodyToys sur `www.lx-y.ephec-ti.be/products.php`

Tous les services sont lancés via Docker Compose. La sécurisation (TLS, gestion fine des utilisateurs DB, etc.) sera abordée dans le prochain TP.

---
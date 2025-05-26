# TP8 :  Docker Swarm & High availability


## 1. Publier une image Docker sur Docker Hub

L'image que nous avons conçue est basée sur `nginx:1.25.4`. Elle contient simplement une page HTML personnalisée.

### Dockerfile utilisé

```Dockerfile
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
```

### Vérification de l'image

Nous avons testé cette image localement sur le VPS-DNS (`54.36.180.12`) avec :

```
docker run -d -p 8080:80 mrnobody0/nginx:1.25.4
```

L’accès à l’adresse `http://54.36.180.12:8080` confirme que la page est bien servie par NGINX.

![TP8_img12](https://github.com/user-attachments/assets/2af90227-e66f-45fe-8185-c30b0f0454cc)


### Publication sur Docker Hub

Pour publier l’image, nous avons utilisé les commandes suivantes :

```
docker login
docker tag <image_id> mrnobody0/nginx:1.25.4
docker push mrnobody0/nginx:1.25.4
```

![TP8_img3](https://github.com/user-attachments/assets/ed02bd21-4d16-4a90-8d02-8750a33a064f)


![TP8_img4](https://github.com/user-attachments/assets/3728a3e0-c199-49e4-97e8-5f3bb7275ca0)

Nous avons ensuite validé depuis un autre VPS que l’image est bien disponible et fonctionnelle publiquement :

```bash
docker pull mrnobody0/nginx:1.25.4
docker run -d -p 8080:80 mrnobody0/nginx:1.25.4
```

![TP8_img20](https://github.com/user-attachments/assets/abf3431a-acb2-423d-981d-a592e8ef4e5f)

Affichage confirmé depuis le navigateur : 

![TP8_img21](https://github.com/user-attachments/assets/a8602733-2f15-42e4-949f-2811307a982c)


# 2. Mise en place de votre Swarm

Nous avons initialisé un cluster Swarm avec 3 VPS :

- VPS-DNS (Manager) — `54.36.180.12`
- VPS-WEB (Manager) — `54.36.181.46` - Promu manuellement depuis VPS-DNS
- VPS-MAIL (Manager) — `54.36.182.213` - Promu manuellement depuis VPS-DNS

Nous avons renommé nos VPS pour plus de clarté avec la commande --> ```sudo hostnamectl set-hostname``` 

![TP8_img21](https://github.com/user-attachments/assets/9eb85884-cd1f-42a4-842c-639ce0d9c3db)

### Initialisation

Sur VPS-DNS :

```
docker swarm init
```

La commande renvoie un token d’invitation que l’on peut utiliser sur les autres noeuds :

```
docker swarm join --token <token> 54.36.180.12:2377
```

### Commandes utiles

![TP8_img6](https://github.com/user-attachments/assets/5c4a9e96-a31b-4db7-9b59-dba755c93979)

```
docker node ls --> Voir les noeuds et leur statut
docker node inspect --> Infos détaillées sur un noeud
docker node update --> Modifier les labels ou rôles
docker node promote/demote --> Change le type d'un noeud (Manager/Worker))
docker node rm --> Retirer un noeud du cluster
```

### Déploiement initial

Nous avons déployé un service simple :

```
docker service create --name demo_web -p 8080:80 mrnobody0/nginx:1.25.4
```
Le service peut être exécuté sur **n'importe quel noeud** du cluster. Il est automatiquement redéployé si un noeud tombe.

### Observation

- Le port 8080 est mappé sur tous les noeuds grâce au mode Swarm.
- Avec `replicas: 1`, si le conteneur tourne sur un noeud qui tombe, il sera redémarré sur un autre.
- Avec `replicas: 2` ou plus, la charge est répartie.

## 3. DNS Round Robin

Nous avons configuré la zone DNS de `l2-4.ephec-ti.be` pour utiliser le Round Robin sur plusieurs VPS en mettant plusieurs enregistrements de type A pour le nom de domaine, chacun pointant vers une adresse IP différente : 

### Exemple :

```dns
www IN A 54.36.180.12
www IN A 54.36.181.46
www IN A 54.36.182.213
```

Cette configuration permet au serveur DNS de retourner aléatoirement l'une ou plusieurs de ces adresses lors de chaque résolution, distribuant ainsi les requêtes entre plusieurs serveurs ("répartition"). Pour vérifier si le Round Robin est mis en place, nous pouvons utiliser cette commande --> ```dig @54.36.180.12 www.l2-4.ephec-ti.be +short``` et observé s'il y a trois IP affectés au site : 
  
![TP8_img17](https://github.com/user-attachments/assets/6e9e16cf-497a-40f8-9f74-4db5f4d3c2d6)

Et si nous faisons cette commande (```dig www.l2-4.ephec-ti.be +short```) plusieurs fois, nous pouvons observé que les IPs retournées s'alternent.

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

### Configuration avant le swarm

Suite à la réalisation de cet exercice, nous avons voulu déployé les services woodytoys sur le swarm créé depuis VPS-DNS. Avant notre configuration était la suivante : 

- VPS-DNS : Héberge le serveur DNS primaire (ns.l2-4.ephec-ti.be), dont les ports exposés sont 53/TCP et UDP.

Nous avons également configuré un serveur DNS secondaire dans le VPS-WEB. En effet le VPS-DNS transfert sa zone vers le VPS-WEB grâce au transfert AXFR (type de transaction DNS). 

Pour réaliser un serveur DNS secondaire il faut modifier le fichier de zone pour rajouter un nouveau record NS pointant vers notre nom de domaine : 

```
ns2     IN A     54.36.181.46
```

Et modifier le fichier named.conf pour autoriser le transfert de zone vers le VPS-WEB : 

```
allow-transfer { 54.36.181.46; 54.36.182.213; };
notify yes; // Active l'envoie de notifications de mis à jours de la zone au serveur(s) secondaire(s)
also-notify { 54.36.181.46; 54.36.182.213; }; // Précise les ip des serveurs secondaires qui vons recevoir la mis à jour de la zone
```

Enfin depuis le serveur secondaire (VPS-WEB), nous devons avoir une configuration proche du serveur primaire sauf qu'on a pas besoin de recréer un fichier de zone mais juste un named.conf, docker-compose.yml et d'un Dockerfile. : 

named.conf : 

```
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-4.ephec-ti.be." {
  type slave; // Ici on précise que c'est un serveur esclave (donc secondaire), dans le serveur primaire, c'était "master"
  file "/etc/bind/zone/l2-4.zone";
  masters { 54.36.180.12; };  // Adresse IP du serveur primaire
  allow-notify { 54.36.180.12; }; // Autorisation de l'envoie des mis à jour venant du serveur primaire
};
``` 

Le serveur secondaire est desormais opérationnel. Maintenant, revenons aux configurations des autres VPS (avant le déploiement dans le swarm). : 

- VPS-WEB : Héberge une DMZ dans laquelle nous pouvons trouver un serveur web NGINX ([www.l2-4.ephec-ti.be](http://www.l2-4.ephec-ti.be/) et blog.l2-4.ephec-ti.be). Du code PHP est exécuté dans ce serveur et une base de donnée MairiaDB est connecté via un réseau docker isolé (db_net).

Ce réseau est uniquement réservé aux communications entre PHP et MariaDB, NGINX est exclu pour empêcher un accès réseau immédiat à la DB en cas de compromission du serveur web.

VPS-MAIL : Héberge le serveur mail (mail.l2-4.ephec-ti.be).


### Déploiement dans le swarm

Pour déployé sur le swarm et avoir une haute disponibilité dans la majorité des services, il ne suffit pas de mettre les services dans le swarm et mettre un replicas 3 pour le service web par exemple.

Si nous faisons ça, nous auront une erreur principal lorsque le VPS-WEB tombe en panne. Le service web ne fonctionnera plus car les autres noeuds : VPS-DNS et VPS-MAIL, n'ont pas les configurations nécessaires pour héberger le site web et donc d'assurer de la redondance. Donc au lieu de mettre manuellement toute les configurations sur chaque VPS (ce qui n'est pas efficace en cas de mis à jours de services), nous avons utilisé une méthodes permettant d'avoir un dossier partagé entre les 3 VPS.

Nous utilison `NFS (Network File System)`. C'est un protocole de partage de fichiers qui permet à plusieurs machines d’accéder à des répertoires distants comme s’ils étaient locaux. Concrètement, un serveur NFS (souvent appelé exportateur) met à disposition un dossier (ex. /mnt/swarm-configs). Cela facilite la centralisation des fichiers de configuration ou des volumes de données dans des environnements distribués comme Docker Swarm. NFS est particulièrement utile pour garantir la cohérence des fichiers entre différents nœuds du cluster, car tous accèdent au même dossier partagé, en temps réel, sans duplication.

#### Installation et configuration du serveur NFS

Sur VPS-WEB (serveur NFS) : 

```
sudo apt update
sudo apt install nfs-kernel-server
sudo mkdir -p /mnt/swarm-configs
sudo chown nobody:nogroup /mnt/swarm-configs
```

Configuration du fichier /etc/exports : 

```
sudo nano /etc/exports
```

Ajout des lignes suivantes : 

Déclaration du répertoire partagé "/mnt/swarm-configs" dont l'accès est accordés aux clients : VPS-DNS et VPS-MAIL (on utilise leur ip).
```
/mnt/swarm-configs 54.36.180.12(rw,sync,no_subtree_check) 54.36.182.213(rw,sync,no_subtree_check) 
```
Application des changements : 

```
sudo exportfs -rav
sudo systemctl restart nfs-kernel-server
```

Maintenant on peut vérifier si le dossier partagé est fonctionnel en créant un fichier test depuis un autre VPS que VPS-WEB, par exemple VPS-DNS : 

```
touch /mnt/swarm-configs/test-from-dns.txt
```

Et sur VPS-WEB ou VPS-MAIL, on devrait voir le fichier créé : 

```
ls /mnt/swarm-configs
```

Maintenant Nous pouvons déployer un service dans le swarm en assurant sa haute disponibilité par exemple le service web : 

Copie de l'arborescense du VPS-WEB dans le dossier partagé : 

On crée un dossier "web" dans /mnt/swarm-configs puis on copie toutes les configurations

```
cp -r ~/web/nginx.conf /mnt/swarm-configs/web/nginx/
cp -r ~/web/certificate /mnt/swarm-configs/web/nginx/
cp -r ~/web/www /mnt/swarm-configs/web/php/
cp -r ~/web/my-resolve.cnf /mnt/swarm-configs/web/mariadb/
cp -r ~/web/init.sql /mnt/swarm-configs/web/mariadb/
```

Maintenant on a : 

```
/mnt/swarm-configs/web$
.
├── blog
│   └── index.html
├── docker-compose.yml
├── mariadb
│   ├── init-sql-volume
│   │   └── init.sql
│   └── my-resolve.cnf
├── nginx
│   ├── certificate
│   │   ├── blog-fullchain.pem
│   │   ├── blog-privkey.pem
│   │   ├── fullchain.pem
│   │   └── privkey.pem
│   └── nginx.conf
└── php
    └── www
        ├── certificate
        ├── index.html
        └── products.php
```

On modifie le docker-compose.yml pour le déployer dans le swarm (changement des chemins de fichiers, ajout des réplicas, etc.) et ensuite nous pouvons déployer notre service dans le swarm : 

```
docker stack deploy -c docker-compose.yml woodytoys
```
Avec `docker service ls` nous pouvons vérifier si nos services tournent correctement : 

![image](https://github.com/user-attachments/assets/cce4d7a0-b7c5-457e-9d97-6e809824ba69)

Nous pouvons tester la redondance avec certaines commandes : 

Exemple : 
`docker node update --availability drain VPS-WEB` --> Cela rend indisponible le noeud VPS-WEB (simule une panne)

Et pour vérifier si tout fonctionne toujours, il suffit de regarder dans les logs avec des commandes comme `docker service ps woodytoys_nginx`, ou juste regarder directement dans le navigateur si le site web est toujours fonctionnel.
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

```bash
docker run -d -p 8080:80 mrnobody0/nginx:1.25.4
```

L’accès à l’adresse `http://54.36.180.12:8080` confirme que la page est bien servie par NGINX.

![TP8_img12](https://github.com/user-attachments/assets/2af90227-e66f-45fe-8185-c30b0f0454cc)


### Publication sur Docker Hub

Pour publier l’image, nous avons utilisé les commandes suivantes :

```bash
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

```bash
docker swarm init
```

La commande renvoie un token d’invitation que l’on peut utiliser sur les autres noeuds :

```bash
docker swarm join --token <token> 54.36.180.12:2377
```


### Gestion des rôles

- Pour promouvoir un noeuds en `manager` :

```bash
docker node promote <hostname>
```

- Pour le rétrograder en `worker` :

```bash
docker node demote <hostname>
```

### Commandes utiles

![TP8_img6](https://github.com/user-attachments/assets/5c4a9e96-a31b-4db7-9b59-dba755c93979)

docker node ls --> Voir les noeuds et leur statut
docker node inspect --> Infos détaillées sur un noeud
docker node update --> Modifier les labels ou rôles
docker node promote/demote --> Change le type d'un noeud (Manager/Worker))
docker node rm --> Retirer un noeud du cluster

### Déploiement initial

Nous avons déployé un service simple :

```bash
docker service create --name demo_web -p 8080:80 mrnobody0/nginx:1.25.4
```
Le service peut être exécuté sur **n'importe quel noeud** du cluster. Il est automatiquement redéployé si un noeud tombe.

### Observation

- Le port 8080 est mappé sur tous les noeuds grâce au mode Swarm.
- Avec `replicas: 1`, si le conteneur tourne sur un noeud qui tombe, il sera redémarré sur un autre.
- Avec `replicas: 2` ou plus, la charge est répartie.

## 3. DNS Round Robin

Nous avons configuré la zone DNS de `l2-4.ephec-ti.be` pour utiliser le Round Robin sur plusieurs VPS.

### Exemple :

```dns
www IN A 54.36.180.12
www IN A 54.36.181.46
www IN A 54.36.182.213
```

Pour vérifier si le Round Robin est mis en place, nous pouvons utiliser cette commande --> ```dig @54.36.180.12 www.l2-4.ephec-ti.be +short``` et observé s'il y a trois IP affectés au site : 
  
![TP8_img17](https://github.com/user-attachments/assets/6e9e16cf-497a-40f8-9f74-4db5f4d3c2d6)

Et si nous faisons cette commande (```dig www.l2-4.ephec-ti.be +short```) plusieurs fois, nous pouvons observé que une alternance dans les IP retournées.

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

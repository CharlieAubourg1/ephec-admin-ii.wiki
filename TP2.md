# TP2 : Suite de la découverte de Docker


## 1. Les volumes Docker

### Commandes importantes

Création d'un Bind Mount pour partager un répertoire local avec un container :
```bash
sudo docker run -d -p 80:80 \
 --name web \
 --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
 mon-serveur-web-personnalise
```

Utilisation d'un volume Docker pour la persistance des données :
```bash
sudo docker run -d -p 80:80 \
 --name web-volume \
 --mount source=mon-volume,target=/usr/share/nginx/html/ \
 custom-nginx
```
Accéder au container :
```bash
sudo docker exec -it web-volume /bin/bash
```

### Différences entre Bind Mount et Volume Docker

- **Bind Mount** : permet de modifier facilement les fichiers depuis l'hôte.
- **Volume Docker** : conçu pour le stockage persistant et le partage entre containers.

## 2. Les réseaux Docker

### 2.1 Réseau par défaut

1. Récupérer les interfaces réseau et adresses IP des containers :
```bash
docker inspect <nom_du_container>
```
2. Tester la communication entre containers :
```bash
ping <adresse_IP_du_container>
```
3. Vérifier l'accès à Internet :
```bash
ping google.com
```
4. Avantages et inconvénients du réseau bridge par défaut :
   - ✅ Simple à utiliser, accès à Internet, communication entre containers sur le même hôte.
   - ❌ Pas de DNS interne, limité à un seul hôte, moins sécurisé.

### 2.2 Réseaux définis par l'utilisateur

Création d'un réseau dédié :
```bash
docker network create my-net
```

Ajout d'un container à ce réseau :
```bash
docker run --net=my-net --name=web-my-net custom-nginx
```

Inspection du réseau :
```bash
docker network inspect my-net
```

Les containers sur un réseau personnalisé peuvent se joindre par nom DNS, mais ne peuvent pas contacter ceux du réseau bridge.

## 3. Docker-compose

### Observation
Docker Compose facilite le déploiement d'infrastructures multi-containers avec gestion des volumes et réseaux. Tous les objets créés sont préfixés par le nom du projet.

### Commandes importantes
Lancer l'infrastructure :
```bash
docker-compose up -d
```
Arrêter et supprimer l'infrastructure :
```bash
docker-compose down
```

## 4. Exercices récapitulatifs

### 4.1 Mise en application simple
Création d'un `docker-compose.yaml` respectant l'infrastructure demandée.
Validation via :
```bash
docker-compose up -d
docker ps
docker network ls
docker volume ls
```
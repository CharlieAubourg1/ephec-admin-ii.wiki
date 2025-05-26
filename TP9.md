# TP9 :  High Throughput on Woodytoys

# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

Dans un environnement Docker Swarm, l'utilisation de la directive build dans un fichier docker-compose.yml n'est pas adaptée, car Swarm ne gère pas directement la construction d’images à partir d’un Dockerfile.
La construction de l’image doit se faire en amont dans une étape de CI/CD. Le rôle de Swarm est uniquement d’orchestrer le déploiement, pas de construire les images. Il faut alors dans un premier temps déployer les images sur DockerHub. Les images seront alors utilisées dans le docker-compose.yml au lieu d'utiliser : build on va alors utiliser ```image: monimage:latest```

Lors de ce TP suite à une erreur d'incompréhension toutes les étapes demandés ont été faites sur le service web déjà créé lors des TP 5 et 6

Le déploiement sur swarm est donc le déploiement qui a été effectué au TP8 dans un dossier partagé grâce à NFS.

![image](https://github.com/user-attachments/assets/988904e1-4742-4c73-9f11-8070bea474e4)

L'augmentation du nombre de replicas sur nos services permet alors de permettre la haute disponibilité si un des services tombe en panne docker swarm permet alors de redémarrer une instance sur un autre noeud cela permet aussi de faire du load balancing. Compliquer à tester car il faut beaucoup d'utilisateurs mais si nous éteignons un des services en le mettant en drain on peut constater que les autres services restent disponible

Voici d'autres options qui auraient pu être ajouter en plus des replicas pour améliorer les performances ainsi que la fiabilité des containers: 

- L'ajout de healthchecks aurait également pu être bénéfique car il permet de surveiller l'état de santé d'un container par exemple si une des routes de l'API devient non fonctionnel docker swarm peut directement la remplacer cela évite d'ajouter du traffic à un service qui est déjà en erreur.

- En utilisant le placement constraint pour la base de donnée cela permettrait de contrôler sur quel noeud un service s'execute c'est utile pour s'assurer qu'un service comme une base de donnée soit hebergé sur un noeud avec de meilleures performances (SSD, RAM, Securité...)


# 2. Mise en place d'une cache

Dans un premier temps il a fallu rajouter une image pour redis dans le ```docker-compose.yml``` ici nous avons décidé d'utiliser le port de défaut utiliser par redis soit le port 6379. Pour rajouter de la disponibilité nous avons également utilisé ```restart_policy: condition: on-failure``` cela permet de redémarrer le conteneur uniquement s'il plante afin d'assurer une haute disponibilité 


```bash
redis:
    image: redis:latest
    ports:
      - "6379:6379"
    networks:
      - db_net
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.role == web
```

On utilise un code python personnaliser qui n'existe pas dans une image docker déjà existante donc nous avons créé un Dockerfile qui installe les dépendances que nous utilisons dans notre **app.py**

```bash
FROM python:3.9-slim

WORKDIR /app
COPY . /app

RUN pip install flask redis

CMD ["python", "app.py"]
```

Ensuite voici le code Python : 

```python
from flask import Flask
import redis
import time

app = Flask(__name__)

# Connexion à Redis
r = redis.Redis(host='redis', port=6379, db=0)

@app.route('/')
def get_data():
    cached_value = r.get('expensive_result')

    if cached_value is not None:
        return f"(CACHE) Résultat : {cached_value.decode('utf-8')}"

    expensive_result = str(int(time.time()))  
    time.sleep(0.5)  

    r.setex('expensive_result', 60, expensive_result)

    return f"(DB) Résultat : {expensive_result}"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Ici dans un premier temps on essaye de récupérer la donnée en cache si elle n'est pas en cache on la récupère et on la met en cache pendant 60 secondes grâce à redis. Donc si on refait une requêtes dans les 60 prochaines secondes elle sera bien plus rapide

En faisant les test avec un localhost on se rend bien compte que le cache est bien mis en place et assure une faible latence en améliorant nettement les performances: 

![image](https://github.com/user-attachments/assets/27439851-6f4a-4209-a051-ba7c612d54f7)


# 3. CDN

Pour le CDN nous avons uiliser Gcore pour cela il a fallu enregistrer notre sous nom de domaine l2-4 dans gcore pour ensuite choisir un sous nom de domaine que Gcore va utiliser ici nous avons choisi gcore. Il a donc fallu enregistrer le record ```origin.l2-4 CNAME cl-gl3b37a6f4.gcdn.co.``` 
Nous pouvons alors vérifier que l'enregistrement du record a fonctionné sur Gcore ici c'est le cas : 

![image](https://github.com/user-attachments/assets/eff2c1f5-7dee-4eab-864d-31111f42862e)

dans notre serveur DNS une fois cela fait nous avons fait une demande aurpès de Gcore pour obtenir un certificat tls sur le ```origin```

![image](https://github.com/user-attachments/assets/a4bb8a04-3287-40a1-bbde-1a34c735bbdd)

De cette manière nous pouvons accéder au site via ```https://origin.l2-4.ephec-ti.be/``` et également par ```https://www.l2-4.ephec-ti.be/```
Nous avons ensuite rajouté une image dans notre image index.html : 

```html
<img src="https://origin.l2-4.ephec-ti.be/images/sunset.jpg" alt="sunset" />
```

on peu donc comparer les performances avec CDN et sans CDN on constate une légère différence avec une meilleure latence pour le CDN
![image](https://github.com/user-attachments/assets/7ae2e351-9da8-4804-8e82-dfdb66fd459e)


# 4. Database

Une des solutions pour améliorer les performances d'une DB est d'augmenter la réplication de celle-ci cela permet de copier la base de donnée d'une base principale (master) vers une ou plusieurs bases secondaires (slaves). Cela permet alors de faire du load balancing les lectures peuvent alors être effectuées sur les replicas et les écritures restent centralisés.

Avantages 👍 : 
- Amélioration des performances en lecture
- Haute disponibilité : En cas de panne c'est un serveur secondaire qui prend le relais
- Des test peuvent être fait sur des slaves pour ainsi ne pas affecté la prod

Inconvénients 👎 : 
- Légère latence de synchronisation entre Master et Slave
- Complexité de mise en place et de gestion 

Particularité : 
- On peut configurer un load balancer ou une logique applicative pour diriger les lectures vers les slaves et les écritures vers le master. 


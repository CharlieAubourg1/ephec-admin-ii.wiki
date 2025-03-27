# TP3 : Sécurisation des VPS

Noms des auteurs :  STOYANOV, AUBOURG, TEXIER, TALIDEC
Date de réalisation : 21 / 02 / 2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation
sudo apt update && sudo apt upgrade

Cette commande met à jour la liste des paquets (apt update) et installe les mises à jour disponibles (apt upgrade). Cela garantit que le système dispose des dernières corrections de sécurité et améliorations.

Validation : Exécution de apt list --upgradable pour vérifier qu’aucune mise à jour n’est en attente.

- [ ] Modifier le port d'écoute SSH par défaut. 
sudo nano /etc/ssh/sshd_config

sudo systemctl restart sshd

Cela empêche les attaques automatisées ciblant le port SSH par défaut (22). Après modification, sudo systemctl restart sshd applique les changements.

Validation : Test de la connexion SSH sur le nouveau port avec ssh -p <nouveau_port> user@ip.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img1.png)
- [ ] Créer un utilisateur avec des droits restreints
sudo adduser username

Cette commande crée un nouvel utilisateur avec un répertoire personnel et un mot de passe défini. Par défaut, il n’a pas de droits administratifs.

Validation : Exécution de id username pour vérifier les groupes auxquels l’utilisateur appartient.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img2.png)
- [ ] Désactiver l'accès SSH de l'utilisateur ```root```
sudo nano /etc/ssh/sshd_config

Cela empêche l’utilisateur root de se connecter directement en SSH, réduisant ainsi les risques d’attaques. Un redémarrage du service SSH est nécessaire (sudo systemctl restart sshd).

Validation : Tentative de connexion SSH avec root (ssh root@ip) qui doit être refusée.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img3.png)

- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

Commande : sudo apt-get install iptables

Cette commande installe iptables, un outil permettant de configurer les règles de filtrage du trafic réseau sous Linux. Il agit comme un pare-feu en autorisant ou bloquant certaines connexions en fonction des règles définies.

Commande : sudo iptables -L

Cette commande liste (-L) les règles de filtrage actuellement appliquées dans les différentes chaînes (INPUT, FORWARD, OUTPUT). Par défaut, si aucune règle spécifique n'est ajoutée, le trafic peut être ouvert à toutes les connexions.

Validation : Exécution de sudo iptables -L -v -n pour afficher les règles en détail (avec les nombres de paquets et adresses IP). Ensuite, des tests de connexion sont réalisés pour s’assurer que seules les connexions autorisées passent et que les connexions non souhaitées sont bloquées.

- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

sudo apt install fail2ban

sudo nano /etc/fail2ban/jail.local

J’ai choisi uniquement de modifier le port SSH pour qu’il corresponde au port personnalisé défini précédemment. Cela permet de protéger le service SSH sans changer les autres paramètres par défaut.

Validation : Redémarrage du service avec sudo systemctl restart fail2ban puis vérification avec sudo fail2ban-client status sshd pour s’assurer que le service fonctionne et surveille correctement les tentatives de connexion.

# Sécurisation et prise en main du VPS

## 2. Mise en place de l'authentification SSH par clé

Pour générer une paire de clés SSH, j'ai utilisé la commande suivante :

```sh
ssh-keygen -t ed25519 -C "Prenom"
```
Ensuite, j'ajoute ma clé publique sur mon serveur en mettant son contenu dans le fichier authorized_keys dans le dossier .ssh

### Affichage de la clé publique : 

```
cat ~/.ssh/id_ed25519.pub
```

### Désactivation de l'authentification par mot de passe : 

Il faut modifier une ligne dans le dossier de configuration : 

```
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Ajouter ou modifier la ligne suivante : 

```
PasswordAuthentication yes --> PasswordAuthentication no
```

Ensuite, il faut activer l'authentification par clé dans un autre fichier de configuration : 

```
sudo nano /etc/ssh/sshd_config
```

Ajouter ou modifier la ligne suivante : 

```
PubkeyAuthentication no --> PubkeyAuthentication yes
```
Enfin, redémarrer le service SSH pour appliquer les modifications : 

```
sudo systemctl restart ssh
```  
## 3.  Prise en main du VPS

### Test Docker :

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img6.png)

### Dockerfile et index.html : 

Dockerfile : 

```
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```
index.html : 

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>TP3</title>
  </head>
  <body>
    <p>Bienvenue sur le site du groupe l2-4</p>
  </body>
</html>
```

Le site web statique a été déployé sur l'ip suivante : 54.36.180.12

docker build :
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img4.png)

site web statique : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP3_img5.png)


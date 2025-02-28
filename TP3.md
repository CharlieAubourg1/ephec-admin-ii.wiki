# TP3 : Sécurisation des VPS

Noms des auteurs :  ....................................
Date de réalisation : ....................................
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
sudo apt-get install iptables
sudo iptables -L
Chain INPUT : Cette chaîne accepte tout le trafic entrant (policy ACCEPT) sans règles spécifiques définies pour l'instant.
Chain FORWARD : Cette chaîne a une politique par défaut de rejet (DROP) pour le trafic transitant par le pare-feu. Elle contient plusieurs règles :
DOCKER-USER : Tout le trafic est dirigé vers cette chaîne utilisateur Docker.
ACCEPT : Le trafic lié aux ponts Docker externes (docker-ext-bridges-v4) est accepté s'il est associé à des connexions établies ou liées.
DOCKER-ISOLATION-STAGE-1 et DOCKER : Le trafic est dirigé vers ces chaînes pour des traitements spécifiques à Docker.
ACCEPT : Une règle générale d'acceptation est présente, mais elle est probablement redondante étant donné les règles précédentes.
Chain OUTPUT : Cette chaîne accepte tout le trafic sortant (policy ACCEPT) sans règles spécifiques définies.
Chain DOCKER : Tout le trafic est rejeté (DROP) dans cette chaîne, ce qui signifie que par défaut, aucun trafic Docker n'est autorisé à moins d'être explicitement accepté par d'autres règles.
Chain DOCKER-ISOLATION-STAGE-1 et DOCKER-ISOLATION-STAGE-2 : Ces chaînes sont utilisées pour l'isolation des conteneurs Docker. Tout le trafic est dirigé vers DOCKER-ISOLATION-STAGE-2, où il est finalement rejeté (DROP).
Chain DOCKER-USER : Cette chaîne retourne tout le trafic (RETURN) au traitement normal, permettant ainsi aux utilisateurs de définir des règles personnalisées pour Docker.
Ces règles montrent une configuration de base pour un environnement Docker, avec une isolation stricte par défaut et des possibilités de personnalisation via la chaîne DOCKER-USER.

- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 





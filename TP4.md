# TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  ....................................
Date de réalisation : ....................................

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

- Hiérarchie de répertoires :

```
ephec-admin-ii
 ┣ img
 ┣ TP3
 ┃ ┣ Dockerfile
 ┃ ┗ index.html
 ┣ TP4
 ┃ ┗ configs
 ┃ ┣ configFiles
 ┃ ┃ ┣ l2-4.zone
 ┃ ┃ ┗ named.conf
 ┃ ┣ docker-compose.yml
 ┃ ┗ Dockerfile
 ┗ README.md

Les fichiers de configurations sont groupés par TP, dans leur dossier respectif
```

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

Pour commit sur le repoitory, nous le faisons avec notre machine local et non depuis le VPS pour avoir nos propres noms d'utilisateurs. Donc nous transférons les dossiers/fichiers modifiés vers notre machine local pour ensuite commit depuis cette dernière via ce type de commande : 

```
scp -i /chemin/vers/ta_cle_ssh.pem utilisateur@ip_du_vps:/chemin/du/fichier /chemin/local
```

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

Nous avons établis un Bind Mount sur le répertoire /etc/bind, ce qui permet de modifier les fichiers de configuration directement sur le vps. Tout ça grâce au fichier docker-compose.yml dans ./TP4/configs, où on peut trouver ces lignes :  

```
volumes:
      - ./configFiles/named.conf:/etc/bind/named.conf 
      - ./configFiles/l2-4.zone:/etc/bind/zone/l2-4.zone
```
Les fichiers named.conf et l2-4.zone situé sur l'hôte (dans .TP4/configs/configFiles/) sont montés dans le conteneur à l'emplacement /etc/bind/named.conf et /etc/bind/zone/l2-4.zone. Toute modification de ces fichiers sur l'hôte est immédiatement reflétée dans le conteneur après un build : 

```
docker compose down && docker compose up --build -d (J'arrête le serveur et le relance en le rebuildant en même temps pour prendre en compte toute les modifications)
```

### Nom de domaine 

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

Le conteneur BIND9 fonctionne correctement, ce dernier que nous avons nommé dns_test basé sur l’image internetsystemsconsortium/bind9:9.18 est en cours d’exécution. Il expose le port 53 en TCP et UDP, ce qui est normal pour un serveur DNS. Le statut Up indique qu'il n'y a pas d'erreur majeure empêchant son exécution : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img1.png)

Le serveur DNS répond aux requêtes, la commande dig @localhost www.google.com a obtenu une réponse valide avec un code NOERROR. L’IP retournée (172.217.169.4) correspond bien à une adresse de Google : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img2.png)

La réponse contient le flag ra (Recursion Available), ce qui signifie que le serveur est capable d’effectuer des requêtes récursives pour résoudre des noms de domaine.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

Interdiction de la récursion et de la mise en cache : 

recursion no; → Désactive la récursion (le serveur ne résout pas les requêtes pour d’autres domaines).
allow-query-cache { none; }; → Interdit la mise en cache.

Requêtes acceptées depuis tout l’Internet : 

allow-query { any; }; → Permet à n’importe quelle machine d’envoyer des requêtes.

Définition du serveur comme maître de zone et interdiction du transfert de zone : 

type master; → Définit le serveur comme maître de la zone.
allow-transfer { none; }; → Désactive le transfert de zone, empêchant ainsi d’autres serveurs d’obtenir une copie des enregistrements DNS.

- Pourquoi interdit-on la récursion ? 

Un serveur autoritaire doit uniquement répondre aux requêtes concernant sa propre zone. Il ne doit pas agir comme un résolveur pour d’autres domaines. De plus, un serveur DNS récursif mal sécurisé peut être utilisé pour des attaques de type IP Spoofing. Donc on l'interdit pour ne répondre qu’aux requêtes pour ses propres zones et ignorer les requêtes pour d’autres domaines.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

Oui, pour permettre aux adresses IP associées à notre sous-domaine d'être résolues en noms de domaine. De plus Les zones de recherche inversée sont utilisées par certaines applications, comme NSLookup. Si aucune zone de recherche inversée n'est configurée sur le serveur vers lequel NSLookup pointe, on recevra un message d'erreur lors de l'appel de l'outil .


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.

named.conf ([Version à jour du fichier named.conf](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/TP4/configs/configFiles/named.conf)): 

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-4.ephec-ti.be." {
  type master;
  file "/etc/bind/zone/l2-4.zone";
  allow-transfer {
    none;
  };
  inline-signing yes;
  dnssec-policy default;
};
```

l2-4.zone ([Version à jour du fichier l2-4.zone](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/TP4/configs/configFiles/l2-4.zone)): 

```
$ORIGIN l2-4.ephec-ti.be.
$TTL 3600
@       IN SOA  ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
        2025031501  ; Numéro de série (YYYYMMDDXX)
        3600        ; Rafraîchissement
        1800        ; Tentatives en cas d'échec
        604800      ; Expiration
        86400       ; TTL minimum
)

@       IN NS    ns.l2-4.ephec-ti.be.
ns      IN A     54.36.180.12
www     IN CNAME ns  
```


Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

Dockerfile : 
```
FROM ubuntu/bind9

RUN mkdir -p /etc/bind/zone

COPY configFiles/named.conf /etc/bind/named.conf
COPY configFiles/l2-4.zone /etc/bind/zone/l2-4.zone

RUN apt-get update && apt-get -y install nano && \
    chown -R bind:bind /etc/bind/zone && \
    chmod -R 770 /etc/bind/zone

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

- Comment avez-vous validé votre image ? 

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

l2-4 IN NS ns.l2-4.ephec-ti.be.
ns.l2-4 IN A 54.36.180.12

- Montrez via des screenshots que la délégation fonctionne.  

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img5.png)

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img6.png)

- Expliquez avec vos mots ce que signifie chaque test

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  
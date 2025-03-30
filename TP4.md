# TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  ....................................
Date de réalisation : ...........30/03/2025...............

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

Les commits sont effectués depuis notre machine locale afin d'utiliser nos propres noms d'utilisateur. Le transfert des fichiers entre le VPS et la machine locale se fait via **SCP** : 

```
scp -i /chemin/vers/ta_cle_ssh.pem utilisateur@ip_du_vps:/chemin/du/fichier /chemin/local
```

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

Nous avons mis en place un Bind Mount sur le répertoire /etc/bind, permettant de modifier les fichiers de configuration directement sur le vps. Tout ça grâce au fichier docker-compose.yml dans ./TP4/configs, où on peut trouver ces lignes :  

```
volumes:
      - ./configFiles/named.conf:/etc/bind/named.conf 
      - ./configFiles/l2-4.zone:/etc/bind/zone/l2-4.zone
```
Les fichiers named.conf et l2-4.zone situé sur l'hôte (dans .TP4/configs/configFiles/) sont montés dans le conteneur à l'emplacement /etc/bind/named.conf et /etc/bind/zone/l2-4.zone. Toute modification de ces fichiers sur l'hôte est appliquée en reconstruisant le conteneur : 

```
docker compose down && docker compose up --build -d 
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

#### **Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre?** 

| Fonctionnalité | Instruction dans `named.conf` |
|-----------------|--------------------------------|
| Interdiction de la récursion et mise en cache | `recursion no;`  et `allow-query-cache { none; };` |
| Accepter les requêtes depuis Internet | `allow-query { any; };` |
| Serveur maître de la zone et interdiction du transfert | `type master;` et `allow-transfer { none; };` |

#### **Pourquoi interdit-on la récursion ?** 

Un serveur autoritaire doit uniquement répondre aux requêtes concernant sa propre zone. Il ne doit pas agir comme un résolveur pour d’autres domaines. De plus, un serveur DNS récursif mal sécurisé peut être utilisé pour des attaques par IP Spoofing qui exploitent la récursion pour surcharger une cible avec du trafic DNS.


#### **Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?**  

Oui. Une **zone inverse** permet la résolution d'IP en noms de domaine. Elle est utile pour certaines applications (ex: `nslookup`) et aide à la validation des requêtes DNS.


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

### **Quelles commandes avez-vous utilisées?**

Nous avons utilisé cette commande : 
```
dig @ns110.ovh.net l2-4.ephec-ti.be
``` 

### **Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

Code de réponse : NOERROR → Cela signifie que la requête a été traitée avec succès et qu'il n'y a pas d'erreur dans la configuration de la délégation de la zone.

Section AUTHORITY : l2-4.ephec-ti.be. IN NS ns.l2-4.ephec-ti.be. → Le serveur interrogé (ns110.ovh.net) reconnaît que la zone est déléguée au serveur ns.l2-4.ephec-ti.be.

Section ADDITIONAL : ns.l2-4.ephec-ti.be. IN A 54.36.180.12 → Le serveur OVH fournit également l'adresse IP associée au serveur de noms, ce qui confirme que la délégation est bien en place.

Donc la délégation de la zone est correcte : OVH renvoie bien notre serveur DNS comme autorité pour l2-4.ephec-ti.be.

### **Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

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

### **Comment avez-vous validé votre image ?** 

## 1.3. Délégation de la zone

### **Indiquez ici les deux Resource Records à transférer à la zone parente**

l2-4 IN NS ns.l2-4.ephec-ti.be.
ns.l2-4 IN A 54.36.180.12

### **Montrez via des screenshots que la délégation fonctionne.**  

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img5.png)

## 1.4. Validation du serveur autoritaire

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP4_img6.png)

### **Expliquez avec vos mots ce que signifie chaque test**

Delegation01 :

Erreur : Pas assez de serveurs autoritaires (1 au lieu de 2) et pas assez d'adresses IPv4 : Le serveur de noms ns.l2-4.ephec-ti.be manque de redondance, il faudrait un second serveur.

Note : Pas d'adresses IPv6 : Aucun serveur de noms avec adresse IPv6 n'est configuré. Il en faudrait au moins 2 si IPv6 est utilisé.

Delegation02

Info : Adresses IP uniques : Les adresses IP des serveurs de noms sont uniques et ne se dupliquent pas.

Delegation03

Info : Paquet de réponse valide : La taille du paquet contenant la réponse DNS est correcte (304 octets).

Delegation04

Info : Vérification des serveurs autoritaires : Le serveur ns.l2-4.ephec-ti.be a bien été identifié comme autoritaire.

Delegation05

Info : Pas de CNAME sur les serveurs de noms : Aucun serveur de noms n'utilise un alias CNAME, ce qui est correct.

Delegation06

Info : SOA présent : Tous les serveurs de noms retournent un enregistrement de type SOA, ce qui est standard pour une zone DNS.

Delegation07

Note : Serveur ns2.l2-4.ephec-ti.be non reconnu par la zone parente : Le serveur secondaire ns2.l2-4.ephec-ti.be n'est pas encore configuré correctement dans la zone parente.

### **Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications.**

Le test de validation a révélé plusieurs points à améliorer, notamment la redondance des serveurs de noms autoritaires. Nous avons actuellement un seul serveur de noms avec une adresse IPv4, ce qui contrevient aux bonnes pratiques qui recommandent au moins deux serveurs, et aucune adresse IPv6 n’est configurée.
 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

Ajout des paramètres suivants dans `named.conf` :

```
inline-signing yes;
dnssec-policy default;
```

### **Après redémarrage de votre serveur, quels changements observez-vous?**

Après le redémarrage du serveur, plusieurs informations apparaissent dans les logs. Il y a notamment des messages indiquant que la zone DNS pour l2-4.ephec-ti.be est chargée avec succès. On observe également que le serveur BIND a chargé des clés DNSSEC pour la validation des zones signées.
 
## 2.2. Validation de la clé publique via la zone parente

### **Documentez la procédure de création du record DS**

Générer la KSK dans le répertoire bind : 

```
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE -f KSK l2-4.ephec-ti.be
```

Utiliser l'outil dnssec-dsfromkey : 

```
dnssec-dsfromkey -2 /etc/bind/Kl2-4.ephec-ti.be.+008+57857.key
```

### **Reproduisez ici votre record DS.** 

Record DS : 
```
l2-4.ephec-ti.be. IN DS 57857 8 2 7D29934F2FF4FDB0A508041AD78B157FBC8BCCDF342F55B3AFA5859A9919298D
```

## 2.3. Tester la sécurisation d'une zone DNS

### **Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés.**

Voici le test réalisé : 

```
dig +dnssec l2-4.ephec-ti.be

; <<>> DiG 9.18.33-1~deb12u2-Debian <<>> +dnssec l2-4.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4726
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 4, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232
;; QUESTION SECTION:
;l2-4.ephec-ti.be.              IN      A

;; AUTHORITY SECTION:
l2-4.ephec-ti.be.       3600    IN      SOA     ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. 2025032905 3600 1800 604800 86400
l2-4.ephec-ti.be.       3600    IN      RRSIG   SOA 13 3 3600 20250413170440 20250330160440 7516 l2-4.ephec-ti.be. AUNmOpNH/dgpHQZkwkKFoctvvZT0dyfdfKKqWI8wfBo3Ad1m/ILp3aTQ +xchA9CRFyoxg4qYb5a7uOwLfTdnSw==
l2-4.ephec-ti.be.       3600    IN      NSEC    blog.l2-4.ephec-ti.be. NS SOA RRSIG NSEC DNSKEY TYPE65534
l2-4.ephec-ti.be.       3600    IN      RRSIG   NSEC 13 3 3600 20250413074359 20250330160440 7516 l2-4.ephec-ti.be. /JuXL2oou3I/6L2PuXbkugdJPM8IXPAgUY8FNRly8T6gtBaCicV8a22U L/BmimETBPqmHOB8JUKPvqzuDH3t1Q==

;; Query time: 27 msec
;; SERVER: 213.186.33.99#53(213.186.33.99) (UDP)
;; WHEN: Sun Mar 30 18:03:49 UTC 2025
;; MSG SIZE  rcvd: 392
```
On observe que : 

- La zone DNS pour l2-4.ephec-ti.be est bien signée avec DNSSEC, comme le montre l'enregistrement RRSIG dans la section d'autorité.
- Le domaine renvoie une signature pour l'enregistrement SOA, ce qui prouve que la zone utilise DNSSEC.

## 2.4. Configurer un résolveur pour valider le DNSSEC

### **Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?**

Pour vérifier si un résolveur DNS valide DNSSEC, il est possible d'utiliser les directives suivantes dans le fichier de configuration BIND :

``` 
    dnssec-enable yes;
    dnssec-validation auto;
```
Ces options permettent de s'assurer que le serveur DNS va valider les signatures DNSSEC des réponses qu’il reçoit.  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  
## 1. Introduction

Voici une analyse de sécurité de l'ensemble de nos services configurés sur nos VPS. Nous avons déployé plusieurs services notamment un serveur DNS (primaire et secondaire), la configuration de plusieurs services web ainsi qu'un serveur mail. Dans ce rapport, nous analyserons en détail la sécurité de chacun de ces services.

## 2. Schéma réseau et identification des biens

### 2.1 Schéma réseau

Infrastructure réseau : 

![schema-reseau-final drawio](https://github.com/user-attachments/assets/1f6e9a73-5143-45f1-a1bb-dc710fac955c)

#### Description : 

Notre environnement se compose de trois VPS principaux, chacun protégé par un pare-feu :

- VPS‑DNS : IPv4 54.36.180.12, IPv6 2001:41d0:302:2200::5e72
- VPS‑WEB : IPv4 54.36.181.46, IPv6 2001:41d0:302:2200::5e97
- VPS‑MAIL : IPv4 54.36.182.213, IPv6 2001:41d0:302:2200::5e6e

Le VPS-DNS héberge le serveur DNS primaire (ns.l2-4.ephec-ti.be), dont les ports exposés sont 53/TCP et UDP. 

Comme nous pouvons le voir dans le schéma, ce dernier transfert sa zone (ns.l2-4.ephec-ti.be) vers un serveur DNS secondaire (VPS-WEB) grâce au transfert AXFR (type de transaction DNS). 
Le VPS-WEB héberge : 
- Une DMZ dans laquelle nous pouvons trouver un serveur web NGINX (www.l2-4.ephec-ti.be et blog.l2-4.ephec-ti.be) exposé sur les ports 80 et 443/TCP. 
- Un conteneur PHP-FPM (port interne 9000/TCP), exécutant le code applicatif.
- Une base de données MariaDB (image mariadb:11.1), connectée via un réseau Docker dédié (db_net).

Ce réseau est uniquement réservé aux communications entre PHP et MariaDB, NGINX est exclu pour empêcher un accès réseau immédiat à la DB en cas de compromission du serveur web.

Enfin, le VPS-MAIL héberge un conteneur docker-mailserver (image docker-mailserver:latest) configuré pour les protocoles SMTP, IMAP et POP3 (ports 25, 143, 465, 587, 993). Il est également connecté à un réseau overlay Swarm (10.0.2.84).

L’ensemble des services est orchestré via Docker Swarm, avec chaque VPS configuré comme nœud manager.

### 2.2 Identification des biens

L'identification des biens est essentiel pour organiser efficacement l'analyse des risques. Elle permet ici de recenser l'ensemble des éléments critiques de notre infrastructure woodytoys qu'ils soient matériels, logiciels, informationnels ou immatériels. Il faut protéger ces bien contre les menaces car leur compromission pourrait affecter l'accessibilité et la confidentialité des données.
 
#### 2.2.1 Biens matériels et infrastructure

Notre infrastructure repose sur 3 VPS distincts, hébergés chez OVH. Il constitue la base de nos services et représente donc un bien critique. Leur bonne configuration leur mise à jour régulière.


- VPS-DNS : héberge le serveur DNS primaire.

- VPS-WEB : héberge le serveur web, les applications PHP, ainsi qu’un serveur DNS secondaire.

- VPS-MAIL : dédié à la gestion de la messagerie.

L'infrastructure réseau qui et également géré par OVH (notamment les connexions, les routeurs et d'autres équipement mis en place). Un incident sur ces vps pourrait avoir une grande incidence qui serait donc de notre responsabilité en terme de régles de pare feu et de services qui se retrouvent exposés.


#### 2.2.2 Biens logiciels et systèmes

Ces biens englobent des services que nous avons installés et configurés ainsi que les couches logiciels ci-dessous :

- Système d'exploitation Debian : OS utilisé sur tous nos vps
- Services réseau : BIND pour la résolution DNS, NGINX pour l’hébergement web, MariaDB pour les bases de données, et Docker-mailserver pour la messagerie.
- Conteneurs Docker : Nos services sont hébergés sur des conteneurs ce qui permet de mieux contrôler les communications interservices.
- Pare-feux et outils de surveillance : UFW pour le filtrage des ports, Fail2Ban pour la détection de comportements anormaux.

Ces services sont interconnectés et un service dépend d'autres services qu'il faudra donc prendre en compte pour l'analyse de sécurité


#### 2.2.3 Données

Nous gérons différents types de données sensibles qui méritent une attention particulière :

- Données utilisateurs : stockées dans la base MariaDB, elles incluent potentiellement des informations personnelles ou confidentielles.
- Contenu des boîtes mail : courriels envoyés et reçus, pièces jointes, métadonnées ; ils peuvent contenir des informations personnelles, sensibles ou confidentielles, et doivent donc être protégés contre l’accès non autorisé.
- Zones DNS : informations critiques pour le routage des requêtes vers nos services.
- Certificats et clés privées : nécessaires pour le chiffrement TLS/SSL (HTTPS, SMTPS).
- Logs système et applicatifs : utiles pour l’analyse en cas d’incident, mais pouvant contenir des données sensibles.
- Fichiers de configuration : ils définissent le comportement des services et contiennent parfois des secrets (mots de passe).

Toutes ces données demande une attention particulière en fonction de leur niveau de sensibilité si ces données seraient exposés.


#### 2.2.4 Bien immatériels

Pour finir il y a certains bien qui ne sont pas technique mais qui restent tout aussi important. A notre échelle ils sont moindres mais à l'échelle d'une entreprise qui proposerait ces services cela pourrait comprendre une perte d'image et de réputations auprès des utilisateurs, des problèmes de conformités avec la réglementation RGPD qui impose un niveau de protection des données ou bien encore la continuité des services car les services DNS MAIL et WEB sont indispensable au fonctionnement d'une entreprise.

## 3. Vulnérabilités et menaces

Cette section présente les vulnérabilités que nous avons identifiés et qui sont liés au bien que nous avons cités précédemment elle est structurée selon 3 axes : la confidentialité, l'intégrité et la disponibilité. L'objectif est de mettre en évidence les faiblesses qui pourraient être exploitées sur les vps.


### 3.1 Service DNS

#### 3.1.1 Confidentialité
- Transferts de zone non autorisés
- Sniffing DNS : les requêtes DNS non chiffrées peuvent être interceptée-
- Fuites d'informations dans les enregistrements

#### 3.1.2 Intégrité
- DNS cache poisoning
- Zone non signée ou mal signée en DNSSEC
- Modification non autorisée des zones DNS

#### 3.1.3 Disponibilité
- Attaques DOS sur le service DNS
- Absence de monitoring ou d’alertes
- Défaillance de synchronisation entre primaire et secondaire


### 4.2 Service Web

#### 4.2.1 Confidentialité
- HTTPS fonctionne mais pas de certificat valide
- Accès non autorisé à la base de données
- Logs d'erreurs concernant des données sensibles

#### 4.2.2 Intégrité
- Renouvellement des certificats TLS
- Droits excessif sur la base de donnée/utilisation de root
- Injections SQL sur MariaDB
- FAilles XSS

#### 4.2.3 Disponibilité
- Attaques DDOS
- Pas de limite sur la taille des uploads 
- absence de mise en cache
- Problèmes de scalability lors de pics de trafic

### 3.3 Service Mail

#### 3.3.1 Confidentialité
- Interception d'emails non chiffrés
- Accès non autorisé aux comptes
- Stockage non sécurisé des mails

#### 3.3.2 Intégrité
- email spoofing
- Mauvaise configuration (SPF,DKIM,DMARC)
- Falsification de journaux de logs

#### 3.3.3 Disponibilité
- Attaque DDOS
- Blocage du serveur si perçu comme spammeur 
- Erreur lors de la configuration des ports


### 3.4 VPS

#### 3.4.1 Confidentialité
- Accès SSH vulnérable
- Pare-feu mal configuré
- Comptes utilisateurs trop permissifs

#### 3.4.2 Intégrité
- Système d'exploitation pas à jour
- Logs modifiables ou supprimable
- Manipulation directe sans validation (yes/no)

#### 3.4.3 Disponibilité
- Ressources systèmes limitées (RAM, CPU)
- Attaque DDOS
- Aucun système de backup configuré

### 3.5 Docker 

#### 3.5.1 Confidentialité
- Mot de passe ou tokens définis en clair dans les fichiers docker-compose.yml
- Utilisation d'image non vérifiées 

#### 3.5.2 Intégrité 
- Image docker obsolète ou non maintenues
- Conteneurs exécutés avec droit root

#### 3.5.3
- Aucune limitation des ressources sur un containeur
- Conflits de ports
---

## 4. Analyse des risques


| N° | Menace                                   | Probabilité | Impact | Estimation du risque | Contre-mesure                                                                 |
|----|------------------------------------------|-------------|--------|----------------------|--------------------------------------------------------------------------------|
| 1  | Transfert de zone DNS non autorisé       | Moyenne     | Moyen  | Moyen                | configurer BIND correctement                                                  |
| 2  | Sniffing DNS (requêtes non chiffrées)    | Forte       | Moyen  | Fort                 | Utilisation de DNS over TLS/HTTPS                                             |
| 3  | DNS cache poisoning                      | Moyenne     | Fort   | Fort                 | Activation de DNSSEC                                                          |
| 4  | Service DNS indisponible (DoS, désynchro)| Moyenne     | Moyen  | Moyen                | Monitoring, alertes, serveurs secondaires DNS                                 |
| 5  | HTTPS sans certificat valide             | Moyenne     | Moyen  | Moyen                | Obtention et renouvellement automatique via Let's Encrypt                     |
| 6  | Accès non autorisé à la base de données  | Moyenne     | Fort   | Fort                 | Comptes limités en tant qu'invité, base de donnée en local                    |
| 7  | Injections SQL sur MariaDB               | Moyenne     | Fort   | Fort                 | Validation des entrées, requêtes préparées                                    |
| 8  | Attaque DDoS sur site web                | Moyenne     | Moyen  | Moyen                | Utilisation de Fail2Ban                                                       |
| 9  | Stockage non sécurisé des mails          | Moyenne     | Faible | Moyen                | Chiffrement des mails sur l'espace de stockage                                |
| 10 | Email spoofing                           | Moyenne     | Moyen  | Moyen                | Mise en place correcte de SPF, DKIM, DMARC                                    |
| 11 | Interception d’emails                    | Moyenne     | Moyen  | Moyen                | TLS obligatoire entre serveurs SMTP                                           |
| 12 | VPS sans pare-feu / SSH vulnérable       | Forte       | Fort   | Fort                 | Pare-feu configuré, clé SSH uniquement, Fail2Ban                              |
| 13 | Système VPS pas à jour                   | Forte       | Fort   | Fort                 | Mises à jour automatiques ou régulières                                       |
| 14 | Conflits de ports Docker                 | Faible      | Faible | Faible               | Communications entre les membres de groupes sur l'utilisation des ports + schéma réseau |
| 15 | Droits root dans Docker                  | Moyenne     | Fort   | Fort                 | Exécuter les conteneurs en tant qu’utilisateur non root                       |



---

## 5. Contre-mesures mises en place

### 1. Transfert de zone DNS non autorisé 

Une des contres-mesures misent en place se situe dans la configuration du fichier named.conf, pour restreindre le transfert de zone (AXFR) il faut déterminer les adresses ip qui ont accès à cette zone, dans notre cas, le VPS-WEB (serveur DNS secondaire) : 

Avec cette ligne on autorise seulement cette adresse ip à accèder à la zone 

```
allow-transfer { 54.36.181.46; };
```

Il y a aussi le filtrage réseau géré par le firewall (ufw) pour bloquer les connexions TCP/53 non autorisés

![image](https://github.com/user-attachments/assets/e13334dc-cdae-4e73-87a0-45fb175cb056)

### 2. Sniffing DNS (requêtes non chiffrées)

La contre-mesure mis en place a été de bloquer les ports DNS sortants non autorisés (UDP/53, TCP/53) pour forcer l’usage interne

### 3. DNS cache poisoning 

Les contre-mesures misent en place ont été, d'abords de désactiver la récursivité sur les serveurs autoritatifs : `recursion no;` (depuis le named.conf) et 
d'ctiver DNSSEC sur toutes les zones (signatures RRSIG, NSEC) `inline-signing yes;` | `dnssec-policy default;`

### 4. Service DNS indisponible (DoS ou désynchronisation)

Les contre-mesures misent en place :

- Déploiement de serveurs secondaires DNS synchronisés via AXFR (ex: sur VPS-WEB)
- Protection réseau avec fail2ban et ufw

![image](https://github.com/user-attachments/assets/5afb7a26-f7dc-4c7c-a6ad-0721e74dfd9e)

### 5. HTTPS sans certificat valide

Contre-mesure mise en place : 

- Utilisation de Let's Encrypt 

### 6. Accès non autorisé à la base de données

Contre-mesure mise en place : 

- Application du principe du moindre privilège : utilisateurs BDD avec droits restreints
- MariaDB non exposée à l’extérieur : uniquement en overlay db_net

### 7. Injections SQL sur MariaDB

Pour se protéger des contre les injections SQL, nous avons limité les permissions des utilisateurs SQL afin de restreindre les actions possibles en cas d'exploitation d'une faille. De plus dans le code du container PHP nous utilisons une requête préparer

### 8. Attaque DDoS sur site web

Ici nous avons décidé d'utiliser fail2ban ainsi que notre parefeu bien configuré pour bloquer automatiquement les IP ayant un comportement suspect. Cela permet de limiter l'impact des attaques de déni de service

### 9. Stockage non sécurisé des mails

Les mails stockés sur nos serveurs sont chiffrés, ce qui empêche tout accès non autorisés aux données personnelles même dans le cas ou le serveur est compromis

### 10. Email spoofing

Pour lutter contre l'usurpation d'identité par mail (email spoofing) nous avons configuré SPF, DKIM ainsi que DMARC. Grâce à cela l'origine des mails et authentifié pour ainsi pouvoir filtrer les mails suspects 

### 11. Interception d’emails

L’implémentation du protocole TLS sur les serveurs SMTP garantit que les emails sont chiffrés. Même si les mails sont interceptés on ne peut pas récupérer leur contenu.

### 12. VPS sans pare-feu / SSH vulnérable

Pour sécuriser l'accès à notre vps nous avons désactivé l'accès à notre VPS par l'utilisation de mot de passe pour l'utilisateur root et le guestuser (qui est notre utilisateur principal sur tous les vps) Le port ssh a été changé est et différent sur tous les vps. Nous avons également mis en place une authentification par clé SSH

Nous utilisons également le pare feu UFW pour ouvrir uniquement les ports nécessaires sur notre vps ainsi que fail2Ban pour bloquer les accès non autorisés sur nos services.

### 13. Système VPS pas à jour

Ce point reste à améliorer. Dans notre situation actuel à chaque connexion sur nos vps nous exécutons un sudo apt update && sudo apt upgrade 

### 14. Conflits de ports Docker 

Afin d'éviter les conflits de ports, une liste des ports utilisés a été mises en place dans nos services de communications interne pour chaque VPS pour ainsi éviter tout conflit 

### 15. Droits root dans docker 

Les conteneurs dockers sont exécutés avec des utilisateurs non-root afin de limiter les conséquences en cas de compromission du système 


---
## 6. Gestion des risques résiduels et plans de réaction

### 6.1 Risques résiduels

Malgrès tout cela il nous reste encore des risques résiduels pour lequel il existe des solutions que nous allons mettre en place prochainement

Nous utilisons un renouvellement manuel qui n'est pas le plus adapté. Nous avons correctement utilisés Let's encrypt cependant ce renouvellement n'est pas encore automatisé. C'est une des prochaines choses à faire pour éviter l'expiration de notre certificat sans s'en rendre compte.

De plus concernant les mises à jours de notre VPS cela est fait manuellement et n'est pas encore automatisé. En effet, cela est important pour pouvoir permettre la maj des patch de sécurité qui sont importants.

Il faudrait également mettre en place des scripts qui permettent de redémarrer un container docker en cas de panne pour assurer la disponibilié car actuellement ils sont mis à jour manuellement.

De plus des risques sont présent car nos systèmes de logs ne sont pas configurer pour tous nos services ce qui peut causer des problèmes d'intégrité car on ne peut pas vérifier directement si il y a des problèmes , la plupart des test sont fait à la main.

Il serait également intéressant de créer un système de dashboard pour avoir tous nos logs au même endroit afin de créer des alertes avec prometheus par exemple.

### 6.2 Détection, réaction, récupération

- **Détection** :

Outil / Méthode | Cible | Détail
-- | -- | --
fail2ban | VPS (SSH, mail, web) | Surveillance active des logs, bannissement automatique sur activité suspecte
Journaux système | fail2ban, ufw, dns, log mail| Analyse régulière des fichiers syslog, auth.log, mail.log, etc.

- **Réaction** :
En cas de compromission ou de restriction d'accès, nous avons mis en place des règles pour maintenir la disponibilité de nos services. Pour rétablir un service facilement une copie de nos configurations est faite à la fois sur nos pc et à la fois sur gitHub pour pouvoir réagir rapidement et rétablir un service rapidement. 

Pour l'ensemble de nos VPS nous avons décidé qu'en cas de problème une analyse de tous nos VPS étaient nécessaire pour remédier aux problèmes. Une fois cela fait les services seront rouverts et une documentation de l'incident doit être fait et poster sur notre service de communication en interne afin que tous les membres du groupes soient tenu au courant de l'incident et puissent rétablir le plus rapidement possible nos services si ça arrive à nouveau.


- **Récupération** :

Concernant notre RTO nous pensons avoir besoin que de 3 heures à compter de la découverte d'un problème afin de le résoudre s'il est sur UN seul VPS. Et nous pensons avoir besoin de 10H pour le RPO.
A notre échelle ces délais ne sont pas très importants car nos services sont utilisés à des biens éducatifs mais sur une échelle plus grandes ces délais doivent être réduit davantage afin d'éviter toute indisponibilité prolongé des services.
En effet, nous avons été confronté plusieurs fois à des problèmes et nous avons du réinitialiser nos VPS pour remettre toute les configurations notamment par exemple sur le serveur DNS auquel nous avons perdu accès. Etant donné que des copies des fichiers sur les vps sont faites de temps en temps il est plus facile pour nous de restaurer nos services étant donnés que les services utilisés sur ce cour sont à petite échelle. 


Nous avons également penser à développer notre communication en cas de problèmes majeures avec un VPS ou un service qui serait DOWN. En effet, sur nos moyens de communications, des listes de choses à faire ont été créés pour éviter ce genre de problèmes et pour éviter d'être bloquer ont été créer de cette manière et en suivant les comptes rendues précédant du TP nous pouvons remettre nos services rapidement en ligne

---

## 7. Amélioration continue

Voici comment nous procédons pour appliquer une amélioration continue de nos systèmes:

Fréquence | Activité | Détail
-- | -- | --
Mensuel | Vérification des règles UFW, des ports ouverts, et du comportement de Fail2ban | Les règles de pare-feu sont revues à l’aide de ufw status et les logs Fail2ban analysés avec fail2ban-client status.
Bimensuel | Vérification des certificats TLS | Les dates de validité des certificats Let’s Encrypt sont vérifiées manuellement (pour plus d'optimisation il faut automatisé le renouvellement des certificats)

### Mises à jour régulières

Pour éviter les bugs inattendus ou les incompatibilités, on utilise des versions fixes dans nos images Docker. On a décidé de rarement utiliser les versions latest dans nos fichiers de déploiement, pour garder le contrôle sur les versions.

Pour rester à jour sur les nouvelles failles de sécurité, chaque membre de l’équipe est responsable de suivre une ou deux sources fiables dans le domaine de la cybersécurité. L'idée, c’est que tout le monde se spécialise un peu sur un sujet (ex : sécurité des applications web, conteneurs Docker, protocoles réseau, etc.), ce qui permet de couvrir plus large sans que ce soit trop lourd pour une seule personne.

CERT-FR : pour les alertes de sécurité officielles en France.

OWASP Top 10 : pour comprendre les principales failles web et comment les prévenir.

NIST National Vulnerability Database : base de données avec les CVE (failles connues).

---

## 8. Utilisation d’intelligence artificielle

- **Outils utilisés** : ChatGPT (OpenAI)
- **Utilisation** :
  - Génération du template markdown : https://chatgpt.com/share/68276b2b-f1ac-8007-8862-adef5dad7423 
  - Aide sur les procédures
  - Debug
  - Correction syntaxique
  - Trouver certaines commandes

---


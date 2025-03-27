# TP4 : Mise en place et sécurisation du DNS public

---

## 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

### 1.1. Préparation

#### Mise en place de l’environnement de travail

**Organisation du VPS**

- Hiérarchie de répertoires :

```
.
├── README.md
├── TP3
│   ├── Dockerfile
│   └── index.html
├── TP4
│   └── configs
│       ├── Dockerfile
│       ├── configFiles
│       │   ├── l2-4.zone
│       │   └── named.conf
│       └── docker-compose.yml
│       
├── configs
│   └── configFiles
│       ├── l2-4.zone
│       └── named.conf
└── img
```

#### Méthode de configuration

1. **Mise en place de la configuration** :  
   - Installation et configuration de Bind9 dans un conteneur Docker.  
   - Création des fichiers de configuration (`named.conf`, `zone file`).  
   - Création du `Dockerfile` et `docker-compose.yml`.  

2. **Mise en production de la configuration** :  
   - Déploiement du conteneur avec `docker-compose up -d`.  
   - Vérification du bon fonctionnement du serveur avec `dig`.  
   - Résolution des erreurs éventuelles et ajustement des permissions.  

**Nom de domaine**  
Le domaine utilisé dans ce TP est : `l2-4.ephec-ti.be`.  

---

### 1.2. Mise en place du serveur autoritaire

#### 1.2.1 Premier test du container

Commande Docker pour démarrer un container Bind :

```
docker run --name dns -p 53:53 ubuntu/bind9
```

Test depuis le VPS :

```sh
dig @localhost www.google.com
```

#### 1.2.2. Configuration du mode autoritaire

Fichier `named.conf` :

```sh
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

#### 1.2.3. Construction d’une image pour votre serveur autoritaire

Fichier `Dockerfile` :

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

### 1.3. Délégation de la zone

Ajoutez les Resource Records à la zone parente `ephec-ti.be` :

```sh
l2-4    IN    NS    ns.l2-4.ephec-ti.be.
ns.l2-4 IN    A     54.36.180.12
```

---

## 2. Sécurisation DNSSEC

### 2.1. Génération des clés et signature de la zone

Ajoutez ces lignes à votre fichier de zone :

```sh
inline-signing yes;
dnssec-policy default;
```

Redémarrez votre serveur DNS et analysez les résultats de cette configuration.

### 2.2. Validation de la clé publique via la zone parente

Générez le Record DS :

```
```

Ajoutez ce record dans votre page Wiki Github.

### 2.3. Tester la sécurisation d’une zone DNS

Vérifiez la configuration DNSSEC avec Dig :

```sh
dig @1.1.1.1 +dnssec www.nixcraft.com
```

Utilisez des outils en ligne comme [[DNSSEC Analyzer](https://dnssec-analyzer.verisignlabs.com/)](https://dnssec-analyzer.verisignlabs.com/) pour valider votre configuration.
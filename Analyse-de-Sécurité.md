## 1. Introduction

Voici une analyse de sécurité de l'ensemble de nos services configurés sur nos VPS. Nous avons déployé plusieurs services notamment un serveur DNS, la configuration de plusieurs services web ainsi qu'un serveur mail. Dans ce rapport, nous analyserons en détail la sécurité de chacun de ces services.

## 2. Schéma réseau et identification des biens

### 2.1 Schéma réseau

Infrastructure réseau : 

![schema-reseau drawio(2)](https://github.com/user-attachments/assets/be5a66d7-7e66-4b4b-9203-2694153fa47a)

#### Description : 

Notre environnement se compose de trois VPS (le quatrième n'est pas encore utilisé). Un pour le DNS, un pour le Web et un pour la messagerie

Chacun protégé par un firewall, et tous dans un cluster Docker Swarm pour l’orchestration des conteneurs. Les adresses IP sont les suivantes :

- VPS‑DNS : IPv4 54.36.180.12, IPv6 2001:41d0:302:2200::5e72
- VPS‑WEB : IPv4 54.36.181.46, IPv6 2001:41d0:302:2200::5e97
- VPS‑MAIL : IPv4 54.36.182.213, IPv6 2001:41d0:302:2200::5e6e

Le cluster Docker Swarm regroupe les trois VPS en tant que nœuds managers. Les ports du Swarm sont 2377/TCP, 7946/TCP & UDP 4789/UDP.

### 2.2 Biens à protéger

| Bien | Type | Description | Sensibilité (CIA) |
|------|------|-------------|-------------------|
| Base de données utilisateurs | Logique | Données personnelles stockées | C: Élevée, I: Moyenne, D: Moyenne |
| Service Web | Service | Accès public à l'application | C: Moyenne, I: Élevée, D: Élevée |
| DNS interne | Service | Résolution de noms pour les services internes | C: Faible, I: Élevée, D: Moyenne |
| VPS (Docker Host) | Physique/virtuel | Hôte des conteneurs applicatifs | C: Moyenne, I: Moyenne, D: Élevée |
| ... | ... | ... | ... |

---

## 3. Vulnérabilités et menaces
### Mickaël
Pour chaque bien identifié, lister les vulnérabilités potentielles et les menaces associées.

> Astuce : Utilisez la triade **Confidentialité, Intégrité, Disponibilité** pour guider l’analyse.

| Bien | Vulnérabilités | Menaces potentielles | CIA affecté |
|------|----------------|----------------------|-------------|
| Web Server | Logiciel non à jour | Exploitation RCE | C, I |
| DNS | Mauvaise configuration | Empoisonnement DNS | I, D |
| Mail | Authentification faible | Spoofing / Phishing | C, I |
| Docker Host | Ports exposés | Intrusion réseau | D |

---

## 4. Analyse des risques
### Mickaël
| # | Bien | Menace | Probabilité | Impact | Niveau de risque | Contre-mesure envisagée |
|---|------|--------|-------------|--------|------------------|--------------------------|
| 1 | Web | Injection SQL | Moyenne | Élevé | Élevé | Filtrage d'entrée, WAF |
| 2 | Mail | Credential stuffing | Élevée | Élevé | Élevé | Authentification forte |
| 3 | DNS | Détournement de cache | Faible | Élevé | Moyen | DNSSEC |
| 4 | Docker VPS | Escalade de privilèges | Moyenne | Élevé | Élevé | Isolation des conteneurs |
| ... | ... | ... | ... | ... | ... | ... |

---

## 5. Contre-mesures mises en place

| Contre-mesure | Cible | Type (technique, organisationnelle, physique) | Détail de mise en œuvre | Vérification |
|---------------|-------|---------------------------------------------|--------------------------|--------------|
| Firewall | VPS | Technique | UFW avec règles spécifiques | sudo ufw status verbose |
| Chiffrement par clé | VPS | Techinque | Éviter la connexion par mot de passe pour renforcer la sécurité du VPS | Visible à la connexion |
| Fail2ban | VPS | Technique | Sert à vérifier les fichiers de log pour détecter des activités suspectes | sudo fail2ban-cient status |
| Gestion des users | VPS | Technique | Supprimer l'accès SSH de root et créer un user avec des droits restreints | sudo -v |
| DNSSEC | Serveur DNS | Technique | Fournir une signature cryptographique pour chaque RR | Utilisation de dig |

---

## 6. Gestion des risques résiduels et plans de réaction

### 6.1 Risques résiduels

| Bien | Risque | Justification |
|------|--------|----------------|
| Web | Attaque zero-day | Aucun patch disponible |
| VPS | Panne matérielle | VPS externe, dépendant du fournisseur |
| Mail | Spoofing externe | Limites de SPF/DKIM/DMARC |

### 6.2 Détection, réaction, récupération

- **Outils de détection** : fail2ban, journaux système, alertes Prometheus
- **Réaction** : procédures internes, contact du responsable sécurité
- **Récupération** :
  - RPO : 1h (sauvegardes horaires)
  - RTO : 3h (procédure de restauration automatisée)

---

## 7. Amélioration continue

- Revues mensuelles de la configuration
- Mises à jour régulières documentées
- Simulations d'incidents internes (tabletop)
- Veille OWASP / CERT-FR / NIST

---

---

## 8. Utilisation d’intelligence artificielle

- **Outils utilisés** : ChatGPT (OpenAI)
- **Utilisation** :
  - Génération de template visuel pour le site web
  - Aide sur les procédures

---


# TP7 : Sécurisation du service mail

Noms des auteurs : AUBOURG, TEXIER, STOYANOV, TALIDEC

# Introduction

Ce document présente la mise en place et la sécurisation complète de notre service mail utilisant Docker-Mailserver. La solution intègre le chiffrement TLS, l'authentification du domaine (SPF/DKIM/DMARC) et le filtrage du spam pour créer un système de messagerie robuste et prêt pour la production.

Environnement de travail et organisation

Notre service mail est déployé sur un VPS dédié avec les caractéristiques suivantes :

Hostname : mail.l2-4.ephec-ti.be
Adresse IP : 54.36.182.213
DNS inverse configuré correctement

Les autres services sont répartis sur des VPS distincts pour une meilleure isolation et sécurité.
 
1. Mise en place du service mail
Étapes principales de configuration

Installation de base :
wget https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master/{compose.yaml,mailserver.env}
docker compose up -d
Configuration des variables d'environnement :
Fichier mailserver.env configuré avec :
SSL_TYPE=letsencrypt
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1

- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation.

docker exec mailserver /bin/sh -c "echo 'Test technique' | mail -s 'Validation' user@l2-4.ephec-ti.be"

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP7_img0.png)
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP7_img1.png)

### Réponses aux questions

Gestion des utilisateurs :
Les utilisateurs sont gérés via le fichier /etc/postfix/accounts.cf dans le conteneur.

Commande pour le consulter :

docker exec mailserver cat /etc/postfix/accounts.cf

Ce fichier liste les utilisateurs virtuels (non système) au format utilisateur@domaine|motdepasse, ce qui permet une gestion simple et centralisée des comptes.
________________________________________
Format des boîtes mail :
Le format de stockage des mails est consultable avec :

docker exec mailserver postconf -n | grep mail_location

Résultat : mail_location = maildir:/var/mail/%d/%n/Maildir

Cela indique l’usage du format Maildir, où chaque mail est un fichier, stocké dans un répertoire dédié par utilisateur.
Ce format présente plusieurs avantages, notamment en termes de performance, de fiabilité et de compatibilité avec de nombreux clients de messagerie. Il facilite également les sauvegardes et les migrations, car chaque message étant un fichier, il est plus simple de manipuler et transférer les données.


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
Ports ouverts :
587 (Soumission): STARTTLS (explicite)
993 (IMAPS): TLS implicite

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  

	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
Envoi : Port 587 avec STARTTLS

	- Même question pour la réception.  
Réception : Port 993 avec TLS implicite


### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A
 
![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP7_img2.png)
Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF
SPF permet d’indiquer quelles adresses IP sont autorisées à envoyer des mails pour un domaine donné. Cela aide à empêcher l’usurpation d’identité.
debian@vps-5c723a4d:~$ dig TXT l2-4.ephec-ti.be +short
"v=spf1 ip4:54.36.180.12 ip4:54.36.181.46 " "ip4:54.36.182.213 ip6:2001:41d0:302:2200::5e72 mx -all"

- Documentez et commentez le résultat MXToolbox de cette étape.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP7_img3.png)

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/TP7_img4.png)
### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM.
 
Génération de la clé DKIM :
Depuis le conteneur Docker du serveur mail :

docker exec mailserver setup config dkim

Cela génère automatiquement les fichiers de configuration et la paire de clés (privée/publique) utilisée pour la signature des e-mails.

Récupération de la clé publique :
Sur l’hôte, récupère le contenu à ajouter dans le DNS :
cat mail.txt
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

Received: from mail.l2-4.ephec-ti.be (mail.l2-4.ephec-ti.be [54.36.182.213])
	by relay-1.us-west-2.tx-prod (Postfix) with ESMTPS id 4F77A49792D
	for <Tk59C95wFJguDJ@dkimvalidator.com>; Fri, 18 Apr 2025 07:27:37 +0000 (UTC)
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=l2-4.ephec-ti.be;
	s=mail; t=1744961255;
	bh=frcCV1k9oG9oKj3dpUqdJg1PxRT2RSN/XKdLCPjaYaY=; h=To:From:Subject;
	b=ENxOn28eMtJhd62+bH2dSILZ7Z9H5Fq4NiYV+IrON1PigTiHDfgukwRShO2cY17/C
	 E+cvSlkW4VjM0tb0nrvpE2cA41Z++vuv9mbyPbwna0pdyGqf9kEvAJxNitp2E1AOhh
	 yVkxHb0pP3+XFMhiidEO7gHzSiRgk7UOSupdnuntoDdhmwsV19p2iSIil77SOSisxB
	 xjbTUDKnbrRzYIGizkY+Sw20SzQEfVvkDDw3z+ukfJ/QwEmEfDDhjvhp0Vr6GPaPhk
	 3yx/ZYtx2B83iozssrmND0nQs+YndAVWtrNA+ogi76tx5Zs0qKXK8svjZe/Jge0c8C
	 SNll4i3mg83mQ==
Message-ID: <fabd7415-429e-4a97-8298-82291f06d2a4@l2-4.ephec-ti.be>
Date: Fri, 18 Apr 2025 09:27:34 +0200
MIME-Version: 1.0
Content-Language: en-GB
To: Tk59C95wFJguDJ@dkimvalidator.com
From: Bogomir Stoyanov <admin@l2-4.ephec-ti.be>
Subject: DKIM Validate
Content-Type: text/plain; charset=UTF-8; format=flowed
Content-Transfer-Encoding: 7bit

Le serveur émetteur identifié dans l'en-tête est mail.l2-4.ephec-ti.be avec l'adresse IP 54.36.182.213. Cette IP correspond à l'enregistrement A du domaine, ce qui confirme que l'e-mail provient bien d'une source autorisée pour ce domaine.
Une signature DKIM est présente et bien structurée. Le domaine utilisé pour signer est l2-4.ephec-ti.be avec le sélecteur mail. L'algorithme de signature utilisé est rsa-sha256, ce qui est conforme aux standards actuels.
Les en-têtes signés incluent To, From et Subject, ce qui garantit que les champs les plus sensibles du message n'ont pas été modifiés en transit. Le bloc de signature (b=) et le hash du corps (bh=) sont correctement fournis.
Aucune erreur de format n’est visible dans la signature. Elle est conforme aux spécifications DKIM, bien intégrée dans l’en-tête, et prête à être vérifiée par les serveurs de réception.
4o



### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat
MXToolbox obtenu. 

Dans le DNS :
_dmarc.l2-4.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:postmaster@l2-4.ephec-ti.be"

Le test via MXToolbox confirme que l'enregistrement DMARC est correctement configuré pour le domaine l2-4.ephec-ti.be. L’enregistrement a la politique p=none, ce qui signifie qu'il n'y a pas encore de mesures strictes appliquées aux messages échouant les tests SPF/DKIM, mais des rapports sont envoyés à postmaster@l2-4.ephec-ti.be. Cela permet d’observer l'impact de DMARC sans rejet immédiat de messages.
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?

docker exec mailserver /bin/sh -c "echo -e 'Subject: Test spam\n\nXJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-TEST-EMAIL*C.34X' | mail -s 'Test spam' user@l2-4.ephec-ti.be"
X-Spam-Flag: YES
X-Spam-Level: **************************************************
X-Spam-Status: Yes, score=87.0

docker exec mailserver sa-learn --spam /var/mail/l2-4.ephec-ti.be/user/Maildir/.Spam/cur/*
docker exec mailserver sa-learn --ham /var/mail/l2-4.ephec-ti.be/user/Maildir/cur/*
--spam : apprend à reconnaître les spams

--ham : apprend ce qui est du bon courrier

## 2.3. Filtrage du spam

1. Activation et Configuration

Activation :
Modification du fichier mailserver.env :
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1  # Conserver les spams avec en-têtes
SA_TAG=2.0                    # Marquer les emails avec score > 2
SA_TAG2=6.0                   # Marquer clairement les spams (score > 6)
SA_KILL=15.0                  # Rejeter les spams évidents (score > 15)
Redémarrage du service :
docker compose restart

Configuration avancée :
Personnalisation des règles dans /etc/spamassassin/local.cf :
docker exec -it mailserver nano /etc/spamassassin/local.cf
rewrite_header Subject [SPAM]
required_score 5.0
whitelist_from *@l2-4.ephec-ti.be


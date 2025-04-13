## Bug report - SERVFAIL

---

### Description du bug

#### Contexte
Lors de la mise en ligne de la zone `l2-4.ephec-ti.be` sur notre serveur DNS primaire, la résolution échoue avec une erreur `SERVFAIL`.

#### Résultat attendu
Lorsque l’on effectue un `dig` sur un enregistrement dans la zone (ex : `SOA`, `A`, `MX`), le serveur DNS doit répondre correctement avec le status `NOERROR`.

exemple : 

```
dig @54.36.180.12 l2-4.ephec-ti.be SOA

; <<>> DiG 9.18.33-1~deb12u2-Debian <<>> @54.36.180.12 l2-4.ephec-ti.be SOA
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36674
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 863630c8c8f532030100000067fbdd13d1d254fdb60208ca (good)
;; QUESTION SECTION:
;l2-4.ephec-ti.be.              IN      SOA

;; ANSWER SECTION:
l2-4.ephec-ti.be.       3600    IN      SOA     ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. 2025040516 14400 3600 604800 86400

;; Query time: 0 msec
;; SERVER: 54.36.180.12#53(54.36.180.12) (UDP)
;; WHEN: Sun Apr 13 15:49:39 UTC 2025
;; MSG SIZE  rcvd: 118
``` 

#### Résultat obtenu
Or la réponse du serveur DNS est `SERVFAIL`.

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bug-report_img1.png)

---

### Analyse du problème

1. **Symptôme 1** : `SERVFAIL` avec `dig` :
   - Commande : `dig @54.36.180.12 l2-4.ephec-ti.be SOA`
   - Résultat obtenu : `SERVFAIL`
   - Conclusion : Le serveur DNS ne répond pas à la requête SOA, ce qui signifie qu’il y a un problème avec la zone.
   
2. **Symptôme 2** : Erreur de parsing dans le fichier de zone :
   - Commande : `docker logs dns` (le nom de notre conteneur)
   - Résultat : ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bur-report_img3.png)
   - Conclusion : Il y a une erreur de syntaxe dans le fichier de zone.

---

### Correction du bug

1. **Corriger la ligne dans le fichier de zone** :
   - Le problème vient du fait qu'une ligne est trop longue dans le fichier de zone et ne peut pas être correctement lu par le serveur.
   - Découper le record `TXT` du DKIM et aussi du SPF sur plusieurs lignes.

C'est à dire de cette forme là : 

```
@ IN TXT ("v=spf1 ip4:54.36.180.12 ip4:54.36.181.46 "
          "ip4:54.36.182.213 ip6:2001:41d0:302:2200::5e72 mx -all")

; DKIM Record for mail server

mail._domainkey.l2-4.ephec-ti.be. IN TXT (
  "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA24GXVt7AV6P9CghlkimB+XHk0WpM/lSYoEo1QxduETpZ7AUln0d3afYllF"
  "M6HhvCBWFO9VuBEAVo2nJxEcpyE4NEbsgzW8IRy0SF+8p0y/+WtNmsud/di63EN6mRIvpGKldq3BRwNhmEpworDgh0sh4yOxkQMnsbvE5otlVClWfZZcnArW438/fyS5BpDS5"
  "ONMKqc2cDgqzLBFkstTTwLsxFr67AyIaDmhm6j1dJwubdxPnSl7YtZPC0cyPFeh0O0kPiC4hpoN6UVAtKgikA3AegNvg1NjDgP0LdjZtHm/TH+GR+DubbCVd7PEcIz8V5v914"
  "hb27o4B07cYgsrpAKwIDAQAB"
)
```

3. **Redémarrage du serveur dns** :
   - Après avoir corrigé la zone, redémarrez le serveur dns pour appliquer les modifications :
     ```bash
     docker restart dns 
     ```

---

### Validation

#### Procédure de validation :
1. **Commande 1** : `dig @54.36.180.12 l2-4.ephec-ti.be SOA`
   - Résultat attendu : Le serveur doit répondre normalement avec les informations SOA.

3. **Commande 2** : Utiliser Zonemaster pour vérifier la résolution DNS.
   - Résultat attendu : Le test Zonemaster ne doit plus signaler d'erreurs critiques. (Il met une dizaines de minutes avant de signaler l'erreur `SERVFAIL` lorsqu'on essait de reproduire le bug)

#### Vérification

Avant : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bug-report_img2.png)

Après : 

![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bug-report_img4.png)

L'erreur dans délégation est normal, on a établi un serveur secondaire pour la redondance, et ce dernier n'est pas encore enregistré dans la zone parente.


#### Analyse Wireshark

- Requête DNS SOA envoyée depuis le client vers le serveur (Erreur de syntaxe toujours présente dans le fichier de zone): 
  ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bug-report_img5.png)
  Requête bien transmise. Le client envoie une requête SOA au serveur DNS (connectivité OK).

- Réponse DNS avec code `Serveur failure` (après avoir résolu l'erreur) :
  ![](https://github.com/CharlieAubourg1/ephec-admin-ii/blob/main/img/bug-report_img6.png)
  Le serveur reçoit la requête, mais renvoie un code d’erreur `Serveur failure`, ce qui indique un problème dans le traitement interne de la zone.


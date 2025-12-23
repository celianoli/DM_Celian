# 1) Injection SQL

## Description détaillée
Une injection SQL est une faille de sécurité dans une application web qui utilise une BDD, sa permet à l’attaquant d’injecter du code SQL dans une requête qui va lui permettre d’accéder au compte utilisateur.  
Voici l’exemple d’une injection SQL :

**Exemple d’un formulaire de connexion :**
```sql
SELECT * FROM utilisateurs WHERE login = 'celian' AND motdepasse = 'celian';
````

Si l’attaquant met comme login :

```
' OR '1'='1
```

et laisse le mot de passe vide, la requête devient :

```sql
SELECT * FROM utilisateurs WHERE login = '' OR '1'='1' AND motdepasse = '';
```

Comme 1 = 1 est toujours vrai, la clause WHERE devient alors inutile, la requête va retourner tous les utilisateurs de la table, l’attaquant va pouvoir contourner l’authentification.

### Risques sur le système

Le risque sur le système d’une injection SQL est élevé car elle donne à l’attaquant un contrôle direct sur la BDD :

1. Vol de données sensibles
2. Modification ou suppression de données sur la BDD
3. Une prise de contrôle sur le système
4. Nuire à la crédibilité et à la réputation de l’entreprise

### Sécurisation

Pour sécuriser contre les injections SQL il y a plusieurs méthodes de sécurité :
Il faut utiliser des requêtes paramétrées, il ne faut pas concaténer les entrées utilisateurs dans les requêtes SQL.

Exemple :

```php
// Requête préparée sécurisée
$stmt = $pdo->prepare("SELECT * FROM users WHERE username = :username AND password = :password");
$stmt->execute([':username' => $username, ':password' => $password]);
```

Ensuite mettre à jour régulièrement la SGBD, valider et filtrer les données saisies par l’utilisateur, limiter les privilèges du compte SQL utilisé par l’application, mettre en place un système d’alerte pour détecter les tentatives suspectes.

---

## 2) XSS (Cross-Site Scripting)

### Description détaillée

Le XSS est une attaque ou un utilisateur injecte du code malveillant, généralement du JavaScript, dans une page web, ce code s’exécute automatiquement dans le navigateur des utilisateurs qui visitent le site.

**Exemple d’une attaque XSS :**

```html
<form method="get" action="recherche.php">
    <input type="text" name="q" placeholder="Rechercher...">
    <button type="submit">OK</button>
</form>
```

Dans la recherche.php, le site affiche directement la recherche :

```php
<p>Résultats pour : <?php echo $_GET['q']; ?></p>
```

L’attaquant va pouvoir mettre dans le champ de recherche :

```html
<script>alert("Vous êtes piraté !")</script>
```

Et quand l’utilisateur va ouvrir la page avec ce paramètre, le navigateur va alors exécuter le script.

### Risques sur le système

1. Modification ou injection de contenu trompeur
2. Vol de cookies et de sessions
3. Une propagation d’attaque vers d’autres utilisateurs du site
4. Exécution de script malveillants côté client
5. Redirection vers des sites malveillants
6. Nuire à la crédibilité et à la réputation de l’entreprise

### Sécurisation

Pour éviter et se protéger contre les attaques XSS il faut :

* Désactiver l’exécution de code injecté via les champs utilisateurs.
* Utiliser une validation stricte des données saisies (nettoyage des entrées).
* Filtrer les entrées utilisateurs avant de les afficher en encodant les caractères spéciaux :

```php
echo htmlspecialchars($message, ENT_QUOTES, 'UTF-8');
```

* Valider les données côté serveur et nettoyer les données côté client.
* Mettre à jour régulièrement les bibliothèques et Framework utilisés.

---

## 3) Brute Force

### Description détaillée

Le Brute Force est une attaque qui consiste à tester automatiquement un grand nombre de combinaisons possible d’identifiants (login/mot de passe) jusqu’à trouver la bonne.
Il existe plusieurs types d’attaque par brute force. Voici quelques exemples :

1. Brute force simple : test systématique de toutes les combinaisons possibles de caractères
2. Attaque par Dictionnaire : test de mots de passe courants
3. Credential stuffing : réutilisation d'identifiants volés sur d'autres sites pour tenter de se connecter
4. Reverse brute force : On fixe un mot de passe courant et on l’essai sur une liste d'utilisateurs
5. Rainbow Table Attack : utilise des tables précalculées de hachages pour retrouver des mots de passe rapidement

### Risques sur le système

Le risque des attaques brutes forces sont :

1. Accès non autorisé aux comptes d’un utilisateur ou d’un compte admin
2. Une prise de contrôle totale du système
3. Vol ou fuite de données sensible

### Sécurisation

Pour sécuriser et éviter les attaques par brute force il faut :

1. Utiliser une authentification Multifacteur (2fA)
2. Des mots de passe robuste avec plusieurs caractère spéciaux,
3. Mettre en place des captchas pour bloquer les attaques qui sont automatique.
4. Une limitation des tentatives avec un blocage après plusieurs tentatives de connexion échouées

---

## Sécurisation d'une base MySQL

Dans le TP FlopSecurity, chaque utilisateur de la base MySQL a son propre compte avec un mot de passe. Chaque compte n’a que les droits nécessaires pour son rôle (lecture, écriture, administration). Ainsi, si un compte est compromis, l’attaquant ne peut pas tout faire, ce qui protège les données et limite les risques.

---

## Connexion SSH

Pour sécuriser openssh-server il faut donc :

* Désactiver l'accès root direct
* Désactiver l’authentification par mot de passe (autoriser que les clés SSH)
* Limiter le nombre de tentative de connexion
* Changer le port par défaut pour réduire les scans automatiques
* Restreindre aux utilisateurs/groupes autorisés
* Forcer l’utilisation de protocoles et algorithmes sécurisés
* Activer la journalisation détaillée
* Mettre à jour régulièrement open SSH

**Fichiers à modifier :**

* `/etc/ssh/sshd_config` → fichier principal côté serveur
* Logs : `/var/log/auth.log` (Debian/Ubuntu) pour surveiller les tentatives de connexion.

**Paramètres à sécuriser :**

* Accès root : `PermitRootLogin no`
* Méthode d’authentification : `PasswordAuthentication no` et `ChallengeResponseAuthentication no`
* Port SSH : changer le port par défaut (ex. `Port 2222`)
* Utilisateurs autorisés : `AllowUsers utilisateur1 utilisateur2`
* Limitation des connexions : `MaxAuthTries`, `MaxSessions`, `LoginGraceTime`
* Désactivation des options inutiles : `X11Forwarding no`, `PermitTunnel no`, etc.
* Cryptographie : forcer l’usage d’algorithmes modernes (Ciphers, MACs, KexAlgorithms)
* Journalisation : `LogLevel VERBOSE`

**Exemple de configuration sécurisée (/etc/ssh/sshd\_config) :**

```ssh
# Port
Port 2222

# Protocole sécurisé uniquement
Protocol 2

# Interdire root
PermitRootLogin no

# Authentification par clé uniquement
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM yes

# Restreindre les utilisateurs autorisés
AllowUsers celian admin

# Limiter les tentatives et connexions
MaxAuthTries 3
MaxSessions 2
LoginGraceTime 30

# Désactiver les fonctionnalités inutiles
X11Forwarding no
AllowAgentForwarding no
PermitTunnel no

# log détaillés
LogLevel VERBOSE
```

---

## Firewall

### Rôle

Protéger un réseau ou un système informatique contre les cyberattaques en filtrant le trafic entrant et sortant.

### Configuration

* Installer et activer le firewall.
* Bloquer tout par défaut.
* Ouvrir les ports nécessaires.
* Surveiller et adapter les règles.

**Configuration d’un firewall avec UFW :**

```bash
sudo ufw enable
sudo ufw allow 22/tcp     # SSH
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS
sudo ufw deny 3306/tcp    # Bloquer MySQL depuis l’extérieur
sudo ufw allow from 192.168.1.10 to any port 22 proto tcp
sudo ufw status verbose
```

**Paramètres configurables :**
Règles de filtrage selon adresses IP, ports, protocoles et applications, profils réseau, journalisation, VPN/proxy, interfaces réseau, routage, certificats, listes d’accès spécifiques, etc.

---

## Rôle des autres solutions de sécurisation

Les mises à jour système corrigent régulièrement les failles de sécurité et améliorent la stabilité.

**Exemple sous Linux :**

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Configuration sécurisée d'Apache2

1. **Réduire les informations sensibles**
   Fichier : `/etc/apache2/conf-enabled/security.conf`

   ```
   ServerTokens Prod
   ServerSignature Off
   ```
2. **Désactiver les modules inutiles**

   ```bash
   sudo a2dismod autoindex status cgi
   ```
3. **Gérer les droits et permissions**

   ```bash
   chmod -R 750 /var/www/html
   chown -R www-data:www-data /var/www/html
   ```
4. **Forcer le HTTPS**

   ```
   <VirtualHost *:80>
       ServerName celiancv.com
       Redirect permanent / https://celiancv.com/
   </VirtualHost>
   ```
5. **Sécuriser les en-têtes HTTP**
   Dans `/etc/apache2/conf-enabled/security.conf` :

   ```
   Header always set X-Content-Type-Options "nosniff"
   Header always set X-XSS-Protection "1; mode=block"
   Header always set X-Frame-Options "SAMEORIGIN"
   Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
   ```
6. **Limiter les méthodes HTTP**

   ```
   <Directory "/var/www/html">
      <LimitExcept GET POST HEAD>
         Deny from all
      </LimitExcept>
   </Directory>
   ```

### Réécriture d'URL

La réécriture d’URL avec Apache n’est pas une vraie mesure de sécurité mais peut avoir une influence indirecte.

* **Positif** : masque la structure interne du site.
* **Négatif si mal configurée** :

  * Redirection ouverte
  * Path Traversal
  * Fuite d’informations sensibles
  * Bypass de restrictions

---

## Veille technologique

**Publications de l'ANSSI utiles pour sécuriser un site web :**
Mettre à jour le site et ses plugins, utiliser des mots de passe forts, limiter les accès aux fichiers sensibles, activer HTTPS, limiter les thèmes/plugins inutiles, sauvegarder le site, bien gérer les droits d’administration, mettre une authentification à plusieurs facteurs et protéger les cookies.


**Résumer en quelques mots les risques identifiés par OWASP** : 
Les risques principaux identifiés par OWASP sont : des failles qui permettent de prendre le contrôle du site (contrôle d’accès cassé), des défauts de sécurité sur les mots de passe, des bugs qui dévoilent des infos sensibles, des failles de configuration, l’absence de protection contre les robots, de mauvaises protections des données et l’utilisation de logiciels non sûrs.

Les risques principaux :
* Mauvaise gestion des accès (contrôle d’accès cassé)
* Défaut dans la gestion des mots de passe
* Fuites d’informations sensibles
* Mauvaise protection des ressources (fichiers, serveurs)
* Problèmes de mises à jour ou plugins non sûrs
* Défauts de configuration de sécurité
* Attaques par robots automatiques
* Mauvaise gestion des données
* Mauvaise utilisation des APIs

Ces risques permettent aux pirates de voler, modifier ou casser le site web.

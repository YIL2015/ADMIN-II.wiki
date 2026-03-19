# TP3 : Sécurisation des VPS

Noms des auteurs : Paule
Date de réalisation : Mars 2026

---

## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

> ⚠️ Aucun mot de passe ni information sensible n'est inclus dans ce wiki (accessible publiquement).

---

### ✅ Mettre à jour le système d'exploitation

**Commandes utilisées :**
```bash
sudo apt update
sudo apt upgrade -y
```

**Validation :**
La commande `sudo apt update` ne retourne plus de paquets à mettre à jour. Le système est à jour.

---

### ✅ Modifier le port d'écoute SSH par défaut

**Commandes utilisées :**
```bash
sudo nano /etc/ssh/sshd_config
# Modifier la ligne : Port 22 → Port 4933

sudo systemctl restart sshd
```

**Validation :**
```bash
# Depuis une machine distante, vérifier que l'ancien port est fermé
# et que le nouveau fonctionne
ssh paule@91.134.137.126 -p 4933
```

La connexion sur le port 4933 fonctionne ✅. La connexion sur le port 22 est refusée ✅.

---

### ✅ Créer un utilisateur avec des droits restreints

**Commandes utilisées :**
```bash
# Création de l'utilisateur
sudo adduser paule

# Ajout aux groupes sudo et docker
sudo usermod -aG sudo paule
sudo usermod -aG docker paule

# Vérification des groupes
groups paule
```

**Validation :**
```bash
# Connexion SSH avec le nouvel utilisateur
ssh paule@91.134.137.126 -p 4933

# Vérification que sudo fonctionne
sudo whoami
# → root ✅

# Vérification que docker fonctionne sans sudo
docker ps
# → liste vide (pas d'erreur de permission) ✅
```

---

### ✅ Désactiver l'accès SSH de l'utilisateur `root`

**Commandes utilisées :**
```bash
sudo nano /etc/ssh/sshd_config
# Modifier la ligne : PermitRootLogin yes → PermitRootLogin no

sudo systemctl restart sshd
```

**Validation :**
```bash
# Tentative de connexion en root depuis une machine distante
ssh root@91.134.137.126 -p 4933
# → "Permission denied, please try again." ✅
```

---

### ✅ Configurer le pare-feu

Nous avons utilisé **`ufw`** (Uncomplicated Firewall), plus simple d'utilisation qu'`iptables`.

**Commandes utilisées :**
```bash
# Installation de ufw
sudo apt install ufw -y

# Règles de base : bloquer tout le trafic entrant par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Autoriser le port SSH personnalisé
sudo ufw allow 4933/tcp

# Autoriser le DNS (port 53 UDP et TCP)
sudo ufw allow 53/tcp
sudo ufw allow 53/udp

# Autoriser HTTP (port 80) pour le serveur web
sudo ufw allow 80/tcp

# Activer le pare-feu
sudo ufw enable

# Vérifier les règles actives
sudo ufw status verbose
```

**Règles actives :**

| Port | Protocole | Action | Description |
|------|-----------|--------|-------------|
| 4933 | TCP | ALLOW | SSH |
| 53 | TCP/UDP | ALLOW | DNS |
| 80 | TCP | ALLOW | HTTP |
| Tout le reste | - | DENY | Bloqué par défaut |

> 📝 Ces règles seront mises à jour au fur et à mesure du semestre (ajout du port 443 pour HTTPS, ports mail, etc.)

**Validation avec `nmap` :**
```bash
# Depuis une machine distante
nmap -sV 91.134.137.126

# Résultat attendu :
# PORT     STATE SERVICE
# 53/tcp   open  domain
# 80/tcp   open  http
# 4933/tcp open  ssh
# Tous les autres ports → filtered ✅
```

---

### ✅ Installer Fail2ban et le configurer

**Pourquoi Fail2ban ?**
Fail2ban surveille les logs SSH et bloque automatiquement les adresses IP qui effectuent trop de tentatives de connexion échouées. C'est une protection efficace contre les attaques par force brute.

**Commandes utilisées :**
```bash
# Installation
sudo apt install fail2ban -y

# Copie du fichier de config par défaut
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# Configuration personnalisée
sudo nano /etc/fail2ban/jail.local
```

**Configuration SSH dans `jail.local` :**
```ini
[sshd]
enabled = true
port    = 4933
filter  = sshd
logpath = /var/log/auth.log
maxretry = 5
bantime  = 3600
findtime = 600
```

- `maxretry = 5` : ban après 5 tentatives échouées
- `bantime = 3600` : ban d'une heure (3600 secondes)
- `findtime = 600` : fenêtre de 10 minutes pour compter les tentatives

```bash
# Redémarrage de fail2ban
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban

# Vérification du statut
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

**Validation :**
```bash
sudo fail2ban-client status sshd
# → affiche le nombre de bans actifs et les IPs bannies ✅
```

> 📝 D'autres services (nginx, DNS) seront ajoutés à Fail2ban au fur et à mesure de leur mise en place.

---

## 2. Mise en place de l'authentification SSH par clé

### ✅ Génération de la paire de clés (sur la machine locale)

```bash
# Génération d'une paire de clés ED25519 (algorithme moderne et sécurisé)
ssh-keygen -t ed25519 -C "paule@m1-6"
# → génère ~/.ssh/id_ed25519 (clé privée) et ~/.ssh/id_ed25519.pub (clé publique)
```

### ✅ Copie de la clé publique sur le VPS

```bash
# Méthode 1 : avec ssh-copy-id
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 4933 paule@91.134.137.126

# Méthode 2 : manuellement
cat ~/.ssh/id_ed25519.pub | ssh paule@91.134.137.126 -p 4933 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### ✅ Sécurisation des permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### ✅ Désactivation de l'authentification par mot de passe

```bash
sudo nano /etc/ssh/sshd_config
# Modifier : PasswordAuthentication yes → PasswordAuthentication no

sudo systemctl restart sshd
```

**Validation :**
```bash
# Connexion par clé → fonctionne ✅
ssh paule@91.134.137.126 -p 4933

# Tentative de connexion par mot de passe → refusée ✅
ssh -o PreferredAuthentications=password paule@91.134.137.126 -p 4933
# → "Permission denied (publickey)"
```

---

## 3. Prise en main du VPS

Le VPS utilisé est : **VPS-9486d309** — IP `91.134.137.126`

### ✅ Vérification de Docker

```bash
docker run hello-world
```

Docker est bien pré-installé et fonctionnel sur le VPS ✅ (version 29.3.0).

### ✅ Déploiement d'un site web statique

Un site web statique a été déployé dans un container nginx, accessible publiquement via l'IP du VPS.

**Fichier `index.html` :**
```html
<!DOCTYPE html>
<html>
<head><title>WoodyToys - M1-6</title></head>
<body>
    <h1>Bienvenue sur le VPS du groupe M1-6</h1>
    <p>Site déployé dans un container Docker nginx.</p>
</body>
</html>
```

**Lancement du container :**
```bash
docker run -d \
    --name=web \
    -p 80:80 \
    --mount type=bind,source=/home/paule/web/html,target=/usr/share/nginx/html \
    nginx
```

**Validation :**
```bash
# Depuis le VPS
curl http://localhost
# → affiche le contenu HTML ✅

# Depuis un navigateur externe
# http://91.134.137.126 → page d'accueil WoodyToys ✅
```

Le site est bien joignable publiquement via l'adresse IP du VPS ✅.
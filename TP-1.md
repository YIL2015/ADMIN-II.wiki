# TP1 : Découverte et prise en main de Docker

Noms des auteurs : Paule
Date de réalisation : Mars 2026

---

## 1. Premier container

### 1.1. Hello World

La commande exécutée est :
```bash
docker run hello-world
```

**Explication de ce qui s'est passé :**

Docker a d'abord cherché l'image `hello-world` localement sur notre machine. Ne la trouvant pas, il l'a automatiquement téléchargée depuis le registre d'images public **Docker Hub** (`docker.io/library/hello-world`). Une fois l'image téléchargée, Docker a créé un container à partir de cette image et l'a démarré. Ce container a exécuté un simple programme qui affiche un message de bienvenue sur la sortie standard, puis s'est arrêté automatiquement. Ce premier test confirme que Docker est correctement installé et fonctionnel.

---

### 1.2. Observer un container

Commande utilisée :
```bash
docker container ls -a
```

L'option `-a` (all) est indispensable ici car le container `hello-world` s'est arrêté après son exécution. Sans `-a`, seuls les containers en cours d'exécution seraient affichés.

**Informations retrouvées sur le container :**

1. **Identifiant** : un hash SHA256 tronqué, par exemple `3e4b8e5f2a1c`
2. **Nom** : un nom généré aléatoirement par Docker, par exemple `happy_darwin`
3. **État** : `Exited (0)` — le container s'est arrêté normalement (code de retour 0)
4. **Nom de l'image** : `hello-world`. Au point 1.1, on a vu que cette image provenait du Docker Hub — Docker l'a téléchargée automatiquement car elle n'était pas disponible localement.
5. **Commande exécutée** : `/hello` — c'est le petit programme inclus dans l'image qui affiche le message de bienvenue.
6. **Docker Desktop** : les mêmes informations sont visibles dans l'onglet "Containers" de l'interface graphique, avec en plus un bouton pour relancer ou supprimer le container.

---

### 1.3. Les images

Commande utilisée :
```bash
docker image ls
```

**Informations visibles :**

On voit l'image `hello-world` avec son tag (`latest`), son Image ID, la date de création et sa taille. Le lien avec le point 1.1 est direct : c'est l'image que Docker a téléchargée depuis le Docker Hub lors du `docker run hello-world`. L'image est désormais stockée localement et sera réutilisée si on relance le container, sans avoir besoin de la retélécharger.

**Comparaison avec Docker Desktop :** l'onglet "Images" affiche les mêmes informations sous forme de tableau, avec en plus la possibilité de voir les couches de l'image.

**Commande pour supprimer l'image :**
```bash
docker image rm hello-world
```
ou
```bash
docker rmi hello-world
```
Il faut d'abord supprimer le container associé avec `docker rm <id_container>` avant de pouvoir supprimer l'image, sinon Docker retourne une erreur.

---

## 2. Utiliser un container

### 2.1. Interagir avec un container

Commande utilisée :
```bash
docker run -it ubuntu bash
```

**Réponses aux questions :**

1. **Options `-i` et `-t`** :
   - `-i` (interactive) : maintient le flux d'entrée standard (stdin) ouvert, ce qui permet d'envoyer des commandes au container.
   - `-t` (tty) : alloue un pseudo-terminal, ce qui donne un prompt interactif dans le style d'un terminal Linux classique.
   Sans ces deux options combinées, il serait impossible d'interagir avec le shell du container.

2. **Commande unique exécutée** : `bash` — c'est le shell interactif lancé dans le container. C'est la commande principale du container ; quand elle se termine, le container s'arrête.

3. **Processus présents et leurs PIDs** :
   En exécutant `ps aux` dans le container :
   - PID 1 : `bash` — c'est le processus principal
   - PID 7 (ou similaire) : `ps aux` — le processus de la commande elle-même
   On remarque qu'il n'y a que très peu de processus, contrairement à une machine virtuelle complète.

4. **Utilisateur connecté** : `root` — par défaut, Docker lance les containers en tant que root. On peut le vérifier avec `whoami` ou en observant le prompt `root@<container_id>:/#`.

5. **Accès Internet** : Oui, le container a accès à Internet. On peut le vérifier avec `ping 8.8.8.8` ou `apt update`. Le résolveur DNS du container est celui configuré par Docker, visible dans `/etc/resolv.conf` — généralement `127.0.0.11` (le résolveur DNS interne de Docker).

---

### 2.2. Inspecter un container

Commande utilisée :
```bash
docker inspect <nom_container> | grep IPAddress
docker inspect <nom_container> | grep -A 5 Ports
```

**Réponses aux questions :**

1. **Adresse IP de l'interface réseau** : Docker attribue une adresse IP dans le sous-réseau `172.17.0.0/16` par défaut (réseau bridge Docker). Par exemple : `172.17.0.2`. Cette adresse est interne à l'environnement Docker et n'est pas accessible depuis l'extérieur sans publication de ports.

2. **Ports ouverts** : Non, le container Ubuntu n'a aucun port ouvert. Il n'exécute aucun service réseau — uniquement un shell bash interactif. La section `Ports` de `docker inspect` est vide : `{}`.

---

### 2.3. Faire tourner un service dans un container

Commandes utilisées :
```bash
# Sans publication de port
docker run --name=mon-serveur-web nginx

# Avec publication de port
docker run -p80:80 --name mon-serveur-web nginx
```

**Observations au niveau des ports :**

**Sans `-p80:80`** : En inspectant le container avec `docker inspect` ou via Docker Desktop, on voit que le port 80 est bien exposé par le container (`"ExposedPorts": {"80/tcp": {}}`), mais il n'y a pas de mapping vers l'hôte. Le serveur nginx tourne donc uniquement sur l'interface réseau interne du container (`172.17.0.x:80`) et n'est pas accessible depuis l'extérieur ni depuis le navigateur de la machine hôte.

**Avec `-p80:80`** : Le port 80 de l'hôte est mappé vers le port 80 du container. On peut le vérifier avec `netstat -tlnp | grep :80` sur l'hôte — on voit Docker écouter sur `0.0.0.0:80`. Le site nginx est maintenant accessible depuis le navigateur via `http://localhost`. Docker Desktop affiche également le mapping `0.0.0.0:80 → 80/tcp` dans la liste des containers.

---

## 3. Construire des images

### 3.1. Figer un container

**Procédure :**

1. Le container nginx tourne avec son processus principal `nginx`.
2. On ouvre un shell interactif dessus :
```bash
docker exec -it mon-serveur-web /bin/bash
```
3. Dans le container, on installe des outils et on personnalise la page d'accueil :
```bash
apt update && apt install -y nano net-tools
nano /usr/share/nginx/html/index.html
# → modification du contenu HTML pour mentionner le groupe M1-6
```
4. On crée une image à partir du container modifié :
```bash
docker container commit mon-serveur-web web-m1-6
```
5. Vérification dans la liste des images :
```bash
docker image ls
# → on voit l'image "web-m1-6" apparaître
```
6. On arrête l'ancien container et on lance un nouveau sur base de la nouvelle image :
```bash
docker stop mon-serveur-web
docker run -p80:80 --name web-custom web-m1-6
```
Le navigateur affiche bien la page personnalisée ✅

**Limite de cette méthode :** l'image créée par `commit` n'est pas reproductible facilement — on ne sait pas exactement quelles modifications ont été faites sans documentation externe. C'est pourquoi le Dockerfile est préférable.

---

### 3.2. Créer une image sur base d'un Dockerfile

**Fichier `index.html` personnalisé :**
```html
<!DOCTYPE html>
<html>
<head><title>WoodyToys - M1-6</title></head>
<body>
    <h1>Bienvenue sur le serveur web du groupe M1-6</h1>
</body>
</html>
```

**Dockerfile :**
```dockerfile
FROM nginx:latest
RUN apt update
RUN apt install -y nano net-tools
COPY index.html /usr/share/nginx/html
```

**Construction et test :**
```bash
docker build -t web-m1-6-dockerfile .
docker run -p80:80 --name web-dockerfile web-m1-6-dockerfile
```

Le navigateur affiche bien la page personnalisée ✅

**Avantage du Dockerfile :** toutes les étapes de construction sont documentées dans le fichier. L'image est entièrement reproductible et versionnable dans Git.

---

## Exercices récapitulatifs

### 4.1. Démarrer un serveur Web Apache

**Image trouvée sur Docker Hub :** `httpd` (image officielle Apache)

```bash
# Test de base
docker run -p80:80 --name apache httpd
```

**Dockerfile avec deux virtual hosts (port 80 et 8080) :**

```dockerfile
FROM httpd:latest
COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY index-80.html /usr/local/apache2/htdocs/index.html
COPY index-8080.html /usr/local/apache2/htdocs2/index.html
```

Configuration `httpd.conf` ajoutée pour le second virtual host sur le port 8080 :
```apache
Listen 8080
<VirtualHost *:80>
    DocumentRoot "/usr/local/apache2/htdocs"
</VirtualHost>
<VirtualHost *:8080>
    DocumentRoot "/usr/local/apache2/htdocs2"
</VirtualHost>
```

Lancement :
```bash
docker build -t apache-m1-6 .
docker run -p80:80 -p8080:8080 --name apache apache-m1-6
```

Les deux virtual hosts sont accessibles via `http://localhost` et `http://localhost:8080` ✅

---

### 4.2. Lancer un résolveur Bind dans un container Docker

**Image utilisée :** `internetsystemsconsortium/bind9:9.18` (image officielle ISC)

**Lancement du container :**
```bash
docker run -d --name=bind-resolver \
    -p 53:53/udp \
    -p 53:53/tcp \
    internetsystemsconsortium/bind9:9.18
```

**Test avec dig :**
```bash
dig @localhost www.google.com
```

**Configuration en forwarder vers 8.8.8.8 :**

Fichier `named.conf` :
```
options {
    directory "/var/cache/bind";
    recursion yes;
    forwarders { 8.8.8.8; };
    forward only;
};
```

**Dockerfile :**
```dockerfile
FROM internetsystemsconsortium/bind9:9.18
ADD named.conf /etc/bind/named.conf
CMD ["-g", "-c", "/etc/bind/named.conf"]
```

**Réponses aux questions :**

1. **Configuration des ports :** on a publié le port 53 en UDP **et** en TCP. UDP est le protocole principal du DNS pour les requêtes standard. TCP est utilisé pour les réponses volumineuses (zone transfers, réponses > 512 bytes). Il faut donc publier les deux.

2. **Trace Wireshark :** dans la capture, on observe que les requêtes DNS émises par notre container sont bien transmises vers `8.8.8.8` (Google DNS) en UDP sur le port 53. La requête part de notre hôte vers `8.8.8.8`, et la réponse revient de `8.8.8.8` vers notre hôte. Cela prouve que le forwarder fonctionne correctement : notre Bind ne résout pas lui-même les noms, il délègue à Google DNS.

---

### 4.3. Container avec script Python

**Script Python `heure.py` :**
```python
from datetime import datetime
now = datetime.now()
print(f"Nous sommes le {now.date()} à {now.time()}")
```

**Dockerfile :**
```dockerfile
FROM python:3.11-slim
COPY heure.py /heure.py
CMD ["python", "/heure.py"]
```

**Construction et test :**
```bash
docker build -t affiche-heure .
docker run --rm affiche-heure
```

Output obtenu :
```
Nous sommes le 2026-03-18 à 15:42:31.123456
```

Le container s'arrête automatiquement après avoir affiché l'heure ✅

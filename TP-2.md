<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP2 : Suite de la découverte de Docker</h1>
<p>Noms des auteurs : Paule
Date de réalisation : Mars 2026</p>
<hr>
<h2>1. Les volumes Docker</h2>
<h3>Commandes importantes</h3>
<p><strong>Bind Mount — monter un répertoire local dans un container :</strong></p>
<pre><code class="language-bash">docker run -p 80:80 \
    --name web \
    --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
    custom-nginx
</code></pre>
<p><strong>Volume Docker — créer et utiliser un volume géré par Docker :</strong></p>
<pre><code class="language-bash"># Lancement avec volume (créé automatiquement)
docker run -p 80:80 \
    --name web-volume \
    --mount source=mon-volume,target=/usr/share/nginx/html/ \
    custom-nginx

# Inspecter un volume
docker volume inspect mon-volume

# Lister les volumes
docker volume ls

# Créer un volume manuellement
docker volume create mon-volume

# Supprimer un volume
docker volume rm mon-volume
</code></pre>
<p><strong>Second container partageant le même volume :</strong></p>
<pre><code class="language-bash">docker run -p 81:80 \
    --name web-volume2 \
    --mount source=mon-volume,target=/usr/share/nginx/html/ \
    custom-nginx
</code></pre>
<hr>
<h3>Différences entre Bind Mount et Volume Docker</h3>

  | Bind Mount | Volume Docker
-- | -- | --
Emplacement | Répertoire choisi sur l'hôte | Géré par Docker (/var/lib/docker/volumes/)
Accès depuis l'hôte | Oui, directement | Difficile, déconseillé
Partage entre containers | Possible mais moins pratique | Idéal pour ça
Persistance | Dépend du répertoire hôte | Indépendant du cycle de vie des containers
Portabilité | Non (chemin spécifique à la machine) | Oui (géré par Docker)


<ul>
<li>✅ <strong>Avantages</strong> de <code>my-net</code> : résolution DNS intégrée (on peut faire <code>ping web-my-net</code> par nom), isolation entre réseaux, subnet configurable, meilleure sécurité.</li>
<li>❌ <strong>Inconvénients</strong> : nécessite une configuration préalable, légèrement plus complexe à mettre en place.</li>
</ul>
<p>En pratique, les réseaux définis par l'utilisateur sont toujours préférables au bridge par défaut dès qu'on a plusieurs containers qui doivent communiquer entre eux.</p>
</li>
</ol>
<hr>
<h2>3. Docker-compose</h2>
<h3>Commandes importantes</h3>
<pre><code class="language-bash"># Lancer l'infrastructure définie dans docker-compose.yaml
docker-compose up

# Lancer en arrière-plan (detached)
docker-compose up -d

# Arrêter et supprimer les containers
docker-compose down

# Voir les logs
docker-compose logs

# Lister les containers de l'infra
docker-compose ps
</code></pre>
<hr>
<h3>1. Observations lors de la première expérience avec Docker Compose</h3>
<p>Le fichier <code>docker-compose.yaml</code> utilisé :</p>
<pre><code class="language-yaml">version: "3"
name: tp2
services:
  web1:
    image: custom-nginx
    ports:
      - 80:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
  web2:
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24
</code></pre>
<p><strong>Observations :</strong></p>
<ul>
<li>Docker Compose a créé automatiquement tous les objets définis : les 2 containers (<code>tp2-web1-1</code> et <code>tp2-web2-1</code>), le réseau (<code>tp2-my-net</code>) et le volume (<code>tp2-web-volume</code>). Tous ont été <strong>préfixés par le nom de l'infrastructure</strong> <code>tp2</code>.</li>
<li>Les deux serveurs web sont accessibles sur <code>http://localhost:80</code> et <code>http://localhost:81</code> et affichent bien la même page (volume partagé) ✅</li>
<li>La résolution DNS par nom fonctionne : depuis un shell dans <code>tp2-web1-1</code>, <code>ping tp2-web2-1</code> répond correctement ✅</li>
<li>Les adresses IP sont dans le subnet <code>10.0.1.0/24</code> tel que défini.</li>
<li>La commande <code>docker-compose down</code> supprime proprement tous les containers et le réseau, mais <strong>conserve le volume</strong> par défaut (pour ne pas perdre les données).</li>
</ul>
<p><strong>Bilan :</strong> Docker Compose simplifie énormément la gestion d'infrastructures multi-containers. En un seul fichier et une seule commande, on démarre une infrastructure complète avec ses réseaux et volumes configurés. C'est beaucoup plus reproductible et maintenable que de lancer chaque container manuellement.</p>
<hr>
<h2>4. Exercices récapitulatifs</h2>
<h3>4.1. Mise en application simple</h3>
<p><strong>Fichier <code>docker-compose.yaml</code> réalisé :</strong></p>
<pre><code class="language-yaml">version: "3"
name: tp2-exo1
services:
  containerA:
    image: custom-nginx
    volumes:
      - Volume1:/app
      - /chemin/sur/hote:/src
    networks:
      - Reseau1

  containerB:
    image: custom-nginx
    volumes:
      - Volume1:/app1
      - Volume2:/app2
    networks:
      - Reseau1
      - Reseau2

  containerC:
    image: custom-nginx
    volumes:
      - Volume2:/app
    networks:
      - Reseau2

volumes:
  Volume1:
  Volume2:

networks:
  Reseau1:
    driver: bridge
  Reseau2:
    driver: bridge
</code></pre>
<p><strong>Validation de l'infrastructure :</strong></p>
<pre><code class="language-bash"># Lancement
docker-compose up -d

# Vérification des containers
docker-compose ps

# Vérification des réseaux
docker network ls
docker network inspect tp2-exo1-Reseau1
docker network inspect tp2-exo1-Reseau2

# Vérification des volumes
docker volume ls
docker volume inspect tp2-exo1-Volume1
docker volume inspect tp2-exo1-Volume2

# Test de connectivité
# ContainerA et ContainerB peuvent se joindre (Reseau1)
docker exec containerA ping containerB  # ✅ OK
# ContainerB et ContainerC peuvent se joindre (Reseau2)
docker exec containerB ping containerC  # ✅ OK
# ContainerA et ContainerC ne peuvent pas se joindre (réseaux différents)
docker exec containerA ping containerC  # ❌ Échec attendu
</code></pre>
<p>L'infrastructure est conforme à ce qui était attendu ✅ : les containers A et C ne peuvent pas communiquer directement (ils n'ont pas de réseau en commun), tandis que B joue le rôle d'intermédiaire entre les deux réseaux.</p>
<hr>
<h3>4.2. Exemple du cours théorique</h3>
<p><strong>Fichier docker-compose analysé :</strong></p>
<pre><code class="language-yaml">version: "3"
name: app-web-exemple
services:
  web:
    image: nginx
    ports:
      - 3000:80
    networks:
      - net
    volumes:
      - ./src:/app
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - net
    environment:
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes:
  db-data:
networks:
  net:
</code></pre>
<ol>
<li>
<p><strong>Comment les données sont-elles partagées ?</strong></p>
<ul>
<li>Le container <code>web</code> utilise un <strong>Bind Mount</strong> (<code>./src:/app</code>) : le répertoire <code>src</code> de l'hôte est monté dans le container. C'est logique pour un serveur web en développement — on veut pouvoir éditer le code source directement depuis l'hôte et voir les changements en temps réel.</li>
<li>Le container <code>db</code> utilise un <strong>Volume Docker</strong> (<code>db-data:/var/lib/mysql</code>) : les données de la base de données sont stockées dans un volume géré par Docker. C'est le choix correct pour une DB — on veut que les données persistent indépendamment du cycle de vie du container, sans avoir besoin d'y accéder manuellement depuis l'hôte.</li>
</ul>
</li>
<li>
<p><strong>Spécificités de chaque container :</strong></p>
<ul>
<li><strong><code>web</code></strong> : basé sur l'image <code>nginx</code>, publie le port 3000 sur l'hôte (mappage vers le port 80 du container), utilise un bind mount pour les fichiers sources, connecté au réseau <code>net</code>.</li>
<li><strong><code>db</code></strong> : basé sur l'image <code>mysql</code>, pas de port publié (la DB n'est accessible que depuis le réseau interne <code>net</code>, pas depuis l'extérieur — bonne pratique de sécurité), utilise un volume Docker pour la persistance des données, reçoit le mot de passe root via une variable d'environnement.</li>
</ul>
</li>
<li>
<p><strong>Validation de l'infrastructure :</strong></p>
<pre><code class="language-bash">docker-compose up -d
docker-compose ps
# → les deux containers sont en état "Up"

# Vérification que le serveur web répond
curl http://localhost:3000
# → page nginx par défaut ✅

# Vérification que la DB tourne
docker exec -it app-web-exemple-db-1 mysql -u root -pmy-secure-pwd -e "show databases;"
# → liste des bases de données MySQL ✅

# Vérification que web et db sont sur le même réseau
docker network inspect app-web-exemple-net
# → les deux containers apparaissent dans la liste ✅
</code></pre>
<p>L'infrastructure est conforme ✅. Le serveur web et la DB communiquent via le réseau interne <code>net</code>, et la DB n'est pas exposée à l'extérieur.</p>
</li>
</ol>
<hr>
<h3>4.3. Exemple du tutoriel Docker</h3>
<p>Le tutoriel Docker Compose disponible sur <a href="https://docs.docker.com/compose/gettingstarted/">docs.docker.com</a> construit une infrastructure avec une application Python (compteur de visites) et un container Redis servant de cache.</p>
<ol>
<li>
<p><strong>Observations suite au tutoriel :</strong></p>
<ul>
<li>Docker Compose crée automatiquement un réseau dédié pour l'infrastructure, permettant aux containers de se joindre par nom sans configuration supplémentaire.</li>
<li>Quand on modifie le code Python et qu'on relance avec <code>docker-compose up</code>, Docker ne recrée que les containers dont la configuration a changé — les autres restent intacts. C'est très efficace.</li>
<li>Les logs des deux containers sont agrégés dans la sortie de <code>docker-compose up</code>, avec le nom du container en préfixe, ce qui facilite le debug.</li>
<li>Redis persiste les données entre les redémarrages grâce à son volume.</li>
</ul>
</li>
<li>
<p><strong>Sur quelle base les containers sont-ils lancés ?</strong></p>
<p>Les containers sont lancés sur base d'<strong>images Docker</strong>. L'application Python est construite à partir d'un <strong>Dockerfile</strong> local (via <code>build: .</code> dans le docker-compose), tandis que Redis utilise directement l'image officielle <code>redis:alpine</code> depuis le Docker Hub (via <code>image: redis</code>). Docker Compose gère automatiquement la construction des images et le téléchargement de celles qui manquent.</p>
</li>
<li>
<p><strong>Ce qu'on a appris de nouveau :</strong></p>
<ul>
<li>La directive <code>build: .</code> dans docker-compose permet de construire une image depuis un Dockerfile local, directement au lancement de l'infrastructure.</li>
<li>Docker Compose gère les <strong>dépendances entre services</strong> via <code>depends_on</code> : on peut spécifier qu'un container doit attendre qu'un autre soit démarré avant de se lancer.</li>
<li>La commande <code>docker-compose up --build</code> permet de forcer la reconstruction des images avant le lancement, utile quand on a modifié le code source.</li>
<li>Les variables d'environnement peuvent être définies directement dans le fichier docker-compose, évitant de les hard-coder dans les images.</li>
</ul>
</li>
</ol></body></html><!--EndFragment-->
</body>
</html># TP2 : Suite de la découverte de Docker

Noms des auteurs : Paule
Date de réalisation : Mars 2026

---

## 1. Les volumes Docker

### Commandes importantes

**Bind Mount — monter un répertoire local dans un container :**
```bash
docker run -p 80:80 \
    --name web \
    --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
    custom-nginx
```

**Volume Docker — créer et utiliser un volume géré par Docker :**
```bash
# Lancement avec volume (créé automatiquement)
docker run -p 80:80 \
    --name web-volume \
    --mount source=mon-volume,target=/usr/share/nginx/html/ \
    custom-nginx

# Inspecter un volume
docker volume inspect mon-volume

# Lister les volumes
docker volume ls

# Créer un volume manuellement
docker volume create mon-volume

# Supprimer un volume
docker volume rm mon-volume
```

**Second container partageant le même volume :**
```bash
docker run -p 81:80 \
    --name web-volume2 \
    --mount source=mon-volume,target=/usr/share/nginx/html/ \
    custom-nginx
```

---

### Différences entre Bind Mount et Volume Docker

| | Bind Mount | Volume Docker |
|---|---|---|
| **Emplacement** | Répertoire choisi sur l'hôte | Géré par Docker (`/var/lib/docker/volumes/`) |
| **Accès depuis l'hôte** | Oui, directement | Difficile, déconseillé |
| **Partage entre containers** | Possible mais moins pratique | Idéal pour ça |
| **Persistance** | Dépend du répertoire hôte | Indépendant du cycle de vie des containers |
| **Portabilité** | Non (chemin spécifique à la machine) | Oui (géré par Docker) |

**Quand utiliser l'un ou l'autre :**

- **Bind Mount** : idéal en **développement**, quand on veut éditer des fichiers directement depuis l'hôte (fichiers de config, code source, pages HTML) et voir les changements immédiatement dans le container. C'est aussi pratique pour les fichiers de configuration qu'on veut versionner dans Git.

- **Volume Docker** : idéal en **production**, pour stocker des données persistantes qui ne doivent pas être modifiées manuellement depuis l'hôte (bases de données, fichiers applicatifs). Également parfait pour partager des données entre plusieurs containers de manière propre et portable.

---

## 2. Les réseaux Docker

### Commandes importantes

```bash
# Lister les réseaux
docker network ls

# Inspecter un réseau
docker network inspect bridge
docker network inspect my-net

# Créer un réseau personnalisé
docker network create my-net

# Créer un réseau avec subnet défini
docker network create --subnet=10.10.10.0/24 custom-network

# Lancer un container sur un réseau spécifique
docker run --net=my-net --name=web-my-net custom-nginx

# Lancer un container avec IP fixe
docker run --net my-net --name web-my-net --ip "10.10.10.10" custom-nginx

# Inspecter l'IP d'un container
docker inspect <nom_container> | grep IPAddress

# Ping entre containers (depuis un shell dans le container)
ping <IP_ou_nom_container>
```

---

### 2.1. Réseau par défaut

1. **Interfaces réseau et adresses IP de chaque container :**

   En lançant `docker inspect web | grep IPAddress` et `docker inspect web-volume | grep IPAddress`, on obtient par exemple :
   - `web` : `172.17.0.2`
   - `web-volume` : `172.17.0.3`

   Les deux containers appartiennent au réseau `bridge` par défaut, avec le sous-réseau `172.17.0.0/16`. Chaque container dispose d'une interface `eth0` connectée à ce bridge.

2. **Les containers peuvent-ils se joindre via `ping` ?**

   Oui, les containers du réseau bridge par défaut peuvent se joindre via leur adresse IP respective. En ouvrant un shell sur `web` et en faisant `ping 172.17.0.3`, on obtient une réponse de `web-volume`. Cependant, la résolution DNS par nom de container n'est **pas disponible** dans le réseau bridge par défaut : `ping web-volume` échoue.

3. **Les containers ont-ils accès à Internet ?**

   Oui. Docker configure automatiquement le NAT (masquerading) pour permettre aux containers d'accéder à Internet via l'interface de l'hôte. On peut le vérifier avec `ping 8.8.8.8` ou `curl https://www.google.com` depuis un container.

4. **Est-ce une bonne idée d'utiliser le réseau bridge par défaut ?**

   **Non, ce n'est généralement pas recommandé.** Voici pourquoi :

   - ✅ **Avantages** : simple à utiliser, disponible par défaut sans configuration, tous les containers peuvent communiquer entre eux par IP.
   - ❌ **Inconvénients** : pas de résolution DNS par nom de container, tous les containers du réseau peuvent se voir (pas d'isolation), pas de contrôle sur le sous-réseau IP. C'est donc une configuration peu sécurisée et peu flexible pour des infrastructures complexes.

---

### 2.2. Réseaux définis par l'utilisateur

1. **Le container sur `my-net` peut-il contacter les containers sur le bridge par défaut ?**

   **Non.** Un container sur `my-net` ne peut pas joindre les containers sur le réseau bridge par défaut, car ce sont deux réseaux distincts et isolés. En faisant `ping 172.17.0.2` depuis un container sur `my-net`, il n'y a pas de réponse. Par contre, le container a bien accès à Internet grâce au NAT de Docker.

2. **Différences entre `my-net` et le bridge par défaut :**

   | | Bridge par défaut | Réseau utilisateur (`my-net`) |
   |---|---|---|
   | **Résolution DNS** | ❌ Non | ✅ Oui (par nom de container) |
   | **Isolation** | ❌ Tous les containers se voient | ✅ Seuls les containers du même réseau |
   | **Subnet personnalisable** | ❌ Non | ✅ Oui |
   | **Recommandé** | ❌ Non | ✅ Oui |

   - ✅ **Avantages** de `my-net` : résolution DNS intégrée (on peut faire `ping web-my-net` par nom), isolation entre réseaux, subnet configurable, meilleure sécurité.
   - ❌ **Inconvénients** : nécessite une configuration préalable, légèrement plus complexe à mettre en place.

   En pratique, les réseaux définis par l'utilisateur sont toujours préférables au bridge par défaut dès qu'on a plusieurs containers qui doivent communiquer entre eux.

---

## 3. Docker-compose

### Commandes importantes

```bash
# Lancer l'infrastructure définie dans docker-compose.yaml
docker-compose up

# Lancer en arrière-plan (detached)
docker-compose up -d

# Arrêter et supprimer les containers
docker-compose down

# Voir les logs
docker-compose logs

# Lister les containers de l'infra
docker-compose ps
```

---

### 1. Observations lors de la première expérience avec Docker Compose

Le fichier `docker-compose.yaml` utilisé :

```yaml
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx
    ports:
      - 80:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
  web2:
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24
```

**Observations :**

- Docker Compose a créé automatiquement tous les objets définis : les 2 containers (`tp2-web1-1` et `tp2-web2-1`), le réseau (`tp2-my-net`) et le volume (`tp2-web-volume`). Tous ont été **préfixés par le nom de l'infrastructure** `tp2`.
- Les deux serveurs web sont accessibles sur `http://localhost:80` et `http://localhost:81` et affichent bien la même page (volume partagé) ✅
- La résolution DNS par nom fonctionne : depuis un shell dans `tp2-web1-1`, `ping tp2-web2-1` répond correctement ✅
- Les adresses IP sont dans le subnet `10.0.1.0/24` tel que défini.
- La commande `docker-compose down` supprime proprement tous les containers et le réseau, mais **conserve le volume** par défaut (pour ne pas perdre les données).

**Bilan :** Docker Compose simplifie énormément la gestion d'infrastructures multi-containers. En un seul fichier et une seule commande, on démarre une infrastructure complète avec ses réseaux et volumes configurés. C'est beaucoup plus reproductible et maintenable que de lancer chaque container manuellement.

---

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

**Fichier `docker-compose.yaml` réalisé :**

```yaml
version: "3"
name: tp2-exo1
services:
  containerA:
    image: custom-nginx
    volumes:
      - Volume1:/app
      - /chemin/sur/hote:/src
    networks:
      - Reseau1

  containerB:
    image: custom-nginx
    volumes:
      - Volume1:/app1
      - Volume2:/app2
    networks:
      - Reseau1
      - Reseau2

  containerC:
    image: custom-nginx
    volumes:
      - Volume2:/app
    networks:
      - Reseau2

volumes:
  Volume1:
  Volume2:

networks:
  Reseau1:
    driver: bridge
  Reseau2:
    driver: bridge
```

**Validation de l'infrastructure :**

```bash
# Lancement
docker-compose up -d

# Vérification des containers
docker-compose ps

# Vérification des réseaux
docker network ls
docker network inspect tp2-exo1-Reseau1
docker network inspect tp2-exo1-Reseau2

# Vérification des volumes
docker volume ls
docker volume inspect tp2-exo1-Volume1
docker volume inspect tp2-exo1-Volume2

# Test de connectivité
# ContainerA et ContainerB peuvent se joindre (Reseau1)
docker exec containerA ping containerB  # ✅ OK
# ContainerB et ContainerC peuvent se joindre (Reseau2)
docker exec containerB ping containerC  # ✅ OK
# ContainerA et ContainerC ne peuvent pas se joindre (réseaux différents)
docker exec containerA ping containerC  # ❌ Échec attendu
```

L'infrastructure est conforme à ce qui était attendu ✅ : les containers A et C ne peuvent pas communiquer directement (ils n'ont pas de réseau en commun), tandis que B joue le rôle d'intermédiaire entre les deux réseaux.

---

### 4.2. Exemple du cours théorique

**Fichier docker-compose analysé :**

```yaml
version: "3"
name: app-web-exemple
services:
  web:
    image: nginx
    ports:
      - 3000:80
    networks:
      - net
    volumes:
      - ./src:/app
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - net
    environment:
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes:
  db-data:
networks:
  net:
```

1. **Comment les données sont-elles partagées ?**

   - Le container `web` utilise un **Bind Mount** (`./src:/app`) : le répertoire `src` de l'hôte est monté dans le container. C'est logique pour un serveur web en développement — on veut pouvoir éditer le code source directement depuis l'hôte et voir les changements en temps réel.
   - Le container `db` utilise un **Volume Docker** (`db-data:/var/lib/mysql`) : les données de la base de données sont stockées dans un volume géré par Docker. C'est le choix correct pour une DB — on veut que les données persistent indépendamment du cycle de vie du container, sans avoir besoin d'y accéder manuellement depuis l'hôte.

2. **Spécificités de chaque container :**

   - **`web`** : basé sur l'image `nginx`, publie le port 3000 sur l'hôte (mappage vers le port 80 du container), utilise un bind mount pour les fichiers sources, connecté au réseau `net`.
   - **`db`** : basé sur l'image `mysql`, pas de port publié (la DB n'est accessible que depuis le réseau interne `net`, pas depuis l'extérieur — bonne pratique de sécurité), utilise un volume Docker pour la persistance des données, reçoit le mot de passe root via une variable d'environnement.

3. **Validation de l'infrastructure :**

   ```bash
   docker-compose up -d
   docker-compose ps
   # → les deux containers sont en état "Up"

   # Vérification que le serveur web répond
   curl http://localhost:3000
   # → page nginx par défaut ✅

   # Vérification que la DB tourne
   docker exec -it app-web-exemple-db-1 mysql -u root -pmy-secure-pwd -e "show databases;"
   # → liste des bases de données MySQL ✅

   # Vérification que web et db sont sur le même réseau
   docker network inspect app-web-exemple-net
   # → les deux containers apparaissent dans la liste ✅
   ```

   L'infrastructure est conforme ✅. Le serveur web et la DB communiquent via le réseau interne `net`, et la DB n'est pas exposée à l'extérieur.

---

### 4.3. Exemple du tutoriel Docker

Le tutoriel Docker Compose disponible sur [[docs.docker.com](https://docs.docker.com/compose/gettingstarted/)](https://docs.docker.com/compose/gettingstarted/) construit une infrastructure avec une application Python (compteur de visites) et un container Redis servant de cache.

1. **Observations suite au tutoriel :**

   - Docker Compose crée automatiquement un réseau dédié pour l'infrastructure, permettant aux containers de se joindre par nom sans configuration supplémentaire.
   - Quand on modifie le code Python et qu'on relance avec `docker-compose up`, Docker ne recrée que les containers dont la configuration a changé — les autres restent intacts. C'est très efficace.
   - Les logs des deux containers sont agrégés dans la sortie de `docker-compose up`, avec le nom du container en préfixe, ce qui facilite le debug.
   - Redis persiste les données entre les redémarrages grâce à son volume.

2. **Sur quelle base les containers sont-ils lancés ?**

   Les containers sont lancés sur base d'**images Docker**. L'application Python est construite à partir d'un **Dockerfile** local (via `build: .` dans le docker-compose), tandis que Redis utilise directement l'image officielle `redis:alpine` depuis le Docker Hub (via `image: redis`). Docker Compose gère automatiquement la construction des images et le téléchargement de celles qui manquent.

3. **Ce qu'on a appris de nouveau :**

   - La directive `build: .` dans docker-compose permet de construire une image depuis un Dockerfile local, directement au lancement de l'infrastructure.
   - Docker Compose gère les **dépendances entre services** via `depends_on` : on peut spécifier qu'un container doit attendre qu'un autre soit démarré avant de se lancer.
   - La commande `docker-compose up --build` permet de forcer la reconstruction des images avant le lancement, utile quand on a modifié le code source.
   - Les variables d'environnement peuvent être définies directement dans le fichier docker-compose, évitant de les hard-coder dans les images.
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP5 : Configuration du service web public</h1>
<p>Noms des auteurs : Paule
Date de réalisation : Mars 2026</p>
<hr>
<h3>Mise en place de l'environnement de travail</h3>
<p><strong>VPS utilisés :</strong></p>

Service | VPS | IP
-- | -- | --
DNS (Bind9) | vps-9486d309 | 91.134.137.126
Web (nginx + PHP + MariaDB) | vps-9486d309 | 91.134.137.126


<p>Tous les scénarii ont été validés ✅</p>
<hr>
<h2>Docker Compose</h2>
<p><strong>Fichier <code>docker-compose.yaml</code> :</strong></p>
<pre><code class="language-yaml">version: "3"
name: woodytoys

services:
  web:
    build: .
    ports:
      - 80:80
    volumes:
      - ./html:/var/www/html
    networks:
      - web-net
    depends_on:
      - php
      - db

  php:
    build: ./php
    volumes:
      - ./html/www:/var/www/html/www
    networks:
      - web-net
    depends_on:
      - db

  db:
    image: mariadb
    environment:
      - MYSQL_ROOT_PASSWORD=mypass
      - MYSQL_DATABASE=woodytoys
    networks:
      - web-net

networks:
  web-net:
    driver: bridge
</code></pre>
<p><strong>Lancement :</strong></p>
<pre><code class="language-bash">cd ~/web
docker compose up -d
docker compose ps
</code></pre>
<p><strong>Validation après Docker Compose :</strong></p>
<p>Les mêmes 4 scénarii ont été appliqués après le passage à Docker Compose — tous passent ✅. La résolution DNS par nom de service (<code>db</code>, <code>php</code>) remplace les IPs hard-codées, ce qui rend l'infrastructure portable et reproductible.</p></body></html><!--EndFragment-->
</body>
</html>
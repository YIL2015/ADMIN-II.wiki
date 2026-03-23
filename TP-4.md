

Noms des auteurs : Paule
Date de réalisation : Mars 2026

---

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**. Nous utiliserons comme domaine parent le domaine **ephec-ti.be**. Le sous-domaine attribué est : `m1-6.ephec-ti.be`.

---

## 1.1. Préparation

### Mise en place de l'environnement de travail

**Organisation du VPS**

La hiérarchie de répertoires choisie est la suivante :

```
~/dns/
├── config/
│   ├── named.conf       # Configuration principale de Bind
│   └── m1-6.zone        # Fichier de zone DNS
├── keys/                # Clés DNSSEC générées par Bind (bind mount vers /var/cache/bind)
└── Dockerfile           # Image Docker personnalisée
```

**Votre repository Github et son Wiki**

Le repository est structuré comme suit :
- `dns/` — contient les fichiers de configuration Bind et le Dockerfile
- Le Wiki GitHub contient la documentation de chaque TP, dont cette page pour le TP4.

**Méthode de configuration**

La procédure choisie est la suivante :
1. **Phase de test** : utilisation de bind mounts sur les fichiers `named.conf` et `m1-6.zone` pour pouvoir modifier la configuration rapidement sans reconstruire l'image.
2. **Phase de production** : une fois la configuration validée, elle est figée dans une image Docker personnalisée construite via un `Dockerfile`. Le dossier `keys/` reste en bind mount car les clés DNSSEC sont générées dynamiquement par Bind.

### Nom de domaine

Domaine attribué : `m1-6.ephec-ti.be`
IP du VPS : `91.134.137.126`

---

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

La commande suivante a été utilisée pour démarrer un premier container Bind :

```bash
docker run \
    -d \
    --name=dns \
    -p 53:53/udp \
    -p 53:53/tcp \
    internetsystemsconsortium/bind9:9.18
```

**Observations :**

En testant avec `dig @localhost www.google.com`, le serveur répond avec un statut `NOERROR` et renvoie l'adresse IP de Google.

**Conclusions :**

Par défaut, Bind est configuré en mode **résolveur récursif** : il accepte les requêtes de n'importe qui et va chercher les réponses sur Internet. Ce n'est pas le comportement souhaité pour un serveur autoritaire public, car cela permettrait à n'importe qui d'utiliser notre serveur pour résoudre des noms, ce qui pourrait mener à des abus (open resolver).

> **Note** : Avant de pouvoir lancer le container, il a fallu désactiver `systemd-resolved` qui occupait déjà le port 53 sur le VPS :
> ```bash
> sudo systemctl stop systemd-resolved
> sudo systemctl disable systemd-resolved
> echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
> ```

### 1.2.2. Configuration du mode autoritaire

**Pour chacune des trois fonctionnalités, les instructions correspondantes :**

| Fonctionnalité | Instructions |
|---|---|
| Interdiction de la récursion et du cache | `recursion no;` et `allow-query-cache { none; };` |
| Requêtes acceptées depuis tout l'Internet | `allow-query { any; };` |
| Serveur maître de la zone, sans transfert | `type master;` et `allow-transfer { none; };` |

**Pourquoi interdit-on la récursion ?**

Un serveur autoritaire n'a pas à résoudre des noms pour des clients externes — il se contente de répondre aux questions concernant sa propre zone. Autoriser la récursion ferait de notre serveur un **open resolver**, ce qui peut être exploité pour des attaques d'amplification DNS (DDoS). C'est donc une bonne pratique de sécurité de la désactiver.

**Faut-il configurer une zone inverse ?**

Non. Une zone inverse (`in-addr.arpa`) permet de résoudre une adresse IP en nom de domaine (reverse DNS). Or, notre IP `91.134.137.126` appartient à notre fournisseur VPS (OVH). C'est lui qui gère la zone inverse pour ce bloc d'adresses. Nous n'avons donc pas autorité sur cette zone et il ne nous appartient pas de la configurer.

**Fichier `named.conf` :**

```
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "m1-6.ephec-ti.be." {
  type master;
  file "/etc/bind/m1-6.zone";
  allow-transfer {
    none;
  };
  inline-signing yes;
  dnssec-policy default;
};
```

**Fichier de zone `m1-6.zone` :**

```
$TTL 86400
@   IN  SOA  ns.m1-6.ephec-ti.be. admin.m1-6.ephec-ti.be. (
              2024031701 ; serial
              3600       ; refresh
              1800       ; retry
              604800     ; expire
              86400 )    ; minimum TTL

@       IN  NS   ns.m1-6.ephec-ti.be.
ns      IN  A    91.134.137.126
www     IN  A    91.134.137.126
mail    IN  A    91.134.137.126
```

**Bilan de la validation :**

Commandes utilisées :
```bash
dig @localhost www.google.com
dig @localhost www.m1-6.ephec-ti.be
```

Résultats :
- `dig @localhost www.google.com` → statut `REFUSED` ✅ : la récursion est bien interdite.
- `dig @localhost www.m1-6.ephec-ti.be` → statut `NOERROR` ✅ : la zone répond correctement avec l'IP `91.134.137.126`.

**Conclusion** : le serveur fonctionne correctement en mode autoritaire. Il refuse les requêtes extérieures à sa zone et répond correctement aux requêtes sur `m1-6.ephec-ti.be`.

**Configuration des logs :**

En utilisant l'option `-g` dans la commande de lancement de Bind, les logs sont redirigés vers `stderr`, ce qui permet à Docker de les collecter. On peut les consulter avec :
```bash
docker logs dns
```

---

### 1.2.3. Construction d'une image pour votre serveur autoritaire

**Dockerfile :**

```dockerfile
FROM internetsystemsconsortium/bind9:9.18

ADD config/named.conf /etc/bind/named.conf
ADD config/m1-6.zone /etc/bind/m1-6.zone
RUN chown -R bind:bind /etc/bind/

CMD ["-g", "-c", "/etc/bind/named.conf"]
```

**Explication ligne par ligne :**
- `FROM` : on part de l'image officielle Bind9 de l'ISC.
- `ADD` : on copie nos fichiers de configuration dans l'image.
- `RUN chown` : on donne les droits sur `/etc/bind/` à l'utilisateur `bind` (l'utilisateur qui exécute le processus Bind dans le container).
- `CMD` : on remplace la commande par défaut de l'image. L'option `-g` redirige les logs vers stderr (visible via `docker logs`). On ne répète pas `/usr/sbin/named -u bind` car l'image de base définit déjà un `ENTRYPOINT` avec ces valeurs.

> **Note technique** : l'image de base possède un `ENTRYPOINT` `/usr/sbin/named -u bind`. Notre `CMD` vient s'y ajouter comme arguments supplémentaires. Il ne faut donc pas répéter `/usr/sbin/named` dans le `CMD`.

**Validation de l'image :**

```bash
docker build -t dns-m1-6 .
docker run -d --name=dns \
    -p 53:53/udp -p 53:53/tcp \
    --mount type=bind,source=/home/paule/dns/keys,target=/var/cache/bind \
    dns-m1-6
dig @localhost www.m1-6.ephec-ti.be
```

Résultat : statut `NOERROR` ✅ — l'image personnalisée fonctionne correctement.

---

## 1.3. Délégation de la zone

Les deux Resource Records transmis au domaine parent `ephec-ti.be` :

```
m1-6        IN  NS   ns.m1-6.ephec-ti.be.
ns.m1-6     IN  A    91.134.137.126
```

- Le **NS record** indique que `ns.m1-6.ephec-ti.be` est le serveur autoritaire pour la zone `m1-6.ephec-ti.be`.
- Le **A record (Glue Record)** donne l'adresse IP de ce serveur de noms, nécessaire pour que les résolveurs puissent le contacter.

> ⏳ En attente d'encodage par le professeur dans la zone parente `ephec-ti.be`.

Une fois la délégation effectuée, la commande de vérification sera :
```bash
dig @ns110.ovh.net m1-6.ephec-ti.be
```

---

## 1.4. Validation du serveur autoritaire

> ⏳ En attente de la délégation de zone par le professeur pour effectuer la validation Zonemaster sur [https://www.zonemaster.net/](https://www.zonemaster.net).

---

# 2. Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

**Modifications effectuées dans `named.conf` :**

Les deux lignes suivantes ont été ajoutées dans la section `zone` :

```
inline-signing yes;
dnssec-policy default;
```

- `inline-signing yes` : Bind génère un fichier de zone signé séparé (`m1-6.zone.signed`) sans modifier le fichier de zone original.
- `dnssec-policy default` : Bind utilise la politique DNSSEC par défaut — il génère automatiquement les clés et signe tous les records.

**Changements observés après redémarrage :**

Dans le dossier `~/dns/keys/`, Bind a généré automatiquement plusieurs fichiers :
- Des fichiers `.key` (clés publiques) et `.private` (clés privées)
- Un fichier `m1-6.zone.signed` contenant la zone avec toutes les signatures ajoutées

Bind génère deux paires de clés :
- **KSK (Key Signing Key)** — identifiée par le flag `257` dans le fichier `.key` — signe les autres clés
- **ZSK (Zone Signing Key)** — identifiée par le flag `256` — signe tous les records de la zone

> **Note** : Le dossier `keys/` doit être accessible en écriture par l'utilisateur `bind` (UID 53 dans le container). On a donc appliqué `sudo chown -R 53:53 ~/dns/keys/`.

**Vérification que les records sont bien signés :**

```bash
dig @localhost www.m1-6.ephec-ti.be +dnssec
```

La réponse contient bien un record **RRSIG** en plus du record A ✅.

---

## 2.2. Validation de la clé publique via la zone parente

**Procédure de création du record DS :**

On identifie d'abord la clé KSK (flag `257`) :
```bash
ls ~/dns/keys/*.key
# Km1-6.ephec-ti.be.+013+44335.key  → c'est la KSK (flag 257)
```

On génère le DS record avec l'outil `dnssec-dsfromkey` :
```bash
docker exec dns dnssec-dsfromkey /var/cache/bind/Km1-6.ephec-ti.be.+013+44335.key
```

**Record DS obtenu :**

```
m1-6.ephec-ti.be. IN DS 44335 13 2 E13FCBA10CC87BC2E75F6D8747ED410555719BF4C4507BDA1F1F1136275DADAB
```

**Signification des champs :**
- `44335` — identifiant de la clé KSK
- `13` — algorithme ECDSA P-256 avec SHA-256
- `2` — type de hash SHA-256
- `E13FCBA1...` — empreinte (hash) de la clé publique KSK

> **Note** : Le fournisseur de nom de domaine ne permettant pas d'ajouter ce DS dans la zone parente `ephec-ti.be`, il est documenté ici conformément aux instructions du TP.

---

## 2.3. Tester la sécurisation d'une zone DNS

**Test 1 — Vérification avec `dig` que le record A est signé :**

```bash
dig @localhost www.m1-6.ephec-ti.be +dnssec
```

Résultat : la réponse contient un record `RRSIG` associé au record `A` ✅. Cela confirme que la zone est bien signée.

**Test 2 — Récupération de la clé publique DNSKEY :**

```bash
dig @localhost m1-6.ephec-ti.be DNSKEY
```

Résultat : la réponse contient les records `DNSKEY` (KSK et ZSK) ✅. La clé publique est bien publiée dans la zone.

**Test 3 — Vérification avec `delv` :**

```bash
delv @localhost www.m1-6.ephec-ti.be
```

Résultat : `broken trust chain` ⚠️

Ce résultat est **attendu et normal**. `delv` tente de valider la chaîne de confiance complète depuis la racine jusqu'à notre zone :
```
. (racine) → .be → ephec-ti.be → m1-6.ephec-ti.be
```
La chaîne est cassée car notre DS record n'a pas encore été inséré dans la zone parente `ephec-ti.be`. Ce n'est pas une erreur de notre configuration.

> Les outils en ligne [[dnssec-analyzer.verisignlabs.com](https://dnssec-analyzer.verisignlabs.com/)](https://dnssec-analyzer.verisignlabs.com) et [[dnsviz.net](https://dnsviz.net/)](https://dnsviz.net) confirmeraient que la zone est correctement signée, avec uniquement le DS record manquant dans la zone parente.

---

## 2.4. Configurer un résolveur pour valider le DNSSEC

L'instruction Bind qui contrôle la validation DNSSEC dans un résolveur est :

```
dnssec-validation auto;
```

Les valeurs possibles sont :
- **`auto`** (défaut dans les versions récentes de Bind9) : la validation est activée, Bind utilise les clés de confiance de la racine intégrées dans l'installation.
- **`yes`** : la validation est activée, mais il faut fournir manuellement les clés de confiance via `trusted-keys` ou `managed-keys`.
- **`no`** : la validation est désactivée ⚠️ — non recommandé en production.

Lorsqu'un résolveur reçoit une réponse DNSSEC invalide, il répond au client par `SERVFAIL` plutôt que de lui transmettre des informations DNS potentiellement falsifiées.

---


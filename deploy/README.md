# Déploiement Yowyob Search — serveur du Kernel, Elasticsearch partagé du core

Ce dossier déploie les 3 services de Yowyob Search **sans Elasticsearch dédié** :

| Service | Rôle | Exposé |
|---|---|---|
| `yowyob-embeddings` | texte → vecteur 384 dimensions | non (réseau privé) |
| `yowyob-search` | backend de recherche, connecté à l'ES du core | `/api/search`, `/api/index`, `/api/geo`, `/api/crawler`, `/actuator` |
| `search-front` | interface Next.js | toutes les autres routes |

Différences avec les anciens `docker-compose.prod.yml` :

- plus de service `search-elasticsearch` : rien n'est téléchargé ni lancé pour ES ;
- l'URL et les identifiants de l'ES viennent du `.env` (plus rien en dur) ;
- `GROQ_MODEL` est obligatoire, côté back **et** front (l'ancien défaut est désactivé chez Groq) ;
- la connexion Google est optionnelle (le front démarre sans) ;
- limites mémoire sur chaque conteneur.

## Prérequis à obtenir

- **Core** : URL interne de l'ES (version 8.4 minimum), identifiants, réseau Docker.
- **Droits ES** du compte sur l'index `yowyob-search-v3` : `create_index`, `read`, `write`,
  `view_index_metadata`, `manage`, plus `monitor` au niveau cluster.
  Le nom d'index est fixé dans le code (`SearchDoc.java`) ; l'appli le crée au démarrage s'il
  n'existe pas. Si le core impose un autre nom, ou un index existant, le code devra être adapté.
- **Kernel** : tenant officiel, client application (`clientId` + `apiKey`).
- **Serveur** : réseau Docker `yowyob`, Traefik (`websecure`, `letsencrypt`), DNS du domaine,
  accès en lecture à `ghcr.io/yowyob/*`.
- **Groq** : clé de production et nom du modèle actif.

## Mise en route

```bash
# sur le serveur
mkdir -p ~/yowyob-search && cd ~/yowyob-search
# copier docker-compose.core.yml (+ docker-compose.core.es-network.yml si besoin) et .env.core.example
cp .env.core.example .env && nano .env

# 1. Vérifier l'accès à l'ES du core depuis le réseau Docker
docker run --rm --network yowyob curlimages/curl -s -u "$ES_USERNAME:$ES_PASSWORD" "$ELASTICSEARCH_URIS"

# 2. Valider la configuration (signale toute variable obligatoire manquante)
docker compose -f docker-compose.core.yml config >/dev/null && echo OK

# 3. Lancer
docker compose -f docker-compose.core.yml up -d
docker compose -f docker-compose.core.yml ps
```

Si l'ES du core est sur un autre réseau que `yowyob`, renseigner `ES_NETWORK` dans le `.env` et
ajouter `-f docker-compose.core.es-network.yml` à chaque commande.

## Vérifications

```bash
curl -s https://search.yowyob.com/actuator/health            # {"status":"UP"}
docker compose -f docker-compose.core.yml logs yowyob-search | grep -iE "elasticsearch|error"
```

L'index est vide au premier démarrage. Pour le remplir :

```bash
curl -X POST https://search.yowyob.com/api/crawler/run \
  -H "X-Client-Id: <clientId>" -H "X-Api-Key: <apiKey>"
```

Le crawler repasse ensuite automatiquement toutes les 6 heures.

## Retour arrière

Remettre le tag d'image précédent dans `.env` (`SEARCH_IMAGE`, `SEARCH_FRONTEND_IMAGE`), puis
`docker compose -f docker-compose.core.yml up -d`.

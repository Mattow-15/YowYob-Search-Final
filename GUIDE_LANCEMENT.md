# 🚀 Guide de lancement — Yowyob Search Stack

> Rédigé le 26 novembre 2026. Résume toutes les modifications apportées et les commandes pour lancer la stack complète.

---

## 📦 Architecture de la stack

```
┌─────────────────────────────────────────────────────────────┐
│                        YOWYOB SEARCH                        │
│                                                             │
│  Frontend Next.js 15        :3000                           │
│      │ proxy /api/gateway   │                               │
│      ▼                      │                               │
│  Backend Spring Boot        :8080  ◄── Groq AI (externe)   │
│      │ kNN + lexical        │                               │
│      ▼                      ▼                               │
│  Elasticsearch 8.15         :9200                           │
│      ▲                                                      │
│  Embeddings (uvicorn/FAISS) :8000  ← texte → vecteur 384d  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 Modifications apportées lors de cette session

### 1. Frontend — `.env.local`
**Fichier :** `Nouveau_Yowyob_Search_Front/.env.local`

Ajouts / modifications :
```env
# Clé API Groq pour le chat IA du frontend (/api/ai/chat)
GROQ_API_KEY=<VOTRE_CLE_API_GROQ>

# Modèle Groq actif sur ce compte (vérifier via API si besoin)
GROQ_MODEL=qwen/qwen3.8-27b
```

> [!IMPORTANT]
> Les modèles `llama-3.3-70b-versatile`, `mixtral-8x7b-32768` et `llama-3.1-8b-instant` sont **désactivés** sur ce compte Groq. Utiliser `qwen/qwen3.8-27b` ou vérifier la liste avec la commande ci-dessous.

### 2. Frontend — `src/app/api/ai/chat/route.ts` (bug fix)
**Ligne 71 — fix crash `history.slice()` quand `history` est `undefined`**

Avant :
```ts
...(history.slice(0, -1).map(m => ({ ... }))),
```

Après :
```ts
...(history?.slice(0, -1).map(m => ({ ... })) ?? []),
```

### 3. Frontend — `package.json`
Alignement de la version `react-dom` sur `18.2.0` pour éviter les conflits de peer dependency avec `zustand`.

```json
"react": "18.2.0",
"react-dom": "18.2.0"
```

### 4. Backend — redémarrage avec `GROQ_MODEL`
Le backend utilise la variable d'environnement `GROQ_MODEL` (définie dans `application.yml` via `${GROQ_MODEL:llama-3.3-70b-versatile}`).  
Le modèle par défaut étant déprécié, il faut le passer explicitement au lancement.

---

## 📋 Vérifier les modèles disponibles sur ton compte Groq

```bash
curl -s -H "Authorization: Bearer <TA_CLE_GROQ>" \
  https://api.groq.com/openai/v1/models | \
  python3 -c "import sys,json; d=json.load(sys.stdin); [print(m['id']) for m in d.get('data',[])]"
```

---

## ▶️ Commandes de lancement (ordre à respecter)

### Étape 1 — Elasticsearch

```bash
cd /home/matteo/.cache/yowyob-es/elasticsearch-8.15.3

ES_JAVA_OPTS="-Xms512m -Xmx1g" \
./bin/elasticsearch \
  -E discovery.type=single-node \
  -E xpack.security.enabled=false \
  -E cluster.name=yowyob-search
```

Vérification :
```bash
curl -s http://localhost:9200 | python3 -c "import sys,json; d=json.load(sys.stdin); print('ES:', d['version']['number'])"
```

---

### Étape 2 — Service Embeddings (vectorisation sémantique)

```bash
cd /home/matteo/Bureau/Yowyob_FINAL/New_Yowyob_Search_Back/yowyob-embeddings

/home/matteo/.local/bin/uvicorn main:app --host 0.0.0.0 --port 8000
```

Vérification :
```bash
curl -s http://localhost:8000/health
# → {"status":"healthy","model_loaded":true,...}
```

---

### Étape 3 — Backend Spring Boot

```bash
cd /home/matteo/Bureau/Yowyob_FINAL/New_Yowyob_Search_Back

SEARCH_AUTH_ENABLED=false \
SEARCH_EMBEDDING_ENABLED=true \
EMBEDDING_SERVICE_URL=http://localhost:8000 \
SEARCH_AI_ENABLED=true \
GROQ_API_KEY=<VOTRE_CLE_API_GROQ> \
GROQ_MODEL=qwen/qwen3.8-27b \
GEMINI_MODEL=gemini-2.5-flash \
CRAWLER_ENABLED=true \
CRAWLER_TENANT_ID=11111111-1111-1111-1111-111111111111 \
CRAWLER_SCHEDULE_CRON=- \
/usr/lib/jvm/java-21-openjdk-amd64/bin/java -jar target/yowyob-search-0.1.0.jar
```

Vérification :
```bash
curl -s http://localhost:8080/actuator/health
# → {"status":"UP"}

# Test endpoint IA
curl -s "http://localhost:8080/api/search/ai?q=pharmacie" \
  -H "X-Tenant-Id: 11111111-1111-1111-1111-111111111111" | \
  python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('aiAnswer','')[:200])"
```

---

### Étape 4 — Frontend Next.js

```bash
cd /home/matteo/Bureau/Yowyob_FINAL/Nouveau_Yowyob_Search_Front

npm run dev
```

Accès : **http://localhost:3000** (ou http://10.69.170.229:3000 depuis le réseau local)

Vérification du chat IA :
```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"pharmacie","context":[{"name":"Pharmacie EMIA","category":"PHARMACY","city":"Yaoundé"}],"history":[]}' \
  http://localhost:3000/api/ai/chat
# → Réponse texte en streaming depuis Groq
```

---

## ✅ Check complet (tous services)

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:9200 ; echo " ← Elasticsearch"
curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/health ; echo " ← Embeddings"
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/actuator/health ; echo " ← Backend"
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000 ; echo " ← Frontend"
```

Résultat attendu :
```
200 ← Elasticsearch
200 ← Embeddings
200 ← Backend
200 ← Frontend
```

---

## 🗂️ Résumé des services et ports

| Service | Dossier | Port | Technologie |
|---------|---------|------|-------------|
| Elasticsearch | `~/.cache/yowyob-es/elasticsearch-8.15.3` | **9200** | Elasticsearch 8.15.3 |
| Embeddings | `New_Yowyob_Search_Back/yowyob-embeddings` | **8000** | Python / uvicorn / sentence-transformers |
| Backend | `New_Yowyob_Search_Back` | **8080** | Spring Boot 3.4.1 / Java 21 |
| Frontend | `Nouveau_Yowyob_Search_Front` | **3000** | Next.js 15.5 / React 18 |

---

## 🤖 Variables d'environnement importantes

### Backend (passées à la commande java)

| Variable | Valeur | Description |
|----------|--------|-------------|
| `SEARCH_AUTH_ENABLED` | `false` | Désactive l'auth Kernel en local |
| `SEARCH_EMBEDDING_ENABLED` | `true` | Active la recherche sémantique |
| `EMBEDDING_SERVICE_URL` | `http://localhost:8000` | URL du service embeddings |
| `SEARCH_AI_ENABLED` | `true` | Active le LLM pour les réponses IA |
| `GROQ_API_KEY` | `gsk_...` | Clé API Groq |
| `GROQ_MODEL` | `qwen/qwen3.8-27b` | Modèle Groq actif |
| `CRAWLER_ENABLED` | `true` | Active le crawler OSM |
| `CRAWLER_TENANT_ID` | `11111111-...` | Tenant ID pour les données indexées |

### Frontend (`Nouveau_Yowyob_Search_Front/.env.local`)

| Variable | Description |
|----------|-------------|
| `GROQ_API_KEY` | Clé API Groq pour `/api/ai/chat` |
| `GROQ_MODEL` | Modèle Groq (doit correspondre à un modèle disponible) |
| `BACKEND_API_URL` | URL du backend (`http://localhost:8080`) |
| `BACKEND_API_TENANT_ID` | Tenant ID (`11111111-1111-1111-1111-111111111111`) |

---

## ⚠️ Points d'attention

> [!WARNING]
> Les modèles Groq suivants sont **décommissionnés** et ne fonctionnent plus :
> - `llama-3.3-70b-versatile`
> - `mixtral-8x7b-32768`
> - `llama-3.1-8b-instant`
>
> Toujours vérifier la liste des modèles disponibles avant de démarrer.

> [!NOTE]
> Si le frontend affiche `ERR_CONNECTION_REFUSED` depuis le navigateur, utiliser l'adresse réseau affichée dans les logs Next.js (ex: `http://10.69.170.229:3000`) ou vérifier que le port 3000 est autorisé par le pare-feu (`sudo ufw allow 3000/tcp`).

> [!TIP]
> Pour stopper proprement le backend Java :
> ```bash
> kill $(ps -ef | grep yowyob-search-0.1.0.jar | grep -v grep | awk '{print $2}')
> ```

---

*Dernière mise à jour : 26 novembre 2026*

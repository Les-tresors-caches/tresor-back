# tresor-back
le code du back-end (Express)

## Lancer le back au quotidien

Pour l'instant, on travaille **uniquement avec Docker** :

```bash
docker compose up -d --build    # après CHAQUE modification du code (reconstruit l'image)
docker compose logs -f back     # voir les logs du back en direct (Ctrl+C pour quitter)
npm run typecheck               # avant CHAQUE commit : il ne doit signaler aucune erreur
```

> `npm run dev` ne fonctionne **pas encore** hors de Docker : il ne lit pas `.env`, et l'adresse `mongo` de `MONGO_URI` n'existe qu'à l'intérieur de Docker. Ce sera réglé dans le ticket « Environnement de développement ».


## Intégration continue (CI)

Une vérification automatique (GitHub Actions) se lance à chaque **pull request vers `main`** et à chaque push sur `main`. Elle est définie dans `.github/workflows/ci.yml`.

### Ce que vérifie la CI

| Étape | Commande | Rôle |
|---|---|---|
| Installation | `npm ci` | installe les dépendances exactement comme dans `package-lock.json` |
| Types | `npm run typecheck` | vérifie que les types TypeScript sont cohérents (Node ne le fait pas) |

La CI ne lance pas encore de tests automatisés ni le serveur : elle ne vérifie que l'installation et les types.

### Si la CI est rouge

- Une pull request dont la CI est rouge **ne doit pas être fusionnée**.
- Ouvre l'onglet **Actions** du dépôt (ou la section « Checks » de la PR), clique sur l'exécution en échec et lis le message de l'étape qui a échoué.
- Pour reproduire le problème en local :

  ```bash
  npm ci
  npm run typecheck
  ```

- Corrige, commite et pousse : la CI se relance toute seule sur la même PR.

### Rappel

La CI est un filet de sécurité pour toute l'équipe, elle ne remplace pas le réflexe de lancer `npm run typecheck` **avant chaque commit**.


## Structure du back-end

### Arborescence

```
src/
  server.ts              ← point d'entrée : démarre le serveur (app.listen)
  app.ts                 ← configure l'application : middlewares, routes, erreurs
  config/
    database.ts          ← connexion MongoDB (Singleton DatabaseConnection)
    auth.ts              ← configuration Better Auth
  routes/
    index.ts             ← routeur principal : un préfixe d'URL par ressource
    health.routes.ts
    me.routes.ts
  controllers/           ← HTTP : lit la requête, choisit le code, envoie la réponse
  services/              ← règles métier : ne connaît ni req, ni res
  repositories/          ← seul endroit qui parle à MongoDB
  middlewares/
    notFound.ts          ← 404 en JSON
    errorHandler.ts      ← erreurs en JSON (sans détail technique)
```

### Rôle de chaque couche

| Couche | Fait | Ne fait pas |
|---|---|---|
| **route** | relie une URL + une méthode HTTP à un controller | aucune logique |
| **controller** | lit `req`, appelle un service, choisit le code HTTP, répond | ne parle pas à MongoDB |
| **service** | applique les règles métier | ne connaît pas `req`, `res`, ni les codes HTTP |
| **repository** | lit et écrit dans MongoDB | aucune règle métier |

Une couche n'appelle que celle **juste en dessous**.

### Exemple complet : `GET /health`

```
routes/index.ts              router.use("/health", healthRouter)
  → routes/health.routes.ts  healthRouter.get("/", getHealth)
  → controllers/health.controller.ts   200 si ok, 503 sinon
  → services/health.service.ts         ping réussi → "ok", erreur → "error"
  → repositories/health.repository.ts  db.command({ ping: 1 })
```

`GET /api/me` suit le même chemin, sans repository : `auth.service.ts` interroge Better Auth, qui lit lui-même la base.

### Ordre des middlewares dans `app.ts` (à ne pas changer)

1. `cors(...)` : autorise le front et ses cookies.
2. `app.all("/api/auth/*splat", toNodeHandler(auth))` : Better Auth **avant** `express.json()`, car il lit lui-même le corps des requêtes.
3. `express.json()`
4. `app.use(router)` : nos routes.
5. `notFound`, puis `errorHandler` : **toujours en dernier**.

### Format commun des erreurs

Toutes les erreurs renvoyées au front ont la même forme :

```json
{ "error": "Message court" }
```

- `notFound` renvoie `404` + `{ "error": "Not found", "path": "/url/demandée" }`.
- `errorHandler` renvoie `500` + `{ "error": "Internal Server Error" }`, sans jamais de détail technique (la vraie cause est dans `docker compose logs back`).
- **Dans les controllers**, utilisez le même format pour les erreurs prévues :

  ```ts
  res.status(404).json({ error: "Hunt not found" });
  ```

### Ajouter une nouvelle route

⚠️ `GET /api/hunts` n'est ici **qu'un modèle** pour montrer les étapes. Il n'y a **pas de catalogue public** : la vraie route (US-12) devra être **protégée** (utilisateur connecté) et **filtrée par utilisateur** (chacun ne voit que ses chasses).

En partant du bas :

1. `src/repositories/hunts.repository.ts` : la requête MongoDB (avec une projection pour n'envoyer que les champs utiles).
2. `src/services/hunts.service.ts` : les règles métier, qui appellent le repository.
3. `src/controllers/hunts.controller.ts` : `(req, res)`, qui appelle le service et répond.
4. `src/routes/hunts.routes.ts` : `huntsRouter.get("/", getHunts)`.
5. `src/routes/index.ts` : `router.use("/api/hunts", huntsRouter)`.

Pas besoin de `try/catch` dans les controllers : avec Express 5, une erreur dans une fonction `async` est transmise automatiquement à `errorHandler`.

### Règles TypeScript (Node exécute le `.ts` directement)

- Les imports locaux finissent par **`.ts`** : `import { getHealth } from "../controllers/health.controller.ts"`.
- Les types s'importent avec **`import type`** : `import type { Request, Response } from "express"`.
- Pas d'`enum` ni de `constructor(private x)` : non supportés par Node sans compilation.

### Scripts

| Commande | Rôle |
|---|---|
| `npm start` | lance le serveur (`node src/server.ts`) ; c'est ce que fait le `Dockerfile` |
| `npm run dev` | lance le serveur et le redémarre à chaque modification (pas encore utilisable, voir « Lancer le back au quotidien ») |
| `npm run typecheck` | vérifie les types (Node ne le fait pas) |

### Points connus (traités dans d'autres tickets)

- `config/auth.ts` ouvre sa propre connexion MongoDB au lieu de réutiliser `DatabaseConnection`.
- Better Auth : `trustedOrigins`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` et l'origine CORS en dur → ticket « Better Auth : inscription et connexion depuis le front ».

## MongoDB

### Vue d'ensemble

- **MongoDB 8**, lancé dans Docker (service `mongo` de `compose.yml`).
- Base de données : **`tresor`**.
- Côté back : driver officiel [`mongodb`](https://www.npmjs.com/package/mongodb) (v7), utilisé via `src/config/database.ts`.
- Les données sont stockées dans le volume Docker `mongo-data`.

### Démarrage

1. Créer un fichier `.env` à la racine de `tresor-back/` (il n'est pas versionné) :

   ```env
   MONGO_URI=mongodb://mongo:27017/tresor
   ```

2. Lancer les conteneurs :

   ```bash
   docker compose up --build
   ```

> `mongo` est le **nom du service Docker** : il ne fonctionne que depuis le conteneur `back`.
> Depuis ta machine (MongoDB Compass, mongosh local…), utilise `mongodb://localhost:27017/tresor`.

### Initialisation de la base (`init-db.js`)

Le script `init-db.js` est monté dans `/docker-entrypoint-initdb.d/` du conteneur `mongo`. Il crée les collections, leurs validateurs (`$jsonSchema`) et leurs index.

⚠️ Il ne s'exécute **qu'au premier démarrage**, quand le volume `mongo-data` est vide.

Pour le relancer après une modification du schéma :

```bash
docker compose down -v        # ⚠️ supprime le volume, donc TOUTES les données
docker compose up --build
```

#### Vérifier rapidement l'insertion du script dans MongoDB

```bash
docker compose up -d
docker compose exec mongo mongosh tresor --eval "db.getCollectionNames()"
```

Résultat attendu (l'ordre peut varier) :

```
[ 'users', 'hunts', 'invitations', 'teams', 'participations' ]
```

Si la liste est vide, le volume existait déjà avant l'ajout du script : voir la commande `down -v` ci-dessus.

### Collections

| Collection | Champs obligatoires | Valeurs possibles (enums) | Index |
|---|---|---|---|
| `users` | `name`, `email`, `createdAt` | — | `email` (unique) |
| `hunts` | `organizerId`, `title`, `status` | `status` : draft, created, started, finished<br>`locationType` : indoor, city, mountain, forest, plain, transport, other | `{ organizerId, status }` |
| `invitations` | `huntId`, `email`, `tokenHash`, `expiresAt`, `status` | `status` : pending, accepted, declined, expired | `tokenHash` (unique), `{ huntId, email }` |
| `teams` | `huntId`, `name` | — | `{ huntId, name }` (unique) |
| `participations` | `huntId`, `userId`, `currentStepOrder`, `status`, `hintsUsed` | `status` : in_progress, completed, abandoned | `{ huntId, userId }` (unique), `userId` |

#### Détail de `hunts`

Une chasse contient directement ses étapes et son trésor :

```js
{
  organizerId: ObjectId,
  title: "…",
  description, rules, difficulty, scenario, endRule,  // strings, facultatifs
  durationMinutes: int,
  status: "draft",
  locationType: "city",
  startedAt: Date | null,
  endedAt: Date | null,
  treasure: { description: "…" },
  steps: [
    {
      order: int, title: "…", riddle: "…", answer: "…",   // obligatoires
      hints: [ { order: int, text: "…" } ]
    }
  ]
}
```

`teamId` est facultatif dans `participations` (`ObjectId` ou `null`).

#### ⚠️ Types stricts

Les validateurs refusent un document dont un champ n'a pas le bon type BSON :

- `durationMinutes`, `order`, `currentStepOrder` et `hintsUsed` doivent être des **`int`**. Avec mongosh, utilise `NumberInt(3)`. Avec le driver Node.js, un entier JS est envoyé en `int` s'il tient sur 32 bits.
- Les dates (`createdAt`, `expiresAt`, `startedAt`…) doivent être des **`Date`**, pas des chaînes de caractères.
- Les références (`organizerId`, `huntId`, `userId`, `teamId`) doivent être des **`ObjectId`**.

### Utilisation dans le code

`DatabaseConnection` est un singleton : une seule connexion, partagée par toute l'application et ouverte au premier appel.
Il ne s'utilise que **dans un repository** (voir « Structure du back-end »).

```ts
// dans src/repositories/…
import { DatabaseConnection } from '../config/database.ts';

const db = await DatabaseConnection.getInstance().getDb();
const users = await db.collection('users').find().toArray();
```

La base utilisée est celle de l'URI (`/tresor`).

### Vérifier la connexion depuis l'API

```bash
curl localhost:3000/health
```

- `{"status":"ok","mongo":"connected"}` : tout fonctionne.
- Code 503 avec `{"status":"error","mongo":"disconnected"}` : vérifie `MONGO_URI` et que le conteneur `mongo` tourne (`docker compose ps`).

### Commandes utiles

```bash
docker compose exec mongo mongosh tresor   # ouvrir un shell interactif
```

Dans le shell :

```js
db.getCollectionNames()                    // liste des collections
db.users.find()                            // contenu d'une collection
db.getCollectionInfos({ name: "hunts" })   // affiche le validateur
db.hunts.getIndexes()                      // index d'une collection
```

### Dépannage

| Problème | Solution |
|---|---|
| `Cannot find package 'mongodb'` au démarrage du conteneur | L'image date d'avant l'ajout de `mongodb` : `docker compose up --build` |
| Import souligné en rouge dans VS Code alors que `npx tsc --noEmit` passe | `npm install` en local (l'éditeur lit le `node_modules` de ta machine, pas celui du conteneur), puis `Cmd+Shift+P` → **TypeScript: Restart TS Server** |
| Les collections ou le schéma ne sont pas créés | Le volume existait déjà : `docker compose down -v` puis `docker compose up --build` |
| `Document failed validation` à l'insertion | Vérifier les champs obligatoires et les types (voir « Types stricts ») |

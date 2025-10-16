# Crypto Spin (Next.js + Coinbase Commerce)

Jeu "payer en crypto pour tourner la roue" — prêt pour Vercel (fonctions serverless).

## ⚙️ Prérequis
- Compte **Coinbase Commerce**, créer:
  - `COINBASE_API_KEY`
  - `COINBASE_WEBHOOK_SECRET`
- Base de données Postgres (Neon / Supabase) — sinon l'app bascule en **mémoire** (OK en local, pas en production).
- Variables d'environnement :
  - `COINBASE_API_KEY`
  - `COINBASE_WEBHOOK_SECRET`
  - `ADMIN_TOKEN` (pour /admin)
  - `DATABASE_URL` (Postgres) + optionnel `PGSSLMODE=require`

## ▶️ Démarrage local
```bash
npm install
# Option 1: sans DB (fallback mémoire pour tests)
COINBASE_API_KEY=xxx \
COINBASE_WEBHOOK_SECRET=yyy \
ADMIN_TOKEN=changeme \
npm run dev

# Option 2: avec Postgres
DATABASE_URL=postgres://user:pass@host:5432/db \
PGSSLMODE=require \
COINBASE_API_KEY=xxx \
COINBASE_WEBHOOK_SECRET=yyy \
ADMIN_TOKEN=changeme \
npm run dev
```

## 🔁 Webhook (local)
Expose ton localhost avec `ngrok http 3000` puis configure dans Coinbase Commerce l'URL du webhook:
`https://<ngrok-id>.ngrok.io/api/webhook`

## 🚀 Déploiement Vercel
- Importer ce repo dans Vercel.
- Dans **Settings → Environment Variables**, définir :
  - `COINBASE_API_KEY`
  - `COINBASE_WEBHOOK_SECRET`
  - `ADMIN_TOKEN`
  - `DATABASE_URL` (Neon/Supabase)
  - (Optionnel) `PGSSLMODE=require`
- Sur Coinbase Commerce: définir le **Webhook URL** vers `https://<your-app>.vercel.app/api/webhook`

## 🧩 Utilisation
- Page principale `/` : bouton "Payer & Tourner" (montant en USD). Coinbase affichera les options crypto (BTC, etc.).
- `/admin` : modifier probabilités et lots — en-tête `x-admin-token: <ADMIN_TOKEN>`.

## 🔒 Sécurité & conformité
- Vérification HMAC du webhook incluse.
- Ne jamais exposer les clés en client-side.
- Pour de l'argent réel et jeux d'argent, vérifier le cadre légal (ANJ en France) et envisagez KYC/AML si nécessaire.

## 🧪 Structure DB
Deux tables:
- `charges(psp_id, status, result_index, result_prize, metadata, webhook_payload, created_at)`
- `game_config(id=1, probabilities[], prizes[], deposit_note)`

Le code crée les tables si absentes (voir `ensureSchema()`).

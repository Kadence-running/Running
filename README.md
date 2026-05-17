# Popop

Popop est une interface web premium pour les coureurs qui preparent un semi-marathon ou un marathon.

Le projet contient maintenant :

- un prototype statique relisible avant publication,
- une navigation par onglets pour les records, les objectifs et le profil,
- une configuration Vercel qui publie le prototype sans lancer le build Vite actuel,
- des endpoints serveur pour connecter Strava, synchroniser les activites et recevoir les webhooks,
- les scripts SQL de base pour les profils et la persistance Strava.

## Fichiers importants

- `prototype/index.html`
  - page principale publiee
- `vercel.json`
  - configuration de deploiement Vercel
- `api/strava/*`
  - endpoints serveur pour Strava
- `database/user-profile.sql`
  - schema du profil utilisateur
- `database/strava.sql`
  - tables de connexion et cache des activites Strava
- `.env.example`
  - variables d'environnement a definir

## Ce qui est pret

- le site statique peut etre servi sur Vercel sans passer par le build Vite local,
- la route `/api/strava/connect` redirige vers l'autorisation Strava,
- la route `/api/strava/callback` echange le code OAuth, stocke les tokens et synchronise les activites,
- la route `/api/strava/webhook` gere la verification et les appels webhook,
- la route `/api/strava/status` permet de verifier si un athlete est connecte.

## Ce qu'il faut configurer avant publication

### 1. Base de donnees

Tu dois disposer d'une base PostgreSQL accessible depuis Vercel.

Applique ces scripts :

- `database/user-profile.sql`
- `database/strava.sql`

### 2. Variables d'environnement Vercel

Ajoute dans Vercel les variables definies dans `.env.example` :

- `APP_BASE_URL`
- `DATABASE_URL`
- `STRAVA_CLIENT_ID`
- `STRAVA_CLIENT_SECRET`
- `STRAVA_WEBHOOK_VERIFY_TOKEN`
- `STRAVA_SETUP_TOKEN`

### 3. Configuration Strava

Dans ton application Strava Developer :

- renseigne ton domaine public comme domaine de callback OAuth
- utilise comme URL de callback finale :
  - `https://ton-domaine.vercel.app/api/strava/callback`

### 4. Initialisation du webhook Strava

Une fois le site deploie et les variables configurees, cree la souscription webhook une fois :

```bash
curl -X POST "https://ton-domaine.vercel.app/api/strava/webhook-subscribe?token=TON_TOKEN_SETUP"
```

## Publication sur GitHub

```powershell
git init
git add .
git commit -m "Prepare Popop for Vercel and Strava"
git branch -M main
git remote add origin https://github.com/<ton-compte>/<ton-repo>.git
git push -u origin main
```

## Publication sur Vercel

1. Connecte GitHub a Vercel.
2. Importe le repository `popop`.
3. Ajoute les variables d'environnement.
4. Deploye.
5. Applique les scripts SQL sur ta base.
6. Lance ensuite la creation du webhook.

## Limites actuelles

- il n'y a pas encore d'authentification utilisateur complete,
- la connexion Strava fonctionne en mode simple, base sur la derniere connexion stockee,
- les donnees affichees dans le prototype restent des donnees de demonstration tant que la couche frontend dynamique n'est pas branchee aux APIs.

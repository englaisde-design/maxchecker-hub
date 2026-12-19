# MAXCHECKER HUB — Guide de déploiement

## Qu'est-ce que le Hub ?

Le **Hub** est un site vitrine indépendant qui :
- Ping `maxchecker.cc.nf` (iFastNet) et `maxchecker.alwaysdata.net/a/` (AlwaysData) toutes les **5 minutes**
- Affiche le statut en temps réel au visiteur
- Si iFastNet est bloqué → **popup automatique** avec lien vers le backup AlwaysData
- Si les 2 sont bloqués → message "essayez plus tard"

---

## Architecture

```
GitHub Pages (hub)
├── index.html              ← Site vitrine du hub
├── status.json             ← Mis à jour par GitHub Actions chaque 5 min
└── .github/workflows/
    └── ping.yml            ← Cron qui ping les 2 sites → met à jour status.json
```

---

## URLs

| Élément | URL |
|---------|-----|
| **Hub (GitHub Pages)** | `https://admimaxcheckersiteje-oss.github.io/maxchecker-hub/` |
| **Main Site (iFastNet)** | `https://maxchecker.cc.nf/` |
| **Backup (AlwaysData)** | `https://maxchecker.alwaysdata.net/a/` |
| **Repo GitHub** | `https://github.com/admimaxcheckersiteje-oss/maxchecker-hub` |

---

## Comment ça marche

### 1. Le cron (GitHub Actions)

| Fréquence | Action |
|-----------|--------|
| Chaque 5 minutes | `curl https://maxchecker.cc.nf/` → si 200 = `"ok"`, sinon = `"blocked"` |
| Chaque 5 minutes | `curl https://maxchecker.alwaysdata.net/a/` → si 200 = `"ok"`, sinon = `"blocked"` |
| Résultat | Écrit dans `status.json` + commit + push |

### 2. Le hub (index.html)

| Étape | Détail |
|-------|--------|
| Le visiteur ouvre le hub | Le JS fetch `status.json` |
| `ifastnet: "ok"` | Badge vert "Main Site Online" — pas de popup |
| `ifastnet: "blocked"` | Badge orange "Main Site Blocked" + **popup** vers backup |

### 3. La consommation

| Source | Hits sur iFastNet | Hits sur AlwaysData | Hits sur GitHub |
|--------|-------------------|---------------------|-----------------|
| **Cron GitHub Actions** | 1 hit / 5 min | 1 hit / 5 min | 0 |
| **Visiteur du hub** | 0 | 0 | 1 (lit status.json) |

> **Le visiteur du hub ne consomme AUCUN hit sur iFastNet ni AlwaysData.**

---

## Dossier local

```
maxchecker-hub/
├── index.html              ← Le hub (site vitrine)
├── status.json             ← Statut (mis à jour par le cron)
└── .github/workflows/
    └── ping.yml            ← Workflow GitHub Actions
```

---

## En cas de blocage GitHub

Si GitHub est bloqué (rare mais possible) :

### Option 1 — Uploader sur un autre compte GitHub

1. Créer un nouveau repo sur un autre compte GitHub
2. Copier les 3 fichiers (`index.html`, `status.json`, `.github/workflows/ping.yml`)
3. Activer GitHub Pages sur le nouveau repo
4. Le nouveau URL : `https://<nouveau-compte>.github.io/<repo>/`

### Option 2 — Uploader sur Netlify

1. Créer un compte Netlify
2. Drag & drop le dossier `maxchecker-hub/`
3. Le URL : `https://<nom>.netlify.app/`
4. Pour le cron : utiliser cron-job.org pour ping chaque 5 min → appeler une Netlify Function qui met à jour `status.json`

### Option 3 — Uploader sur Cloudflare Pages

1. Créer un compte Cloudflare
2. Connecter le repo GitHub
3. Le URL : `https://<nom>.pages.dev/`
4. Pour le cron : Cloudflare Workers Cron Triggers (gratuit)

---

## Commandes Git

### Créer le repo et pousser

```bash
cd maxchecker-hub
git init
git add .
git commit -m "Initial hub — ping iFastNet + AlwaysData"
git branch -M main
git remote add origin https://github.com/admimaxcheckersiteje-oss/maxchecker-hub.git
git push -u origin main
```

### Activer GitHub Pages

1. Va sur `https://github.com/admimaxcheckersiteje-oss/maxchecker-hub/settings/pages`
2. Source : **Deploy from a branch**
3. Branch : `main` / `/ (root)`
4. Clique **Save**
5. Attends 1-2 min → le site est en ligne

### Activer GitHub Actions

1. Va sur `https://github.com/admimaxcheckersiteje-oss/maxchecker-hub/actions`
2. Le workflow "Ping MaxChecker" doit apparaître
3. Il s'exécute automatiquement chaque 5 min

---

## status.json — Format

```json
{
  "ifastnet": "ok",
  "alwaysdata": "ok",
  "timestamp": "2026-12-19T18:00:00Z"
}
```

| Valeur | Signification |
|--------|---------------|
| `"ok"` | Le site répond (HTTP 200) |
| `"blocked"` | Le site ne répond pas (timeout, 500, etc.) |

---

## Modifier la fréquence du cron

Dans `.github/workflows/ping.yml` :

```yaml
on:
  schedule:
    - cron: '*/5 * * * *'   # Chaque 5 minutes
    # - cron: '*/10 * * * *'  # Chaque 10 minutes
    # - cron: '*/1 * * * *'   # Chaque minute (attention : 2000 min/mois = limite)
```

> **Limite GitHub Actions gratuite** : 2000 minutes/mois = ~400 exécutions/jour = chaque 5 min = 288/jour ✅

---

## Notes importantes

1. **Le hub est indépendant** des 2 sites — GitHub Pages ne tombe jamais
2. **Le cron ne consomme pas les ressources** d'iFastNet ni AlwaysData — il tourne sur GitHub
3. **Le visiteur du hub ne consomme pas de hits** sur iFastNet/AlwaysData — il lit un fichier statique
4. **En cas de blocage GitHub** → uploader sur un autre compte ou Netlify
5. **Le popup s'affiche automatiquement** si `ifastnet: "blocked"` dans `status.json`
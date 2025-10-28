# 🚀 Déploiement Rapide - Gotenberg sur Cloud Run

## ⚡ Déploiement le plus simple (1 minute)

Utilisez l'image officielle directement :

```bash
# 1. Modifiez PROJECT_ID dans deploy-cloudrun.bat
# 2. Double-cliquez sur deploy-cloudrun.bat
```

Ou en ligne de commande :

```bash
gcloud config set project VOTRE-PROJET-ID
gcloud services enable run.googleapis.com

gcloud run deploy gotenberg \
  --image=gotenberg/gotenberg:8 \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --timeout=300 \
  --max-instances=10
```

## 🔨 Construire depuis la source

### Option A : Avec Cloud Build (Automatique)

1. Modifiez `PROJECT_ID` dans `deploy-cloudrun-build.bat`
2. Lancez le script :
```bash
deploy-cloudrun-build.bat
```

### Option B : Manuellement

```bash
# 1. Activer les APIs
gcloud services enable run.googleapis.com cloudbuild.googleapis.com

# 2. Construire avec Cloud Build
gcloud builds submit --config=cloudbuild.yaml

# 3. Déployer
gcloud run deploy gotenberg \
  --image=gcr.io/VOTRE-PROJET-ID/gotenberg:latest \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2
```

## 📁 Fichiers de déploiement

- `deploy-cloudrun.bat` - Déploie l'image officielle (RECOMMANDÉ)
- `deploy-cloudrun-build.bat` - Construit et déploie depuis la source
- `cloudbuild.yaml` - Configuration Cloud Build
- `DEPLOY-CLOUDRUN.md` - Documentation complète
- `TROUBLESHOOTING.md` - Guide de dépannage

## ⚙️ Configuration

Modifiez les variables au début des scripts `.bat` :

```bat
set PROJECT_ID=votre-projet-gcp
set REGION=europe-west1
set SERVICE_NAME=gotenberg
```

## ✅ Vérifier le déploiement

```bash
# Obtenir l'URL
gcloud run services describe gotenberg \
  --region=europe-west1 \
  --format='value(status.url)'

# Tester
curl https://VOTRE-URL/health
```

## 🐛 Résolution de problèmes

Si vous rencontrez des erreurs, consultez `TROUBLESHOOTING.md`.

**Erreur fréquente** : `Dockerfile: no such file or directory`

➡️ Utilisez `deploy-cloudrun.bat` (image officielle) ou `deploy-cloudrun-build.bat` (avec cloudbuild.yaml)

## 📊 Configuration recommandée

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| Mémoire | 2Gi | Minimum pour Chromium |
| CPU | 2 | Bonnes performances |
| Timeout | 300s | Conversions longues |
| Max instances | 10 | Scaling automatique |
| Port | PORT | Configuré automatiquement |

## 💰 Coûts estimés

- Gratuit : 2M de requêtes/mois
- Ensuite : ~0.40€ par 1M de requêtes
- Scaling à zéro : Payé uniquement lors de l'utilisation

## 🔍 Scripts disponibles

| Script | Description | Temps |
|--------|-------------|-------|
| `deploy-cloudrun.bat` | Image officielle | ~2 min |
| `deploy-cloudrun-build.bat` | Build depuis source | ~30-60 min |

**Recommandation** : Utilisez `deploy-cloudrun.bat` pour un déploiement rapide et fiable.


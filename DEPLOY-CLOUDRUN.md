# Déploiement de Gotenberg sur Google Cloud Run

Guide complet pour déployer Gotenberg sur Google Cloud Run.

## Prérequis

1. **Installer Google Cloud CLI**
   - Téléchargez depuis : https://cloud.google.com/sdk/docs/install
   - Ou via : `choco install gcloud` (Windows avec Chocolatey)

2. **Authentification**
   ```bash
   gcloud auth login
   gcloud auth configure-docker
   ```

3. **Configurer le projet**
   ```bash
   gcloud config set project VOTRE-PROJET-ID
   ```

## Méthode 1 : Utiliser l'image Docker officielle (Recommandé)

### Étape 1 : Activer les APIs nécessaires

```bash
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com
```

### Étape 2 : Déployer Gotenberg

```bash
# Définir vos variables
PROJECT_ID="votre-projet-id"
REGION="europe-west1"
SERVICE_NAME="gotenberg"

# Déployer le service
gcloud run deploy $SERVICE_NAME \
  --image=gotenberg/gotenberg:8 \
  --platform=managed \
  --region=$REGION \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --timeout=300 \
  --max-instances=10
```

### Étape 3 : Obtenir l'URL du service

```bash
gcloud run services describe $SERVICE_NAME \
  --region=$REGION \
  --format='value(status.url)'
```

## Méthode 2 : Construire l'image avec Cloud Build (À partir du code source)

Cette méthode construit l'image Docker depuis le code source de Gotenberg en utilisant Cloud Build.

### Étape 1 : Configurer et construire avec Cloud Build

```bash
PROJECT_ID="votre-projet-id"

# Activer les APIs nécessaires
gcloud services enable run.googleapis.com cloudbuild.googleapis.com

# Construire et pousser l'image avec Cloud Build
gcloud builds submit --config=cloudbuild.yaml
```

**Note** : Le fichier `cloudbuild.yaml` à la racine du projet configure Cloud Build pour construire l'image depuis `build/Dockerfile`.

### Étape 2 : Déployer sur Cloud Run

```bash
gcloud run deploy gotenberg \
  --image=gcr.io/$PROJECT_ID/gotenberg:latest \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --timeout=300
```

## Méthode 3 : Construire localement une image personnalisée

### Étape 1 : Construire et pousser l'image

```bash
PROJECT_ID="votre-projet-id"

# Construire l'image
docker build \
  --build-arg DOCKER_REGISTRY=gcr.io \
  --build-arg DOCKER_REPOSITORY=$PROJECT_ID/gotenberg \
  --build-arg GOTENBERG_VERSION=8 \
  -f build/Dockerfile.cloudrun \
  -t gcr.io/$PROJECT_ID/gotenberg:8 \
  .

# Pousser vers Google Container Registry
docker push gcr.io/$PROJECT_ID/gotenberg:8
```

### Étape 2 : Déployer

```bash
gcloud run deploy gotenberg \
  --image=gcr.io/$PROJECT_ID/gotenberg:8 \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --timeout=300
```

## Configuration recommandée pour Cloud Run

- **Mémoire** : `2Gi` (minimum recommandé pour Chromium)
- **CPU** : `2` (pour de meilleures performances)
- **Timeout** : `300s` (pour les conversions longues)
- **Max instances** : `10` (ajustable selon votre budget)
- **Min instances** : `0` (pour économiser les coûts)
- **Concurrency** : `10` (requêtes par instance)

## Variables d'environnement Cloud Run

L'image `Dockerfile.cloudrun` configure automatiquement :

- `API_PORT_FROM_ENV=PORT` : Utilise le port défini par Cloud Run
- `CHROMIUM_AUTO_START=true` : Lance Chromium au démarrage
- `LIBREOFFICE_AUTO_START=true` : Lance LibreOffice au démarrage
- `WEBHOOK_ENABLE_SYNC_MODE=true` : Mode synchrone pour les webhooks
- `LOG_ENABLE_GCP_FIELDS=true` : Logs optimisés pour Google Cloud

## Tester votre déploiement

```bash
# Vérifier la santé
curl https://VOTRE-URL/health

# Convertir un document (exemple)
curl -X POST \
  --fail \
  --form "files=@document.docx" \
  --form "engine=libreoffice" \
  https://VOTRE-URL/forms/libreoffice/convert \
  --output resultat.pdf
```

## Coûts estimés

- **Prix** : ~0.40€ pour 1M de requêtes
- **Mémoire/CPU** : Facturé par l'utilisation
- **Min instances** : Gratuit si 0
- **Gratuit** : 2M de requêtes/mois

## Surveillance et logs

```bash
# Voir les logs en temps réel
gcloud run services logs read $SERVICE_NAME --region=$REGION --tail=50

# Monitoring
gcloud run services describe $SERVICE_NAME --region=$REGION
```

## Scaling automatique

Cloud Run gère automatiquement le scaling :
- **Scale to zero** : Pas de requêtes = 0 instance
- **Scale up** : Jusqu'à 1000 instances selon la demande
- **Scale down** : Réduit automatiquement après l'activité

## Sécurité

Pour activer l'authentification :

```bash
gcloud run deploy gotenberg \
  --no-allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --region=europe-west1

# Obtenir un token
gcloud auth print-identity-token

# Utiliser avec curl
curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  https://VOTRE-URL/health
```

## Dépannage

### Logs de débogage
```bash
# Activer les logs détaillés
gcloud run services update $SERVICE_NAME \
  --region=$REGION \
  --update-env-vars="LOG_LEVEL=debug"
```

### Vérifier les erreurs
```bash
# Logs des erreurs
gcloud run services logs read $SERVICE_NAME \
  --region=$REGION \
  --limit=100 \
  | grep -i error
```

### Redémarrer le service
```bash
gcloud run services update $SERVICE_NAME \
  --region=$REGION \
  --update-traffic gotenberg=100
```

## Support

- Documentation officielle : https://gotenberg.dev
- Issues GitHub : https://github.com/gotenberg/gotenberg/issues
- Cloud Run docs : https://cloud.google.com/run/docs


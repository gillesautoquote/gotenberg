# Guide de dépannage - Gotenberg Cloud Run

## Problème : Dockerfile non trouvé lors du déploiement Cloud Build

### Erreur rencontrée
```
unable to prepare context: unable to evaluate symlinks in Dockerfile path: lstat /workspace/Dockerfile: no such file or directory
```

### Cause
Cette erreur se produit lorsque Cloud Build cherche un `Dockerfile` à la racine du projet, alors que dans Gotenberg, le Dockerfile se trouve dans le répertoire `build/`.

### Solution

#### Option 1 : Utiliser l'image officielle (Recommandé - Plus simple et plus rapide)

Utilisez le script `deploy-cloudrun.bat` qui déploie directement l'image officielle :

```bat
deploy-cloudrun.bat
```

**Avantages** :
- ✅ Pas de construction d'image nécessaire
- ✅ Déploiement rapide
- ✅ Image testée et stable

#### Option 2 : Construire depuis la source avec Cloud Build

1. **Créez un fichier `cloudbuild.yaml`** à la racine du projet (déjà créé)

2. **Lancez le build avec Cloud Build** :
```bash
gcloud builds submit --config=cloudbuild.yaml
```

3. **Déployez sur Cloud Run** :
```bash
gcloud run deploy gotenberg \
  --image=gcr.io/VOTRE-PROJET-ID/gotenberg:latest \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2 \
  --timeout=300
```

**Note** : Le fichier `cloudbuild.yaml` spécifie le chemin correct vers le Dockerfile : `build/Dockerfile`

#### Option 3 : Construire localement puis pousser

Si vous souhaitez construire l'image localement :

```bash
# Construire l'image depuis build/Dockerfile
docker build -f build/Dockerfile -t gcr.io/VOTRE-PROJET-ID/gotenberg:latest .

# Pousser vers Google Container Registry
docker push gcr.io/VOTRE-PROJET-ID/gotenberg:latest

# Déployer
gcloud run deploy gotenberg \
  --image=gcr.io/VOTRE-PROJET-ID/gotenberg:latest \
  --platform=managed \
  --region=europe-west1 \
  --allow-unauthenticated \
  --memory=2Gi \
  --cpu=2
```

## Autres erreurs courantes

### Erreur : "Permission denied" lors de la construction
**Solution** : Vérifiez que votre compte a les permissions nécessaires :
```bash
gcloud projects add-iam-policy-binding VOTRE-PROJET-ID \
  --member=user:VOTRE-EMAIL@gmail.com \
  --role=roles/cloudbuild.builds.editor
```

### Erreur : "Timeout during build"
**Solution** : Augmentez le timeout dans `cloudbuild.yaml` :
```yaml
options:
  timeout: '7200s'  # 2 heures au lieu de 3600s
```

### Erreur : "Not enough memory"
**Solution** : Augmentez la machine type dans `cloudbuild.yaml` :
```yaml
options:
  machineType: 'E2_HIGHCPU_16'  # Plus de CPU et de mémoire
```

### Erreur : "Image pull failed" sur Cloud Run
**Solution** : Vérifiez que l'image a bien été poussée :
```bash
# Lister les images dans votre projet
gcloud container images list --repository=gcr.io/VOTRE-PROJET-ID

# Inspecter une image
gcloud container images describe gcr.io/VOTRE-PROJET-ID/gotenberg:latest
```

### Service qui se bloque ou timeout sur Cloud Run
**Solutions** :
1. Augmenter le timeout : `--timeout=600` (10 minutes)
2. Augmenter les ressources : `--memory=4Gi --cpu=4`
3. Vérifier les logs : 
```bash
gcloud run services logs read gotenberg --region=europe-west1 --limit=50
```

## Commandes utiles

### Voir les builds en cours
```bash
gcloud builds list --limit=10
```

### Voir les logs d'un build
```bash
gcloud builds log BUILD_ID
```

### Nettoyer les anciennes images
```bash
# Lister les images
gcloud container images list-tags gcr.io/VOTRE-PROJET-ID/gotenberg

# Supprimer une version spécifique
gcloud container images delete gcr.io/VOTRE-PROJET-ID/gotenberg:TAG

# Supprimer toutes les anciennes versions (garder les 5 dernières)
gcloud container images list-tags gcr.io/VOTRE-PROJET-ID/gotenberg \
  --limit=999999 \
  --sort-by=TIMESTAMP \
  --format='get(digest)' | \
  tail -n +6 | \
  xargs -I {} gcloud container images delete gcr.io/VOTRE-PROJET-ID/gotenberg@{} --quiet
```

### Vérifier le statut d'un service Cloud Run
```bash
gcloud run services describe gotenberg --region=europe-west1
```

### Redémarrer un service
```bash
gcloud run services update gotenberg --region=europe-west1
```

## Besoin d'aide ?

- Documentation Gotenberg : https://gotenberg.dev
- Documentation Cloud Run : https://cloud.google.com/run/docs
- Issues GitHub : https://github.com/gotenberg/gotenberg/issues


# 🚀 Déployer Gotenberg depuis GitHub vers Cloud Run

## Déploiement automatique depuis GitHub (SANS construction locale)

Vous pouvez déployer Gotenberg directement depuis votre repo GitHub vers Cloud Run, sans rien construire localement !

## Méthode 1 : Via l'interface Google Cloud Console (⭐ Le plus simple)

### Étape 1 : Créer un trigger Cloud Build

1. **Allez sur Google Cloud Console** : https://console.cloud.google.com
2. **Ouvrez Cloud Build > Triggers**
3. **Cliquez sur "CREATE TRIGGER"**

### Étape 2 : Configurer le trigger

```
Nom : gotenberg-from-github
Événement : Push sur une branche
Branche : ^main$
Source : Connectez votre repo GitHub
Fichier de configuration : cloudbuild.yaml (à la racine)
```

### Étape 3 : Déployer !

À chaque push sur la branche `main`, Cloud Build va :
1. ✅ Cloner votre repo GitHub
2. ✅ Construire l'image Docker depuis `build/Dockerfile`
3. ✅ Pousser l'image vers Google Container Registry
4. ✅ Déployer automatiquement sur Cloud Run

**C'est tout !** 🎉

## Méthode 2 : Via la ligne de commande gcloud

### Principe
Vous pointez vers le repo GitHub, Cloud Build fait TOUT le reste.

### Étape 1 : Activer les APIs

```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com containerregistry.googleapis.com
```

### Étape 2 : Créer le trigger avec gcloud

```bash
# Remplacez ces variables
PROJECT_ID="votre-projet-id"
GITHUB_REPO="votre-nom-utilisateur/gotenberg"
GITHUB_BRANCH="main"

# Créer le trigger
gcloud builds triggers create github \
  --name="gotenberg-deploy" \
  --repo-name="$GITHUB_REPO" \
  --repo-owner="$(echo $GITHUB_REPO | cut -d/ -f1)" \
  --branch-pattern="^$GITHUB_BRANCH$" \
  --build-config="cloudbuild.yaml"
```

### Étape 3 : Le déployer manuellement (première fois)

```bash
# Connecter votre repo GitHub
gcloud builds triggers run gotenberg-deploy \
  --branch main
```

## Après la configuration initiale

Une fois configuré, **chaque push sur GitHub déploie automatiquement** :

```bash
# Modifiez votre code
git add .
git commit -m "Ma modification"
git push origin main

# Cloud Build détecte le push et déploie automatiquement !
```

## Vérifier le déploiement

```bash
# Voir les builds
gcloud builds list --limit=5

# Voir les services Cloud Run
gcloud run services list

# Obtenir l'URL
gcloud run services describe gotenberg \
  --region=europe-west1 \
  --format='value(status.url)'
```

## Tester votre API

```bash
# Test de santé
curl https://VOTRE-URL/health

# Test de conversion
curl -X POST \
  --form "files=@document.docx" \
  --form "engine=libreoffice" \
  https://VOTRE-URL/forms/libreoffice/convert \
  --output resultat.pdf
```

## Configuration dans le fichier cloudbuild.yaml

Le fichier `cloudbuild.yaml` à la racine configure :
- ✅ Construction depuis `build/Dockerfile`
- ✅ Push vers Google Container Registry
- ✅ Déploiement automatique sur Cloud Run
- ✅ Configuration : 2Gi RAM, 2 CPU, timeout 300s

**Vous n'avez rien à modifier !** Le fichier est déjà prêt.

## Permissions nécessaires

Cloud Build a besoin de ces permissions :

```bash
# Accorder les permissions au service Cloud Build
gcloud projects add-iam-policy-binding VOTRE-PROJECT-ID \
  --member=serviceAccount:$(gcloud projects describe VOTRE-PROJECT-ID --format='value(projectNumber)')@cloudbuild.gserviceaccount.com \
  --role=roles/run.admin

gcloud projects add-iam-policy-binding VOTRE-PROJECT-ID \
  --member=serviceAccount:$(gcloud projects describe VOTRE-PROJECT-ID --format='value(projectNumber)')@cloudbuild.gserviceaccount.com \
  --role=roles/iam.serviceAccountUser
```

## Alternative : Utiliser l'image officielle

Si vous voulez déployer rapidement sans construire :

1. **Créez un service Cloud Run**
2. **Dans l'interface**, sélectionnez "Deploy one revision from an existing container image"
3. **Entrez** : `gotenberg/gotenberg:8`
4. **Configurez** :
   - Memory: 2 GiB
   - CPU: 2
   - Timeout: 300s
   - Max instances: 10

**C'est tout !** En 2 minutes.

## Comparaison des méthodes

| Méthode | Temps | Complexité | Auto-deploy |
|---------|-------|------------|-------------|
| **Image officielle** | 2 min | ⭐ Simple | ❌ Non |
| **GitHub + trigger** | 30-60 min | ⭐⭐⭐ Moyen | ✅ Oui |
| **Build local** | 30-60 min | ⭐⭐⭐⭐ Complexe | ❌ Non |

## Dépannage

### Erreur : "No Dockerfile found"
➡️ Le fichier `cloudbuild.yaml` spécifie `build/Dockerfile`, c'est correct !

### Erreur : "Permission denied"
➡️ Exécutez les commandes de permissions ci-dessus

### Erreur : "Build timeout"
➡️ Le build peut prendre 30-60 minutes. Patience ! ☕

### Le service ne démarre pas
➡️ Vérifiez les logs :
```bash
gcloud run services logs read gotenberg --region=europe-west1 --limit=50
```

## Support

- Documentation Gotenberg : https://gotenberg.dev
- Cloud Build docs : https://cloud.google.com/build/docs
- Cloud Run docs : https://cloud.google.com/run/docs


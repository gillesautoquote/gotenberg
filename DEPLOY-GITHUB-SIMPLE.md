# ✅ Déployer depuis GitHub en 2 étapes

## 🎯 Ce que vous voulez faire

Vous avez un repo GitHub et vous voulez que Google Cloud :
1. Clone le repo
2. Construise l'image
3. Déploie sur Cloud Run

**Sans rien faire localement !**

## 📝 Étapes rapides

### Étape 1 : Aller sur Google Cloud Console

1. Ouvrez : https://console.cloud.google.com
2. Sélectionnez votre projet
3. Activez les APIs si nécessaire :
   - Cloud Build API
   - Cloud Run API
   - Container Registry API

### Étape 2 : Créer un Cloud Build Trigger

**Option A - Via l'interface (le plus simple) :**

1. Allez dans **Cloud Build > Triggers**
2. Cliquez **CREATE TRIGGER**
3. Nommez : `gotenberg-deploy`
4. Source : Connectez votre repo GitHub
5. Configuration : **Cloud Build configuration file**
6. Location : `cloudbuild.yaml`
7. Branch : `^main$` (ou votre branche par défaut)
8. Cliquez **CREATE**

**C'est tout !** 🎉

À chaque `git push` sur `main`, Cloud Build va automatiquement :
- ✅ Cloner votre repo
- ✅ Construire l'image depuis `build/Dockerfile`
- ✅ Déployer sur Cloud Run

## 🧪 Tester

```bash
# Poussez vos modifications
git add .
git commit -m "Test deployment"
git push origin main

# Vérifiez le build
gcloud builds list --limit=5

# Voir l'URL du service
gcloud run services describe gotenberg --region=europe-west1 --format='value(status.url)'
```

## ⚙️ Paramètres Cloud Run (déjà configurés)

Le fichier `cloudbuild.yaml` configure automatiquement :
- Mémoire : 2 GiB
- CPU : 2
- Timeout : 300 secondes
- Max instances : 10
- Public : Oui (--allow-unauthenticated)

Si vous voulez changer quelque chose, modifiez `cloudbuild.yaml`.

## 💡 Alternative : Utiliser l'image officielle

Si vous voulez juste tester rapidement sans construire :

**Allez sur Cloud Run dans la console :**
1. Créez un service
2. URL de l'image : `gotenberg/gotenberg:8`
3. Configurez : 2Gi RAM, 2 CPU
4. Déployez !

**Temps : 2 minutes** ⚡

## 🆘 Besoin d'aide ?

Voir `DEPLOY-FROM-GITHUB.md` pour plus de détails.


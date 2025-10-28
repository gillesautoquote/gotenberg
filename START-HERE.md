# 🚀 Déployer Gotenberg sur Cloud Run

## Vous avez 2 options :

### 🎯 Option 1 : Depuis GitHub (Automation complète)

**Vous voulez juste pousser sur GitHub et que ça déploie ?**

📖 **Lisez** : `DEPLOY-GITHUB-SIMPLE.md`

**En gros :**
1. Configurez un trigger Cloud Build dans Google Cloud Console
2. Connectez votre repo GitHub
3. À chaque `git push`, ça déploie automatiquement !

**C'est la méthode recommandée si vous avez un repo GitHub !**

---

### ⚡ Option 2 : Utiliser l'image officielle

**Vous voulez juste tester rapidement ?**

📖 **Lisez** : `README-DEPLOY.md`

**En gros :**
1. Modifiez `PROJECT_ID` dans `deploy-cloudrun.bat`
2. Double-cliquez sur le fichier
3. C'est déployé en 2 minutes !

---

## 📁 Fichiers de documentation

| Fichier | À lire si vous... |
|---------|-------------------|
| `DEPLOY-GITHUB-SIMPLE.md` | Voulez déployer depuis GitHub (🎯 recommandé) |
| `DEPLOY-FROM-GITHUB.md` | Voulez plus de détails sur GitHub + Cloud Build |
| `README-DEPLOY.md` | Voulez déployer avec l'image officielle (rapide) |
| `DEPLOY-CLOUDRUN.md` | Voulez toutes les options de déploiement |
| `TROUBLESHOOTING.md` | Avez des erreurs ou problèmes |

---

## 🎁 Scripts prêts à l'emploi

| Script | Description |
|--------|-------------|
| `setup-github-trigger.bat` | Configure le déploiement auto depuis GitHub |
| `deploy-cloudrun.bat` | Déploie l'image officielle (rapide) |
| `deploy-cloudrun-build.bat` | Construit et déploie depuis la source |

---

## ✅ Solution à votre problème initial

**Erreur :** `lstat /workspace/Dockerfile: no such file or directory`

**Cause :** Cloud Build cherchait un Dockerfile à la racine

**Fix :** Le fichier `cloudbuild.yaml` spécifie maintenant correctement `build/Dockerfile`

---

## 🎯 Que faire MAINTENANT ?

### Si vous avez un repo GitHub :
1. Lisez `DEPLOY-GITHUB-SIMPLE.md`
2. Configurez le trigger dans Cloud Console
3. Faites `git push`
4. C'est tout ! 🎉

### Si vous voulez juste tester rapidement :
1. Ouvrez `deploy-cloudrun.bat`
2. Modifiez `PROJECT_ID`
3. Lancez le script
4. C'est déployé ! 🎉

---

## 📞 Besoin d'aide ?

Consultez `TROUBLESHOOTING.md` pour :
- Erreurs de build
- Problèmes de permissions
- Timeout
- Problèmes de déploiement

---

**Bonne chance ! 🚀**


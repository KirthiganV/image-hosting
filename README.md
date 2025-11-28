# 📸 Hébergement d'Images - 4humens

Application web simple pour héberger des images de manière permanente via GitHub Pages.

## ✨ Fonctionnalités

- Upload d'images par drag & drop ou sélection
- Génération automatique de liens permanents
- Historique des 10 dernières images uploadées
- Interface moderne et responsive
- 100% gratuit via GitHub

## 🚀 Installation (5 minutes)

### Étape 1 : Créer un repository GitHub

1. Va sur [GitHub](https://github.com) et connecte-toi
2. Clique sur le bouton vert **"New"** (nouveau repository)
3. Nomme le repository : `image-hosting` (ou ce que tu veux)
4. Coche **"Public"**
5. Clique sur **"Create repository"**

### Étape 2 : Créer un token d'accès

1. Va dans tes paramètres GitHub : [Settings > Developer settings > Personal access tokens > Tokens (classic)](https://github.com/settings/tokens)
2. Clique sur **"Generate new token"** > **"Generate new token (classic)"**
3. Donne un nom : `Image Hosting App`
4. Coche la permission : **`repo`** (Full control of private repositories)
5. Clique sur **"Generate token"**
6. **IMPORTANT** : Copie le token et sauvegarde-le (tu ne pourras plus le revoir)

### Étape 3 : Configurer l'application

1. Ouvre le fichier `index.html` dans un éditeur de texte
2. Trouve ces lignes (vers la ligne 280) :

```javascript
const GITHUB_CONFIG = {
    owner: 'VOTRE_USERNAME',        // Ton nom d'utilisateur GitHub
    repo: 'VOTRE_REPO',             // Le nom de ton repository (ex: image-hosting)
    token: 'VOTRE_TOKEN',           // Le token que tu viens de créer
    branch: 'main'
};
```

3. Remplace les valeurs :
   - `VOTRE_USERNAME` : ton nom d'utilisateur GitHub
   - `VOTRE_REPO` : le nom du repository créé (ex: `image-hosting`)
   - `VOTRE_TOKEN` : le token que tu as copié

**Exemple :**
```javascript
const GITHUB_CONFIG = {
    owner: 'kirthigan',
    repo: 'image-hosting',
    token: 'ghp_abc123xyz...',
    branch: 'main'
};
```

### Étape 4 : Uploader les fichiers sur GitHub

**Option A : Via l'interface web GitHub**

1. Va sur ton repository sur GitHub
2. Clique sur **"Add file"** > **"Upload files"**
3. Glisse le fichier `index.html` et `README.md`
4. Clique sur **"Commit changes"**

**Option B : Via ligne de commande**

```bash
cd /Users/kirthigan/image-host
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TON_USERNAME/TON_REPO.git
git push -u origin main
```

### Étape 5 : Activer GitHub Pages

1. Va dans ton repository sur GitHub
2. Clique sur **Settings** (en haut à droite)
3. Dans le menu de gauche, clique sur **Pages**
4. Sous "Source", sélectionne **main** et **/ (root)**
5. Clique sur **Save**
6. Attends 1-2 minutes, puis rafraîchis la page
7. Tu verras l'URL de ton app : `https://ton-username.github.io/ton-repo/`

## 📱 Utilisation

### Pour toi

1. Va sur l'URL de ton app (ex: `https://kirthigan.github.io/image-hosting/`)
2. Glisse une image ou clique pour la sélectionner
3. Clique sur **"Uploader l'image"**
4. Copie le lien généré
5. Partage ce lien où tu veux, il est permanent et public

### Pour ton équipe

Partage simplement l'URL de l'app à ton équipe : `https://ton-username.github.io/ton-repo/`

Ils pourront uploader des images exactement comme toi, sans configuration.

## 🔒 Sécurité

**ATTENTION** : Le token est visible dans le code source de la page.

**Solutions :**

1. **Pour usage personnel/équipe de confiance** : Ça marche très bien tel quel
2. **Pour usage public** : Il faudrait créer un backend (API) qui cache le token

Pour ton cas d'usage (équipe 4humens), c'est parfait comme ça.

## 📊 Limitations

- Taille max par image : ~25MB
- Pas de limite du nombre d'images (tant que le repo fait moins de 1GB)
- Les URLs sont un peu longues (mais fonctionnelles)

## 🎨 Personnalisation

Tu peux changer les couleurs dans le CSS :
- Ligne 19 : `background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);`
- Change `#667eea` et `#764ba2` pour d'autres couleurs

## 🆘 Support

Si tu rencontres un problème :
1. Vérifie que le token a bien la permission `repo`
2. Vérifie que les infos dans `GITHUB_CONFIG` sont correctes
3. Regarde la console du navigateur (F12) pour voir les erreurs

## 📝 Structure des fichiers

```
image-host/
├── index.html          # L'application web
├── README.md          # Ce fichier
└── images/            # Dossier créé automatiquement pour stocker les images
```

## 🎯 Prochaines étapes possibles

- Ajouter un domaine personnalisé (ex: `images.4humens.com`)
- Ajouter redimensionnement automatique des images
- Créer des dossiers/catégories
- Ajouter une galerie de toutes les images

Besoin d'aide ? Demande-moi !

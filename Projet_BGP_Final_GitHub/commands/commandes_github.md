# Commandes pour pousser le projet sur GitHub

## 1. Créer un dépôt GitHub

Sur GitHub, créer un dépôt nommé par exemple :

```text
TP3_BGP_GNS3
```

## 2. Aller dans le dossier du projet

```bash
cd "C:\Users\Emmanuel Christian\Documents\Projet_BGP"
```

## 3. Initialiser Git

```bash
git init
```

## 4. Ajouter tous les fichiers

```bash
git add .
```

## 5. Créer le commit

```bash
git commit -m "Initial commit - TP3 BGP GNS3"
```

## 6. Lier au dépôt distant

Remplacer `TON-UTILISATEUR` par ton identifiant GitHub.

```bash
git remote add origin https://github.com/TON-UTILISATEUR/TP3_BGP_GNS3.git
```

## 7. Renommer la branche principale

```bash
git branch -M main
```

## 8. Pousser sur GitHub

```bash
git push -u origin main
```

## 9. Pour les futures modifications

```bash
git status
git add .
git commit -m "Update documentation"
git push
```

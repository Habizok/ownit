# GitHub Pages Deployment Guide

## 📋 Előfeltételek

1. GitHub repository létrehozva
2. A `docs/` mappa tartalmazza a HTML fájlokat:
   - `privacy.html`
   - `terms.html`
   - `support.html`

## 🚀 Deployment Lépések

### 1. GitHub Repository Setup

1. Hozz létre egy új GitHub repository-t (pl. `ownit-legal` vagy használd a meglévő projekt repo-ját)
2. Ha új repo-t hozol létre, nevezd el pl. `ownit-legal`-nek

### 2. Fájlok feltöltése

```bash
# Navigate to project root
cd /Users/laszloaradi/Badhabits

# Add and commit docs folder
git add docs/
git commit -m "Add legal pages (privacy, terms, support)"
git push origin main
```

### 3. GitHub Pages engedélyezése

1. Menj a GitHub repository **Settings** oldalára
2. Bal oldali menüben: **Pages**
3. **Source**: Válaszd a `main` branch-t és a `/docs` mappát
4. Kattints a **Save** gombra
5. Várj 1-2 percet, amíg a GitHub Pages build lefut

### 4. URL meghatározása

A GitHub Pages URL formátuma:
- **Ha új repo-t hoztál létre**: `https://YOUR_USERNAME.github.io/REPO_NAME/`
- **Példa**: `https://laszloaradi.github.io/ownit-legal/`

### 5. AppConstants.swift frissítése

Frissítsd az `AppConstants.swift` fájlban az URL-eket:

```swift
static let privacyPolicyURL = "https://YOUR_USERNAME.github.io/REPO_NAME/privacy.html"
static let termsOfUseURL = "https://YOUR_USERNAME.github.io/REPO_NAME/terms.html"
static let supportURL = "https://YOUR_USERNAME.github.io/REPO_NAME/support.html"
```

## ✅ Ellenőrzés

1. Nyisd meg a böngészőben:
   - `https://YOUR_USERNAME.github.io/REPO_NAME/privacy.html`
   - `https://YOUR_USERNAME.github.io/REPO_NAME/terms.html`
   - `https://YOUR_USERNAME.github.io/REPO_NAME/support.html`

2. Ellenőrizd, hogy az app-ban a Settings → Data & Privacy szekcióban a linkek működnek

## 🔄 Frissítés

Ha módosítod a HTML fájlokat:

```bash
# Módosítsd a docs/ mappában lévő fájlokat
# Majd commit és push
git add docs/
git commit -m "Update legal pages"
git push origin main
```

A GitHub Pages automatikusan frissül 1-2 perc alatt.

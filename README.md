# 🌟 GOLDWAY - Application de Transport de Colis

**Votre colis, notre chemin d'or**

Application de mise en relation entre voyageurs et expéditeurs de colis entre Paris et Bamako.

---

## 📱 INSTALLATION ET LANCEMENT

### 1. Vérifier que Node.js est installé

Ouvrez l'invite de commande (cmd) et tapez:
```
node --version
```

Si vous voyez un numéro de version (ex: v20.11.0), c'est bon ! ✅

---

### 2. Installer le serveur local

Dans VS Code, ouvrez le Terminal :
- Menu **Terminal** → **New Terminal** (ou Ctrl + ù)

Copiez-collez cette commande et appuyez sur Entrée:
```
npm install -g http-server
```

Attendez que l'installation se termine (environ 30 secondes).

---

### 3. Lancer l'application

Dans le terminal de VS Code, copiez-collez:
```
http-server -p 3000
```

Vous verrez:
```
Starting up http-server...
Available on:
  http://127.0.0.1:3000
  http://192.168.x.x:3000
```

✅ **L'application est lancée !**

---

### 4. Voir l'application

**Sur votre ordinateur:**
- Ouvrez votre navigateur (Chrome, Edge, Firefox...)
- Tapez dans la barre d'adresse: `http://localhost:3000`
- Appuyez sur Entrée
- 🎉 **Vous voyez GoldWay !**

**Sur votre téléphone (même WiFi):**
1. Regardez l'adresse qui commence par `http://192.168...` dans votre terminal
2. Ouvrez le navigateur de votre téléphone
3. Tapez cette adresse (ex: http://192.168.1.45:3000)
4. 🎉 **GoldWay sur votre mobile !**

---

## 🎨 IDENTITÉ DE MARQUE

**Nom**: GoldWay  
**Slogan FR**: Votre colis, notre chemin d'or  
**Slogan EN**: Your parcel, our golden way

**Couleurs:**
- Or principal: #FFD700
- Bleu nuit: #1a1a2e
- Or clair: #FFE55C
- Or foncé: #DAA520

---

## 📂 STRUCTURE DU PROJET

```
goldway-app/
├── index.html          → Page d'accueil
├── manifest.json       → Configuration PWA
├── README.md           → Ce fichier
└── package.json        → Configuration Node.js
```

---

## 🚀 PROCHAINES ÉTAPES (SEMAINES À VENIR)

**Semaine 2**: Page d'inscription/connexion  
**Semaine 3**: Profil utilisateur  
**Semaine 4**: Publication de trajet (voyageurs)  
**Semaine 5**: Recherche de transporteurs (expéditeurs)  
**Semaine 6**: Système de réservation  
**Semaine 7**: Messagerie intégrée  
**Semaine 8**: Suivi de colis  
**Semaine 9**: Système de notation  
**Semaine 10**: Tests et corrections

---

## ❓ AIDE

**Pour arrêter le serveur:**
- Dans le terminal, appuyez sur `Ctrl + C`

**Pour relancer:**
- Tapez à nouveau: `http-server -p 3000`

**En cas de problème:**
- Fermez le terminal
- Rouvrez-en un nouveau
- Relancez la commande

---

## 📞 CONTACT

Projet créé pour connecter la France et l'Afrique  
Paris ↔ Bamako

---

**Version**: 0.1.0 (MVP - Page d'accueil)  
**Date**: Février 2025

# 🚀 LANCER GOLDWAY - GUIDE RAPIDE WINDOWS

## ÉTAPE 1 : Copier les fichiers

1. Téléchargez tous les fichiers du projet
2. Copiez-les dans votre dossier: `Documents\GoldWay`

---

## ÉTAPE 2 : Ouvrir le projet dans VS Code

1. Ouvrez **Visual Studio Code**
2. Menu **File** → **Open Folder**
3. Sélectionnez le dossier **GoldWay** dans Documents
4. Cliquez sur **"Sélectionner un dossier"**

---

## ÉTAPE 3 : Ouvrir le Terminal

Dans VS Code:
- Menu **Terminal** → **New Terminal**
- OU appuyez sur **Ctrl + ù**

Un terminal s'ouvre en bas de VS Code.

---

## ÉTAPE 4 : Installer http-server (UNE SEULE FOIS)

Dans le terminal, copiez-collez cette commande:

```
npm install -g http-server
```

Appuyez sur **Entrée** et attendez (30 secondes environ).

---

## ÉTAPE 5 : Lancer l'application

Dans le terminal, tapez:

```
http-server -p 3000
```

Appuyez sur **Entrée**.

Vous verrez:
```
Available on:
  http://127.0.0.1:3000
  http://192.168.x.x:3000
```

✅ **C'EST BON !**

---

## ÉTAPE 6 : Voir l'application

### Sur votre PC:
1. Ouvrez **Chrome** (ou Edge/Firefox)
2. Dans la barre d'adresse, tapez: `localhost:3000`
3. Appuyez sur Entrée
4. 🎉 **Vous voyez GoldWay !**

### Sur votre téléphone:
1. Connectez votre téléphone au **même WiFi** que votre PC
2. Regardez l'adresse `http://192.168.x.x:3000` dans le terminal
3. Ouvrez le navigateur de votre téléphone
4. Tapez cette adresse (exemple: `192.168.1.45:3000`)
5. 🎉 **GoldWay sur mobile !**

---

## 🛑 POUR ARRÊTER

Dans le terminal:
- Appuyez sur **Ctrl + C**

Pour relancer:
- Tapez à nouveau: `http-server -p 3000`

---

## ❓ PROBLÈMES COURANTS

**"npm n'est pas reconnu"**
→ Réinstallez Node.js et cochez "Add to PATH"

**"Port 3000 déjà utilisé"**
→ Changez le port: `http-server -p 8080`

**"Impossible de se connecter"**
→ Vérifiez que le serveur tourne (terminal affiche "Available on...")
→ Vérifiez l'adresse tapée

---

**Bon développement ! 🚀**

# 💳 GUIDE DE CONFIGURATION STRIPE

## 🎯 Ce que vous allez obtenir

Après ce setup, vous pourrez :
- ✅ Accepter des paiements par carte bancaire
- ✅ Apple Pay / Google Pay automatique
- ✅ Système de séquestre (Hold)
- ✅ Dashboard pour suivre les paiements
- ✅ Webhooks pour automatisation

---

## 📋 ÉTAPE 1 : Créer un compte Stripe (5 minutes)

### 1.1 Aller sur Stripe

**Ouvrez votre navigateur et allez sur :**
```
https://dashboard.stripe.com/register
```

### 1.2 Créer le compte

**Remplissez :**
- Email
- Nom complet
- Pays : **France**
- Mot de passe

**Cliquez sur "Créer votre compte"**

### 1.3 Vérifier l'email

- Allez dans votre boîte email
- Cliquez sur le lien de vérification

✅ **Votre compte Stripe est créé !**

---

## 🔑 ÉTAPE 2 : Obtenir vos clés API (2 minutes)

### 2.1 Aller dans "Développeurs"

1. Connectez-vous sur https://dashboard.stripe.com
2. En haut à droite, cliquez sur **"Développeurs"**
3. Dans le menu de gauche, cliquez sur **"Clés API"**

### 2.2 Copier vos clés

Vous verrez 2 types de clés :

**MODE TEST (pour tester) :**
```
Clé publique : pk_test_51H...
Clé secrète : sk_test_51H...
```

**MODE PRODUCTION (pour vrais paiements) :**
```
Clé publique : pk_live_51H...
Clé secrète : sk_live_51H...
```

### 2.3 Mettre la clé dans votre code

**Ouvrez le fichier `payment.html`**

**Ligne 421, remplacez :**
```javascript
const STRIPE_PUBLIC_KEY = 'pk_test_51234567890abcdef'; // ⚠️ À REMPLACER
```

**Par votre vraie clé :**
```javascript
const STRIPE_PUBLIC_KEY = 'pk_test_VOTRE_VRAIE_CLE_ICI';
```

✅ **Stripe est configuré !**

---

## 🧪 ÉTAPE 3 : Tester le paiement (5 minutes)

### 3.1 Ouvrir la page de paiement

**Dans votre navigateur :**
```
localhost:3000/payment.html
```

### 3.2 Remplir le formulaire

**Informations :**
- Prénom : Fatou
- Nom : Binta
- Email : test@email.com
- Téléphone : +33 6 12 34 56 78

**Carte de test Stripe :**
```
Numéro : 4242 4242 4242 4242
Date : 12/34 (n'importe quelle date future)
CVC : 123
Code postal : 75018
```

### 3.3 Cliquer "Payer"

**Vous devriez voir :**
1. Animation de chargement
2. Redirection vers `payment-success.html`
3. Message "Paiement réussi !"
4. Code du colis affiché

✅ **Votre premier paiement test fonctionne !**

---

## 📊 ÉTAPE 4 : Voir le paiement dans Stripe (2 minutes)

### 4.1 Aller dans Paiements

1. Ouvrez https://dashboard.stripe.com
2. Cliquez sur **"Paiements"** dans le menu de gauche

### 4.2 Voir le détail

Vous verrez :
- Montant : 50,00 €
- Client : test@email.com
- Statut : **Réussi** ✅
- Date et heure

**Cliquez dessus pour voir tous les détails !**

✅ **Vous voyez vos paiements en temps réel !**

---

## 🔒 SYSTÈME DE SÉQUESTRE (IMPORTANT)

### Comment ça marche ?

**Le paiement se fait en 2 temps :**

**1. Quand le client paie (aujourd'hui) :**
```
✅ 50€ bloqués sur la carte
⏸️ Argent en "Hold" (séquestre)
❌ Voyageur ne reçoit RIEN encore
```

**2. Quand le colis est livré (après confirmation) :**
```
✅ Code vérifié
✅ Photos prises
✅ Signature obtenue
→ Paiement libéré automatiquement
→ Voyageur reçoit 35€ (70%)
→ GoldWay garde 15€ (30%)
```

### Configuration du Hold

**Pour activer le système de séquestre, vous aurez besoin d'un backend.**

**2 options :**

**OPTION A : Backend simple (Node.js)**
```javascript
// server.js
const stripe = require('stripe')('sk_test_VOTRE_CLE_SECRETE');

app.post('/create-payment-intent', async (req, res) => {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 5000, // 50€ en centimes
    currency: 'eur',
    capture_method: 'manual', // ⚠️ IMPORTANT : séquestre
    metadata: {
      parcel_code: req.body.parcelCode
    }
  });
  
  res.json({ clientSecret: paymentIntent.client_secret });
});

// Plus tard, après livraison
app.post('/confirm-delivery', async (req, res) => {
  await stripe.paymentIntents.capture(req.body.paymentIntentId);
  // Paiement capturé et libéré !
});
```

**OPTION B : Utiliser un service (Zapier + Stripe)**
- Plus simple mais moins flexible
- Pas besoin de coder

---

## 💰 ÉTAPE 5 : Activer les vrais paiements (10 minutes)

### 5.1 Compléter votre profil Stripe

**Pour accepter de VRAIS paiements, Stripe a besoin de :**

1. **Informations légales :**
   - Type d'entreprise (auto-entrepreneur, SASU, etc.)
   - SIRET
   - Adresse

2. **Vérification identité :**
   - Pièce d'identité (CNI ou passeport)
   - Justificatif de domicile

3. **Coordonnées bancaires :**
   - IBAN français
   - C'est sur ce compte que vous recevrez l'argent

### 5.2 Où remplir ça ?

**Sur le dashboard Stripe :**
1. https://dashboard.stripe.com
2. Cliquez sur **"Paramètres"** (en haut à droite)
3. Cliquez sur **"Informations sur l'entreprise"**
4. Remplissez tous les champs

**Stripe vérifie en 1-2 jours ouvrés.**

### 5.3 Basculer en mode production

**Une fois vérifié :**

1. Dans `payment.html`, remplacez :
```javascript
const STRIPE_PUBLIC_KEY = 'pk_test_...'; // TEST
```

Par :
```javascript
const STRIPE_PUBLIC_KEY = 'pk_live_...'; // PRODUCTION
```

2. **Utilisez de vraies cartes** (plus de cartes de test !)

✅ **Vous acceptez de VRAIS paiements !**

---

## 💡 CARTES DE TEST STRIPE

### Cartes qui fonctionnent

**Paiement réussi :**
```
4242 4242 4242 4242 (Visa)
5555 5555 5555 4444 (Mastercard)
```

**Paiement refusé :**
```
4000 0000 0000 0002 (carte refusée)
4000 0000 0000 9995 (fonds insuffisants)
```

**Authentification 3D Secure :**
```
4000 0027 6000 3184 (nécessite vérification)
```

**Toutes les cartes de test :**
https://stripe.com/docs/testing#cards

---

## 📱 STRIPE SUR MOBILE

### Application Stripe

**Téléchargez l'app Stripe :**
- iOS : App Store
- Android : Google Play

**Vous pourrez :**
- ✅ Voir les paiements en temps réel
- ✅ Recevoir des notifications
- ✅ Faire des remboursements
- ✅ Voir les graphiques

---

## 🔔 WEBHOOKS (Automatisation)

### À quoi ça sert ?

**Les webhooks permettent à Stripe de prévenir votre backend quand :**
- Un paiement est réussi
- Un paiement échoue
- Un remboursement est demandé
- etc.

### Configuration

1. https://dashboard.stripe.com
2. **Développeurs** → **Webhooks**
3. **Ajouter un endpoint**
4. URL : `https://votre-site.com/webhook`
5. Événements à écouter :
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`
   - `charge.captured`

---

## 💸 FRAIS STRIPE

### Tarifs France

**Par transaction :**
```
1.4% + 0.25€
```

**Exemples :**
- Colis 5kg (50€) : 50€ - 0.95€ = 49.05€ net
- Colis 10kg (100€) : 100€ - 1.65€ = 98.35€ net

**Pas de frais :**
- ✅ Pas d'abonnement mensuel
- ✅ Pas de frais cachés
- ✅ Pas de minimum

**Versements :**
- Automatique tous les 2-7 jours sur votre compte bancaire
- Gratuit

---

## ❓ PROBLÈMES FRÉQUENTS

### "Cette clé API n'existe pas"

**Solution :**
- Vérifiez que vous avez copié la CLÉE PUBLIQUE (pk_test_...)
- Pas la clé secrète (sk_test_...)

### "Le paiement ne fonctionne pas"

**Vérifications :**
1. Clé API correctement collée ?
2. Mode test activé dans Stripe ?
3. Carte de test utilisée (4242 4242 4242 4242) ?
4. Console du navigateur (F12) : des erreurs ?

### "Je ne vois pas le paiement dans Stripe"

**Solution :**
- Êtes-vous en mode TEST dans Stripe ?
- Cliquez sur le toggle "Afficher les données de test" en haut du dashboard

---

## 🎯 CHECKLIST FINALE

**Avant de lancer en production :**

- [ ] Compte Stripe créé et vérifié
- [ ] Informations légales complètes
- [ ] Compte bancaire ajouté
- [ ] Clé API test → production
- [ ] Tests de paiement OK
- [ ] Webhooks configurés (si backend)
- [ ] Système de séquestre implémenté
- [ ] Page de paiement testée sur mobile
- [ ] Conditions générales de vente affichées

---

## 📚 RESSOURCES

**Documentation Stripe :**
- Guide complet : https://stripe.com/docs
- API Reference : https://stripe.com/docs/api
- Cartes de test : https://stripe.com/docs/testing

**Support :**
- Email : support@stripe.com
- Chat : disponible dans le dashboard

---

## 🚀 VOUS ÊTES PRÊT !

**Vous pouvez maintenant :**
1. ✅ Accepter des paiements
2. ✅ Gérer le séquestre
3. ✅ Suivre vos revenus
4. ✅ Faire des remboursements

**Votre système de paiement GoldWay est opérationnel ! 💰**

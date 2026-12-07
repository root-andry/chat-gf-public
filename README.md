<div align="center">

<img src="public/icons/app-logo.png" alt="Logo Chat Flirt" width="96" height="96" />

# Chat Flirt 💕

**Messagerie privée IA en temps réel, appels vocaux en direct, mémoire émotionnelle et notifications proactives — installable en PWA sur Mobile & Desktop.**

[![PWA Ready](https://img.shields.io/badge/PWA-Installable-c048e8?style=for-the-badge)](public/manifest.webmanifest)
[![Netlify Functions](https://img.shields.io/badge/Backend-Netlify%20Functions-00c7b7?style=for-the-badge)](netlify.toml)
[![Supabase](https://img.shields.io/badge/Auth%20%26%20DB-Supabase-3ecf8e?style=for-the-badge)](supabase/schema.sql)
[![Google Gemini](https://img.shields.io/badge/AI%20%26%20Voice-Google%20Gemini-4285f4?style=for-the-badge)](lib/gemini.mjs)

[Présentation animée](#-présentation-en-images--vidéo-animée) •
[Fonctionnalités](#-fonctionnalités-complètes) •
[Captures Desktop & Mobile](#-captures-décran-desktop--mobile) •
[Architecture](#️-architecture-du-projet) •
[Installation](#-installation--déploiement)

</div>

---

## ✨ À propos du projet

**Chat Flirt** est une application web progressive (**PWA**) de discussions privées propulsée par **Google Gemini** et **Supabase**.  
Contrairement à un chatbot classique, chaque personnage possède sa propre personnalité, son quotidien, une **mémoire à long terme**, une **évolution relationnelle réaliste (score de 0 à 100)**, la capacité d'**envoyer et comprendre des photos**, de **passer des appels vocaux en temps réel**, et même de **t'écrire spontanément** au fil de la journée via des notifications push.

---

## 🎬 Présentation en images (démo animée)

<div align="center">
  <img src="docs/screenshots/demo-presentation.gif" alt="Présentation animée de toutes les fonctionnalités de Chat Flirt" width="100%" />
  <br />
  <sub>Aperçu complet : Connexion OTP • Multi-personas Mobile & Desktop • Chat & Photos • Mémoire & Score • Appel vocal Live • Dashboard Admin</sub>
</div>

---

## 🚀 Fonctionnalités complètes

### 1. 💬 Messagerie naturelle multi-personnages
- **Plusieurs personas prêts à l'emploi** :
  - **Abby 💕** — *Pétillante & joueuse*
  - **Sophie ✨** — *Douce & romantique*
  - Ajout et personnalisation illimitée de nouveaux personnages depuis le dashboard `/admin`.
- **Barre latérale & liste de contacts moderne** : recherche instantanée, aperçu du dernier message, horodatage, badge du stade relationnel et score en direct.
- **Style SMS authentique & contextuel** : les réponses s'adaptent automatiquement à ton heure locale, au jour de la semaine et à la période de la journée (*matin, midi, après-midi, soirée, nuit*).
- **Réactions emojis** : le personnage peut réagir spontanément à tes messages marquants (`❤️`, `🥰`, `😂`, `🔥`, etc.), et tu peux réagir aux siens via le sélecteur d'emojis (survol sur Desktop, appui long sur Mobile).

### 2. 📸 Partage & compréhension de photos (Vision + Catalogue intelligent)
- **Envoi de photos par l'utilisateur** : joins une image depuis ton appareil ; elle est redimensionnée côté client puis analysée directement par Gemini Vision pour une réaction naturelle.
- **Envoi de photos par le personnage** : sélection contextuelle à partir d'un catalogue classé par catégories et tenues (`public/images/classement_images.json` et `public/images/classement_sophie.json`), servi via **Cloudflare R2**.
- **Cohérence & filtrage progressif** :
  - Anti-doublon automatique (une photo déjà envoyée n'est pas réutilisée).
  - Cohérence de tenue et de lieu dans une même scène.
  - Déblocage progressif de certaines catégories de photos selon le score relationnel (`photoGating`).
- **Visionneuse plein écran (Lightbox)** : zoom jusqu'à **400 %**, double-clic / pincement tactile (*pinch-to-zoom*), déplacement libre et glissement vertical pour fermer.

### 3. 🧠 Mémoire long terme & Progression relationnelle (0–100)
Chaque personnage possède une mémoire indépendante et persistante dans Supabase, consultable et réinitialisable à tout moment depuis le menu **Mémoire 🧠** :
- **Souvenirs retenus** : ton prénom/surnom, jusqu'à **40 faits personnels** (`facts`) et **20 moments ou promesses** (`abbyNotes`).
- **6 stades relationnels progressifs** :
  1. **0 – 9** : *En froid / Blessée 💔*
  2. **10 – 19** : *Nouvelle rencontre ✨*
  3. **20 – 39** : *On fait connaissance 🙂*
  4. **40 – 64** : *Complicité & séduction 😉*
  5. **65 – 84** : *Coup de cœur 💕*
  6. **85 – 100** : *En couple ❤️*
- **Stade spécial Réconciliation** : en cas de tension après un rapprochement, le personnage garde le souvenir de votre histoire et permet une vraie réconciliation sans repartir de zéro.

### 4. 📞 Appels vocaux en temps réel (Gemini Live API)
- **Audio bidirectionnel en direct** : streaming PCM (16 kHz en entrée, 24 kHz en sortie via `AudioWorklet`) connecté à l'API Gemini Live grâce à des jetons éphémères générés côté serveur (`netlify/functions/live-call.mjs`).
- **Voix dédiée par personnage** (ex. `Aoede` pour Abby, `Despina` pour Sophie).
- **Contrôles d'appel complets** :
  - Bascule **Mains-libres** / **Maintenir pour parler (Push-to-Talk)**.
  - **Sous-titres en temps réel** activables à la volée.
  - Boutons **Micro (Muet)**, **Son / Haut-parleur** et **Raccrocher**.
- **Continuité avec le chat écrit** : à la fin de l'appel, un résumé de la discussion vocale et la durée sont enregistrés dans l'historique et la mémoire du personnage.

### 5. 🔔 Messages spontanés & Notifications Web Push
- **Vie autonome par créneaux horaires** : grâce au cron `netlify/functions/abby-proactive.mjs` et aux clés **VAPID**, tes contacts peuvent t'envoyer des messages (et parfois une photo) selon leur rythme de journée (*réveil, après le sport, pause déjeuner, après-midi, soirée*), même lorsque l'application est fermée.
- **Gestion dédiée dans le menu Notifications 🔔** : activation/désactivation en un clic et bouton **Tester maintenant** pour recevoir une notification push immédiate.

### 6. 📱 Application PWA installable (Mobile & Desktop)
- **Installation directe** sur Android, iOS et Desktop (`manifest.webmanifest` + Service Worker `public/sw.js`).
- **Expérience mobile soignée** : tiroir de contacts plein écran, gestion fluide du clavier virtuel (`interactive-widget=resizes-content`), chargement squelette adaptatif et protection contre la fermeture accidentelle par le bouton Retour.

### 7. 🔐 Authentification & Gestion du compte
- **Connexion flexible** : Email + Mot de passe, ou **code OTP envoyé par email** (validation sans mot de passe).
- **Inscription complète** : prénom/pseudo, email (validation OTP), **numéro de téléphone international** avec sélecteur de pays (`intl-tel-input`) et mot de passe.
- **Espace Mon compte 👤** : modification du prénom et du téléphone, changement de mot de passe et suppression définitive du compte.

### 8. 🛠️ Dashboard d'administration (`/admin`)
Une interface d'administration dédiée (`public/admin.html`) protégée par compte admin Supabase (`ADMIN_EMAILS`) ou clé secrète (`ADMIN_SECRET`) :
- **Vue d'ensemble** : statistiques utilisateurs, messages totaux et sur 24h, abonnés Push actifs, score relationnel moyen, état des services et activité par personnage.
- **Personas & Photos** : création/édition/désactivation de personnages, prompt dynamique (`{age}`), **recadrage circulaire d'avatar intégré**, configuration des créneaux proactifs et import de catalogue JSON.
- **Règles IA & Cron** : réglage en temps réel du modèle Gemini, du modèle Live vocal, des températures, limites de tokens/historique/mémoire, paramètres de fréquence du Cron proactif, seuils de filtrage photo et prompts de chaque stade relationnel.
- **Utilisateurs & Mémoires** : recherche d'utilisateurs, consultation des derniers messages, édition directe de la mémoire et du score relationnel, envoi manuel de notification push, réinitialisation du chat ou suppression d'utilisateur.

---

## 📸 Captures d'écran (Desktop & Mobile)

### 💻 Interface Desktop

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Connexion & Validation OTP</strong><br /><br />
      <img src="docs/screenshots/desktop-auth.png" alt="Écran de connexion Desktop" width="100%" />
    </td>
    <td align="center" width="50%">
      <strong>Chat multi-personas, Photos & Réactions</strong><br /><br />
      <img src="docs/screenshots/desktop-chat.png" alt="Interface de discussion Desktop" width="100%" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Mémoire long terme & Score relationnel</strong><br /><br />
      <img src="docs/screenshots/desktop-memory.png" alt="Modal Mémoire Desktop" width="100%" />
    </td>
    <td align="center" width="50%">
      <strong>Appel vocal en direct & Sous-titres</strong><br /><br />
      <img src="docs/screenshots/desktop-voice-call.png" alt="Appel vocal Desktop" width="100%" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Dashboard Admin — Vue d'ensemble</strong><br /><br />
      <img src="docs/screenshots/desktop-admin.png" alt="Dashboard Admin Vue d'ensemble" width="100%" />
    </td>
    <td align="center" width="50%">
      <strong>Dashboard Admin — Personas & Photos</strong><br /><br />
      <img src="docs/screenshots/desktop-admin-personas.png" alt="Dashboard Admin Personas" width="100%" />
    </td>
  </tr>
</table>

### 📱 Interface Mobile (PWA)

<table>
  <tr>
    <td align="center" width="25%">
      <strong>Connexion</strong><br /><br />
      <img src="docs/screenshots/mobile-auth.png" alt="Connexion Mobile" width="100%" />
    </td>
    <td align="center" width="25%">
      <strong>Contacts & Scores</strong><br /><br />
      <img src="docs/screenshots/mobile-contacts.png" alt="Liste des discussions Mobile" width="100%" />
    </td>
    <td align="center" width="25%">
      <strong>Discussion & Photo</strong><br /><br />
      <img src="docs/screenshots/mobile-chat.png" alt="Discussion Mobile" width="100%" />
    </td>
    <td align="center" width="25%">
      <strong>Appel vocal Live</strong><br /><br />
      <img src="docs/screenshots/mobile-voice-call.png" alt="Appel vocal Mobile" width="100%" />
    </td>
  </tr>
</table>

---

## 🏗️ Architecture du projet

```text
chat-flirt/
├── lib/
│   ├── abby-core.mjs              # Logique des personas, mémoire, stades relationnels & filtrage photos
│   ├── gemini.mjs                 # Client Gemini REST + bascule multi-modèles + jetons Live éphémères
│   ├── proactive-sender.mjs       # Génération de messages spontanés & envoi Web Push VAPID
│   └── supabase.mjs               # Client admin Supabase, chargement config runtime & persistance
├── netlify/functions/
│   ├── chat.mjs                   # Endpoint principal (GET historique, POST message/réaction/reset/mémoire)
│   ├── live-call.mjs              # Initialisation & fin d'appel vocal Gemini Live
│   ├── abby-proactive.mjs         # Cron planifié de messages proactifs
│   ├── push-subscribe.mjs         # Abonnement Web Push & notification de test
│   ├── account.mjs                # Mise à jour du profil & suppression de compte
│   ├── admin.mjs                  # API complète du dashboard /admin
│   └── public-config.mjs          # Configuration publique (Supabase, VAPID, personas actifs)
├── public/
│   ├── index.html                 # Interface utilisateur principale (Auth, Chat, Modals, Appel vocal)
│   ├── admin.html                 # Interface Dashboard Admin (/admin)
│   ├── manifest.webmanifest       # Manifeste PWA installable
│   ├── sw.js                      # Service Worker (cache App Shell & réception Push en arrière-plan)
│   ├── css/                       # Feuilles de style (style.css, admin.css)
│   ├── js/                        # Logique frontend (app.js, voice-call.js, admin.js)
│   ├── icons/                     # Icônes PWA & avatars par défaut
│   └── images/                    # Catalogues JSON des photos (classement_images.json, classement_sophie.json)
├── supabase/
│   ├── schema.sql                 # Schéma SQL complet (tables, index, RLS & triggers)
│   ├── email-confirm-otp.html     # Template email de confirmation OTP
│   └── email-magic-link-otp.html  # Template email de connexion OTP
├── netlify.toml                   # Configuration build, redirection /admin & en-têtes PWA
└── package.json
```

---

## ⚙️ Installation & Déploiement

### Prérequis
- **Node.js** (v18+ recommandé) et **Netlify CLI** (`npm i -g netlify-cli`)
- Un projet **Supabase** (Base PostgreSQL + Authentification Email/OTP)
- Une clé API **Google Gemini** ([Google AI Studio](https://aistudio.google.com/app/apikey))
- *(Optionnel pour les notifications en arrière-plan)* Une paire de clés **VAPID** générée via `npx web-push generate-vapid-keys`
- *(Optionnel pour l'hébergement CDN des photos)* Un bucket **Cloudflare R2** public

### 1. Cloner et installer les dépendances
```bash
git clone <url-de-ton-depot>
cd chat-flirt
npm install
```

### 2. Configurer Supabase
1. Ouvre ton projet dans **Supabase → SQL Editor**.
2. Exécute le contenu du fichier [`supabase/schema.sql`](supabase/schema.sql) pour créer les tables (`profiles`, `messages`, `memories`, `push_subscriptions`, `personas`, `app_settings`), les politiques **Row Level Security** et le trigger d'inscription.
3. *(Optionnel)* Configure les templates d'emails OTP fournis dans [`supabase/email-confirm-otp.html`](supabase/email-confirm-otp.html) et [`supabase/email-magic-link-otp.html`](supabase/email-magic-link-otp.html) dans **Authentication → Email Templates**.

### 3. Configurer les variables d'environnement
Copie le fichier d'exemple `.env.gemini-example` vers `.env` et renseigne tes clés :

```bash
cp .env.gemini-example .env
```

Variables principales (voir [`.env.gemini-example`](.env.gemini-example)) :
- `GOOGLE_API_KEY` & `MODEL` : clé API Gemini et modèle par défaut.
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` : identifiants de ton projet Supabase.
- `IMAGE_BASE_URL` / `SOPHIE_IMAGE_BASE_URL` : URLs publiques Cloudflare R2 (ou `/images` en local).
- `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` : clés Web Push pour les notifications PWA.
- `ADMIN_EMAILS` / `ADMIN_SECRET` : accès au dashboard `/admin`.

### 4. Lancer en local
```bash
netlify dev
```
L'application est accessible sur `http://localhost:8888` et le dashboard admin sur `http://localhost:8888/admin`.

### 5. Déployer sur Netlify
1. Connecte ton dépôt GitHub à **Netlify** (ou utilise `netlify deploy --prod`).
2. Renseigne les mêmes variables d'environnement dans **Site configuration → Environment variables**.
3. Le fichier [`netlify.toml`](netlify.toml) configure automatiquement le dossier publié (`public`), les fonctions (`netlify/functions`), la redirection `/admin` et les en-têtes PWA (`/sw.js`, `/manifest.webmanifest`).

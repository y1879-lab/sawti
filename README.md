# Sawti – صوتي

> 🇹🇳 Conçue pour les utilisateurs tunisiens, d’où les expressions en dialecte tunisien.

Application de communication alternative et améliorée (CAA) pour une personne qui a perdu la parole et ne parle que le **tunisien (darja)**. On touche une tuile, l'appareil dit la phrase. Fonctionne **hors ligne**, aucune donnée n'est envoyée sur Internet.

- `www/index.html` : toute l'application (un seul fichier, publiable tel quel comme page web)
- Android : APK via Capacitor ; Chromebook : application web installable (PWA)

## Important : la voix

Les voix de synthèse arabes parlent un arabe plus formel que le tunisien. Pour un vrai accent tunisien :
1. Ouvrir ⚙️ (appui long 2 s) → **Phrases** → bouton 🎙 sur chaque phrase : un proche enregistre sa voix.
2. Sinon, l'appli utilise la synthèse vocale (Android : moteur Google avec données **Arabe** installées ; Chromebook : Paramètres → Accessibilité → Synthèse vocale → Voix).

### Voix intégrée « Hamdi » (par défaut, sans clé ni réglage)

L'appli embarque `www/voix/sawti_voix_hamdi.mp3` (voix tunisienne Hamdi générée avec ElevenLabs) : un seul fichier MP3 contenant les 167 phrases par défaut, découpé par les repères temps intégrés à `index.html`. L'en-tête affiche « 🔊 Hamdi (intégrée) ». Si le fichier est absent ou ne charge pas, l'appli retombe silencieusement sur les autres voix. Le fichier est mis en cache par le service worker (hors ligne).

Crédits : voix « Hamdi » et synthèse par ElevenLabs (https://elevenlabs.io).

Priorité : enregistrement d'un proche > voix Hamdi intégrée > cache/API ElevenLabs > synthèse de l'appareil. Les phrases non présentes dans le MP3 (texte modifié par l'aidant) passent aux voix suivantes.

### Voix tunisienne ElevenLabs (optionnelle, avec clé personnelle)

Priorité : enregistrement d'un proche > voix Hamdi intégrée > voix ElevenLabs (cache, sinon génération en ligne) > synthèse de l'appareil.
1. Mode aidant → **Voix** → « Voix tunisienne (ElevenLabs) » : coller la clé API (https://elevenlabs.io/app/settings/api-keys), choisir la voix (Hamdi par défaut) et le modèle (`eleven_v3`).
2. **Tester**, puis **Générer toutes les phrases** : l'appli affiche le nombre de caractères à générer avant de lancer, puis garde chaque MP3 sur l'appareil (lecture instantanée, hors ligne). La génération est reprenable ; les phrases ajoutées ou modifiées sont générées à la volée la première fois.
3. **Coût indicatif** : facturation au nombre de caractères (environ 2 000 à 3 000 caractères pour l'ensemble des phrases par défaut ; voir l'estimation affichée). 
4. Programme gratuit **ElevenLabs Impact Program** pour les personnes atteintes de SLA ou de maladies neurologiques : https://elevenlabs.io/impact-program
5. La clé reste dans le stockage local de l'appareil et n'est jamais incluse dans l'export JSON. Seul le texte des phrases est envoyé à ElevenLabs lors de la génération.

Un message clair s'affiche si aucune voix arabe n'est trouvée. L'onglet **Voix** du mode aidant montre l'état.

## Installer sur Chromebook (PWA)

1. Publier le dossier `www/` sur un hébergement HTTPS gratuit (GitHub Pages, Netlify, Cloudflare Pages…). L'URL doit être en `https://`.
2. Ouvrir l'URL dans Chrome sur le Chromebook.
3. Cliquer sur l'icône **Installer** dans la barre d'adresse (ou menu ⋮ → *Caster, enregistrer et partager* → **Installer Sawti**).
4. L'appli s'ouvre comme une application et fonctionne ensuite hors ligne.

Pour tester en local : `npx http-server www -p 8080` puis http://localhost:8080.

## Obtenir l'APK (Android)

1. Créer un dépôt GitHub et y envoyer ce dossier.
2. Onglet **Actions** → workflow **Build APK** (il se lance à chaque push, ou bouton *Run workflow*).
3. Quand il est vert, ouvrir l'exécution → section **Artifacts** → télécharger **Sawti-debug-apk**, dézipper.
4. Copier `app-debug.apk` sur le téléphone/la tablette et l'ouvrir (autoriser « sources inconnues »).
5. Au premier enregistrement, accepter l'autorisation du microphone.

Build local (avec Android SDK + Java 17) : `npm install && npx cap add android && npx cap sync && cd android && ./gradlew assembleDebug`. N'oubliez pas d'ajouter `RECORD_AUDIO` et `MODIFY_AUDIO_SETTINGS` dans `AndroidManifest.xml` (le workflow le fait).

## Alternative sans code : PWABuilder

1. Publier `www/` en HTTPS (voir ci-dessus).
2. Aller sur https://www.pwabuilder.com, coller l'URL, *Start*.
3. *Package for stores* → **Android** → télécharger le paquet (APK/AAB).
Attention : dans ce mode, la synthèse vocale passe par le navigateur Android (peu fiable pour l'arabe) ; les **enregistrements** d'un proche restent la meilleure option.

## Utilisation rapide

- Accueil : thèmes colorés ; suggestions « Maintenant » selon l'heure.
- Barre du bas toujours visible : **إيه (oui)** et **لا (non)**, plus 🏠 accueil.
- **SOS** : alarme sonore + écran qui clignote + « عاونوني! » ; toucher l'écran pour arrêter.
- 🧩 construire une phrase ; 💬 un proche pose une question ; 📋 journal (export CSV pour le médecin).
- ⚙️ (appui long 2 s) : mode aidant (phrases, photos, voix, famille, affichage, accès, export/import JSON pour synchroniser téléphone ↔ Chromebook).
- Clavier : O/Y = oui, N = non, Échap = accueil, 1–9 = tuiles. Balayage : Espace = avancer, Entrée = valider.

## Licence

Sawti est un logiciel libre distribué sous licence **GNU GPL v3 ou ultérieure** (voir `LICENSE`).

© 2026 Yaniss KERDEL — yaniss.kerdel@gmail.com

Voix : Hamdi (ElevenLabs) — vérifier les conditions de redistribution des audios avant publication.

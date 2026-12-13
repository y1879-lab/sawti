# Sawti – صوتي

**Sawti** (صوتي, « ma voix ») est une application gratuite de **communication alternative et améliorée (CAA)**. Elle permet à une personne qui **ne peut plus parler** de dire ce dont elle a besoin à ses proches et aux soignants, **en dialecte tunisien (darja)**.

---

## À qui s’adresse Sawti ?

- Aux personnes qui ont **perdu la parole** après une maladie ou un accident : AVC, aphasie, maladie de Charcot (SLA), laryngectomie, trachéotomie, maladie neurologique, fin de vie…
- Aux personnes **âgées** ou **fatiguées** pour qui parler est devenu difficile.
- À leur **famille**, aux **aidants** et aux **soignants** (à domicile, à l’hôpital, en EHPAD), qui ne comprennent pas toujours ce que la personne veut dire.

Sawti a été pensée pour une personne qui **ne parle que le tunisien** : toutes les phrases sont écrites et prononcées en darja, avec une traduction française en petit pour les soignants qui ne parlent pas l’arabe.

## Comment ça marche ?

1. La personne **touche une image** (ou la sélectionne avec un contacteur, un pointage de tête ou du regard).
2. La tablette ou le téléphone **prononce la phrase à voix haute en tunisien**, avec une voix masculine naturelle intégrée.
3. Les grands boutons **إيه (Oui)** et **لا (Non)** restent **toujours visibles** en bas de l’écran pour répondre à n’importe quelle question.

Aucune lecture, aucune écriture, aucun réglage n’est nécessaire pour la personne : un seul toucher suffit.

## Ce que contient l’application

| Thème | Exemples |
|---|---|
| 🆘 Urgent / besoins | toilettes, médicament, envie de vomir, soif, faim, froid, chaud, aide, médecin |
| 🩹 Douleur | carte du corps détaillée (visage, yeux, dents, mâchoire, cœur, poumons, ventre, dos, membres…) avec 5 niveaux d’intensité |
| 🍽️ Manger et boire | eau, thé, café, repas, « j’ai fini »… |
| 😊 Émotions | content, triste, peur, fatigué, seul… |
| 👨‍👩‍👧 Famille | prénoms et photos des proches, « je veux voir… », « où est… ? », « je t’aime » |
| 🛏️ Confort et soins | position, couverture, lumière, douche, lunettes… |
| 📺 Activités | télé, radio, Coran, prière, sortir… |
| 💬 Réponses rapides | je ne sais pas, plus tard, répète, merci, attends… |
| 👋 Salutations | bonjour, bonsoir, bienvenue… |

**Et aussi :**
- 🚨 **Bouton SOS** (نجدة) : alarme sonore et écran clignotant pour appeler à l’aide.
- 🕐 **Suggestions selon l’heure** (petit-déjeuner le matin, dormir le soir…).
- ❓ **Mode « un proche pose une question »** : la question s’affiche en grand, la personne répond oui ou non.
- 🧩 **Construction de phrases** en enchaînant plusieurs images.
- 📋 **Journal** horodaté des demandes, exportable pour le médecin.
- ⚙️ **Mode aidant** (appui long 2 s) : ajouter ou modifier des phrases, des photos, les prénoms de la famille, **enregistrer la voix d’un proche** pour chaque phrase.
- ♿ **Accessibilité** : très grandes cibles, balayage par contacteur, sélection par survol prolongé, raccourcis clavier (Chromebook), contraste élevé, mode sombre.

## Vie privée

- Fonctionne **100 % hors ligne**.
- **Aucune donnée n’est envoyée** sur Internet : phrases, photos, enregistrements et journal restent sur l’appareil.
- **Aucun compte, aucune publicité, aucun traceur.**

## Installation

- **Android** : installer l’APK (version publiée dans les *Releases* de ce dépôt ; publication F-Droid en cours).
- **Chromebook / ordinateur** : ouvrir `www/index.html` dans Chrome, ou l’héberger en HTTPS puis « Installer l’application ».

Compatible Android 6.0 et plus récent.

## Pour les développeurs

- `www/index.html` : toute l’application (un seul fichier HTML/CSS/JS, voix intégrée).
- Emballage Android avec [Capacitor](https://capacitorjs.com) :
  ```
  npm ci
  npx cap sync android
  cd android && ./gradlew assembleRelease
  ```
- Métadonnées F-Droid / stores : `fastlane/metadata/android/`.

## Licence et crédits

Le code source de Sawti est distribué sous licence GNU General Public License v3.0 ou ultérieure (GPL-3.0-or-later).

### Fichiers audio

Les fichiers audio en arabe tunisien ont été générés avec la voix « Hamdi » fournie par ElevenLabs, dans le cadre de son offre gratuite.

Ces fichiers audio sont exclus de la licence GPL. Leur utilisation est soumise aux conditions d’utilisation d’ElevenLabs, notamment l’usage non commercial et l’obligation d’attribution.

Voix générée avec ElevenLabs — https://elevenlabs.io

© 2026 Yaniss KERDEL — yaniss.kerdel@gmail.com

---

## English summary

**Sawti** (“my voice”) is a free, offline **AAC (augmentative and alternative communication)** app for people who can no longer speak (stroke, aphasia, ALS, laryngectomy…) and who speak **Tunisian Arabic (Derja)** only. Tap a picture and the device speaks the sentence in Tunisian with a built-in natural voice; large **Yes / No** buttons are always on screen. Includes a detailed pain body map, SOS alarm, family photos and names, caregiver mode with voice recording, switch scanning and dwell selection. No account, no ads, no data ever leaves the device. The source code is licensed under GPL-3.0-or-later; the Tunisian audio files are excluded (see below).

## License and credits

The source code of Sawti is licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later).

### Audio assets

The Tunisian Arabic audio files were generated using the Hamdi voice provided by ElevenLabs under its free plan.

These audio files are excluded from the GPL license. Their use is subject to ElevenLabs' Terms of Use, including non-commercial use and attribution requirements.

Voice generated with ElevenLabs — https://elevenlabs.io

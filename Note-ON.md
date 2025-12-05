# 🎹 Commande MIDI – Note On

La commande **Note On** permet d’envoyer une *note MIDI* avec une **hauteur (pitch)** et une **vélocité**.  
Sur le contrôleur MIDI GIRA ÉCHO 1, un encodeur configuré en *Note On* agit comme un **déclencheur de note** : il peut envoyer une note fixe ou dynamique selon votre configuration.

Cette commande est couramment utilisée pour :
- déclencher des sons de batterie ou percussions  
- jouer des one-shots dans un sampler  
- piloter un synthétiseur mono ou un module externe  
- déclencher des événements dans une piste MIDI ou un séquenceur  

---

## ⚙️ Paramètres configurables

### 🎵 Numéro de note

Selon la configuration, l’encodeur peut :
- envoyer **toujours la même note**,  
- envoyer une note qui dépend d’une logique interne,  
- ou déclencher seulement la note configurée dans votre système.

---

### 🔊 Vélocité (Velocity)

La vélocité définit l’**intensité de la note**, souvent associée au volume ou au timbre selon le synthétiseur.

Elle peut être :
- **fixe** (toujours la même valeur),
- **variable** selon la rotation de l’encodeur,
- ou définie par un autre paramètre.

---

## 🖱️ Click to Reset (Action à l’appui)

En mode *Note On*, cliquer sur l'encodeur peut envoyer une action particulière, par exemple :
- renvoyer une note spécifique,
- forcer une vélocité,
- couper/relancer un son,
- déclencher une variation.

Si désactivé, la pression ne génère aucun message MIDI.

---

## 🎛️ After Effect (Effet secondaire)

L’**After Effect** est un second effet modulé **uniquement lorsque :**
1. une note a été envoyée, **et**
2. l’encodeur est **tourné en étant enfoncé**.

C’est un comportement expressif permettant d’enrichir une note déjà jouée.

Options disponibles :

### • **None**  
Aucun effet n’est appliqué lorsque l’encodeur est bougé en étant pressé.

---

### • **Pitch**  
Modulation du **pitch** de la note en cours.  
Le point de départ est **le pitch de la première note envoyée**.

Permet :
- du *pitch bending* manuel,
- du dépitch progressif,
- des variations expressives en temps réel.

---

### • **Velocity**  
Modulation de la **vélocité** après l’envoi de la note.  
Le point de départ est **0**.

Utile pour :
- accentuer ou adoucir une note déjà jouée,
- simuler un comportement semblable à un *aftertouch* selon le synthé,
- créer des effets dynamiques sur un sampler.

---

### • **Aftertouch** (Polyphonic Aftertouch)  
Modulation du **polyphonic aftertouch**, point de départ **0**.

Permet de contrôler en continu :
- pression par note individuelle,  
- morphing de timbre,  
- vibrato ou modulation dépendante de la pression.

> ⚠️ L’effet dépend du support du polyphonic aftertouch par votre synthétiseur.

---

## 🎯 Exemples d’utilisation

- **Drum pad rotatif** : tourner → réglage fin, cliquer → réinitialisation.  
- **Sampler** : envoyer une note puis modifier son intensité ou son attaque via l’After Effect.  
- **Lead synth** : jouer une note → maintenir l'encodeur pressé → moduler pitch ou aftertouch.  
- **Performances live** : ajouter des variations expressives sans lâcher l’encodeur.

---

## 📌 Remarques

- Une commande *Note On* est suivie d’un *Note Off*.  
- L’After Effect permet une expressivité proche de celle d’un **pad sensible à la pression**, mais contrôlée par encodeur.  
- Les synthés réagissent différemment selon leur architecture (mono, poly, MPE, etc.).

---

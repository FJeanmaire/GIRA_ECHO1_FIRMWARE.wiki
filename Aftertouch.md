# 🎹 Commande MIDI – Channel Aftertouch  
*(Channel Pressure / Aftertouch global)*

La commande **Channel Aftertouch** (appelée aussi *Channel Pressure*) envoie une information de **pression globale** appliquée à l’ensemble du canal MIDI.  
Contrairement à l’Aftertouch polyphonique, ici **une seule valeur** contrôle tous les sons joués sur le canal.

Sur GIRA ÉCHO 1, lorsqu’un encodeur est configuré en *Channel Aftertouch*, tourner l’encodeur permet de moduler la pression envoyée, ce qui peut influer sur :
- la brillance,
- le vibrato,
- la profondeur d’un effet,
- la dynamique expressive,
selon la manière dont votre synthétiseur interprète l’aftertouch.

---

## ⚙️ Paramètres configurables

### 🔊 Valeur d’Aftertouch (pression)

L’encodeur envoie une valeur comprise entre **0 et 127**, où :

- **0** = aucune pression  
- **127** = pression maximale

La fonction d’aftertouch dépend entièrement de votre synthétiseur :
- modulation de vibrato,
- ouverture de filtre,
- intensité d’un effet,
- morphing de timbre,
etc.

---

## 🖱️ On Press (Action à l’appui)

L’appui sur l’encodeur peut être configuré pour envoyer une action spécifique, par exemple :

- remettre la pression à **0**
- envoyer une pression maximale
- déclencher un pic d’aftertouch (effet de *push*)
- activer/désactiver un comportement particulier dans un synthé compatible

Si désactivé, la pression du bouton n’envoie aucun message MIDI.

---

## 🎯 Exemples d’utilisation

- **Vibrato contrôlé à la main** : tourner l’encodeur augmente la pression → vibrato plus intense.  
- **Évolution de timbre** : contrôler un filtre ou un morphing sonore via aftertouch.  
- **Pads expressifs** : simuler la pression progressive d’un pad sensible.  
- **Performances live** : effets dynamiques instantanés via le bouton en On Press.

---

## 📌 Remarques

- Channel Aftertouch affecte **toutes les notes d’un canal**, contrairement au **Polyphonic Aftertouch**, qui cible chaque note individuellement.  
- La manière dont un synthé réagit dépend de sa configuration interne : certains l’utilisent pour le vibrato, d’autres pour des effets plus complexes.  
- Idéal pour donner une **expression supplémentaire** à une note déjà jouée.

---

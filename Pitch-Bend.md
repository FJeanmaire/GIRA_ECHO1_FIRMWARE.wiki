# 🎚️ Commande MIDI – Pitch Bend

La commande **Pitch Bend** permet de modifier la hauteur d’une note de manière **continue**, sans être limitée aux demi-tons.  
Elle est utilisée pour créer des effets expressifs tels que :

- glissando,
- vibrato manuel,
- montées ou descentes progressives,
- bending de guitare ou d’instruments à vent.

Sur le contrôleur MIDI GIRA ÉCHO 1, un encodeur configuré en *Pitch Bend* envoie des variations fluides entre la valeur minimale et maximale du message MIDI dédié.

---

## ⚙️ Fonctionnement

Contrairement à un CC classique limité à 0–127, le **Pitch Bend utilise une valeur sur 14 bits**, soit une plage de :

**0 → 16383**  
avec **8192** comme **point neutre** (aucun bend).

Cependant, le contrôleur MIDI GIRA ÉCHO 1 vous permet d’y accéder **via la course de l’encodeur**, convertie automatiquement dans cette plage.

- Valeur basse → bend maximal vers le bas  
- Valeur haute → bend maximal vers le haut  
- Milieu de course (~8192) → aucune modification de pitch  

📌 *L’amplitude réelle du bend (±1 demi-ton, ±2, ±12…) dépend de votre synthétiseur.*

---

## ⚙️ Paramètres configurables

### 🎛️ Click to reset

Définit si l'action de clic sur l'encodeur engendre un retour à l'état repos de la pitch wheel.

Dans le cas ou **Click to reset" est activé en même temps que **Send on press**, le premier clic envoie l'effet et le second y met fin.

---

### 🖱️ On Press (Action à l’appui)

En pressant l’encodeur, une action spécifique peut être exécutée :

- **reset du bend** (retour direct au point neutre)  
- **bend max instantané**  
- **bend min instantané**  
- déclenchement d’un effet spécial dans votre synthé  

Si désactivé, un appui n’envoie aucun message MIDI.

---

## 🎯 Exemples d’utilisation

- **Vibrato manuel** en oscillant légèrement l’encodeur autour du point neutre.  
- **Montées expressives** typiques des leads de synthé.  
- **Effets de dip / dive** comme sur guitare.  
- **Transitions continues** entre deux hauteurs.  
- **Contrôle live** de la hauteur sur un pad, un lead ou un instrument à vent virtuel.

---

## 📌 Remarques

- La plage réelle du Pitch Bend est déterminée par le **Range** configuré sur votre synthétiseur (±1, ±2, ±7, ±12 demi-tons…).  
- Le Pitch Bend s’applique **à toutes les notes du canal**, sauf en mode MPE où chaque note a son propre canal.  
- Idéal pour ajouter une expressivité instrumentale à vos performances avec l’ECHO-1.

---

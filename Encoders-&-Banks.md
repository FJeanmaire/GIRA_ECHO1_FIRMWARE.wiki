# 🔁 Encoders & Banks

Chaque encodeur rotatif :
- a un clic (push)
- possède une bank active (0 ou 1)
- peut envoyer différents types MIDI

---

## Types de commandes

- NONE
- [[Note ON]]
- [[MIDI Control Change (CC)]]
- [[Aftertouch]]
- [[Pitch Bend]]

---

## Paramètres génériques configurables

### 🎚️ Valeur Min / Max

Définit la plage dans laquelle l’encodeur peut envoyer des valeurs MIDI.

- **Min** : limite basse (0–127)  
- **Max** : limite haute (0–127, doit être > Min)

Exemples d’utilisation :
- limiter une ouverture de filtre entre 40 et 100  
- empêcher une résonance trop élevée  
- adapter précisément la course d’un paramètre particulier  

---

### 🎛️ Canal MIDI

Choisit le **canal MIDI (1–16)** sur lequel la commande CC sera envoyée.

Utile pour :
- contrôler plusieurs synthés séparément  
- adresser différentes parties d’un instrument multitimbral  
- organiser un setup multi-instruments  

---

## Banks A/B

Chaque encodeur possède deux banks indépendantes :

- Valeur MIDI propre  
- Couleur front  
- Couleur back  
- Type de LED  
- Brightness  


# 🎛️ Commande MIDI – Control Change (CC)

La commande **Control Change (CC)** permet d’envoyer des valeurs MIDI continues comprises entre **0 et 127**.  
C’est l’un des messages les plus utilisés pour contrôler des paramètres de synthétiseurs : filtres, effets, enveloppes, modulation, panoramique, etc.

GIRA ÉCHO 1 permet de personnaliser entièrement le comportement d’un encodeur configuré en CC.

---

## ⚙️ Paramètres configurables

### 🔢 Numéro de Control Change (CC)

Sélectionne le **numéro de CC (0–127)** envoyé par l’encodeur.

Quelques exemples courants :

| CC | Description        |
|----|--------------------|
| 1  | Modulation Wheel   |
| 7  | Volume             |
| 10 | Panoramique        |
| 64 | Sustain Pedal      |
| 74 | Filtre (Cutoff)    |

→ Voir : [[Liste complète des CC]]

Chaque synthétiseur possède sa propre table de CC — référez-vous à sa documentation.

---

### ➕ Step (Pas)

Définit l’incrément appliqué à chaque “cran” de l’encodeur.

- **1** → mouvement fin et précis  
- **2–5** → réglages rapides mais contrôlés  
- **>5** → transitions très rapides (effets de sweep, live tweaking)  

Permet d’adapter la sensibilité de l’encodeur à votre style de jeu.

---

### 🟦 Multiple CC

Active **deux comportements CC indépendants** pour un même encodeur.  
La sélection entre **Bank 0** et **Bank 1** modifie :

- le numéro de CC  
- le canal MIDI  
- les valeurs min/max  
- le pas (step)  
- tout autre paramètre spécifique  

Cela revient à disposer de **deux encodeurs en un seul**, idéal pour les performances live.

---

### 🖱️ On Press (Action à l’appui)

Activable uniquement si **Multiple CC** est activé.

Définit ce que l’encodeur envoie lorsqu’on **appuie** dessus.

Exemples d’utilisation :
- envoyer une valeur fixe (ex. 0 = OFF, 127 = ON)  
- activer/désactiver un effet  
- déclencher une action dans un DAW ou un synthé  
- changer de banque CC (si Multiple CC est actif)  

Si cette option est désactivée, la pression n’envoie aucun message MIDI.

---


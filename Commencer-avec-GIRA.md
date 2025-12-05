# ▶️ Commencer avec GIRA

## Alimentation

* Tension d'alimentation : 12V
* Courant min : 3A
* Connectique : 5,5 mm x 2,1 mm

**Nota :** Le câble USB ne suffit pas à alimenter le contrôleur GIRA.

## Connexion

1. Branche GIRA en USB → l’appareil apparaît comme **USB MIDI Class Compliant**.
2. (Optionnel) Connecte les ports **MIDI DIN** à ton synthé / interface.
3. Tourne les encodeurs → envoie des messages MIDI (CC, Note On, etc.)
4. Les LED rings indiquent l’état, la valeur ou la bank active.

---

## Démarrage du logiciel de paramétrage GIRA Config

* Télécharger le fichier d'installation :
> * Windows : [GiraConfig.exe](https://github.com/FJeanmaire/GIRA_ECHO1_GUI/releases/download/1.0.0/GiraConfig.exe)
> * Mac : [GiraConfig.app.zip](https://github.com/FJeanmaire/GIRA_ECHO1_GUI/releases/download/1.0.0/GiraConfig.app.zip)

* Lancer le logiciel :
> * Windows : Lancer le fichier `GiraConfig.exe` puis suivre la procédure d'installation
> * Mac : 
>> * Ouvrir `GiraConfig.app.zip` afin d'en extraire l'applicatif `GiraConfig.app`
>> * Lancer `GiraConfig.app`


  → Voir : [[Firmware Update (OTA)]]

---

## Configuration

Tu peux configurer presque tout via SysEx :

- Type MIDI : CC / NoteOn / Aftertouch / Pitch Bend
- Bank active  
- Valeur min/max  
- Couleurs LED (front/back)
- Step & acceleration
- Fade / modes d’affichage

→ Voir : [[SysEx Protocol]]

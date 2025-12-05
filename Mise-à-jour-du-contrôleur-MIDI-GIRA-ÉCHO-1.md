# 🎛️ Mise à jour de l’IHM **GIRA Config**

Cette page explique simplement comment mettre à jour :

- **le firmware du contrôleur GIRA**  

L'application GIRA Config possèdent :  
✔ Détection automatique de nouvelle version  
✔ Vérification manuelle possible  
✔ Téléchargement automatique  
✔ Possibilité de retarder la mise à jour  
✔ Indication dans les menus lorsqu'une mise à jour est disponible  

---

# 🧠 Détection automatique des mises à jour

Au démarrage, l’IHM :

1. Lit la version du firmware présente dans l’appareil.  
2. Télécharge le fichier `latest.json` en ligne.  
3. Compare les deux versions.

➡ Si une version plus récente existe :  
- un **popup** s’affiche,  
- et le **menu Mise à jour** devient **rouge** pour attirer l’attention.

Si l’utilisateur clique **“Ne plus afficher pour cette version”**, l’avertissement ne reviendra plus pour cette version précise, mais le menu restera marqué comme disponible.

---

# 🔁 Processus détaillé de mise à jour

## 1️⃣ Mise à jour du firmware (OTA MIDI)

### Étapes côté utilisateur :

1. **Téléchargement du firmware**  
   Automatique ou manuel depuis le menu.

2. **Préparation du contrôleur**  
   L’application envoie une commande `FW_BEGIN`.

3. **Envoi progressif du firmware via MIDI**  
   Le fichier est découpé en petits blocs transmis.  
   Une barre de progression s’affiche.

4. **Validation de la mise à jour**  
   Le contrôleur confirme la réception et l'intégrité.

5. **Redémarrage automatique**  

### En cas d’erreur :
- Le processus s’arrête  
- Un message d’erreur s’affiche  
- L'utilisateur peut relancer ou abandonner

---

# ⏳ Retarder une mise à jour

Lorsqu’une nouvelle version est disponible, l'IHM propose :

- **Mettre à jour**
- **Ignorer cette version (ne plus afficher)**

Ignorer la version :

- désactive le popup automatique,  
- **mais laisse l’icône du menu en rouge** tant qu’une version plus récente existe.

L’utilisateur peut toujours effectuer la mise à jour ultérieurement via le menu.

---

# 📂 Menus disponibles

## 🔧 Menu « Mise à jour du firmware »

Permet de :

- Télécharger automatiquement la dernière version disponible  
- Vérifier manuellement la dernière version  
- Importer un fichier `.bin` local pour mise à jour  
- Lancer la mise à jour OTA

Quand une mise à jour existe → **l’icône devient rouge**
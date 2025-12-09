# 📥 Installation

> **Navigation** : [Accueil](Home) • **Installation**

---

## 📋 Table des Matières

1. [Prérequis](#-prérequis)
2. [Téléchargement](#-téléchargement)
3. [Installation](#️-installation)
4. [Premier Lancement](#-premier-lancement)
5. [Configuration Initiale](#️-configuration-initiale)
6. [Mise à Jour](#-mise-à-jour)
7. [Désinstallation](#️-désinstallation)

---

## 🎯 Prérequis

### Configuration Système Requise

| Élément | Minimum | Recommandé |
|---------|---------|------------|
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **RAM** | 2 GB | 4 GB |
| **Espace Disque** | 5 MB | 50 MB (avec sauvegardes) |
| **Écran** | 1280x720 | 1920x1080 |
| **Internet** | Optionnel* | Recommandé |

> *Requis uniquement pour l'import depuis Eden Herald

### Logiciels Requis

✅ **Aucun logiciel supplémentaire** n'est nécessaire !

L'application est **standalone** (autonome) et inclut :
- Python runtime intégré
- Toutes les bibliothèques nécessaires
- Interface graphique Qt

---

## 📥 Téléchargement

### Méthode 1 : Téléchargement Direct (Recommandé)

1. **Visitez la page des releases GitHub** :
   ```
   https://github.com/ChristophePelichet/DAOC-Character-Management/releases
   ```

2. **Téléchargez la dernière version** :
   - Cliquez sur la **dernière release** (ex: `v0.108`)
   - Téléchargez le fichier : `DAOC-Character-Manager.exe`

3. **Enregistrez le fichier** :
   - Dossier recommandé : `C:\Program Files\DAOC-Character-Manager\`
   - OU n'importe quel dossier de votre choix

### Méthode 2 : Clone Git (Développeurs)

```powershell
git clone https://github.com/ChristophePelichet/DAOC-Character-Management.git
cd DAOC-Character-Management
python main.py
```

> 💡 **Pour les développeurs** : Cette méthode nécessite Python 3.10+ et les dépendances dans `requirements.txt`

---

## 🛠️ Installation

### Installation Simple (Recommandée)

**DAOC Character Manager ne nécessite PAS d'installation traditionnelle !**

1. **Créez un dossier** (optionnel mais recommandé) :
   ```
   C:\Program Files\DAOC-Character-Manager\
   ```

2. **Déplacez le fichier** `DAOC-Character-Manager.exe` dans ce dossier

3. **Créez un raccourci sur le Bureau** (optionnel) :
   - Clic-droit sur `DAOC-Character-Manager.exe`
   - `Envoyer vers` > `Bureau (créer un raccourci)`

✅ **C'est tout !** L'application est prête à être utilisée.

### Structure des Dossiers

Au premier lancement, l'application créera automatiquement :

```
C:\Users\VotreNom\AppData\Local\DAOC_Character_Manager\
├── Characters\          # Fichiers JSON des personnages
├── Configuration\       # config.json (paramètres)
├── Logs\               # Fichiers de logs
├── Backup\             # Sauvegardes automatiques
│   ├── Characters\     # Backups personnages
│   ├── Cookies\        # Backups cookies Eden
│   └── Armor\          # Backups armures
└── Eden\               # Cookies Eden Herald
    └── eden_cookies.pkl
```

> 💡 **Astuce** : Ces dossiers sont dans `%LOCALAPPDATA%` pour faciliter les sauvegardes Windows

---

## 🎬 Premier Lancement

### Étape 1 : Lancer l'Application

1. **Double-cliquez** sur `DAOC-Character-Manager.exe`

2. **Windows SmartScreen** peut afficher un avertissement :
   ```
   Windows a protégé votre PC
   ```
   - Cliquez sur `Informations complémentaires`
   - Cliquez sur `Exécuter quand même`

   > ⚠️ **Note** : Cet avertissement est normal pour les applications non signées. Le code source est open-source et vérifiable.

### Étape 2 : Message de Disclaimer

Un message d'information apparaît :

```
┌────────────────────────────────────────┐
│  DAOC Character Manager - Alpha        │
│                                        │
│  Ceci est une version Alpha.           │
│  Pensez à sauvegarder vos données.     │
│                                        │
│              [OK]                      │
└────────────────────────────────────────┘
```

- Cliquez sur **OK** pour continuer

> 💡 **Astuce** : Vous pouvez désactiver ce message dans `Paramètres` > `Démarrage` > `Désactiver le message de disclaimer`

### Étape 3 : Interface Principale

L'interface principale s'affiche avec :
- ✅ Menu principal (Fichier, Action, Affichage, ?)
- ✅ Barre d'outils (Nouveau, Recherche, Paramètres)
- ✅ Tableau vide (aucun personnage pour l'instant)
- ✅ Barre d'état (Sauvegarde quotidienne effectuée)

---

## ⚙️ Configuration Initiale

### Configuration Rapide (Recommandée)

1. **Ouvrez les Paramètres** :
   - Menu `Interface` > `Paramètres`
   - OU Raccourci : `Ctrl+P`

2. **Onglet Général** :
   - **Langue** : Sélectionnez `Français`, `English` ou `Deutsch`
   - **Serveur par défaut** : `Eden`
   - **Saison par défaut** : `S3`
   - **Royaume par défaut** : `Albion` / `Hibernia` / `Midgard`

3. **Onglet Thèmes** :
   - **Thème** : `Light` (clair) / `Dark` (sombre) / `Purple` (Dracula)
   - **Taille de police** : `Medium` (recommandé)

4. **Onglet Démarrage** :
   - ☑️ **Désactiver le message de disclaimer** (si souhaité)

5. **Onglet Sauvegarde** :
   - ✅ **Activer les sauvegardes quotidiennes** (RECOMMANDÉ)
   - **Limite de stockage** : `100 MB` (ajustez selon vos besoins)
   - ✅ **Suppression automatique des anciennes sauvegardes**

6. Cliquez sur **Sauvegarder**

> 📚 **Configuration avancée** : Consultez [Paramètres](Parametres) pour toutes les options

---

## 🔄 Mise à Jour

### Vérifier les Mises à Jour

L'application vérifie automatiquement les mises à jour au démarrage.

**Notification de mise à jour** :
```
┌────────────────────────────────────────┐
│  Mise à Jour Disponible                │
│                                        │
│  Version actuelle : 0.108              │
│  Nouvelle version : 0.109              │
│                                        │
│  [Télécharger]  [Plus Tard]            │
└────────────────────────────────────────┘
```

### Installer une Mise à Jour

1. **Fermez l'application** complètement

2. **Téléchargez la nouvelle version** :
   - Visitez [Releases GitHub](https://github.com/ChristophePelichet/DAOC-Character-Management/releases)
   - Téléchargez `DAOC-Character-Manager.exe` (nouvelle version)

3. **Remplacez l'ancien fichier** :
   - Supprimez l'ancien `DAOC-Character-Manager.exe`
   - Copiez le nouveau à sa place

4. **Relancez l'application**

✅ **Vos données sont conservées** ! Elles sont stockées dans `%LOCALAPPDATA%` et ne sont jamais supprimées.

> ⚠️ **Important** : Toujours **sauvegarder vos données** avant une mise à jour (bien que ce ne soit généralement pas nécessaire)

---

## 🗑️ Désinstallation

### Désinstallation Complète

1. **Supprimez l'exécutable** :
   ```
   C:\Program Files\DAOC-Character-Manager\DAOC-Character-Manager.exe
   ```

2. **Supprimez les données** (si vous ne voulez plus les conserver) :
   ```
   C:\Users\VotreNom\AppData\Local\DAOC_Character_Manager\
   ```

3. **Supprimez le raccourci Bureau** (si créé)

### Désinstallation Partielle (Conserver les Données)

Supprimez uniquement l'exécutable. Vos personnages, sauvegardes et paramètres seront conservés pour une réinstallation future.

---

## 🆘 Problèmes d'Installation

### L'application ne démarre pas

**Problème** : Double-clic ne fait rien

**Solutions** :
1. ✅ Vérifiez que vous utilisez **Windows 10/11 (64-bit)**
2. ✅ Exécutez en **mode Administrateur** :
   - Clic-droit sur `DAOC-Character-Manager.exe`
   - `Exécuter en tant qu'administrateur`
3. ✅ Vérifiez l'**antivirus** (peut bloquer l'exécutable)
4. ✅ Consultez les [Logs](Logs) : `%LOCALAPPDATA%\DAOC_Character_Manager\Logs\app.log`

### Erreur "VCRUNTIME140.dll manquant"

**Problème** : Message d'erreur au lancement

**Solution** :
1. Téléchargez et installez [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe)
2. Redémarrez votre ordinateur
3. Relancez l'application

### Windows SmartScreen bloque l'exécution

**Problème** : "Windows a protégé votre PC"

**Solution** :
1. Cliquez sur `Informations complémentaires`
2. Cliquez sur `Exécuter quand même`

> ⚠️ **Sécurité** : Le code source est open-source et vérifiable sur GitHub. L'application n'est pas signée car cela nécessite un certificat coûteux.

### L'application se ferme immédiatement

**Problème** : Fenêtre s'ouvre puis se ferme

**Solutions** :
1. ✅ Lancez depuis **CMD** pour voir les erreurs :
   ```powershell
   cd "C:\Program Files\DAOC-Character-Manager"
   .\DAOC-Character-Manager.exe
   ```
2. ✅ Consultez `Logs\app.log` pour les détails de l'erreur
3. ✅ Activez le [Mode Debug](Mode-Debug)

---

## 📚 Pages Connexes

- **[Guide de Démarrage](Demarrage)** - Premiers pas avec l'application
- **[Premiers Pas](Premiers-Pas)** - Tour de l'interface
- **[Paramètres](Parametres)** - Configuration complète
- **[Problèmes Courants](Problemes-Courants)** - FAQ et solutions
- **[Logs](Logs)** - Comprendre les fichiers de log

---

🏠 [Retour à l'Accueil](Home)

**Dernière Mise à Jour** : 9 décembre 2025  
**Version** : 0.108

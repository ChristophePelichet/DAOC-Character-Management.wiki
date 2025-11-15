# 💾 Système de Sauvegarde

> **Navigation Wiki** : [Accueil](FR-Home) • [Paramètres](FR-Settings) • **Sauvegardes**

---

## 📋 Table des Matières

1. [Vue d'Ensemble](#vue-densemble)
2. [Sauvegarde Automatique](#sauvegarde-automatique)
3. [Sauvegarde Manuelle](#sauvegarde-manuelle)
4. [Restauration](#restauration)
5. [Gestion des Sauvegardes](#gestion-des-sauvegardes)
6. [Configuration Avancée](#configuration-avancée)
7. [Résolution de Problèmes](#résolution-de-problèmes)

---

## 🎯 Vue d'Ensemble

### Qu'est-ce qui est sauvegardé ?

Le système de sauvegarde protège **3 types de données** :

#### 🎮 Personnages
- **Fichiers** : Tous les `.json` dans `Characters/`
- **Structure** : `Season/Realm/Character.json`
- **Contenu** : Stats, équipement, commentaires, etc.
- **Format** : Archive ZIP horodatée

#### 📋 Logs
- **Fichiers** : Tous les `.log` dans `Logs/`
- **Format** : `daoc_manager_YYYY-MM-DD.log`
- **Contenu** : Historique des opérations
- **Utilité** : Débogage, audit

#### 🛡️ Armures
- **Fichier** : `armor_resists.json`
- **Contenu** : Résistances par type d'armure
- **Localisation** : Dossier `Data/`
- **Format** : Archive ZIP horodatée

### Formats de Sauvegarde

**Nom des archives :**

```
Personnages : backup_YYYY-MM-DD_HH-MM-SS.zip
Logs        : logs_backup_YYYY-MM-DD_HH-MM-SS.zip
Armures     : armor_backup_YYYY-MM-DD_HH-MM-SS.zip
```

**Exemple :**
```
backup_2024-11-15_14-30-45.zip
└── S3/
    ├── Albion/
    │   ├── Merlin.json
    │   └── Arthur.json
    ├── Hibernia/
    │   └── Cuchulainn.json
    └── Midgard/
        └── Thor.json
```

### Emplacements par Défaut

| Type | Dossier par Défaut |
|------|-------------------|
| Personnages | `Backup/Characters/` |
| Logs | `Backup/Logs/` |
| Armures | `Backup/Armor/` |

> 💡 **Personnalisable** : Tous les emplacements sont modifiables dans `Interface` → `Paramètres` → `Sauvegarde`

---

## 🔄 Sauvegarde Automatique

### Activation

**Accès :** `Interface` → `Paramètres` → `Sauvegarde`

#### Fréquence de Sauvegarde

**4 modes disponibles :**

##### 🚫 Jamais
- Aucune sauvegarde automatique
- Sauvegardes manuelles uniquement
- Pour les utilisateurs qui gèrent eux-mêmes

##### 📅 Quotidienne
- **Déclenchement** : Au premier lancement de la journée
- **Vérification** : Dernière sauvegarde > 24h ?
- **Cas d'usage** : Modifications quotidiennes fréquentes

**Exemple de planning :**
```
Lundi 08:00    → Sauvegarde créée
Lundi 14:00    → Rien (déjà fait aujourd'hui)
Lundi 20:00    → Rien (déjà fait aujourd'hui)
Mardi 09:00    → Nouvelle sauvegarde (>24h)
```

##### 📅 Hebdomadaire
- **Déclenchement** : Chaque lundi au premier lancement
- **Vérification** : Dernière sauvegarde > 7 jours ?
- **Cas d'usage** : Modifications régulières mais pas quotidiennes

**Exemple de planning :**
```
Lundi 15/11    → Sauvegarde créée
Mardi 16/11    → Rien
Mercredi 17/11 → Rien
Lundi 22/11    → Nouvelle sauvegarde (>7 jours)
```

##### 📅 Mensuelle
- **Déclenchement** : Le 1er du mois au premier lancement
- **Vérification** : Dernière sauvegarde > 30 jours ?
- **Cas d'usage** : Modifications occasionnelles

**Exemple de planning :**
```
01/11/2024 → Sauvegarde créée
05/11/2024 → Rien
15/11/2024 → Rien
01/12/2024 → Nouvelle sauvegarde (>30 jours)
```

### Nombre de Sauvegardes à Conserver

**Plage** : 1 à 99 sauvegardes

#### Rotation Automatique

Le système supprime automatiquement les **sauvegardes les plus anciennes** pour ne garder que le nombre configuré.

**Exemple avec limite de 5 :**

```
Étape 1 - Sauvegardes existantes :
├── backup_2024-11-01_10-00-00.zip  ← Plus ancienne
├── backup_2024-11-02_10-00-00.zip
├── backup_2024-11-03_10-00-00.zip
├── backup_2024-11-04_10-00-00.zip
└── backup_2024-11-05_10-00-00.zip  ← Plus récente

Étape 2 - Nouvelle sauvegarde créée :
backup_2024-11-06_10-00-00.zip

Étape 3 - Rotation automatique :
✗ backup_2024-11-01_10-00-00.zip  ← Supprimée (trop ancienne)
✓ backup_2024-11-02_10-00-00.zip
✓ backup_2024-11-03_10-00-00.zip
✓ backup_2024-11-04_10-00-00.zip
✓ backup_2024-11-05_10-00-00.zip
✓ backup_2024-11-06_10-00-00.zip  ← Nouvelle
```

#### Recommandations

| Usage | Fréquence | Nombre à Conserver |
|-------|-----------|-------------------|
| 🎮 Très actif | Quotidienne | 7-10 |
| 🎯 Régulier | Hebdomadaire | 5-8 |
| 📅 Occasionnel | Mensuelle | 3-6 |
| 💾 Manuel | Jamais | 10+ |

**Calcul de l'espace disque :**
```
Exemple : 50 personnages × 5 Ko = 250 Ko par backup
         10 sauvegardes × 250 Ko = 2,5 Mo total
```

> 💡 **Astuce** : Commencez avec 5 sauvegardes, ajustez selon vos besoins.

### Processus Automatique

**Au démarrage de l'application :**

```
1. ⏰ Vérification de la fréquence configurée
   ├─ Jamais → Fin
   └─ Quotidienne/Hebdomadaire/Mensuelle → Suite

2. 📅 Vérification de la date de dernière sauvegarde
   ├─ Sauvegarde récente → Fin
   └─ Sauvegarde trop ancienne → Suite

3. 📁 Vérification du dossier Characters
   ├─ Dossier vide → Fin
   └─ Personnages trouvés → Suite

4. 💾 Création de la sauvegarde
   ├─ Création du ZIP
   ├─ Copie des fichiers
   └─ Horodatage

5. 🔄 Rotation des anciennes sauvegardes
   ├─ Comptage des sauvegardes
   ├─ Tri par date
   └─ Suppression des plus anciennes

6. ✅ Notification de succès
```

**Messages possibles :**

✅ **Succès**
```
Sauvegarde automatique créée avec succès
📦 backup_2024-11-15_08-30-45.zip
📊 42 personnages sauvegardés (245 KB)
```

⚠️ **Aucune sauvegarde nécessaire**
```
Sauvegarde automatique non nécessaire
📅 Dernière sauvegarde : Il y a 2 heures
```

❌ **Échec**
```
Erreur lors de la sauvegarde automatique
📁 Dossier Characters introuvable
```

---

## 💾 Sauvegarde Manuelle

### Accès

**3 méthodes :**

1. **Menu** : `Interface` → `Paramètres` → `Sauvegarde`
2. **Boutons dédiés** dans l'onglet Sauvegarde
3. **Raccourcis** (si configurés)

### Types de Sauvegarde Manuelle

#### 💾 Sauvegarder les Personnages

**Bouton** : `Sauvegarder les Personnages`

**Processus :**
1. Clic sur le bouton
2. Vérification du dossier Characters
3. Création de `backup_YYYY-MM-DD_HH-MM-SS.zip`
4. Copie de tous les fichiers `.json`
5. Sauvegarde dans `Backup/Characters/` (ou chemin configuré)
6. Notification de succès

**Résultat :**
```
✅ Sauvegarde créée avec succès
📦 Fichier : backup_2024-11-15_14-30-45.zip
📁 Dossier : D:\Backup\Characters
📊 Taille : 245 KB
📂 Fichiers : 42 personnages
```

**Utilisation du chemin actuel :**
> ⚠️ **Important** : Le bouton utilise **immédiatement** le chemin affiché dans le champ "Emplacement des Sauvegardes", **même si vous n'avez pas cliqué sur Sauvegarder** !

**Exemple :**
```
1. Chemin actuel : D:\Backup\Characters
2. Modifier le chemin : E:\MyBackups
3. Cliquer sur "Sauvegarder les Personnages"
   → Sauvegarde créée dans E:\MyBackups (NOUVEAU chemin)
4. Cliquer sur "Sauvegarder" pour rendre permanent
```

#### 📋 Sauvegarder les Logs

**Bouton** : `Sauvegarder les Logs`

**Processus :**
1. Clic sur le bouton
2. Vérification du dossier Logs
3. Création de `logs_backup_YYYY-MM-DD_HH-MM-SS.zip`
4. Copie de tous les fichiers `.log`
5. Sauvegarde dans `Backup/Logs/`

**Utilité :**
- Archivage des logs anciens
- Libération d'espace disque
- Conservation pour audit/débogage

#### 🛡️ Sauvegarder les Armures

**Bouton** : `Sauvegarder les Armures`

**Processus :**
1. Clic sur le bouton
2. Vérification de `armor_resists.json`
3. Création de `armor_backup_YYYY-MM-DD_HH-MM-SS.zip`
4. Copie du fichier
5. Sauvegarde dans `Backup/Armor/`

**Utilité :**
- Sauvegarde avant modification
- Backup de configuration personnalisée
- Restauration facile

### Vérifications Automatiques

**Avant chaque sauvegarde, le système vérifie :**

✅ **Dossier source existe**
```python
if not os.path.exists(source_folder):
    return "Erreur : Dossier source introuvable"
```

✅ **Fichiers présents**
```python
if len(files) == 0:
    return "Aucun fichier à sauvegarder"
```

✅ **Dossier backup créé**
```python
# Création automatique si nécessaire
os.makedirs(backup_folder, exist_ok=True)
```

✅ **Espace disque disponible**
```python
# Vérification implicite lors de l'écriture
```

### Création Intelligente de Dossiers

**Nouveauté v2.1** : Les dossiers de sauvegarde ne sont créés que **si nécessaire**.

**Ancien comportement :**
```
Au démarrage :
├── Backup/           ← Créé même si vide
│   ├── Characters/   ← Créé même si vide
│   ├── Logs/         ← Créé même si vide
│   └── Armor/        ← Créé même si vide
```

**Nouveau comportement :**
```
Au démarrage :
└── (rien)  ← Pas de dossier Backup/

Après sauvegarde manuelle :
└── Backup/
    └── Characters/   ← Créé UNIQUEMENT si sauvegarde effectuée
        └── backup_2024-11-15_14-30-45.zip
```

**Avantages :**
- ✅ Pas de dossiers vides
- ✅ Structure propre
- ✅ Respect de l'organisation utilisateur

---

## 🔄 Restauration

### Restauration Manuelle

**Le système ne propose pas de restauration automatique** pour éviter les écrasements accidentels.

#### Restauration des Personnages

**Étape par étape :**

1. **Localiser la sauvegarde**
   ```
   Ouvrir : Backup/Characters/
   Trouver : backup_2024-11-15_14-30-45.zip
   ```

2. **Extraire l'archive**
   ```
   Clic droit → Extraire tout...
   Ou utiliser 7-Zip / WinRAR
   ```

3. **Vérifier le contenu**
   ```
   backup_2024-11-15_14-30-45/
   └── S3/
       ├── Albion/
       │   ├── Merlin.json
       │   └── Arthur.json
       └── Hibernia/
           └── Cuchulainn.json
   ```

4. **Restaurer les fichiers**

   **Option A - Restauration complète :**
   ```
   1. Renommer Characters/ → Characters_old/
   2. Copier le dossier extrait → Characters/
   3. Relancer l'application
   ```

   **Option B - Restauration sélective :**
   ```
   1. Ouvrir le ZIP
   2. Copier uniquement les fichiers souhaités
   3. Coller dans Characters/Season/Realm/
   4. Confirmer l'écrasement si demandé
   ```

5. **Vérification**
   ```
   Ouvrir l'application
   Vérifier la liste des personnages
   Confirmer les données restaurées
   ```

#### Restauration des Logs

**Processus :**

1. Extraire `logs_backup_YYYY-MM-DD_HH-MM-SS.zip`
2. Copier les fichiers `.log` dans `Logs/`
3. Les logs sont immédiatement disponibles

**Utilité :**
- Retrouver l'historique d'opérations
- Analyser des erreurs passées
- Audit de modifications

#### Restauration des Armures

**Processus :**

1. Extraire `armor_backup_YYYY-MM-DD_HH-MM-SS.zip`
2. Copier `armor_resists.json` dans `Data/`
3. Confirmer l'écrasement
4. Relancer l'application

**Cas d'usage :**
- Annuler une modification erronée
- Revenir à une configuration antérieure
- Récupérer des données supprimées

### Restauration d'Urgence

**En cas de perte totale de données :**

1. **Identifier la sauvegarde la plus récente**
   ```
   Trier par date de modification
   Sélectionner le fichier le plus récent
   ```

2. **Extraire complètement**
   ```
   Extraire tout le contenu
   Vérifier l'intégrité des fichiers
   ```

3. **Remplacer les dossiers**
   ```
   Sauvegarder l'état actuel (même corrompu)
   Copier les fichiers restaurés
   Redémarrer l'application
   ```

4. **Validation**
   ```
   Ouvrir chaque personnage
   Vérifier les données
   Tester les fonctionnalités
   ```

---

## 📊 Gestion des Sauvegardes

### Consultation des Sauvegardes

#### Via l'Explorateur Windows

**Ouvrir le dossier de sauvegarde :**

1. **Méthode 1 - Depuis les Paramètres :**
   ```
   Interface → Paramètres → Sauvegarde
   Copier le chemin affiché
   Coller dans l'Explorateur Windows
   ```

2. **Méthode 2 - Navigation directe :**
   ```
   Aller dans le dossier de l'application
   Ouvrir Backup/
   Ouvrir Characters/ (ou Logs/, Armor/)
   ```

**Affichage :**
```
Backup/Characters/
├── backup_2024-11-01_10-00-00.zip  (245 KB)
├── backup_2024-11-02_10-00-00.zip  (248 KB)
├── backup_2024-11-03_10-00-00.zip  (251 KB)
├── backup_2024-11-04_10-00-00.zip  (246 KB)
└── backup_2024-11-05_10-00-00.zip  (250 KB)
```

**Tri recommandé :**
- Par **Date de modification** (plus récent en premier)
- Affichage **Détails** pour voir la taille

#### Inspection du Contenu

**Sans extraction :**

1. Clic droit sur le fichier ZIP
2. Sélectionner **Ouvrir avec** → **Explorateur Windows**
3. Naviguer dans l'arborescence
4. Prévisualiser les fichiers JSON

**Extraction temporaire :**

1. Copier le ZIP dans un dossier temp
2. Extraire
3. Consulter les fichiers
4. Supprimer après vérification

### Suppression Manuelle

**Pourquoi supprimer manuellement ?**

- Libérer de l'espace disque
- Supprimer des sauvegardes corrompues
- Nettoyer des tests

**Processus :**

1. **Identifier les sauvegardes à supprimer**
   ```
   Trier par date
   Sélectionner les plus anciennes
   Ou sélectionner les plus volumineuses
   ```

2. **Supprimer**
   ```
   Clic droit → Supprimer
   Ou Touche Suppr
   Confirmer la suppression
   ```

3. **Vider la Corbeille** (optionnel)
   ```
   Pour libérer l'espace définitivement
   ```

> ⚠️ **Attention** : La suppression est **irréversible** après vidage de la Corbeille !

### Archivage Externe

**Pour conserver des sauvegardes importantes :**

#### Sur Disque Externe

1. Brancher une clé USB ou disque dur externe
2. Copier les fichiers ZIP importants
3. Renommer avec un contexte :
   ```
   backup_2024-11-15_AVANT_REFONTE.zip
   backup_2024-12-01_SAISON_4_COMPLETE.zip
   ```

#### Sur Cloud

**Services compatibles :**
- Google Drive
- OneDrive
- Dropbox
- Mega
- pCloud

**Processus :**
1. Ouvrir le client cloud
2. Copier les fichiers ZIP
3. Attendre la synchronisation
4. Vérifier en ligne

**Avantages :**
- ✅ Sauvegarde hors-site
- ✅ Protection contre les pannes matérielles
- ✅ Accessible de n'importe où

### Nettoyage Automatique

**Le système nettoie automatiquement selon la configuration.**

**Exemple avec 5 sauvegardes max :**

```
État initial (6 sauvegardes) :
├── backup_2024-11-01_10-00-00.zip  ← Plus ancienne
├── backup_2024-11-02_10-00-00.zip
├── backup_2024-11-03_10-00-00.zip
├── backup_2024-11-04_10-00-00.zip
├── backup_2024-11-05_10-00-00.zip
└── backup_2024-11-06_10-00-00.zip

Après rotation automatique :
├── backup_2024-11-02_10-00-00.zip
├── backup_2024-11-03_10-00-00.zip
├── backup_2024-11-04_10-00-00.zip
├── backup_2024-11-05_10-00-00.zip
└── backup_2024-11-06_10-00-00.zip  ← Plus récente
```

**Déclenchement :**
- ✅ Après chaque sauvegarde automatique
- ✅ Après chaque sauvegarde manuelle
- ✅ Immédiatement après création du ZIP

---

## ⚙️ Configuration Avancée

### Modification de l'Emplacement

**Accès :** `Interface` → `Paramètres` → `Sauvegarde` → `Emplacement des Sauvegardes`

#### Parcourir

**Processus :**

1. Cliquer sur **📂 Parcourir**
2. Sélectionner le nouveau dossier de destination
3. Le chemin est mis à jour dans le champ texte
4. **Cliquer sur Sauvegarder** pour rendre permanent

**Exemple :**
```
Ancien : D:\Projets\Python\DAOC-Character-Management\Backup\Characters
Nouveau : E:\Sauvegardes\DAOC\Characters
```

#### Déplacer

**Pour déplacer les sauvegardes existantes :**

1. Cliquer sur **📦 Déplacer**
2. Sélectionner le nouveau dossier
3. **Si le dossier existe déjà :**
   ```
   Question : "Voulez-vous fusionner les fichiers ?"
   
   Oui → Les sauvegardes sont mélangées
   Non → Opération annulée
   ```
4. **Copie des fichiers**
   ```
   Tous les .zip sont copiés
   Progression affichée
   ```
5. **Vérification de la source**
   ```
   Si source vide → Suppression automatique
   Si parent Backup/ vide → Suppression automatique
   ```
6. **Mise à jour du chemin**
   ```
   Configuration sauvegardée automatiquement
   ```

**Résultat :**
```
✅ Dossier déplacé avec succès
📁 Nouveau chemin : E:\Sauvegardes\DAOC\Characters
📦 15 sauvegardes déplacées
🗑️ Ancien dossier supprimé (vide)
```

### Chemins Multiples

**Le système gère 3 emplacements indépendants :**

```
Configuration :
├── Personnages → E:\Backup\DAOC\Characters
├── Logs        → D:\Logs\DAOC\Backup
└── Armures     → C:\Data\DAOC\Armor
```

**Chaque type peut avoir son propre emplacement.**

### Modification du config.json

**Pour utilisateurs avancés** :

**Fichier :** `Configuration/config.json`

**Champs concernés :**
```json
{
  "backup_frequency": "daily",
  "backup_retention": 5,
  "backup_location": "Backup/Characters"
}
```

**Valeurs autorisées :**

| Champ | Type | Valeurs |
|-------|------|---------|
| `backup_frequency` | string | `never`, `daily`, `weekly`, `monthly` |
| `backup_retention` | number | 1-99 |
| `backup_location` | string | Chemin absolu ou relatif |

**Modification manuelle :**
```json
{
  "backup_frequency": "weekly",
  "backup_retention": 10,
  "backup_location": "E:\\Sauvegardes\\DAOC"
}
```

> ⚠️ **Attention** : Utilisez des doubles backslashes `\\` sous Windows dans le JSON !

**Redémarrage requis** après modification manuelle du JSON.

---

## ❓ Résolution de Problèmes

### La sauvegarde automatique ne se déclenche pas

**Symptômes :**
- Aucune sauvegarde créée au démarrage
- Pas de notification

**Vérifications :**

1. **Fréquence configurée**
   ```
   Interface → Paramètres → Sauvegarde
   Vérifier que "Fréquence" n'est PAS sur "Jamais"
   ```

2. **Date de dernière sauvegarde**
   ```
   Vérifier dans Backup/Characters/
   Trier par date de modification
   
   Si < 24h pour "Quotidienne" → Normal
   Si < 7j pour "Hebdomadaire" → Normal
   Si < 30j pour "Mensuelle" → Normal
   ```

3. **Dossier Characters existe**
   ```
   Vérifier que Characters/ contient des fichiers
   Si vide → Aucune sauvegarde nécessaire
   ```

4. **Permissions disque**
   ```
   Vérifier les droits d'écriture sur Backup/
   Tester une sauvegarde manuelle
   ```

**Solution :**
- Forcer une sauvegarde manuelle pour tester
- Vérifier les logs dans `Logs/daoc_manager_YYYY-MM-DD.log`
- Chercher "BACKUP" dans les logs

### Erreur "Aucun fichier à sauvegarder"

**Cause :** Le dossier source est vide.

**Solutions :**

1. **Pour Characters :**
   ```
   Vérifier que Characters/ contient des .json
   Importer ou créer un personnage
   Réessayer la sauvegarde
   ```

2. **Pour Logs :**
   ```
   Vérifier que Logs/ contient des .log
   Lancer l'application plusieurs fois
   Réessayer la sauvegarde
   ```

3. **Pour Armures :**
   ```
   Vérifier que Data/armor_resists.json existe
   Restaurer depuis les sources si absent
   ```

### Le dossier Backup/ n'est pas créé

**Nouveauté v2.1** : C'est **normal** !

Les dossiers de sauvegarde ne sont créés que lors de la **première sauvegarde effective**.

**Déclenchement :**
1. Lancer une sauvegarde manuelle
2. Ou attendre la première sauvegarde automatique
3. Le dossier sera créé automatiquement

**Si problème persiste :**
```
Vérifier les permissions du dossier parent
Tester avec un autre emplacement (ex: C:\Temp)
Consulter les logs pour voir les erreurs
```

### Les sauvegardes ne sont pas supprimées automatiquement

**Symptômes :**
- Plus de sauvegardes que la limite configurée
- Ancien fichiers non supprimés

**Vérifications :**

1. **Limite configurée**
   ```
   Interface → Paramètres → Sauvegarde
   Vérifier "Nombre de sauvegardes à conserver"
   Exemple : Si 5, maximum 5 fichiers .zip
   ```

2. **Fichiers nommés correctement**
   ```
   Format attendu : backup_YYYY-MM-DD_HH-MM-SS.zip
   
   Fichiers personnalisés (ex: ma_sauvegarde.zip)
   ne seront PAS comptés ni supprimés
   ```

3. **Rotation après nouvelle sauvegarde**
   ```
   La suppression se fait APRÈS création d'un nouveau backup
   
   Si limite = 5 et 5 backups existants :
   - Nouvelle sauvegarde → 6 backups temporairement
   - Rotation → Suppression du plus ancien
   - Résultat → 5 backups
   ```

**Solution :**
- Créer une nouvelle sauvegarde pour déclencher la rotation
- Ou supprimer manuellement les sauvegardes excédentaires

### Impossible de restaurer une sauvegarde

**Symptômes :**
- Archive corrompue
- Fichiers manquants après extraction
- Erreur d'extraction

**Diagnostics :**

1. **Vérifier l'intégrité du ZIP**
   ```
   Clic droit sur le .zip → Propriétés
   Vérifier la taille (> 0 Ko)
   Essayer d'ouvrir avec un autre outil (7-Zip, WinRAR)
   ```

2. **Tester l'extraction**
   ```
   Extraire dans un dossier temporaire
   Vérifier le contenu
   Comparer avec la structure attendue
   ```

3. **Utiliser une sauvegarde antérieure**
   ```
   Si la dernière est corrompue
   Essayer l'avant-dernière
   Continuer jusqu'à trouver une sauvegarde valide
   ```

**Prévention :**
- Conserver plusieurs sauvegardes (>5)
- Tester régulièrement les restaurations
- Utiliser des sauvegardes externes en complément

### Espace disque insuffisant

**Symptômes :**
- Erreur lors de la création de sauvegarde
- Message "Espace disque insuffisant"

**Solutions :**

1. **Réduire le nombre de sauvegardes**
   ```
   Interface → Paramètres → Sauvegarde
   Réduire "Nombre à conserver" (ex: 10 → 5)
   Sauvegarder
   Créer une nouvelle sauvegarde → Rotation
   ```

2. **Changer l'emplacement**
   ```
   Utiliser un disque avec plus d'espace
   Exemple : D:\ vers E:\ (plus grand)
   ```

3. **Nettoyer manuellement**
   ```
   Ouvrir Backup/Characters/
   Supprimer les sauvegardes très anciennes
   Vider la Corbeille
   ```

4. **Archiver externement**
   ```
   Copier les anciennes sauvegardes sur disque externe
   Supprimer de l'emplacement principal
   ```

### La fusion ne fonctionne pas

**Symptômes :**
- Lors du déplacement, la fusion échoue
- Fichiers manquants après fusion

**Cause probable :**
- Conflits de noms
- Permissions insuffisantes

**Solutions :**

1. **Vérifier les permissions**
   ```
   Vérifier les droits sur le dossier destination
   Tester en tant qu'administrateur
   ```

2. **Déplacer manuellement**
   ```
   Copier les fichiers .zip manuellement
   Vérifier chaque fichier
   Confirmer la copie
   Supprimer la source si OK
   ```

3. **Annuler et créer nouveau dossier**
   ```
   Annuler l'opération
   Choisir un nouveau dossier vierge
   Réessayer le déplacement
   ```

---

## 💡 Bonnes Pratiques

### Recommandations Générales

1. **✅ Sauvegardes régulières**
   - Activer la sauvegarde automatique
   - Choisir une fréquence adaptée à votre usage
   - Ne jamais désactiver complètement

2. **✅ Vérifications périodiques**
   - Consulter le dossier Backup/ chaque mois
   - Vérifier l'intégrité des sauvegardes
   - Tester une restauration de temps en temps

3. **✅ Sauvegardes multiples**
   - Conserver au moins 5 sauvegardes
   - Augmenter si modifications fréquentes
   - Pas plus de 20 (espace disque)

4. **✅ Sauvegardes externes**
   - Copier les sauvegardes importantes sur clé USB
   - Utiliser un service cloud en complément
   - Archiver les sauvegardes de fin de saison

5. **✅ Sauvegarde avant modification importante**
   - Avant refonte complète des personnages
   - Avant migration vers nouvelle version
   - Avant modification du fichier armures

### Stratégie de Sauvegarde

#### Pour Usage Quotidien

```
Fréquence : Quotidienne
Rétention : 7 sauvegardes
Résultat  : 1 semaine d'historique

Planning :
Lundi    → backup_2024-11-11.zip
Mardi    → backup_2024-11-12.zip
Mercredi → backup_2024-11-13.zip
Jeudi    → backup_2024-11-14.zip
Vendredi → backup_2024-11-15.zip
Samedi   → backup_2024-11-16.zip
Dimanche → backup_2024-11-17.zip
Lundi    → backup_2024-11-18.zip (supprime 11/11)
```

#### Pour Usage Hebdomadaire

```
Fréquence : Hebdomadaire
Rétention : 5 sauvegardes
Résultat  : 5 semaines d'historique

Planning :
Semaine 45 → backup_2024-11-04.zip
Semaine 46 → backup_2024-11-11.zip
Semaine 47 → backup_2024-11-18.zip
Semaine 48 → backup_2024-11-25.zip
Semaine 49 → backup_2024-12-02.zip
Semaine 50 → backup_2024-12-09.zip (supprime 04/11)
```

#### Pour Usage Occasionnel

```
Fréquence : Mensuelle
Rétention : 12 sauvegardes
Résultat  : 1 an d'historique

Planning :
Janvier   → backup_2024-01-01.zip
Février   → backup_2024-02-01.zip
Mars      → backup_2024-03-01.zip
...
Décembre  → backup_2024-12-01.zip
Janvier   → backup_2025-01-01.zip (supprime 2024-01-01)
```

### Avant Migration ou Mise à Jour

**Checklist :**

1. ✅ Créer une sauvegarde manuelle
2. ✅ Renommer avec contexte : `backup_AVANT_MIGRATION_v0.109.zip`
3. ✅ Copier sur disque externe ou cloud
4. ✅ Vérifier l'extraction du ZIP
5. ✅ Procéder à la migration
6. ✅ Créer une nouvelle sauvegarde APRÈS migration

**En cas de problème :**
- Restaurer depuis `backup_AVANT_MIGRATION_v0.109.zip`
- Signaler le bug
- Attendre correction

---

## 📊 Statistiques

### Informations de Sauvegarde

**Chaque sauvegarde affiche :**

```
✅ Sauvegarde créée avec succès
📦 Fichier : backup_2024-11-15_14-30-45.zip
📁 Dossier : D:\Backup\Characters
📊 Taille : 245 KB
📂 Fichiers : 42 personnages
```

**Détails :**
- **Nom du fichier** : Horodatage précis
- **Emplacement** : Chemin complet
- **Taille** : Espace utilisé
- **Contenu** : Nombre de fichiers sauvegardés

### Calcul de l'Espace Disque

**Estimation :**

```
Taille moyenne par personnage : ~5 KB
Nombre de personnages : 50
Taille d'une sauvegarde : 50 × 5 = 250 KB

Rétention : 10 sauvegardes
Espace total : 10 × 250 = 2,5 MB
```

**Avec compression ZIP :**
- Ratio de compression : ~40-60%
- Sauvegarde compressée : ~150 KB
- Total pour 10 : ~1,5 MB

> 💡 **Conclusion** : Même avec beaucoup de personnages, les sauvegardes prennent peu d'espace.

---

## 🆘 Support

**Besoin d'aide avec les sauvegardes ?**

1. 📖 **Consultez les logs**
   ```
   Ouvrir : Logs/daoc_manager_YYYY-MM-DD.log
   Chercher : "BACKUP"
   Analyser les erreurs
   ```

2. 🔍 **Vérifiez la configuration**
   ```
   Fichier : Configuration/config.json
   Champs : backup_frequency, backup_retention, backup_location
   ```

3. 🐛 **Signalez un bug**
   ```
   GitHub Issues : https://github.com/ChristophePelichet/DAOC-Character-Management/issues
   Inclure : Logs, config.json, description du problème
   ```

4. 💬 **Demandez de l'aide**
   ```
   Ouvrir une nouvelle issue
   Décrire le problème
   Joindre les fichiers pertinents
   ```

---

## 📚 Ressources Complémentaires

**Pages Wiki connexes :**
- [FR-Settings](FR-Settings) : Configuration complète des paramètres
- [FR-Home](FR-Home) : Accueil de la documentation
- [FR-Create-Character](FR-Create-Character) : Créer un personnage
- [FR-Edit-Character](FR-Edit-Character) : Modifier un personnage

**Documentation technique :**
- `Documentations/BACKUP_USER_GUIDE.md` : Guide technique complet
- `Documentations/FOLDER_MOVE_SYSTEM_EN.md` : Système de déplacement
- `Documentations/BACKUP_INTEGRATION_EN.md` : Intégration du système

**Fichiers de code :**
- `Functions/backup_manager.py` : Gestionnaire de sauvegardes
- `UI/settings_dialog.py` : Interface de configuration

---

**Version de la documentation :** v2.1 (15 novembre 2024)  
**Compatibilité :** DAOC Character Manager v0.108+  
**Dernière mise à jour :** Système de création intelligente de dossiers

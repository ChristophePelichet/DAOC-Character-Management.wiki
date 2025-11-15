# ⚙️ Paramètres de l'Application

> **Navigation Wiki** : [Accueil](FR-Home) • **Paramètres** • [Sauvegardes](FR-Backup)

---

## 📋 Table des Matières

1. [Accès aux Paramètres](#accès-aux-paramètres)
2. [Onglet Général](#onglet-général)
3. [Onglet Dossiers](#onglet-dossiers)
4. [Onglet Colonnes](#onglet-colonnes)
5. [Onglet Cookies](#onglet-cookies)
6. [Onglet Sauvegarde](#onglet-sauvegarde)
7. [Boutons et Actions](#boutons-et-actions)

---

## 🎯 Accès aux Paramètres

### Ouverture de la fenêtre

**3 méthodes disponibles :**

1. **Menu** : `Interface` → `Paramètres`
2. **Raccourci clavier** : `Ctrl+P`
3. **Barre d'outils** : Cliquer sur l'icône ⚙️

### Interface

La fenêtre de paramètres se compose de **5 onglets** thématiques et **3 boutons** de contrôle.

---

## 🌍 Onglet Général

### Langue de l'Interface

**Langues disponibles :**
- 🇫🇷 **Français** (par défaut)
- 🇬🇧 **English**
- 🇩🇪 **Deutsch**

**Changement de langue :**
1. Sélectionner la langue dans le menu déroulant
2. Cliquer sur **Sauvegarder**
3. L'interface se met à jour **instantanément** (pas de redémarrage nécessaire)

> 💡 **Astuce** : Tous les textes, menus et messages sont traduits automatiquement.

### Thème Visuel

**2 thèmes disponibles :**

#### 🌙 Thème Sombre (par défaut)
- Fond noir/gris foncé
- Texte blanc/gris clair
- Idéal pour utilisation prolongée
- Réduit la fatigue oculaire

#### ☀️ Thème Clair
- Fond blanc/gris clair
- Texte noir/gris foncé
- Interface plus traditionnelle
- Meilleur contraste en plein jour

**Application du thème :**
- Changement **immédiat** après sauvegarde
- Aucun redémarrage requis

---

## 📁 Onglet Dossiers

Cet onglet gère les emplacements des dossiers critiques de l'application.

### 🎮 Dossier Personnages

**Emplacement par défaut :** `Characters/`

**Contenu :**
- Fichiers JSON des personnages
- Structure : `Season/Realm/Character.json`
- Exemple : `S3/Albion/Merlin.json`

**Actions disponibles :**

#### 📂 Parcourir
1. Cliquer sur **Parcourir**
2. Sélectionner le nouveau dossier
3. La liste des personnages **se recharge automatiquement**

> ✅ **Nouvelle fonctionnalité v2.1** : Rechargement instantané sans redémarrage !

#### 📦 Déplacer
Déplace le dossier actuel vers un nouvel emplacement avec **3 options** :

**Option 1 : Déplacement simple**
- Copie tous les fichiers vers le nouveau dossier
- Supprime automatiquement le dossier source **si vide**
- Nettoie aussi le dossier parent `Backup/` si vide

**Option 2 : Fusion**
- Si le dossier destination existe déjà
- Propose de **fusionner** les personnages
- Évite les pertes de données

**Option 3 : Annulation**
- Annule l'opération
- Aucune modification

**Processus de déplacement :**
```
1. Sélection du nouveau chemin
2. Vérification de l'existence
3. Question de fusion si nécessaire
4. Copie des fichiers
5. Vérification du dossier source
6. Suppression auto si vide
7. Rechargement instantané
```

> ⚠️ **Important** : L'opération crée une sauvegarde automatique avant tout déplacement.

### 📋 Dossier Logs

**Emplacement par défaut :** `Logs/`

**Contenu :**
- Fichiers de log quotidiens
- Format : `daoc_manager_YYYY-MM-DD.log`
- Historique des opérations

**Actions :**
- **Parcourir** : Change le dossier, reconfigure le système de logging immédiatement
- **Déplacer** : Même processus que pour les personnages

> ✅ **Mise à jour v2.1** : Les logs sont redirigés instantanément vers le nouveau dossier.

### 🛡️ Dossier Armures

**Emplacement par défaut :** `Data/`

**Contenu :**
- Fichier `armor_resists.json`
- Données de résistances des armures
- Configuration des sets

**Actions :**
- **Parcourir** : Change le dossier, sauvegarde immédiatement
- **Déplacer** : Même processus que pour les personnages

### 🍪 Dossier Cookies

**Emplacement par défaut :** `Configuration/`

**Contenu :**
- Fichier `eden_cookies.pkl`
- Cookies de session Eden
- Utilisé pour la recherche Herald

**Actions :**
- **Parcourir** : Change le dossier, sauvegarde immédiatement
- **Déplacer** : Même processus, avec vérification de l'existence du fichier cookies

> ⚠️ **Attention** : Sans fichier cookies valide, la recherche Herald ne fonctionnera pas.

---

## 📊 Onglet Colonnes

Configure l'affichage des colonnes dans le tableau des personnages.

### Colonnes Disponibles

**Informations de base :**
- ✅ **Nom** (obligatoire, non désactivable)
- 🏰 **Royaume** (Albion/Midgard/Hibernia)
- 🎭 **Classe** (Warrior, Cleric, etc.)
- 🧬 **Race** (Briton, Norse, Elf, etc.)
- 📊 **Niveau** (1-50)

**Statistiques :**
- 💪 **Force** (STR)
- 🏃 **Dextérité** (DEX)
- 🧠 **Constitution** (CON)
- 🔮 **Intelligence** (INT)
- 🌟 **Charisme** (CHA)
- ⚡ **Vivacité** (QUI)
- 💎 **Empathie** (EMP)
- 🎯 **Acuité** (ACU)

**Progression :**
- 👑 **Rang de Royaume** (Realm Rank)
- ⚔️ **Points de Royaume** (Realm Points)

**Autres :**
- 📝 **Commentaires** (notes personnelles)
- 📅 **Dernière Modification**
- 📁 **Saison** (S1, S3, etc.)

### Configuration

**Pour chaque colonne :**

1. **☑️ Case à cocher** : Active/Désactive l'affichage
2. **Ordre** : Les colonnes actives apparaissent dans l'ordre de la liste

**Colonnes obligatoires :**
- 👤 **Nom** : Toujours visible (grisée)
- 🏰 **Royaume** : Recommandée pour la navigation

> 💡 **Conseil** : Activez uniquement les colonnes que vous utilisez régulièrement pour une meilleure lisibilité.

### Application

1. Cocher/Décocher les colonnes souhaitées
2. Cliquer sur **Sauvegarder**
3. Le tableau se met à jour **instantanément**

---

## 🍪 Onglet Cookies

Gestion des cookies de session pour la recherche Eden Herald.

### Génération Automatique

**Méthode recommandée** pour créer le fichier `eden_cookies.pkl` :

1. Cliquer sur **Générer Cookies Automatiquement**
2. Une fenêtre Chrome s'ouvre automatiquement
3. **Connexion manuelle** :
   - Aller sur Eden Herald
   - Se connecter avec vos identifiants
   - Cliquer sur **"J'ai terminé"**
4. Les cookies sont **extraits et sauvegardés** automatiquement
5. La fenêtre Chrome se ferme

> ✅ **Avantage** : Processus guidé, pas d'erreur possible.

### Import Manuel

**Pour utilisateurs avancés** qui ont déjà un fichier cookies :

1. Cliquer sur **Importer Cookies Manuellement**
2. Sélectionner le fichier `.pkl`
3. Le fichier est copié vers `Configuration/eden_cookies.pkl`

> ⚠️ **Format requis** : Fichier `.pkl` généré par Selenium/Chrome.

### Vérification

**Indicateurs visuels :**

- ✅ **Vert** : Cookies présents et valides
- ⚠️ **Jaune** : Cookies anciens (>30 jours)
- ❌ **Rouge** : Cookies manquants ou invalides

**Chemin actuel :**
- Affiché sous les boutons
- Format : `D:\...\Configuration\eden_cookies.pkl`

### Résolution de Problèmes

**La recherche Herald ne fonctionne pas :**

1. Vérifier que le fichier `eden_cookies.pkl` existe
2. Vérifier que les cookies ne sont pas expirés
3. Régénérer les cookies avec la méthode automatique
4. Redémarrer l'application

> 💡 **Conseil** : Régénérez les cookies tous les 30 jours pour éviter les expirations.

---

## 💾 Onglet Sauvegarde

Configuration du système de sauvegarde automatique.

### Paramètres de Sauvegarde

#### 🔄 Fréquence de Sauvegarde

**Options disponibles :**

- 🚫 **Jamais** : Aucune sauvegarde automatique
- 📅 **Quotidienne** : Une fois par jour au premier lancement
- 📅 **Hebdomadaire** : Une fois par semaine (chaque lundi)
- 📅 **Mensuelle** : Une fois par mois (le 1er du mois)

**Comportement :**
- Vérification au démarrage de l'application
- Sauvegarde lancée automatiquement si la période est dépassée
- Notification en cas de succès/échec

#### 📁 Nombre de Sauvegardes à Conserver

**Valeur :** 1 à 99 sauvegardes

**Fonctionnement :**
- Les sauvegardes les plus anciennes sont **supprimées automatiquement**
- Seules les N dernières sauvegardes sont conservées
- Libère l'espace disque automatiquement

**Exemple :**
```
Limite : 5 sauvegardes
Existantes : backup_2024-01-01.zip
             backup_2024-01-02.zip
             backup_2024-01-03.zip
             backup_2024-01-04.zip
             backup_2024-01-05.zip

Nouvelle sauvegarde créée → backup_2024-01-06.zip
Suppression automatique → backup_2024-01-01.zip
```

#### 🗂️ Emplacement des Sauvegardes

**Dossier par défaut :** `Backup/Characters/`

**Actions :**

1. **📂 Parcourir** : Sélectionne un nouveau dossier
2. **📦 Déplacer** : Déplace toutes les sauvegardes existantes

**Options de déplacement :**
- Copie tous les fichiers `.zip`
- Propose la fusion si le dossier destination existe
- Supprime automatiquement le dossier source si vide
- Nettoie le dossier parent `Backup/` si vide

> ✅ **Nouveau v2.1** : Création intelligente du dossier uniquement si nécessaire.

### Sauvegardes Manuelles

**Boutons rapides :**

#### 💾 Sauvegarder les Personnages
- Crée une sauvegarde ZIP immédiate
- Nom : `backup_YYYY-MM-DD_HH-MM-SS.zip`
- Emplacement : Utilise le chemin configuré

#### 📋 Sauvegarder les Logs
- Crée une sauvegarde ZIP des logs
- Nom : `logs_backup_YYYY-MM-DD_HH-MM-SS.zip`
- Emplacement : `Backup/Logs/`

#### 🛡️ Sauvegarder les Armures
- Crée une sauvegarde ZIP du fichier armures
- Nom : `armor_backup_YYYY-MM-DD_HH-MM-SS.zip`
- Emplacement : `Backup/Armor/`

> 💡 **Astuce** : Les boutons manuels utilisent **immédiatement** le chemin affiché dans le champ, même sans sauvegarder.

### Résultat

**Message de confirmation :**
```
Sauvegarde créée avec succès
📦 Fichier : backup_2024-11-15_14-30-45.zip
📁 Dossier : D:\Backup\Characters
📊 Taille : 245 KB
📂 Fichiers : 42 personnages
```

---

## 🎛️ Boutons et Actions

La fenêtre de paramètres propose **3 boutons** avec des comportements distincts.

### 💾 Sauvegarder

**Fonction :** Enregistre tous les changements effectués

**Comportement :**
- ✅ Sauvegarde dans `Configuration/config.json`
- ✅ Applique les changements **immédiatement**
- ✅ **La fenêtre reste ouverte**
- ✅ Permet des modifications successives

**Cas d'usage :**
- Tester plusieurs configurations
- Vérifier l'effet des changements
- Ajuster progressivement les paramètres

**Exemple :**
```
1. Change la langue → Sauvegarder
   → Interface traduite instantanément
2. Ajuste les colonnes → Sauvegarder
   → Tableau mis à jour
3. Change le thème → Sauvegarder
   → Couleurs appliquées
4. Fermer quand satisfait
```

### ❌ Annuler

**Fonction :** Annule les modifications non sauvegardées

**Comportement :**
1. Demande confirmation : *"Annuler les modifications non sauvegardées ?"*
2. **Oui** : Recharge les valeurs depuis `config.json`
3. **Non** : Retour aux paramètres
4. **La fenêtre reste ouverte**

**Cas d'usage :**
- Annuler une erreur de saisie
- Revenir à la configuration précédente
- Tester sans risque

### 🚪 Fermer

**Fonction :** Quitte la fenêtre de paramètres

**Comportement :**
- ⚠️ **Ne sauvegarde PAS automatiquement**
- Les modifications non sauvegardées sont **perdues**
- Fermeture immédiate de la fenêtre

**Cas d'usage :**
- Fermer après avoir sauvegardé
- Annuler complètement les changements
- Sortie rapide

> ⚠️ **Attention** : Toujours cliquer sur **Sauvegarder** avant **Fermer** pour conserver les changements !

---

## 🔄 Mises à Jour en Temps Réel

### Fonctionnalités v2.1

**Plus besoin de redémarrer l'application !**

#### 📁 Changement de Dossier Personnages
1. Cliquer sur **Parcourir**
2. Sélectionner le nouveau dossier
3. **→ Liste des personnages rechargée instantanément**

#### 📋 Changement de Dossier Logs
1. Cliquer sur **Parcourir**
2. Sélectionner le nouveau dossier
3. **→ Système de logging reconfiguré immédiatement**
4. **→ Prochains logs écrits dans le nouveau dossier**

#### 🛡️ Changement de Dossier Armures
1. Cliquer sur **Parcourir**
2. Sélectionner le nouveau dossier
3. **→ Configuration sauvegardée immédiatement**

#### 📦 Opérations de Déplacement
- **→ Fusion intelligente** si le dossier existe
- **→ Suppression automatique** du dossier source si vide
- **→ Nettoyage du parent Backup/** si vide
- **→ Rechargement instantané** des données

#### 🌍 Changement de Langue
- **→ Traduction immédiate** de toute l'interface
- **→ Menus, boutons, messages** mis à jour
- **→ Aucun redémarrage nécessaire**

#### 🎨 Changement de Thème
- **→ Application instantanée** des couleurs
- **→ Tous les éléments graphiques** mis à jour
- **→ Effet visuel immédiat**

---

## ❓ Questions Fréquentes

### Puis-je modifier plusieurs paramètres avant de sauvegarder ?

✅ **Oui** ! Vous pouvez :
1. Changer la langue
2. Modifier le thème
3. Ajuster les colonnes
4. Configurer les sauvegardes
5. **Puis** cliquer une seule fois sur **Sauvegarder**

Tous les changements seront appliqués ensemble.

### Que se passe-t-il si je clique sur Fermer sans sauvegarder ?

⚠️ **Toutes les modifications non sauvegardées sont perdues.**

Si vous avez fait des changements importants, pensez à cliquer sur **Sauvegarder** d'abord.

### Puis-je annuler après avoir sauvegardé ?

❌ **Non**. Le bouton **Annuler** ne fonctionne que pour les modifications **non sauvegardées**.

Une fois sauvegardé, les changements sont permanents. Vous devrez modifier manuellement pour revenir en arrière.

### Comment savoir si mes changements sont sauvegardés ?

🔍 **Méthode simple :**
1. Fermer la fenêtre Paramètres
2. Rouvrir les Paramètres (`Ctrl+P`)
3. Vérifier que vos changements sont présents

Si vos modifications apparaissent, elles ont bien été sauvegardées.

### Le déplacement de dossier est-il sûr ?

✅ **Oui, très sûr** :
- Copie d'abord les fichiers
- Vérifie la copie
- Ne supprime la source que si elle est vide
- Propose la fusion en cas de conflit
- Permet l'annulation à tout moment

### Quelle fréquence de sauvegarde choisir ?

**Recommandations :**

- 🎮 **Usage quotidien** → Sauvegarde **Quotidienne**
- 🎯 **Usage régulier** → Sauvegarde **Hebdomadaire**
- 📅 **Usage occasionnel** → Sauvegarde **Mensuelle**
- 💾 **Manuel uniquement** → Jamais (vous gérez vous-même)

**Nombre de sauvegardes :**
- **5-10** : Bon compromis espace/historique
- **20+** : Si beaucoup d'espace disque
- **3** : Minimum recommandé

### Les cookies expirent-ils ?

⏰ **Oui**, les cookies Eden Herald expirent après environ **30 jours**.

**Signes d'expiration :**
- ⚠️ Indicateur jaune/rouge dans l'onglet Cookies
- ❌ Échec de la recherche Herald
- 🔒 Demande de reconnexion

**Solution :**
1. Cliquer sur **Générer Cookies Automatiquement**
2. Se reconnecter sur Eden Herald
3. Valider avec **"J'ai terminé"**

---

## 🆘 Support

**Problèmes avec les paramètres ?**

1. 📖 Consultez la [documentation complète](https://github.com/ChristophePelichet/DAOC-Character-Management)
2. 🐛 Vérifiez les [issues GitHub](https://github.com/ChristophePelichet/DAOC-Character-Management/issues)
3. 💬 Ouvrez une nouvelle issue si nécessaire

**Fichiers de configuration :**
- `Configuration/config.json` : Paramètres généraux
- `Configuration/eden_cookies.pkl` : Cookies Herald
- `Logs/` : Fichiers de log pour diagnostic

---

**Version de la documentation :** v2.1 (15 novembre 2024)  
**Compatibilité :** DAOC Character Manager v0.108+

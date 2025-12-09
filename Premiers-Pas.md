# 👣 Premiers Pas

> **Navigation** : [Accueil](Home) • **Premiers Pas**

---

## 📋 Table des Matières

1. [Introduction](#-introduction)
2. [Interface Principale](#️-interface-principale)
3. [Menu Principal](#-menu-principal)
4. [Barre d'Outils](#️-barre-doutils)
5. [Liste des Personnages](#-liste-des-personnages)
6. [Menu Contextuel](#-menu-contextuel)
7. [Barre d'État](#-barre-détat)
8. [Raccourcis Clavier](#⌨️-raccourcis-clavier)
9. [Prochaines Étapes](#-prochaines-étapes)

---

## 🎯 Introduction

Ce guide vous fait découvrir l'interface de **DAOC Character Manager** en 5 minutes.

**Objectifs** :
- ✅ Comprendre l'interface principale
- ✅ Naviguer dans les menus
- ✅ Utiliser la barre d'outils
- ✅ Manipuler la liste des personnages

**Temps estimé** : 5 minutes

---

## 🖼️ Interface Principale

L'interface se divise en **4 zones principales** :

```
┌─────────────────────────────────────────────────────────┐
│  1. MENU PRINCIPAL                                      │
│  [Fichier] [Action] [Affichage] [?]                     │
├─────────────────────────────────────────────────────────┤
│  2. BARRE D'OUTILS                                      │
│  [+ Nouveau] [🔍 Herald] [⚙️ Paramètres] [💾 Backup]   │
├─────────────────────────────────────────────────────────┤
│  3. LISTE DES PERSONNAGES                               │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Nom    │ Classe   │ Niveau │ Royaume │ Guilde   │  │
│  ├───────────────────────────────────────────────────┤  │
│  │ Arthas │ Armsman  │ 50     │ Albion  │ Knights  │  │
│  │ Gandor │ Paladin  │ 48     │ Albion  │ Knights  │  │
│  │ Elara  │ Druid    │ 50     │ Hibernia│ Emerald  │  │
│  └───────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  4. BARRE D'ÉTAT                                        │
│  Personnages: 3 | Sauvegarde: Aujourd'hui 08:45        │
└─────────────────────────────────────────────────────────┘
```

---

## 📂 Menu Principal

Le menu principal contient **4 sections** :

### 1. Fichier

```
Fichier
├── Nouveau Personnage        (Ctrl+N)
├── Recherche Herald         (Ctrl+H)
├── Paramètres               (Ctrl+P)
└── Quitter                  (Alt+F4)
```

**Actions principales** :
- **Nouveau Personnage** : Créer un personnage manuellement
- **Recherche Herald** : Importer depuis Eden Herald
- **Paramètres** : Configuration de l'application
- **Quitter** : Fermer l'application

### 2. Action

```
Action
├── Gérer les Armures        (Ctrl+A)
└── Calculer les Résistances (Ctrl+R)
```

**Actions principales** :
- **Gérer les Armures** : Ouvrir l'Armurerie (gestion des sets)
- **Calculer les Résistances** : Calculateur de résistances

### 3. Affichage

```
Affichage
└── Configurer les Colonnes  (Ctrl+L)
```

**Actions principales** :
- **Configurer les Colonnes** : Choisir quelles colonnes afficher

### 4. ? (Aide)

```
?
├── Documentation            (F1)
├── Créer un Personnage      
├── Modifier un Personnage   
├── Supprimer un Personnage  
└── À Propos                 (Ctrl+I)
```

**Actions principales** :
- **Documentation** : Ouvre ce Wiki
- **Guides spécifiques** : Aide contextuelle
- **À Propos** : Informations sur l'application

---

## 🛠️ Barre d'Outils

La barre d'outils offre un **accès rapide** aux actions courantes :

| Bouton | Icône | Action | Raccourci |
|--------|-------|--------|-----------|
| **Nouveau** | ➕ | Créer un personnage | Ctrl+N |
| **Herald** | 🔍 | Recherche Eden Herald | Ctrl+H |
| **Armures** | 🛡️ | Gérer les armures | Ctrl+A |
| **Résistances** | 🧮 | Calculer résistances | Ctrl+R |
| **Paramètres** | ⚙️ | Ouvrir paramètres | Ctrl+P |
| **Colonnes** | 📋 | Configurer colonnes | Ctrl+L |

> 💡 **Astuce** : Survolez un bouton pour voir une info-bulle descriptive

---

## 📊 Liste des Personnages

La liste affiche tous vos personnages sous forme de **tableau**.

### Colonnes par Défaut

| Colonne | Description | Exemple |
|---------|-------------|---------|
| **Nom** | Nom du personnage | `Arthas` |
| **Classe** | Classe DAOC | `Armsman` |
| **Niveau** | Niveau du personnage | `50` |
| **Royaume** | Albion/Hibernia/Midgard | `Albion` |
| **Race** | Race du personnage | `Briton` |
| **Guilde** | Nom de la guilde | `Knights of Glory` |
| **RR** | Realm Rank | `RR5L3` |
| **Serveur** | Serveur de jeu | `Eden` |
| **Saison** | Saison (S1, S2, S3...) | `S3` |

### Colonnes Optionnelles

Vous pouvez afficher/masquer des colonnes via `Affichage` > `Configurer les Colonnes` :

- ☑️ **Stats** : Force, Constitution, Dextérité...
- ☑️ **Armures** : Sets d'armures configurés
- ☑️ **Notes** : Notes personnelles
- ☑️ **Dernière Modification** : Date de dernière édition

> 📚 **Pour en savoir plus** : [Configuration des Colonnes](Parametres-Colonnes)

### Actions sur la Liste

**Navigation** :
- ⬆️⬇️ **Flèches** : Se déplacer dans la liste
- 🖱️ **Clic** : Sélectionner un personnage
- 🖱️🖱️ **Double-clic** : Modifier le personnage
- **Ctrl+Clic** : Sélection multiple

**Tri** :
- Cliquez sur un **en-tête de colonne** pour trier
- Cliquez à nouveau pour **inverser l'ordre**

**Recherche** :
- Tapez directement pour **rechercher** dans la liste
- La sélection se déplace automatiquement

---

## 🖱️ Menu Contextuel

Le **clic-droit** sur un personnage ouvre un menu contextuel :

```
Clic-droit sur un personnage
├── Modifier                (Double-clic ou Entrée)
├── Renommer                (F2)
├── Dupliquer               (Ctrl+D)
├── Supprimer               (Suppr)
├── ──────────────────
├── Exporter vers JSON      
├── Exporter vers CSV       
├── ──────────────────
├── Copier le Nom           
└── Voir les Détails        
```

**Actions principales** :
- **Modifier** : Ouvrir la fenêtre d'édition
- **Renommer** : Changer le nom du personnage
- **Dupliquer** : Créer une copie
- **Supprimer** : Supprimer le personnage
- **Exporter** : Sauvegarder en JSON/CSV

> 📚 **Pour en savoir plus** : [Menu Contextuel](Menu-Contextuel)

---

## 📊 Barre d'État

La **barre d'état** en bas de la fenêtre affiche :

```
┌─────────────────────────────────────────────────────────┐
│ Personnages: 3 | Sauvegarde: Aujourd'hui 08:45 | Eden: ✅│
└─────────────────────────────────────────────────────────┘
```

**Informations affichées** :

| Info | Description | Exemple |
|------|-------------|---------|
| **Personnages** | Nombre total | `Personnages: 3` |
| **Sauvegarde** | Dernière sauvegarde auto | `Aujourd'hui 08:45` |
| **Eden** | État connexion Eden | `✅ Connecté` / `❌ Déconnecté` |

**États de sauvegarde** :
- ✅ **Aujourd'hui HH:MM** : Sauvegarde effectuée aujourd'hui
- ⚠️ **Hier** : Dernière sauvegarde datant d'hier
- ❌ **Jamais** : Aucune sauvegarde effectuée

> 💡 **Astuce** : Cliquez sur "Sauvegarde" pour ouvrir les paramètres de backup

---

## ⌨️ Raccourcis Clavier

Les raccourcis clavier vous permettent de **gagner du temps** :

### Gestion des Personnages

| Raccourci | Action |
|-----------|--------|
| **Ctrl+N** | Nouveau personnage |
| **Entrée** | Modifier le personnage sélectionné |
| **F2** | Renommer le personnage |
| **Ctrl+D** | Dupliquer le personnage |
| **Suppr** | Supprimer le(s) personnage(s) |

### Navigation

| Raccourci | Action |
|-----------|--------|
| **F5** | Actualiser la liste |
| **Ctrl+F** | Rechercher |
| **Ctrl+A** | Sélectionner tout |
| **Échap** | Désélectionner |

### Menus et Fenêtres

| Raccourci | Action |
|-----------|--------|
| **Ctrl+H** | Recherche Herald |
| **Ctrl+P** | Paramètres |
| **Ctrl+L** | Configurer colonnes |
| **F1** | Aide (Wiki) |
| **Alt+F4** | Quitter |

### Armurerie

| Raccourci | Action |
|-----------|--------|
| **Ctrl+A** | Gérer les armures |
| **Ctrl+R** | Calculer résistances |
| **Ctrl+I** | Import template |

> 📚 **Liste complète** : [Tous les Raccourcis Clavier](Raccourcis-Clavier)

---

## 🎯 Prochaines Étapes

Maintenant que vous connaissez l'interface, voici ce que vous pouvez faire :

### Débutant

1. ✅ **[Créer votre premier personnage](Creer-Personnage)**
2. ✅ **[Modifier un personnage](Modifier-Personnage)**
3. ✅ **[Configurer les colonnes](Parametres-Colonnes)**

### Intermédiaire

4. ✅ **[Importer depuis Eden](Import-Eden)**
5. ✅ **[Gérer les armures](Gestion-Armures)**
6. ✅ **[Configurer les sauvegardes](Parametres-Sauvegardes)**

### Avancé

7. ✅ **[Import de templates](Import-Template)**
8. ✅ **[Explorer la base d'items](Base-Items)**
9. ✅ **[Utiliser les filtres avancés](Filtres)**

---

## 💡 Astuces et Bonnes Pratiques

### Organisation

- ✅ **Utilisez les guildes** pour grouper vos personnages
- ✅ **Ajoutez des notes** pour mémoriser les rôles (tank, heal, etc.)
- ✅ **Triez par royaume** pour voir vos personnages par faction

### Sauvegardes

- ✅ **Activez les sauvegardes automatiques** (recommandé)
- ✅ **Exportez régulièrement** en JSON pour backup externe
- ✅ **Vérifiez la barre d'état** pour l'état des sauvegardes

### Performance

- ✅ **Masquez les colonnes inutiles** pour accélérer l'affichage
- ✅ **Utilisez les filtres** pour limiter la liste affichée
- ✅ **Actualisez (F5)** si la liste semble figée

---

## 🆘 Problèmes Courants

### La liste est vide

**Solution** :
1. Vérifiez le **dossier de personnages** dans `Paramètres` > `Général`
2. Cliquez sur **F5** pour actualiser
3. Créez votre **premier personnage** avec `Ctrl+N`

### Les colonnes sont trop étroites

**Solution** :
1. **Double-cliquez** sur le séparateur de colonnes pour auto-ajuster
2. OU configurez le **mode manuel** dans `Paramètres` > `Colonnes`

### Je ne trouve pas un personnage

**Solution** :
1. Tapez son nom pour **rechercher** automatiquement
2. OU triez par **nom** en cliquant sur l'en-tête de colonne
3. OU utilisez **Ctrl+F** pour recherche avancée

---

## 📚 Pages Connexes

- **[Guide de Démarrage](Demarrage)** - Démarrage rapide
- **[Créer un Personnage](Creer-Personnage)** - Guide création détaillé
- **[Modifier un Personnage](Modifier-Personnage)** - Guide édition
- **[Paramètres](Parametres)** - Configuration complète
- **[Raccourcis Clavier](Raccourcis-Clavier)** - Liste complète

---

🏠 [Retour à l'Accueil](Home)

**Dernière Mise à Jour** : 9 décembre 2025  
**Version** : 0.108

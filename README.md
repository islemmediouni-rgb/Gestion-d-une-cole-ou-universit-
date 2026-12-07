# Gestion d'une école

Application de bureau Windows Forms (C# / .NET 10) pour gérer une école :
étudiants, enseignants, classes, matières, salles, emploi du temps et notes.
Les données sont enregistrées dans une base **SQLite** avec **Entity Framework Core** (approche Code First).

Réalisé par : …  ·  Mini-projet Programmation avancée — 2026

## Fonctionnalités

- Écran d'accueil donnant accès à tous les modules
- CRUD (ajouter, modifier, supprimer, rechercher) : étudiants, enseignants, classes, matières, salles, séances, notes
- Inscription d'un étudiant dans une classe pour une année universitaire
- Emploi du temps par classe, avec détection des conflits (salle ou classe déjà occupée) et contrôle de la capacité des salles
- Saisie des notes par l'enseignant de la matière et calcul de la moyenne pondérée par les coefficients
- Règles de validation : champs obligatoires, unicité (matricule, email, numéro de salle…), suppressions protégées

## Technologies

| Élément | Version |
| --- | --- |
| .NET / C# | .NET 10 (LTS) |
| Interface | Windows Forms |
| Accès aux données | Entity Framework Core 10.0.11 |
| Base de données | SQLite (`ConsoleApp1/ecole.db`) |
| IDE | Visual Studio 2026 |

## Lancer le projet

1. Cloner le dépôt :
   `git clone https://github.com/islemmediouni-rgb/Gestion-d-une-cole-ou-universit-.git`
2. Ouvrir `ConsoleApp1.slnx` dans Visual Studio (charge de travail « Développement .NET Desktop »).
3. Appuyer sur **F5**. Les paquets NuGet sont restaurés automatiquement.

La base `ecole.db` est fournie avec des données d'exemple. Si elle est absente, elle est **créée automatiquement**
au premier lancement (migrations appliquées + données de départ).

## Structure

| Dossier | Rôle |
| --- | --- |
| `Models/` | Classes du diagramme de classes (Personne, Etudiant, Enseignant, Classe, Matiere, Note…) |
| `Data/` | `EcoleDbContext` (configuration EF Core) et `DbInitializer` (données de départ) |
| `Migrations/` | Migration `InitialCreate` générée par EF Core |
| `Services/` | Logique métier : un service CRUD par entité + règles de validation |
| `UI/` | Écrans Windows Forms (accueil + 7 écrans de gestion) |

## Faire évoluer la base

Dans la Console du Gestionnaire de package :

    Add-Migration NomDeLaMigration
    Update-Database

## Documentation

Le rapport (présentation, diagramme de classes, diagramme de cas d'utilisation) se trouve dans `docs/`.
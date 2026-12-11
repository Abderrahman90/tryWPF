<div align="center">

<img src="WpfApp1/WPF%20blue.png" alt="Logo WPF" width="110"/>

# tryWPF

**Petit projet d'apprentissage C# / WPF : formulaire de saisie avec styles XAML personnalisés.**

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?style=for-the-badge&logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-XAML-0C54C2?style=for-the-badge&logo=windows&logoColor=white)
![Platform](https://img.shields.io/badge/Windows-only-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
[![License: MIT](https://img.shields.io/badge/Licence-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## Sommaire

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Prérequis](#prérequis)
- [Installation et lancement](#installation-et-lancement)
- [Structure du projet](#structure-du-projet)
- [Notions abordées](#notions-abordées)
- [Mémo : méthode statique ou méthode d'instance](#mémo--méthode-statique-ou-méthode-dinstance)
- [Licence](#licence)

---

## Aperçu

![Capture de l'application](https://github.com/user-attachments/assets/aa9bb900-52fa-4892-9043-e69d193c1580)

La fenêtre **« Gestion WPF »** propose deux champs texte, une liste déroulante et un bouton d'envoi.

## Fonctionnalités

- Deux champs de saisie (`Input A`, `Input B`) aux **coins arrondis**, grâce à un `ControlTemplate` personnalisé
- Une **liste déroulante** (`Input C`) pour choisir un système d'exploitation : Windows, Linux, macOS, iOS, Android
- Un bouton **« Envoyer ! »** qui affiche un message de confirmation
- Une **icône de fenêtre** personnalisée, embarquée comme ressource

## Prérequis

| Outil | Version |
|-------|---------|
| Windows | 10 ou 11 |
| [.NET SDK](https://dotnet.microsoft.com/download/dotnet/8.0) | 8.0 ou plus |
| Visual Studio (optionnel) | 2022, avec la charge de travail *Développement .NET Desktop* |

## Installation et lancement

```bash
git clone https://github.com/Abderrahman90/tryWPF.git
cd tryWPF
dotnet run --project WpfApp1
```

Avec Visual Studio : ouvrir `WpfApp1.sln`, puis appuyer sur **F5**.

## Structure du projet

```
tryWPF/
├── WpfApp1.sln              # Solution Visual Studio
└── WpfApp1/
    ├── App.xaml(.cs)        # Point d'entrée de l'application
    ├── MainWindow.xaml      # Interface : styles, champs, ComboBox, bouton
    ├── MainWindow.xaml.cs   # Code-behind : gestion du clic
    ├── WPF blue.png         # Icône de la fenêtre
    └── WpfApp1.csproj       # Projet .NET 8 (net8.0-windows)
```

## Notions abordées

| Notion | Où la trouver |
|--------|---------------|
| Mise en page avec `StackPanel` et `DockPanel` | `MainWindow.xaml` |
| `Style` global appliqué à tous les `TextBox` | `Window.Resources` |
| `ControlTemplate` avec `Border` et `CornerRadius` | `Window.Resources` |
| `TemplateBinding` pour garder une propriété personnalisable | `Background` du `TextBox` |
| Gestion d'événements (`Click`) dans le code-behind | `MainWindow.xaml.cs` |
| Ressource image embarquée dans l'exécutable | `WpfApp1.csproj` |

---

## Mémo : méthode statique ou méthode d'instance

Rendre une méthode **statique** ou passer par une **instance** pour appeler une méthode non statique a des effets sur la conception du code, les performances et la flexibilité.

```csharp
public class Calculatrice
{
    private int _total;                                     // état propre à chaque instance

    public static int Additionner(int a, int b) => a + b;   // statique : aucun état nécessaire

    public void Ajouter(int valeur) => _total += valeur;    // d'instance : modifie l'état de l'objet
}

int somme = Calculatrice.Additionner(2, 3);   // appel direct sur la classe

var calc = new Calculatrice();                // création d'une instance
calc.Ajouter(5);                              // appel sur l'objet
```

| | Méthode statique (`static`) | Méthode d'instance |
|---|---|---|
| **Appel** | Directement sur la classe | Sur un objet créé avec `new` |
| **Accès aux données** | Membres statiques seulement | Membres statiques et membres d'instance |
| **Usage typique** | Utilitaires, calculs, services partagés | Objets qui ont un état propre |
| **Avantages** | Appel simple, légèrement plus rapide | Encapsulation, héritage, polymorphisme |
| **Inconvénients** | Peu flexible, difficile à simuler (mock) dans les tests unitaires | Instance à créer, état à gérer |

<details>
<summary><b>Explication détaillée</b></summary>

### 1. Méthode statique

**Caractéristiques**
- **Accès direct sans instance** : la méthode est liée à la classe elle-même et s'appelle sans créer d'objet.
- **Partage des données** : elle ne peut pas accéder aux membres d'instance, seulement aux données statiques de la classe.
- **Usage typique** : utilitaires ou opérations qui ne dépendent pas de l'état d'un objet (calculs mathématiques, services partagés).

**Avantages**
- **Simplicité** : pas besoin de créer une instance pour l'appeler.
- **Performance** : l'appel est légèrement plus rapide, puisqu'il ne passe par aucun objet.
- **Conception cohérente** : adaptée aux utilitaires et aux services globaux sans état.

**Inconvénients**
- **Manque de flexibilité** : pas d'accès aux données d'instance.
- **Tests unitaires plus difficiles** : surtout quand la méthode est fortement couplée au reste du code.

### 2. Méthode d'instance (non statique)

**Caractéristiques**
- **Accès via une instance** : il faut créer un objet avant d'appeler la méthode, qui peut alors lire et modifier l'état interne de cet objet.
- **Encapsulation et flexibilité** : chaque objet a son propre état.

**Avantages**
- **Accès à l'état de l'objet** : lecture et modification des données propres à l'instance.
- **Flexibilité** : chaque objet peut conserver un état différent.
- **Extensibilité** : compatible avec l'héritage et le polymorphisme.

**Inconvénients**
- **Instance nécessaire** : créer des objets coûte de la mémoire et du temps, surtout s'ils sont nombreux.
- **Complexité accrue** : gérer l'état des objets complique le code et les tests unitaires.

</details>

---

## Licence

Ce projet est distribué sous licence **MIT**. Voir le fichier [LICENSE](LICENSE).

---

<div align="center">

Réalisé par **[Abderrahman90](https://github.com/Abderrahman90)**

</div>

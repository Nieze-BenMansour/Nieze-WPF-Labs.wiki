# TP .NET/WPF - Data Binding avec WPF

## Objectifs
- Apprendre à implémenter différents modes de *data binding* en WPF.
- Configurer un `DataContext` pour lier les données entre la vue et le modèle.
- Utiliser `INotifyPropertyChanged` pour actualiser automatiquement les données dans la vue.
- Gérer des données dynamiques avec `ObservableCollection`.
- Utiliser `ObservableObject` et `TaskNotifier` pour des interactions asynchrones.

## Étapes du TP

### 1. Création du projet
**Instructions** : Créez un nouveau projet WPF nommé `Wpf.Day1.Lab2`. Organisez le projet avec les dossiers suivants :
- `Models` : pour les classes de données.
- `ViewModels` : pour la logique de gestion de données.
- `Views` : pour les fichiers XAML (interfaces).

### 2. Configuration de la classe Product
**Instructions** :
Dans `Models`, créez une classe `Product` avec les propriétés suivantes : `Name`, `Quantity`, et `Price`.

**Exemple de Code** :

```csharp
using System.ComponentModel;

public class Product
{
    private string name;
    // ...
    // ...

    public string Name
    {
        get => name;
        set
        {
            name = value;
        }
    }

    public int Quantity
    {
        // ...
    }

    public decimal Price
    {
        // ...
    }
}
```

### 3. Création de InventoryViewModel avec ObservableCollection
**Instructions** :
1. Dans `ViewModels`, créez une classe `InventoryViewModel` qui hérite de la classe `ObservableCollection<Product>`.
2. Configurez `InventoryViewModel` comme `DataContext` dans la vue principale (`MainWindow.xaml.cs`).

**Exemple de Code** :

```csharp
using System.Collections.ObjectModel;
using Wpf.Day1.Lab2.Models;

public class InventoryViewModel : ObservableCollection<Product>
{
    public InventoryViewModel()
    {
        Add(new Product { Name = "Produit 1", Price = 150, Quantity = 5 });
        Add(new Product { Name = "Produit 2", Price = 250, Quantity = 20 });
        Add(new Product { Name = "Produit 3", Price = 350, Quantity = 35 });
    }
}
```

Dans `MainWindow.xaml.cs` :

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        DataContext = new InventoryViewModel();
    }
}
```

### 4. Liaison de données avec TwoWay et OneWay
**Instructions** :
1. Dans `MainWindow.xaml`, créez une interface pour afficher et modifier la liste des produits.
2. Utilisez `TwoWay` binding pour permettre à l’utilisateur de modifier les informations d’un produit directement depuis l’interface.
3. Utilisez `OneWay` binding pour afficher des informations calculées comme le `TotalInventoryValue` (valeur totale de l’inventaire).

**Exemple de XAML** :

```xml
<Window x:Class="Wpf.Day1.Lab2.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:Wpf.Day1.Lab2"
        xmlns:localvm="clr-namespace:Wpf.Day1.Lab2.ViewModels"
        mc:Ignorable="d"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <ListView>
            <ListView.ItemsSource>
                <localvm:InventoryViewModel/>
            </ListView.ItemsSource>
            <ListView.View>
                <GridView>
                    <GridViewColumn Header="Name" DisplayMemberBinding="{Binding Name}" />
                    <!-- ... Quantity ... -->
                    <!-- ... Price ... -->
                </GridView>
            </ListView.View>
        </ListView>

    </Grid>
</Window>

```

**Test** :
- Lancer l'application et il faut avoir la liste des 3 produits qui s'affiche.

### 5. Implémentation de `INotifyPropertyChanged` avec `TwoWay` Data Binding

#### Objectifs de la Tâche
- Permettre la création d'un nouveau produit via des contrôles de saisie liés en `TwoWay` data binding.
- Utiliser `ObservableCollection<Product>` pour gérer dynamiquement la liste des produits et observer les modifications en temps réel.

#### Étapes

1. **Mise en Place de la Classe `Product` avec `INotifyPropertyChanged`**

   Implémentons `INotifyPropertyChanged` dans `Product` pour que toute modification d’une propriété soit notifiée automatiquement, et que l'interface soit actualisée en conséquence.

   ```csharp
   using System.ComponentModel;
   using System.Runtime.CompilerServices;

   namespace Wpf.Day1.Lab2.Models
   {
       public class Product : INotifyPropertyChanged
       {
           private string name;
           private int quantity;
           private decimal price;

           public string Name
           {
               get => name;
               set
               {
                   if (name != value)
                   {
                       name = value;
                       OnPropertyChanged();
                   }
               }
           }

           public int Quantity
           {
               get => quantity;
               set
               {
                   if (quantity != value)
                   {
                       quantity = value;
                       OnPropertyChanged();
                   }
               }
           }

           public decimal Price
           {
               get => price;
               set
               {
                   if (price != value)
                   {
                       price = value;
                       OnPropertyChanged();
                   }
               }
           }

           public event PropertyChangedEventHandler PropertyChanged;
           protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
           {
               PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
           }
       }
   }
   ```

2. **Mise à Jour du `InventoryViewModel`**

   Ajoutons une propriété `NewProduct` dans `InventoryViewModel` pour permettre le binding des champs de saisie à un nouveau produit. Nous utiliserons `ObservableCollection<Product>` pour la collection de produits existants.

```csharp
namespace Wpf.Day1.Lab2.ViewModels;

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using Wpf.Day1.Lab2.Models;

public class InventoryViewModel : ObservableCollection<Product>, INotifyPropertyChanged
{
    private Product newProduct;

    public Product NewProduct
    {
        get => newProduct;
        set
        {
            if (newProduct != value)
            {
                newProduct = value;
                OnPropertyChanged();
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    public InventoryViewModel()
    {
        Add(new Product { Name = "Produit 1", Price = 150, Quantity = 5 });
        Add(new Product { Name = "Produit 2", Price = 250, Quantity = 20 });
        Add(new Product { Name = "Produit 3", Price = 350, Quantity = 35 });
    }

    public void AddNewProduct()
    {
        Add(new Product
        {
            Name = NewProduct.Name,
            Quantity = NewProduct.Quantity,
            Price = NewProduct.Price
        });

        // Réinitialisation de NewProduct pour la prochaine entrée
        NewProduct = new Product();
    }
}

   ```

3. **Conception de l'Interface Utilisateur avec `TwoWay` Binding**

   Dans `MainWindow.xaml`, configurons des champs de saisie pour ajouter un produit, liés en `TwoWay` data binding à `NewProduct`. Un bouton permettra de déclencher l'ajout du produit dans la collection.

```xml
<Window x:Class="Wpf.Day1.Lab2.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:Wpf.Day1.Lab2"
        xmlns:localvm="clr-namespace:Wpf.Day1.Lab2.ViewModels"
        mc:Ignorable="d"
        Title="MainWindow" Height="400" Width="525">
    <Grid>
        <ListView x:Name="ProductListView">
            <ListView.ItemsSource>
                <localvm:InventoryViewModel/>
            </ListView.ItemsSource>
            <ListView.View>
                <GridView>
                    <GridViewColumn Header="Name" DisplayMemberBinding="{Binding Name}" />
                    <GridViewColumn Header="Quantity" DisplayMemberBinding="{Binding Quantity}" />
                    <GridViewColumn Header="Price" DisplayMemberBinding="{Binding Price}" />

                </GridView>
            </ListView.View>
        </ListView>

        <!-- Formulaire d'ajout de produit -->
        <StackPanel Orientation="Horizontal" Margin="0,308,0,0">
            <TextBox Width="120" Text="{Binding Path= NewProduct.Name, Mode=TwoWay}"  />
            <TextBox Width="80" Text="{Binding Path= NewProduct.Quantity, Mode=TwoWay}"  />
            <TextBox Width="80" Text="{Binding Path= NewProduct.Price, Mode=TwoWay}"  />
            <Button Content="Add Product" Click="AddProduct_Click" />
        </StackPanel>
    </Grid>
</Window>
```

4. **Gestion du Click pour Ajouter un Produit**

   Dans `MainWindow.xaml.cs`, nous ajoutons le code pour gérer l’événement `Click` du bouton "Add Product". Cela va appeler la méthode `AddNewProduct` de `InventoryViewModel`.

   ```csharp
   using System.Windows;
using Wpf.Day1.Lab2.Models;
using Wpf.Day1.Lab2.ViewModels;

namespace Wpf.Day1.Lab2
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public InventoryViewModel ViewModel { get; set; }

        public MainWindow()
        {
            InitializeComponent();
            ViewModel = new InventoryViewModel();
            ViewModel.NewProduct = new Product();
            DataContext = ViewModel;
        }

        private void AddProduct_Click(object sender, RoutedEventArgs e)
        {
            ViewModel.AddNewProduct();
            ProductListView.ItemsSource = ViewModel;
        }
    }
}
   ```

---

### Test
Lancez l'application et rajouter un nouveau produit.

## Remplacer `INotifyPropertyChanged` par `ObservableObject`

Nous allons utiliser `ObservableObject` du package `CommunityToolkit.Mvvm` pour simplifier le code de `Product`. Cette classe remplace l'interface `INotifyPropertyChanged` en nous permettant de définir des propriétés avec notification de changement de manière beaucoup plus concise.

### 6. Installer le package NuGet CommunityToolkit.Mvvm
**Instructions** : 
- Installez le package `CommunityToolkit.Mvvm` via NuGet dans votre projet. Vous pouvez le faire via la Console du Gestionnaire de Packages NuGet en utilisant la commande suivante :

```PowerShell
Install-Package CommunityToolkit.Mvvm
```

### 7. Mise à jour de la classe Product avec ObservableObject

**Instructions** :
1. Importez le namespace `CommunityToolkit.Mvvm.ComponentModel`.
2. Modifiez `Product` pour qu'elle hérite de `ObservableObject` à la place de l'implémentation manuelle de `INotifyPropertyChanged`.
3. Remplacez les propriétés en utilisant l'attribut `[ObservableProperty]` pour générer automatiquement le code de notification de changement.

**Nouveau code pour `Product`** :

```csharp
using CommunityToolkit.Mvvm.ComponentModel;

public class Product : ObservableObject
{
    [ObservableProperty]
    private string name;

    [ObservableProperty]
    private int quantity;

    [ObservableProperty]
    private decimal price;
}
```

### Explication
L'attribut `[ObservableProperty]` permet de générer automatiquement la notification de changement de propriété sans avoir à écrire explicitement le code dans `OnPropertyChanged`. Le code est simplifié et plus lisible.

### 8. Mise à jour de InventoryViewModel

`InventoryViewModel` peut également bénéficier de `ObservableObject` pour la propriété `IsLoading`.

**Code mis à jour pour `InventoryViewModel`** :

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using System.Collections.ObjectModel;
using System.Threading.Tasks;

public class InventoryViewModel : ObservableObject
{
    [ObservableProperty]
    private bool isLoading;

    public ObservableCollection<Product> Products { get; set; } = new ObservableCollection<Product>();

    public void AddProduct(Product product)
    {
        Products.Add(product);
    }

    public void RemoveProduct(Product product)
    {
        Products.Remove(product);
    }

    public async Task LoadProductsAsync()
    {
        IsLoading = true;
        await Task.Delay(2000); // Simule le chargement
        IsLoading = false;
    }
}
```

### Tests

**Instructions** : 
- Vérifiez que la mise à jour des propriétés `Name`, `Quantity`, et `Price` de `Product` et la propriété `IsLoading` de `InventoryViewModel` fonctionnent comme prévu dans l’interface. Les propriétés devraient automatiquement notifier les changements.

**Explications** : 
En utilisant `ObservableObject` de `CommunityToolkit.Mvvm`, le code est plus concis et facile à maintenir. Vous n'avez plus besoin d'implémenter manuellement `INotifyPropertyChanged`, ce qui rend la gestion des données dans WPF beaucoup plus propre et rapide.

---

## DataTemplate pour l’affichage des `Product` dans MainWindow.xaml

Voici comment configurer un `DataTemplate` pour embellir l'affichage des objets `Product` dans un contrôle `ListView`.

Dans le fichier `MainWindow.xaml`, vous pouvez ajouter le `DataTemplate` directement dans la définition du `ListView` pour définir la présentation de chaque élément de la liste.

```xml
<ListView ItemsSource="{Binding Products}" Margin="10">
    <ListView.ItemTemplate>
        <DataTemplate>
            <Border BorderBrush="Gray" BorderThickness="1" CornerRadius="5" Padding="10" Margin="5">
                <StackPanel Orientation="Horizontal">
                    <StackPanel Width="200">
                        <TextBlock Text="{Binding Name}" FontWeight="Bold" FontSize="16" />
                        <TextBlock Text="Quantité:" FontWeight="SemiBold" />
                        <TextBlock Text="{Binding Quantity}" Margin="0,0,0,5"/>
                        <TextBlock Text="Prix:" FontWeight="SemiBold" />
                        <TextBlock Text="{Binding Price, StringFormat=C}" />
                    </StackPanel>
                    <Button Content="Modifier" Margin="10,0,0,0"/>
                    <Button Content="Supprimer" Margin="10,0,0,0"/>
                </StackPanel>
            </Border>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

### Explication des éléments du DataTemplate

- **`Border`** : Ajoute un contour autour de chaque produit avec une couleur de bordure `Gray`, un arrondi léger (`CornerRadius="5"`) et une marge pour espacer les éléments.
- **`StackPanel (Horizontal)`** : Contient les informations du produit et les boutons dans une seule ligne.
  - **`StackPanel (Vertical)`** : Organise les informations de chaque produit (`Name`, `Quantity`, `Price`) dans un format vertical et lisible.
  - **`TextBlock`** : Affiche les propriétés du produit, avec un texte en gras pour le nom du produit et des sous-titres pour la quantité et le prix.
- **`Button`** : Les boutons « Modifier » et « Supprimer » sont placés à droite pour offrir des actions sur chaque produit.

Ce `DataTemplate` rend l'affichage des produits plus agréable visuellement, en facilitant la lecture et la gestion des informations.
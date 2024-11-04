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

### 4. Liaison de données avec DataContext

**Instructions** :

1. Dans `MainWindow.cs.xaml`, rajouter l'affectation du DataContext par 'InventoryViewModel'.

**Exemple de CSharp** 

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
2. Dans `MainWindow.xaml`, créez une interface pour afficher et modifier la liste des produits.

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
            <!-- ... Quantity ... -->
            <!-- ... Price ... -->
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

public partial class Product : ObservableObject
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

Pour intégrer `TaskNotifier` pour la gestion d'une barre de progression dans votre projet WPF, nous allons ajouter un mécanisme permettant de notifier l'interface utilisateur de l'état d'une tâche asynchrone, ce qui permettra de mettre à jour une barre de progression. Voici comment procéder : 

Voici la tâche mise à jour pour votre projet WPF, intégrant les derniers ajustements que vous avez mentionnés, y compris la configuration de la `MainWindow` et de la `ProductListWindow`.

### 8. Afficher la liste des produits avec DataTemplates dans une nouvelle fenêtre

**Instructions** : 

1. **Créer une nouvelle fenêtre `ProductListWindow.xaml` sous le dossier `Views`.**
   
   - **Fichier** : `ProductListWindow.xaml`

   ```xml
   <Window x:Class="Wpf.Day1.Lab2.Views.ProductListWindow"
           xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
           xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
           Title="Product List" Height="300" Width="400"
           Background="#1E1E1E">
       <Window.Resources>
           <DropShadowEffect x:Key="DropShadowEffect" Color="#FF000000" Direction="315" ShadowDepth="5" BlurRadius="8" Opacity="0.5"/>
       </Window.Resources>
       <Grid>
           <ListBox ItemsSource="{Binding}" Background="#2D2D2D" BorderBrush="#444444" BorderThickness="1">
               <ListBox.ItemTemplate>
                   <DataTemplate>
                       <Border Background="#2D2D2D" Margin="5" CornerRadius="5" 
                               Effect="{StaticResource DropShadowEffect}">
                           <StackPanel Orientation="Horizontal" Margin="5">
                               <TextBlock Text="{Binding Name}" Width="100" Margin="5" VerticalAlignment="Center"
                                          Foreground="White" FontWeight="Bold" FontSize="16" FontFamily="Calibri"/>
                               <TextBlock Text="{Binding Quantity}" Width="50" Margin="5" VerticalAlignment="Center"
                                          Foreground="White" FontWeight="Bold" FontSize="16" FontFamily="Calibri"/>
                               <TextBlock Text="{Binding Price}" Width="50" Margin="5" VerticalAlignment="Center"
                                          Foreground="White" FontWeight="Bold" FontSize="16" FontFamily="Calibri"/>
                               <TextBlock Text="{Binding Total}" Width="80" Margin="5" VerticalAlignment="Center"
                                          Foreground="White" FontWeight="Bold" FontSize="16" FontFamily="Calibri"/>
                           </StackPanel>
                       </Border>
                   </DataTemplate>
               </ListBox.ItemTemplate>
           </ListBox>
       </Grid>
   </Window>
   ```

2. **Modifier `InventoryViewModel` pour ajouter une propriété `Total`.**

   Vous devez ajouter une propriété `Total` qui calcule le total (Quantité * Prix) des produits dans votre `Product` model ou dans le `InventoryViewModel`.

   - **Modification dans le modèle `Product.cs`** :

   ```csharp
   public class Product
   {
       public string Name { get; set; }
       public int Quantity { get; set; }
       public decimal Price { get; set; }

       // Propriété pour le total
       public decimal Total => Quantity * Price;
   }
   ```

3. **Modifier `MainWindow.xaml` pour inclure un bouton qui ouvre `ProductListWindow`.**

   - **Fichier** : `MainWindow.xaml`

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
               <TextBox Width="120" Text="{Binding Path=NewProduct.Name, Mode=TwoWay}" />
               <TextBox Width="80" Text="{Binding Path=NewProduct.Quantity, Mode=TwoWay}" />
               <TextBox Width="80" Text="{Binding Path=NewProduct.Price, Mode=TwoWay}" />
               <Button Content="Add Product" Click="AddProduct_Click" />
           </StackPanel>
           <Button Content="Full View Dark Mode" HorizontalAlignment="Left" Margin="0,283,0,0" VerticalAlignment="Top" Click="ShowProductList_Click" Width="131"/>
       </Grid>
   </Window>
   ```

4. **Créer l’événement `ShowProductList_Click` dans `MainWindow.xaml.cs`.**

   - **Fichier** : `MainWindow.xaml.cs`

   ```csharp
   private void ShowProductList_Click(object sender, RoutedEventArgs e)
   {
       var productListWindow = new ProductListWindow();
       productListWindow.DataContext = ProductListView.ItemsSource; // Lier la source de données
       productListWindow.Show();
   }
   ```

### Résumé des modifications :
- Création d'une nouvelle fenêtre pour afficher la liste des produits en utilisant un `DataTemplate`.
- Ajout d'une propriété `Total` dans le modèle `Product`.
- Intégration d'un bouton dans `MainWindow` pour ouvrir la nouvelle fenêtre.
- Association des données de `ProductListView` à `ProductListWindow`.
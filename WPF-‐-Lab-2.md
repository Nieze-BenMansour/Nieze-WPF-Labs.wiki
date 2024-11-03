# TP .NET/WPF - Data Binding avec WPF

## Objectifs
- Apprendre à implémenter différents modes de *data binding* en WPF.
- Configurer un `DataContext` pour lier les données entre la vue et le modèle.
- Utiliser `INotifyPropertyChanged` pour actualiser automatiquement les données dans la vue.
- Gérer des données dynamiques avec `ObservableCollection`.
- Utiliser `ObservableObject` et `TaskNotifier` pour des interactions asynchrones.

## Étapes du TP

### 1. Création du projet
**Instructions** : Créez un nouveau projet WPF nommé `InventoryManager`. Organisez le projet avec les dossiers suivants :
- `Models` : pour les classes de données.
- `ViewModels` : pour la logique de gestion de données.
- `Views` : pour les fichiers XAML (interfaces).

### 2. Configuration de la classe Product avec INotifyPropertyChanged
**Instructions** :
1. Dans `Models`, créez une classe `Product` avec les propriétés suivantes : `Name`, `Quantity`, et `Price`.
2. Implémentez l'interface `INotifyPropertyChanged` dans cette classe pour permettre la mise à jour automatique des données dans la vue.

**Exemple de Code** :

```csharp
using System.ComponentModel;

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
            name = value;
            OnPropertyChanged(nameof(Name));
        }
    }

    public int Quantity
    {
        get => quantity;
        set
        {
            quantity = value;
            OnPropertyChanged(nameof(Quantity));
        }
    }

    public decimal Price
    {
        get => price;
        set
        {
            price = value;
            OnPropertyChanged(nameof(Price));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

**Test** :
- Créez une instance de `Product` et modifiez ses propriétés. Vérifiez que le changement est bien détecté par `PropertyChanged` (ajoutez un `Console.WriteLine` dans `OnPropertyChanged` pour le valider).

### 3. Création de InventoryViewModel avec ObservableCollection
**Instructions** :
1. Dans `ViewModels`, créez une classe `InventoryViewModel` qui contient une `ObservableCollection<Product>`.
2. Ajoutez des méthodes pour ajouter, modifier et supprimer des produits.
3. Configurez `InventoryViewModel` comme `DataContext` dans la vue principale (`MainWindow.xaml.cs`).

**Exemple de Code** :

```csharp
using System.Collections.ObjectModel;

public class InventoryViewModel
{
    public ObservableCollection<Product> Products { get; set; } = new ObservableCollection<Product>();

    public void AddProduct(Product product)
    {
        Products.Add(product);
    }

    public void RemoveProduct(Product product)
    {
        Products.Remove(product);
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

**Test** :
- Ajoutez un produit à `Products` dans `InventoryViewModel` et vérifiez que l’interface se met à jour automatiquement.

### 4. Liaison de données avec TwoWay et OneWay
**Instructions** :
1. Dans `MainWindow.xaml`, créez une interface pour afficher et modifier la liste des produits.
2. Utilisez `TwoWay` binding pour permettre à l’utilisateur de modifier les informations d’un produit directement depuis l’interface.
3. Utilisez `OneWay` binding pour afficher des informations calculées comme le `TotalInventoryValue` (valeur totale de l’inventaire).

**Exemple de XAML** :

```xml
<Window x:Class="InventoryManager.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Inventory Manager" Height="350" Width="525">
    <Grid>
        <ListView ItemsSource="{Binding Products}">
            <ListView.View>
                <GridView>
                    <GridViewColumn Header="Name" DisplayMemberBinding="{Binding Name}" />
                    <GridViewColumn Header="Quantity" DisplayMemberBinding="{Binding Quantity}" />
                    <GridViewColumn Header="Price" DisplayMemberBinding="{Binding Price}" />
                </GridView>
            </ListView.View>
        </ListView>

        <TextBox Text="{Binding SelectedProduct.Name, Mode=TwoWay}" />
        <TextBox Text="{Binding SelectedProduct.Quantity, Mode=TwoWay}" />
        <TextBox Text="{Binding SelectedProduct.Price, Mode=TwoWay}" />
        
        <TextBlock Text="{Binding TotalInventoryValue, Mode=OneWay}" />
    </Grid>
</Window>
```

**Test** :
- Essayez de modifier les valeurs dans les champs `TextBox` et vérifiez que la collection `Products` est mise à jour.
- Vérifiez que `TotalInventoryValue` se met à jour automatiquement.

### 5. Utilisation de TaskNotifier pour la gestion asynchrone
**Instructions** :
1. Implémentez `TaskNotifier` pour notifier la vue d’une tâche asynchrone, comme le chargement des données.
2. Ajoutez une propriété `IsLoading` dans `InventoryViewModel` qui utilisera un `TaskNotifier` pour indiquer si les données sont en cours de chargement.
3. Configurez le binding pour afficher un indicateur de chargement lorsque `IsLoading` est actif.

**Exemple de Code** :

```csharp
public class InventoryViewModel : ObservableObject
{
    private bool isLoading;
    public bool IsLoading
    {
        get => isLoading;
        set
        {
            isLoading = value;
            OnPropertyChanged(nameof(IsLoading));
        }
    }

    public async Task LoadProductsAsync()
    {
        IsLoading = true;
        await Task.Delay(2000); // Simule le chargement
        IsLoading = false;
    }
}
```

**Exemple de XAML pour l'indicateur de chargement** :

```xml
<ProgressBar IsIndeterminate="True" Visibility="{Binding IsLoading, Converter={StaticResource BooleanToVisibilityConverter}}" />
```

**Test** :
- Appelez `LoadProductsAsync` depuis `MainWindow` et vérifiez que l'indicateur de chargement s’affiche pendant la durée de la tâche asynchrone.

--- 

Voici comment ajouter l'utilisation de `ObservableObject` pour simplifier le code et remplacer l'interface `INotifyPropertyChanged`, en utilisant le package `CommunityToolkit.Mvvm`.

---

## Remplacer `INotifyPropertyChanged` par `ObservableObject`

Nous allons utiliser `ObservableObject` du package `CommunityToolkit.Mvvm` pour simplifier le code de `Product`. Cette classe remplace l'interface `INotifyPropertyChanged` en nous permettant de définir des propriétés avec notification de changement de manière beaucoup plus concise.

### 1. Installer le package NuGet CommunityToolkit.Mvvm
**Instructions** : 
- Installez le package `CommunityToolkit.Mvvm` via NuGet dans votre projet. Vous pouvez le faire via la Console du Gestionnaire de Packages NuGet en utilisant la commande suivante :

```PowerShell
Install-Package CommunityToolkit.Mvvm
```

### 2. Mise à jour de la classe Product avec ObservableObject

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

### 3. Mise à jour de InventoryViewModel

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

---

En utilisant `ObservableObject` de `CommunityToolkit.Mvvm`, le code est plus concis et facile à maintenir. Vous n'avez plus besoin d'implémenter manuellement `INotifyPropertyChanged`, ce qui rend la gestion des données dans WPF beaucoup plus propre et rapide.

---

### DataTemplate pour l’affichage des `Product` dans MainWindow.xaml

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
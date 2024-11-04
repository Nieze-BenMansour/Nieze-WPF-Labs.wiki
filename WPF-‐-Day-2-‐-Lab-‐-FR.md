# Étape 1 : Créer un nouveau projet WPF

1. Ouvrez Visual Studio.
2. Créez un nouveau projet WPF App (.NET Core).
3. Nommez le projet **WPF.Labs.Lab3**.

# Étape 2 : Modifier MainWindow.xaml

## Description
Remplacez le code XAML existant dans `MainWindow.xaml` par le code suivant pour créer la mise en page de base de la fenêtre.

### Code

```xml
<Window x:Class="WPF.Labs.Lab3.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:WPF.Labs.Lab3"
        mc:Ignorable="d"
        Title="MainWindow" Height="431" Width="625">
    <DockPanel>
        <!-- Boutons de menu alignés au centre -->
        <DockPanel DockPanel.Dock="Top" Background="LightBlue">
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
                <Button Content="Accueil" Margin="5" Padding="10"/>
                <Button Content="Profil" Margin="5" Padding="10"/>
                <Button Content="Paramètres" Margin="5" Padding="10"/>
                <Button Content="Aide" Margin="5" Padding="10"/>
            </StackPanel>
        </DockPanel>
    </DockPanel>
</Window>
```

✅ Exécutez l'application et observez comment les boutons s'étendent horizontalement et sont alignés au centre dans le DockPanel supérieur.

# Étape 3 : Ajouter les mentions de droits d’auteur

## Description
Ajoutez des éléments de droits d’auteur à côté des boutons de menu centrés dans le DockPanel.

### Code

```xml
<!-- Droits d’auteur -->
<TextBlock DockPanel.Dock="Bottom" Background="LightYellow" HorizontalAlignment="Left" Padding="5">
    <Run Text="Copyright © "/>
    <Run Text="2024"/>
    <Run Text=" Votre Nom de Société. Tous droits réservés."/>
</TextBlock>
```

✅ Le résultat devrait ressembler à ceci :

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/1a77e3bd-4691-41d1-904a-ec8bd4252631)

# Étape 4 : Ajouter des éléments Canvas

## Description
Ajoutez le contenu des éléments Canvas à côté des zones de texte des droits d’auteur.

### Code

```xml
<!-- Éléments Canvas -->
<StackPanel x:Name="canvasContainer" DockPanel.Dock="Left" Background="Lavender">
    <!-- Premier carré Canvas -->
    <Canvas x:Name="firstCanvas" Width="100" Height="100" Background="Red" Margin="5">
        <Rectangle Width="100" Height="100" Fill="Blue"/>
    </Canvas>
    <!-- Canvas cercle -->
    <Canvas x:Name="circleCanvas" Width="100" Height="100" Background="Green" Margin="5">
        <Ellipse Width="100" Height="100" Fill="Yellow"/>
    </Canvas>
    <!-- Deuxième carré Canvas -->
    <Canvas x:Name="secondCanvas" Width="100" Height="100" Background="Orange" Margin="5">
        <Rectangle Width="100" Height="100" Fill="Purple"/>
    </Canvas>
</StackPanel>
```

✅ Le résultat devrait ressembler à ceci :

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/733e5e8d-7b9b-489e-91b7-bce3c8a95253)

# Étape 5 : Ajouter des boutons réactifs

## Description
Créez un DockPanel principal et ajoutez-y des boutons horizontaux.

### Code

```xml
<DockPanel Background="Bisque">
    <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" HorizontalAlignment="Stretch">
        <!-- Grille pour les boutons -->
        <WrapPanel HorizontalAlignment="Center" VerticalAlignment="Top">
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton1"/>
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton2"/>
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton3"/>
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton4"/>
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton5"/>
            <Button Height="30px" Margin="10,10,10,10" Content="Bouton6"/>
        </WrapPanel>
    </StackPanel>
</DockPanel>
```

✅ Le résultat devrait ressembler à ceci :

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/d76f69a8-6d97-465f-aff8-0b0bbef65fce)

# Étape 6 : Formulaire de saisie avec une grille

## Description
Ajoutez une grille qui contiendra un formulaire, comprenant deux zones de texte et une liste déroulante.

### Code

```xml
<!-- Grille de formulaire avec liaisons -->
<Grid Background="LightGreen" Margin="10">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
    <!-- Entrées de formulaire avec liaisons -->
    <TextBlock Grid.Row="0" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Nom:</TextBlock>
    <TextBox Grid.Row="0" Grid.Column="1" Margin="5" />
    <TextBlock Grid.Row="1" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Âge:</TextBlock>
    <TextBox Grid.Row="1" Grid.Column="1" Margin="5"  />
    <TextBlock Grid.Row="2" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold" >État actuel:</TextBlock>
    <ComboBox Grid.Row="2" Grid.Column="1" Margin="5">
        <ComboBoxItem>État 1</ComboBoxItem>
        <ComboBoxItem>État 2</ComboBoxItem>
        <ComboBoxItem>État 3</ComboBoxItem>
    </ComboBox>
    <!-- Bouton de soumission -->
    <Button Grid.Row="3" Grid.Column="1" Margin="5" HorizontalAlignment="Right" Width="100" >Soumettre</Button>
</Grid>
```

✅ Le résultat devrait ressembler à ceci :

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/5a259be0-ea79-4bd8-81b2-8bad52f12be5)

# Étape 7 : Créer la classe UserViewModel

## Description
Créez une classe `UserViewModel` pour gérer la liaison de données.

### Code

```csharp
namespace WPF.Labs.Lab3;

using System.ComponentModel;

public class UserViewModel : INotifyPropertyChanged
{
    private string _name = "Alex";
    private int _age = 40;

    public string Name
    {
        get { return _name; }
        set
        {
            if (_name != value)
            {
                _name = value;
                OnPropertyChanged("Name");
            }
        }
    }

    public int Age
    {
        get { return _age; }
        set
        {
            if (_age != value)
            {
                _age = value;
                OnPropertyChanged("Age");
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

Bien sûr, voici la suite de la traduction à partir de l'Étape 8 :

---

# Étape 8 : Ressource de fenêtre - DataContext pour le formulaire

## Description
Ajoutez une liaison de données (`data binding`) à `UserViewModel` dans la grille.

### Code 

Ajoutez une ressource de fenêtre pour référencer le `UserViewModel` :

```xml
<Window.Resources>
    <local:UserViewModel x:Key="UserViewModelInstance"/>
</Window.Resources>
```

Ensuite, définissez le contexte de données pour la grille afin d'utiliser les propriétés du `UserViewModel` comme source de données pour les éléments du formulaire :

```xml
<Grid DataContext="{StaticResource UserViewModelInstance}">
    <!-- éléments de formulaire ici -->
</Grid>
```

Ajoutez la liaison (`binding`) pour les propriétés `Name` et `Age` dans les champs de texte :

```xml
<TextBox Grid.Row="0" Grid.Column="1" Margin="5" Text="{Binding Name}"/>
<TextBox Grid.Row="1" Grid.Column="1" Margin="5" Text="{Binding Age}"/>
```

Votre formulaire est maintenant connecté aux propriétés `Name` et `Age` du `UserViewModel`.

---

# Étape 9 : Ressource de fenêtre - style pour les entrées de formulaire

## Description
Ajoutez un style pour les entrées du formulaire via les ressources de la fenêtre. Collez le code ci-dessous dans la balise `Window.Resources`.

### Code 

```xml
<Window.Resources>
    <!-- Style pour les TextBox aplaties -->
    <Style x:Key="FlatTextBox" TargetType="TextBox">
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="BorderBrush" Value="Gray"/>
        <Setter Property="Padding" Value="5"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
    <!-- Style pour les ComboBox aplaties -->
    <Style x:Key="FlatComboBox" TargetType="ComboBox">
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="BorderBrush" Value="Gray"/>
        <Setter Property="Padding" Value="5"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</Window.Resources>
```

Ensuite, appliquez le style en utilisant la clé `x:Key` dans les contrôles de l'interface utilisateur :

```xml
<TextBox Grid.Row="0" Grid.Column="1" Margin="5" Style="{StaticResource FlatTextBox}" Text="{Binding Name}"/>
<TextBox Grid.Row="1" Grid.Column="1" Margin="5" Style="{StaticResource FlatTextBox}" Text="{Binding Age}"/>
<ComboBox Grid.Row="2" Grid.Column="1" Margin="5" Style="{StaticResource FlatComboBox}">
    <ComboBoxItem>État 1</ComboBoxItem>
    <ComboBoxItem>État 2</ComboBoxItem>
    <ComboBoxItem>État 3</ComboBoxItem>
</ComboBox>
```

✅ Cela devrait maintenant ressembler à l’image fournie.

---

# Étape 10 : WrapPanel

## Description
Ajoutez un `WrapPanel` pour un menu vertical réactif avant la balise de fermeture de `DockPanel` principal.

### Code 

```xml
<!-- Grille pour les boutons -->
<WrapPanel HorizontalAlignment="Center" VerticalAlignment="Top">
    <Button Height="30px" Margin="10" Content="Bouton1"/>
    <Button Height="30px" Margin="10" Content="Bouton2"/>
    <Button Height="30px" Margin="10" Content="Bouton3"/>
    <Button Height="30px" Margin="10" Content="Bouton4"/>
    <Button Height="30px" Margin="10" Content="Bouton5"/>
    <Button Height="30px" Margin="10" Content="Bouton6"/>
</WrapPanel>
```

✅ Exécutez l'application et essayez de redimensionner la fenêtre horizontalement pour voir le menu de boutons changer de position en fonction de la taille de la fenêtre.

---

# Étape 11 : Animation

## Description
Ajoutez une animation qui sera appliquée au `Canvas` après le clic sur le bouton de soumission.

### Code 

Dans le code-behind de la fenêtre principale, ajoutez la méthode suivante pour démarrer l'animation :

```csharp
using System.Windows;
using System.Windows.Media.Animation;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void AnimateCanvas()
    {
        DoubleAnimation animation = new DoubleAnimation();
        animation.From = 1.0;
        animation.To = 0.5;
        animation.Duration = new Duration(TimeSpan.FromSeconds(1));
        firstCanvas.BeginAnimation(OpacityProperty, animation);
    }

    private void SubmitButton_Click(object sender, RoutedEventArgs e)
    {
        AnimateCanvas();
    }
}
```

Dans la balise du bouton de soumission, enregistrez l'événement `Click` pour lancer l'animation :

```xml
<Button Grid.Row="3" Grid.Column="1" Margin="5" HorizontalAlignment="Right" Width="100" Content="Soumettre" Click="SubmitButton_Click"/>
```

✅ Maintenant, en appuyant sur le bouton "Soumettre", vous verrez l'animation appliquée au `Canvas` sur la gauche.
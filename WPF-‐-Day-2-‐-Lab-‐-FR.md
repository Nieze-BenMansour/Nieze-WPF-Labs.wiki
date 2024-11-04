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

![image](https://github.com/user-attachments/assets/365b6422-e2bb-4a69-a1eb-8165dbdc32c4)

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

![image](https://github.com/user-attachments/assets/61357e98-085a-47a3-88d8-594d6d958976)

✅ Cela devrait maintenant ressembler à l’image fournie.

![image](https://github.com/user-attachments/assets/18a5728b-ecee-411f-9c28-a9d7dbac78c2)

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

![image](https://github.com/user-attachments/assets/7c4995d7-6691-4a29-a317-38f247213b71)


---

# Étape 11 : Animation

## Description
Ajoutez une animation qui sera appliquée au `Canvas` après le clic sur le bouton de soumission.

### Code 

Dans le code-behind de la fenêtre principale, ajoutez la méthode suivante pour démarrer l'animation :

![image](https://github.com/user-attachments/assets/7ef192d3-b802-4f6c-a8cd-0c685ebb62b3)

Dans la balise du bouton de soumission, enregistrez l'événement `Click` pour lancer l'animation :

```xml
<Button Grid.Row="3" Grid.Column="1" Margin="5" HorizontalAlignment="Right" Width="100" Content="Soumettre" Click="SubmitButton_Click"/>
```

✅ Maintenant, en appuyant sur le bouton "Soumettre", vous verrez l'animation appliquée au `Canvas` sur la gauche.

Voici la partie 2 du TP, axée sur la gestion des **styles** et des **ressources** dans WPF. Cette section vous guidera sur la création et l'application de styles et de ressources à l’échelle globale ainsi que spécifiquement pour certaines fenêtres. Cela permet une cohérence dans l’apparence de l’application tout en facilitant la gestion centralisée des éléments visuels.

---

# Partie 2 : Styles et Ressources dans WPF

Dans cette partie, nous allons apprendre à gérer les styles et les ressources dans une application WPF en trois étapes :

1. **Définir des styles globaux** pour l’application.
2. **Créer des styles spécifiques à une fenêtre.**
3. **Gérer les ressources globales** et locales (pour chaque fenêtre).

---

## Étape 1 : Styles Globaux de l'Application

Les styles globaux permettent d'uniformiser l’apparence des contrôles dans toute l'application. Par exemple, un bouton peut avoir la même couleur et la même taille de police sur toutes les fenêtres.

1. **Créer un dictionnaire de ressources** :
   - Dans le dossier `Resources` de votre projet (si le dossier n'existe pas, créez-le), ajoutez un nouveau fichier (de type `ResourceDictionary`) appelé `Styles.xaml`.
   
2. **Définir des styles globaux** dans `Styles.xaml` :
   - Dans ce fichier, nous allons définir des styles réutilisables pour les `Button`, `TextBox` et `ComboBox`.

   ```xml
   <!-- Styles.xaml -->
   <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                       xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
       <!-- Style global pour les boutons -->
       <Style TargetType="Button">
           <Setter Property="Background" Value="#4CAF50"/>
           <Setter Property="Foreground" Value="White"/>
           <Setter Property="FontSize" Value="14"/>
           <Setter Property="Padding" Value="10,5"/>
           <Setter Property="Margin" Value="5"/>
           <Setter Property="BorderBrush" Value="DarkGreen"/>
           <Setter Property="BorderThickness" Value="1"/>
       </Style>
       
       <!-- Style global pour les TextBox -->
       <Style TargetType="TextBox">
           <Setter Property="BorderBrush" Value="#9E9E9E"/>
           <Setter Property="BorderThickness" Value="1"/>
           <Setter Property="FontSize" Value="14"/>
           <Setter Property="Padding" Value="5"/>
           <Setter Property="Margin" Value="5"/>
       </Style>
       
       <!-- Style global pour les ComboBox -->
       <Style TargetType="ComboBox">
           <Setter Property="BorderBrush" Value="#9E9E9E"/>
           <Setter Property="FontSize" Value="14"/>
           <Setter Property="Padding" Value="5"/>
           <Setter Property="Margin" Value="5"/>
       </Style>
   </ResourceDictionary>
   ```

3. **Intégrer le dictionnaire de ressources** dans `App.xaml` :
   - Ouvrez `App.xaml` et ajoutez une référence à `Styles.xaml` pour rendre les styles globaux disponibles dans toute l'application.

   ```xml
   <Application.Resources>
       <ResourceDictionary>
           <ResourceDictionary.MergedDictionaries>
               <ResourceDictionary Source="Resources/Styles.xaml"/>
           </ResourceDictionary.MergedDictionaries>
       </ResourceDictionary>
   </Application.Resources>
   ```

✅ **Résultat** : Les styles définis dans `Styles.xaml` sont appliqués globalement à tous les contrôles de l’application.

---

## Étape 2 : Styles Spécifiques pour une Fenêtre

Parfois, vous souhaitez que certaines fenêtres aient un style différent du style global. Voici comment définir des styles locaux pour une fenêtre particulière.

1. **Ouvrez la fenêtre cible** (par exemple, `MainWindow.xaml`) et ajoutez une section `Window.Resources` pour y définir les styles spécifiques.

2. **Définir un style pour un type de contrôle** dans `MainWindow.xaml` :

   ```xml
   <!-- MainWindow.xaml -->
   <Window.Resources>
       <!-- Style pour les TextBox de cette fenêtre uniquement -->
       <Style TargetType="TextBox">
           <Setter Property="Background" Value="#FFE0B2"/>
           <Setter Property="FontWeight" Value="Bold"/>
           <Setter Property="BorderBrush" Value="DarkOrange"/>
       </Style>
   </Window.Resources>

   <Grid>
       <!-- Utilisation du style local sur un TextBox -->
       <TextBox Margin="10" Width="200" Text="Style spécifique pour cette fenêtre"/>
   </Grid>
   ```

✅ **Résultat** : Les contrôles `TextBox` de cette fenêtre auront un fond orange clair et un contour orange foncé, ce qui remplace le style global pour cette fenêtre.

---

## Étape 3 : Ressources Globales (Couleurs, Polices, et Tailles)

Les ressources globales centralisent des valeurs réutilisables telles que les couleurs, les tailles de police, etc. Cela vous permet de gérer ces valeurs dans un seul fichier.

1. **Ajouter un dictionnaire de ressources globales** :
   - Dans le dossier `Resources`, ajoutez un fichier nommé `GlobalResources.xaml`.

2. **Définir des ressources** dans `GlobalResources.xaml` :

   ```xml
   <!-- GlobalResources.xaml -->
   <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                       xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
       <!-- Couleurs globales -->
       <Color x:Key="PrimaryColor">#2196F3</Color>
       <Color x:Key="SecondaryColor">#FFC107</Color>

       <!-- Brushes (pinceaux) basés sur les couleurs -->
       <SolidColorBrush x:Key="PrimaryBrush" Color="{StaticResource PrimaryColor}"/>
       <SolidColorBrush x:Key="SecondaryBrush" Color="{StaticResource SecondaryColor}"/>
   </ResourceDictionary>
   ```

3. **Utiliser les ressources globales** dans `Styles.xaml` :
   - Ouvrez `Styles.xaml` et référez-vous aux ressources définies dans `GlobalResources.xaml` :

   ```xml
   <!-- Utilisation de la ressource PrimaryBrush dans les boutons -->
   <Style TargetType="Button">
       <Setter Property="Background" Value="{StaticResource PrimaryBrush}"/>
       <Setter Property="Foreground" Value="White"/>
   </Style>
   ```

4. **Ajouter les ressources globales à `App.xaml`** :
   - Intégrez `GlobalResources.xaml` dans `App.xaml` pour les rendre accessibles à l’ensemble de l’application.

   ```xml
   <Application.Resources>
       <ResourceDictionary>
           <ResourceDictionary.MergedDictionaries>
               <ResourceDictionary Source="Resources/GlobalResources.xaml"/>
               <ResourceDictionary Source="Resources/Styles.xaml"/>
           </ResourceDictionary.MergedDictionaries>
       </ResourceDictionary>
   </Application.Resources>
   ```

✅ **Résultat** : Vous pouvez maintenant utiliser des couleurs et des tailles de police uniformes dans toute l’application en utilisant les ressources définies.

---

## Étape 4 : Ressources Locales dans une Fenêtre

En plus des ressources globales, vous pouvez définir des ressources locales pour une fenêtre spécifique. Cela est utile pour des éléments visuels qui ne sont utilisés que dans une seule fenêtre.

1. **Définir des ressources locales** dans `MainWindow.xaml` :

   ```xml
   <!-- MainWindow.xaml -->
   <Window.Resources>
       <!-- Couleur de fond spécifique pour cette fenêtre -->
       <SolidColorBrush x:Key="LocalBackgroundBrush" Color="#FFE0B2"/>
   </Window.Resources>

   <Grid Background="{StaticResource LocalBackgroundBrush}">
       <!-- Contenu de la fenêtre ici -->
   </Grid>
   ```

✅ **Résultat** : Cette couleur de fond est définie uniquement pour `MainWindow` et ne sera pas utilisée dans d'autres fenêtres.

---

# Conclusion

Vous avez maintenant configuré des styles et des ressources dans votre application WPF ! Voici un résumé de ce que vous avez appris dans cette partie :

1. **Styles globaux** – Uniformiser les contrôles dans l’ensemble de l’application.
2. **Styles spécifiques aux fenêtres** – Personnaliser l’apparence dans une seule fenêtre.
3. **Ressources globales** – Centraliser des valeurs réutilisables comme les couleurs et les tailles de police.
4. **Ressources locales** – Définir des valeurs spécifiques pour une seule fenêtre.

En utilisant des styles et des ressources de cette manière, vous rendez votre application WPF plus maintenable et visuellement cohérente.
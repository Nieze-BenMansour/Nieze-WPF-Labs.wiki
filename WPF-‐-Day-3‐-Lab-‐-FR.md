### TP Jour 3 : Création d'une Application de TODO List en WPF avec Blend – Flat Design et Fonctions Avancées

#### Objectifs :
- Concevoir une application de **TODO list** en utilisant WPF avec un design **Flat Design** moderne.
- Personnaliser les contrôles WPF via des `ControlTemplate` pour des composants réutilisables.
- Utiliser `ItemsControl` pour afficher les tâches de la liste de manière fluide et élégante.
- Implémenter des `ValueConverter` pour la conversion et le formatage de données (ex. : gestion des valeurs monétaires en euros selon les paramètres régionaux français).
- Mettre en place la validation des entrées pour garantir l'exactitude et la cohérence des données.

---

### Partie 1 : Mise en Place du Projet
1. **Création d'un projet** : Dans Blend for Visual Studio, créez un projet WPF nommé `TodoListApp`.
2. **Structure du projet** : Ajoutez les dossiers suivants :
   - `Views` : contiendra les interfaces utilisateur (ex. : fenêtre principale, fenêtres de détails).
   - `Templates` : pour les `ControlTemplate` des différents contrôles.
   - `Converters` : pour stocker les classes de conversion.
   - `ValidationRules` : pour ajouter les règles de validation des entrées.
   - `ViewModels` : pour les modèles de vue qui géreront la logique de l'application.

---

### Partie 2 : Création de `ControlTemplate` pour un Design Flat
1. **Bouton personnalisable pour l'ajout de tâches** :
   - Modifiez le modèle de contrôle par défaut pour obtenir un bouton avec des coins arrondis et une teinte uniforme.

   **Exemple de `ControlTemplate` pour un `Button`** :
   ```xml
   <ControlTemplate x:Key="AddTaskButtonTemplate" TargetType="Button">
       <Border Background="{TemplateBinding Background}" CornerRadius="5" BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="1">
           <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center" />
       </Border>
       <ControlTemplate.Triggers>
           <Trigger Property="IsMouseOver" Value="True">
               <Setter Property="Background" Value="#0288D1" />
               <Setter Property="Foreground" Value="White" />
           </Trigger>
       </ControlTemplate.Triggers>
   </ControlTemplate>
   ```

2. **TextBox pour la saisie des tâches** :
   - Créez un `ControlTemplate` plat pour les `TextBox` afin de correspondre au style général de l'application.

   **Exemple de `ControlTemplate` pour une `TextBox`** :
   ```xml
   <ControlTemplate x:Key="FlatTextBoxTemplate" TargetType="TextBox">
       <Border Background="#F5F5F5" CornerRadius="3" BorderBrush="Gray" BorderThickness="1">
           <ScrollViewer x:Name="PART_ContentHost" Margin="2" />
       </Border>
   </ControlTemplate>
   ```

---

### Partie 3 : Gestion et Affichage des Tâches avec `ItemsControl`
1. **Utilisation de `ItemsControl`** pour afficher la liste des tâches :
   - Chaque tâche doit être affichée dans un `DataTemplate` utilisant un design plat, avec des couleurs douces et une mise en forme alignée.
   
   **Exemple de `ItemsControl` pour afficher les tâches** :
   ```xml
   <ItemsControl ItemsSource="{Binding TaskList}">
       <ItemsControl.ItemTemplate>
           <DataTemplate>
               <Border Background="#212121" CornerRadius="5" Margin="5" Padding="10" BorderBrush="Gray" BorderThickness="1">
                   <StackPanel Orientation="Horizontal">
                       <CheckBox IsChecked="{Binding IsCompleted}" Margin="0,0,10,0" />
                       <TextBlock Text="{Binding TaskDescription}" FontSize="16" FontWeight="Bold" Foreground="White" />
                       <Button Content="Supprimer" Command="{Binding DataContext.RemoveTaskCommand, RelativeSource={RelativeSource AncestorType=ItemsControl}}" Margin="10,0,0,0" Style="{StaticResource FlatButtonTemplate}" />
                   </StackPanel>
               </Border>
           </DataTemplate>
       </ItemsControl.ItemTemplate>
   </ItemsControl>
   ```

2. **Ajout de contrôles interactifs** :
   - Intégrez un champ de saisie et un bouton permettant d'ajouter de nouvelles tâches à la liste.
   
   **Exemple** :
   ```xml
   <StackPanel Orientation="Horizontal" Margin="10">
       <TextBox Width="200" Height="30" PlaceholderText="Nouvelle tâche" Template="{StaticResource FlatTextBoxTemplate}" Text="{Binding NewTaskDescription, UpdateSourceTrigger=PropertyChanged}" />
       <Button Content="Ajouter" Template="{StaticResource AddTaskButtonTemplate}" Command="{Binding AddTaskCommand}" Width="80" Height="30" />
   </StackPanel>
   ```

---

### Partie 4 : Conversion et Formatage Monétaire
1. **Création d'un `ValueConverter` pour formater les valeurs monétaires** :
   - Implémentez un `ValueConverter` pour afficher les montants en euros en respectant la culture française.

   **Exemple de `CurrencyConverter`** :
   ```csharp
   using System;
   using System.Globalization;
   using System.Windows.Data;

   public class CurrencyConverter : IValueConverter
   {
       public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
       {
           if (value is decimal decimalValue)
           {
               return decimalValue.ToString("C", new CultureInfo("fr-FR"));
           }
           return value;
       }

       public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
       {
           if (value is string stringValue && decimal.TryParse(stringValue, NumberStyles.Currency, new CultureInfo("fr-FR"), out decimal result))
           {
               return result;
           }
           return 0;
       }
   }
   ```

2. **Utilisation du `CurrencyConverter` dans le XAML** :
   ```xml
   <TextBox Text="{Binding Path=TaskAmount, Converter={StaticResource CurrencyConverter}, UpdateSourceTrigger=PropertyChanged}" Width="150" Template="{StaticResource FlatTextBoxTemplate}" />
   ```

---

### Partie 5 : Validation des Entrées
1. **Ajout d'une `ValidationRule`** pour garantir la validité des montants et des entrées utilisateur.
   
   **Exemple de `CurrencyValidationRule`** :
   ```csharp
   using System.Globalization;
   using System.Windows.Controls;

   public class CurrencyValidationRule : ValidationRule
   {
       public override ValidationResult Validate(object value, CultureInfo cultureInfo)
       {
           if (value is string input && decimal.TryParse(input, NumberStyles.Currency, new CultureInfo("fr-FR"), out _))
           {
               return ValidationResult.ValidResult;
           }
           return new ValidationResult(false, "Entrée invalide. Utilisez un format monétaire (ex : 1 234,56 €).");
       }
   }
   ```

2. **Application de la validation sur les champs de saisie** :
   ```xml
   <TextBox Width="150">
       <TextBox.Text>
           <Binding Path="TaskAmount" UpdateSourceTrigger="PropertyChanged">
               <Binding.ValidationRules>
                   <local:CurrencyValidationRule />
               </Binding.ValidationRules>
           </Binding>
       </TextBox.Text>
   </TextBox>
   ```

---

### Partie 6 : Exemples de Contrôles Customisés pour la TODO List
1. **Création d'un contrôle `ProgressBar`** plat pour montrer l'avancement des tâches.
2. **Conception d'un `ToggleSwitch`** personnalisé pour marquer une tâche comme prioritaire.

   **Exemple de `ControlTemplate` pour un `ProgressBar`** :
   ```xml
   <ControlTemplate x:Key="FlatProgressBarTemplate" TargetType="ProgressBar">
       <Grid>
           <Rectangle Fill="#444" Height="6" VerticalAlignment="Center" />
           <Rectangle Fill="#0288D1" Height="6" Width="{TemplateBinding Value}" VerticalAlignment="Center" />
       </Grid>
   </ControlTemplate>
   ```

   **Exemple de `ToggleSwitch`** :
   ```xml
   <ControlTemplate x:Key="FlatToggleSwitchTemplate" TargetType="CheckBox">
       <Grid Width="50" Height="25" Background="Gray" CornerRadius="12.5">
           <Ellipse Width="20" Height="20" Fill="White" Margin="2.5">
               <Ellipse.RenderTransform>
                   <TranslateTransform x:Name="toggleTransform" />
               </Ellipse.RenderTransform>
           </Ellipse>
       </Grid>
       <ControlTemplate.Triggers>
           <Trigger Property="IsChecked" Value="True">
               <Setter TargetName="toggleTransform" Property="X" Value="25" />
               <Setter Property="Background" Value="#0288D1" />
           </Trigger>
       </ControlTemplate.Triggers>
   </ControlTemplate>
   ```

---

### Conclusion :
Ce TP vous guide dans la création d'une application de TODO list moderne et élégante en WPF, en appliquant les concepts de flat design, de `ControlTemplate`, d'`ItemsControl`, de conversion et de validation des entrées. L'application créée peut être enrichie avec de nouveaux contrôles et fonctionnalités pour améliorer l'expérience utilisateur et la rendre plus dynamique.
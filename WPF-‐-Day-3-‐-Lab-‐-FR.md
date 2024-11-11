### TP Jour 3 : Développement d'une Application TODO List avec WPF Flat Design

#### Objectifs :
- Créer une application WPF de gestion de tâches (TODO list) avec un design **Flat Design** moderne.
- Personnaliser les contrôles WPF à l'aide de `ControlTemplate` pour assurer la réutilisabilité.
- Intégrer un `ValueConverter` pour gérer l'affichage et la saisie des budgets des tâches en euros, selon les paramètres régionaux français.
- Implémenter la validation des entrées pour s'assurer de l'exactitude des budgets saisis.

---

### Partie 1 : Mise en Place du Projet
1. **Création du projet** : Créez un projet WPF dans Blend for Visual Studio et nommez-le `TodoListBudgetApp`.
2. **Structure du projet** :
   - Dossiers à créer :
     - `Views` : Pour les interfaces utilisateur.
     - `Templates` : Pour les `ControlTemplate` personnalisés.
     - `Converters` : Pour les classes de conversion des valeurs.
     - `ValidationRules` : Pour les règles de validation.
     - `ViewModels` : Pour la logique de l'application.

---

### Partie 2 : Interface Utilisateur Flat Design
1. **Page principale** (`MainWindow.xaml`) :
   - Utilisez un `Grid` pour structurer l'interface principale, avec une section pour la liste des tâches et une autre pour l'ajout de nouvelles tâches.

   **Exemple de XAML pour la structure de base** :
   ```xml
   <Window x:Class="TodoListBudgetApp.MainWindow"
           xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
           xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
           xmlns:local="clr-namespace:TodoListBudgetApp"
           Title="TODO List - Budget Tracker" Height="450" Width="800">
       <Grid Background="#1E1E1E" Padding="10">
           <Grid.RowDefinitions>
               <RowDefinition Height="*" />
               <RowDefinition Height="Auto" />
           </Grid.RowDefinitions>

           <!-- Liste des tâches -->
           <ItemsControl x:Name="TaskListControl" ItemsSource="{Binding TaskList}" Grid.Row="0">
               <ItemsControl.ItemTemplate>
                   <DataTemplate>
                       <Border Background="#2D2D2D" CornerRadius="5" Margin="5" Padding="10" BorderBrush="Gray" BorderThickness="1">
                           <StackPanel Orientation="Vertical">
                               <TextBlock Text="{Binding TaskName}" FontSize="16" FontWeight="Bold" Foreground="White" />
                               <TextBlock Text="{Binding TaskBudget, Converter={StaticResource CurrencyConverter}}" FontSize="14" Foreground="LightGray" />
                               <Button Content="Supprimer" Command="{Binding DataContext.RemoveTaskCommand, RelativeSource={RelativeSource AncestorType=ItemsControl}}" Margin="5,5,0,0" HorizontalAlignment="Left" />
                           </StackPanel>
                       </Border>
                   </DataTemplate>
               </ItemsControl.ItemTemplate>
           </ItemsControl>

           <!-- Formulaire d'ajout de tâche -->
           <StackPanel Orientation="Horizontal" Grid.Row="1" Margin="0,10,0,0">
               <TextBox Width="200" Height="30" PlaceholderText="Nom de la tâche" Text="{Binding NewTaskName, UpdateSourceTrigger=PropertyChanged}" />
               <TextBox Width="150" Height="30" PlaceholderText="Budget (€)" Text="{Binding NewTaskBudget, UpdateSourceTrigger=PropertyChanged, ValidatesOnDataErrors=True}" />
               <Button Content="Ajouter" Command="{Binding AddTaskCommand}" Width="100" Height="30" />
           </StackPanel>
       </Grid>
   </Window>
   ```

---

### Partie 3 : Personnalisation des Contrôles avec `ControlTemplate`
1. **Bouton personnalisé** :
   - Créez un bouton avec un design plat, des bords arrondis et des interactions au survol.

   **Exemple de `ControlTemplate` pour un `Button`** :
   ```xml
   <ControlTemplate x:Key="FlatButtonTemplate" TargetType="Button">
       <Border Background="{TemplateBinding Background}" CornerRadius="5">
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

2. **TextBox personnalisé** :
   - Utilisez un design plat et une bordure arrondie.

   **Exemple de `ControlTemplate` pour `TextBox`** :
   ```xml
   <ControlTemplate x:Key="FlatTextBoxTemplate" TargetType="TextBox">
       <Border Background="#F5F5F5" CornerRadius="3" BorderBrush="Gray" BorderThickness="1">
           <ScrollViewer x:Name="PART_ContentHost" Margin="2" />
       </Border>
   </ControlTemplate>
   ```

---

### Partie 4 : Conversion et Formatage des Budgets
1. **Création d'un `ValueConverter` pour les valeurs monétaires** :
   - Ajoutez un `CurrencyConverter` pour formater et afficher les budgets en euros.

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

2. **Utilisation dans le XAML** :
   ```xml
   <TextBox Text="{Binding NewTaskBudget, Converter={StaticResource CurrencyConverter}, UpdateSourceTrigger=PropertyChanged}" Width="150" />
   ```

---

### Partie 5 : Validation des Entrées
1. **Création d'une `ValidationRule` pour le budget** :
   - Implémentez une validation pour vérifier que le budget est un montant valide en euros.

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

2. **Application de la validation dans le XAML** :
   ```xml
   <TextBox Width="150">
       <TextBox.Text>
           <Binding Path="NewTaskBudget" UpdateSourceTrigger="PropertyChanged" ValidatesOnDataErrors="True">
               <Binding.ValidationRules>
                   <local:CurrencyValidationRule />
               </Binding.ValidationRules>
           </Binding>
       </TextBox.Text>
   </TextBox>
   ```

---

### Partie 6 : Fonctionnalités Avancées
1. **Ajout et suppression de tâches** :
   - Liez des commandes `AddTaskCommand` et `RemoveTaskCommand` dans votre `ViewModel` pour gérer l'ajout et la suppression de tâches.

   **Exemple de commandes dans le `ViewModel`** :
   ```csharp
   public ICommand AddTaskCommand { get; }
   public ICommand RemoveTaskCommand { get; }

   public MainViewModel()
   {
       AddTaskCommand = new RelayCommand(AddTask);
       RemoveTaskCommand = new RelayCommand<Task>(RemoveTask);
   }

   private void AddTask()
   {
       TaskList.Add(new Task { TaskName = NewTaskName, TaskBudget = NewTaskBudget });
       NewTaskName = string.Empty;
       NewTaskBudget = 0;
   }

   private void RemoveTask(Task task)
   {
       TaskList.Remove(task);
   }
   ```

2. **Affichage des tâches complétées** :
   - Ajoutez une case à cocher pour marquer les tâches comme complétées et changez la couleur de fond pour indiquer leur statut.

   **Exemple de XAML** :
   ```xml
   <CheckBox IsChecked="{Binding IsCompleted}" Content="Marquer comme complétée" />
   ```

---

### Conclusion :
Cette application TODO list inclut la gestion des tâches avec un design plat, la conversion et la validation des budgets en euros, et une interface élégante prête à être utilisée. Enrichissez l'application avec des fonctionnalités supplémentaires comme la modification des tâches ou la sauvegarde de la liste.
Voici une version complète et mise à jour du TP pour le développement d'une application de To-Do list flat design, intégrant des dossiers structurés pour améliorer la maintenabilité et la réutilisabilité de votre code.

### Objectif du TP
Créer une application WPF de To-Do list utilisant un design flat, avec des fonctionnalités avancées telles que des templates personnalisés, des convertisseurs de valeurs pour la gestion des devises (en euro) et des validations spécifiques. L'application sera bien organisée avec une structure de dossiers.

### Structure du Projet

- **`Views`** : Contient les interfaces utilisateur (fichiers XAML).
- **`Templates`** : Contient les `ControlTemplate` personnalisés pour les contrôles WPF.
- **`Converters`** : Contient les classes de conversion des valeurs.
- **`ValidationRules`** : Contient les règles de validation personnalisées.
- **`ViewModels`** : Contient la logique de l'application (MVVM).

### Étapes du TP

1. **Création du Projet**
   - Créez un projet WPF nommé `ToDoListApp`.
   - Ajoutez les dossiers `Views`, `Templates`, `Converters`, `ValidationRules` et `ViewModels`.

2. **Création des Classes et Fichiers**

#### a. `MainWindow.xaml` (sous `Views`)
Voici un design de base pour l'interface principale :
```xml
<Window x:Class="ToDoListApp.Views.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:ToDoListApp"
        xmlns:vm="clr-namespace:ToDoListApp.ViewModels"
        Title="To-Do List" Height="450" Width="800">
    <Window.DataContext>
        <vm:MainViewModel />
    </Window.DataContext>
    <Grid>
        <ListView ItemsSource="{Binding Tasks}" Margin="10">
            <ListView.ItemTemplate>
                <DataTemplate>
                    <Border BorderBrush="Gray" BorderThickness="1" CornerRadius="5" Padding="10" Margin="5" Background="#333333">
                        <StackPanel Orientation="Horizontal" VerticalAlignment="Center">
                            <TextBlock Text="{Binding Name}" Foreground="White" FontSize="16" FontWeight="Bold" FontFamily="Calibri" />
                            <TextBlock Text="{Binding Budget, Converter={StaticResource CurrencyConverter}}" Foreground="White" Margin="10,0,0,0" />
                        </StackPanel>
                    </Border>
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>

        <!-- Formulaire pour ajouter une tâche -->
        <StackPanel Orientation="Horizontal" Margin="10,350,10,10">
            <TextBox Width="200" Text="{Binding NewTask.Name, Mode=TwoWay}" PlaceholderText="Task Name" />
            <TextBox Width="100" Text="{Binding NewTask.Budget, Mode=TwoWay, ValidatesOnDataErrors=True, UpdateSourceTrigger=PropertyChanged}">
                <TextBox.ToolTip>
                    <ToolTip Content="Entrez un montant valide en euros." />
                </TextBox.ToolTip>
            </TextBox>
            <Button Content="Add Task" Command="{Binding AddTaskCommand}" />
        </StackPanel>
    </Grid>
</Window>
```

#### b. `MainViewModel.cs` (sous `ViewModels`)
```csharp
namespace ToDoListApp.ViewModels
{
    using System.Collections.ObjectModel;
    using System.ComponentModel;
    using System.Windows.Input;
    using ToDoListApp.Models;
    using ToDoListApp.Commands;

    public class MainViewModel : INotifyPropertyChanged
    {
        public ObservableCollection<TaskItem> Tasks { get; set; } = new ObservableCollection<TaskItem>();
        public TaskItem NewTask { get; set; } = new TaskItem();

        public ICommand AddTaskCommand { get; }

        public MainViewModel()
        {
            AddTaskCommand = new RelayCommand(AddTask, CanAddTask);
        }

        private bool CanAddTask(object parameter) => !string.IsNullOrWhiteSpace(NewTask.Name) && NewTask.Budget > 0;

        private void AddTask(object parameter)
        {
            Tasks.Add(new TaskItem
            {
                Name = NewTask.Name,
                Budget = NewTask.Budget
            });

            NewTask = new TaskItem();
            OnPropertyChanged(nameof(NewTask));
        }

        public event PropertyChangedEventHandler PropertyChanged;
        protected void OnPropertyChanged(string propertyName) => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

#### c. `TaskItem.cs` (sous `Models`)
```csharp
namespace ToDoListApp.Models
{
    public class TaskItem
    {
        public string Name { get; set; }
        public double Budget { get; set; }
    }
}
```

#### d. `CurrencyConverter.cs` (sous `Converters`)
```csharp
namespace ToDoListApp.Converters
{
    using System;
    using System.Globalization;
    using System.Windows.Data;

    public class CurrencyConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is double budget)
            {
                return budget.ToString("C", CultureInfo.CreateSpecificCulture("fr-FR"));
            }
            return value;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is string budgetStr && double.TryParse(budgetStr, NumberStyles.Currency, CultureInfo.CreateSpecificCulture("fr-FR"), out double budget))
            {
                return budget;
            }
            return 0;
        }
    }
}
```

#### e. `BudgetValidationRule.cs` (sous `ValidationRules`)
```csharp
namespace ToDoListApp.ValidationRules
{
    using System.Globalization;
    using System.Windows.Controls;

    public class BudgetValidationRule : ValidationRule
    {
        public override ValidationResult Validate(object value, CultureInfo cultureInfo)
        {
            if (double.TryParse(value as string, NumberStyles.Currency, cultureInfo, out double budget))
            {
                return budget > 0 ? ValidationResult.ValidResult : new ValidationResult(false, "Le budget doit être supérieur à 0.");
            }
            return new ValidationResult(false, "Entrée invalide.");
        }
    }
}
```

### Intégration et Utilisation
- Assurez-vous que les `Converters` et `ValidationRules` soient référencés dans `App.xaml` ou dans les fichiers `XAML` où ils sont utilisés.
- Utilisez le `CurrencyConverter` pour afficher les montants en euros avec le format régional français.
- Appliquez la `BudgetValidationRule` pour les entrées de budget.

### Résultat Attendu
Une application WPF de To-Do list bien organisée, utilisant un design flat moderne, avec des entrées de budget converties et validées selon les standards régionaux français.
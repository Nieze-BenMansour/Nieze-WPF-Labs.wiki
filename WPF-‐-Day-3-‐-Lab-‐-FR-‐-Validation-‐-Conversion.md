### Objectifs du TP
- Comprendre comment utiliser un `IValueConverter` pour la conversion de données entre l'interface utilisateur et le code-behind.
- Implémenter des `ValidationRules` pour valider les entrées de l'utilisateur.

### Scénario
Nous allons créer une application simple de gestion de contacts. L'interface comportera des champs pour entrer le nom, le numéro de téléphone et l'email d'un contact. Les règles de validation seront appliquées pour s'assurer que le nom et l'email soient valides. Un convertisseur sera utilisé pour afficher le numéro de téléphone au format `(XXX) XXX-XXXX`.

### Étape 1 : Création du projet
1. Crée un projet WPF en .NET 8 :
   ```bash
   dotnet new wpf -n GestionContactsApp
   cd GestionContactsApp
   ```

### Étape 2 : Structure du projet
- `MainWindow.xaml`: Interface utilisateur principale.
- `MainWindow.xaml.cs`: Code-behind pour l'interaction avec l'interface.
- `Converters`: Dossier contenant un convertisseur de format de numéro de téléphone.
- `ValidationRules`: Dossier contenant les règles de validation.

### Étape 3 : Implémentation de l'interface utilisateur (`MainWindow.xaml`)
```xml
<Window x:Class="GestionContactsApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:GestionContactsApp"
        Title="Gestion des Contacts" Height="350" Width="400">
    <Grid Margin="10">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>
        <TextBox Grid.Row="0" Name="NomTextBox" Width="300" Margin="0,5"
                 Validation.ErrorTemplate="{StaticResource ValidationTemplate}">
            <TextBox.Text>
                <Binding Path="Nom" UpdateSourceTrigger="PropertyChanged">
                    <Binding.ValidationRules>
                        <local:NomValidationRule/>
                    </Binding.ValidationRules>
                </Binding>
            </TextBox.Text>
        </TextBox>

        <TextBox Grid.Row="1" Name="TelephoneTextBox" Width="300" Margin="0,5">
            <TextBox.Text>
                <Binding Path="Telephone" Converter="{StaticResource TelephoneConverter}"/>
            </TextBox.Text>
        </TextBox>

        <TextBox Grid.Row="2" Name="EmailTextBox" Width="300" Margin="0,5">
            <TextBox.Text>
                <Binding Path="Email" UpdateSourceTrigger="PropertyChanged">
                    <Binding.ValidationRules>
                        <local:EmailValidationRule/>
                    </Binding.ValidationRules>
                </Binding>
            </TextBox.Text>
        </TextBox>

        <Button Grid.Row="3" Content="Enregistrer" Width="100" Margin="0,10,0,0" HorizontalAlignment="Left"/>
    </Grid>
</Window>
```

### Étape 4 : Création des convertisseurs (`Converters/TelephoneConverter.cs`)
```csharp
using System;
using System.Globalization;
using System.Windows.Data;

namespace GestionContactsApp.Converters
{
    public class TelephoneConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is string number && number.Length == 10)
            {
                return $"({number.Substring(0, 3)}) {number.Substring(3, 3)}-{number.Substring(6, 4)}";
            }
            return value;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is string formattedNumber)
            {
                return formattedNumber.Replace("(", "").Replace(")", "").Replace(" ", "").Replace("-", "");
            }
            return value;
        }
    }
}
```

### Étape 5 : Création des règles de validation (`ValidationRules/NomValidationRule.cs` et `ValidationRules/EmailValidationRule.cs`)
**NomValidationRule.cs**
```csharp
using System.Globalization;
using System.Windows.Controls;

namespace GestionContactsApp.ValidationRules
{
    public class NomValidationRule : ValidationRule
    {
        public override ValidationResult Validate(object value, CultureInfo cultureInfo)
        {
            if (value == null || string.IsNullOrWhiteSpace(value.ToString()))
            {
                return new ValidationResult(false, "Le nom ne peut pas être vide.");
            }
            return ValidationResult.ValidResult;
        }
    }
}
```

**EmailValidationRule.cs**
```csharp
using System.Globalization;
using System.Text.RegularExpressions;
using System.Windows.Controls;

namespace GestionContactsApp.ValidationRules
{
    public class EmailValidationRule : ValidationRule
    {
        public override ValidationResult Validate(object value, CultureInfo cultureInfo)
        {
            var emailPattern = @"^[^@\s]+@[^@\s]+\.[^@\s]+$";
            if (value == null || !Regex.IsMatch(value.ToString(), emailPattern))
            {
                return new ValidationResult(false, "L'email n'est pas valide.");
            }
            return ValidationResult.ValidResult;
        }
    }
}
```

### Étape 6 : Configuration des ressources
Ajoute les convertisseurs et les modèles de validation comme ressources :
```xml
<Window.Resources>
    <local:TelephoneConverter x:Key="TelephoneConverter"/>
    <ControlTemplate x:Key="ValidationTemplate">
        <StackPanel>
            <Border BorderBrush="Red" BorderThickness="1">
                <AdornedElementPlaceholder/>
            </Border>
            <TextBlock Foreground="Red" FontSize="12" Text="{Binding ElementName=NomTextBox, Path=(Validation.Errors)[0].ErrorContent}"/>
        </StackPanel>
    </ControlTemplate>
</Window.Resources>
```

### Étape 7 : Code-behind (`MainWindow.xaml.cs`)
```csharp
using System.Windows;

namespace GestionContactsApp
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            DataContext = new ContactViewModel();
        }
    }
}
```

**ContactViewModel.cs**
```csharp
public class ContactViewModel : INotifyPropertyChanged
{
    private string _nom;
    private string _telephone;
    private string _email;

    public string Nom
    {
        get => _nom;
        set
        {
            _nom = value;
            OnPropertyChanged(nameof(Nom));
        }
    }

    public string Telephone
    {
        get => _telephone;
        set
        {
            _telephone = value;
            OnPropertyChanged(nameof(Telephone));
        }
    }

    public string Email
    {
        get => _email;
        set
        {
            _email = value;
            OnPropertyChanged(nameof(Email));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
    protected virtual void OnPropertyChanged(string propertyName) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```
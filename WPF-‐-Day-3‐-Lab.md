### TP Jour 3 : WPF et Blend - Composants graphiques et Personnalisation pour des Contrôles Flat Design Prêts à l'Emploi

#### Objectifs :
- Concevoir des contrôles WPF au style **Flat Design** pour une interface moderne et élégante.
- Créer des `ControlTemplate` personnalisés pour des contrôles communs (boutons, sliders, etc.).
- Utiliser `ItemsControl` pour gérer et afficher des collections de données avec un style fluide.
- Implémenter des `ValueConverter` pour formater les entrées de type currency en suivant les paramètres régionaux français.
- Ajouter des validations sur les champs pour garantir l'exactitude des entrées et la cohérence avec les paramètres culturels.

---

### Partie 1 : Création du Projet et Structuration
1. **Ouvrir Blend for Visual Studio** et créer un projet WPF nommé `FlatDesignControlsApp`.
2. **Organiser le projet** en ajoutant les dossiers suivants :
   - `Views` : pour les fenêtres et interfaces.
   - `Converters` : pour les classes de conversion.
   - `Templates` : pour les modèles de contrôle personnalisés.
   - `ValidationRules` : pour la logique de validation.

---

### Partie 2 : Création de `ControlTemplate` Flat Design
1. **Personnalisation d'un `Button` Flat Design** :
   - Allez dans Blend, sélectionnez un bouton, puis faites un clic droit pour choisir **Modifier le modèle > Créer un `ControlTemplate`**.
   - Concevez un bouton avec des coins arrondis, une couleur uniforme et des effets minimalistes.

   **Exemple de `ControlTemplate` :**
   ```xml
   <ControlTemplate x:Key="FlatButtonTemplate" TargetType="Button">
       <Border Background="{TemplateBinding Background}" CornerRadius="5" BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="1">
           <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center" />
       </Border>
       <ControlTemplate.Triggers>
           <Trigger Property="IsMouseOver" Value="True">
               <Setter Property="Background" Value="#0078D7" />
               <Setter Property="Foreground" Value="White" />
           </Trigger>
       </ControlTemplate.Triggers>
   </ControlTemplate>
   ```
   **Utilisation** :
   ```xml
   <Button Template="{StaticResource FlatButtonTemplate}" Content="Valider" Width="120" Height="40" Background="#0066CC" Foreground="White" />
   ```

2. **Personnalisation d'un `TextBox` avec un design plat** :
   - Modifiez le `ControlTemplate` pour un `TextBox` pour inclure des bordures fines et des coins légèrement arrondis.

   **Exemple de `TextBox` personnalisée :**
   ```xml
   <ControlTemplate x:Key="FlatTextBoxTemplate" TargetType="TextBox">
       <Border Background="White" CornerRadius="3" BorderBrush="Gray" BorderThickness="1">
           <ScrollViewer x:Name="PART_ContentHost" Margin="2" />
       </Border>
   </ControlTemplate>
   ```
   **Utilisation** :
   ```xml
   <TextBox Template="{StaticResource FlatTextBoxTemplate}" Width="200" Height="30" />
   ```

---

### Partie 3 : Utilisation d'`ItemsControl` et Design des Listes
1. **Création d'un `ItemsControl` pour l'affichage de produits** :
   - Ajoutez un `DataTemplate` dans le `ItemsControl` pour structurer l'affichage de chaque item.
   - Utilisez un design minimaliste avec des bordures et des icônes SVG pour enrichir l'interface.

   **Exemple de `ItemsControl` :**
   ```xml
   <ItemsControl ItemsSource="{Binding Products}">
       <ItemsControl.ItemTemplate>
           <DataTemplate>
               <Border Background="#252525" CornerRadius="5" Margin="5" Padding="10" BorderBrush="Gray" BorderThickness="1">
                   <StackPanel Orientation="Horizontal">
                       <TextBlock Text="{Binding Name}" FontSize="16" FontWeight="Bold" Foreground="White" />
                       <TextBlock Text="{Binding Price, StringFormat=C}" Margin="10,0,0,0" Foreground="LightGray" />
                       <TextBlock Text="{Binding Quantity}" Margin="10,0,0,0" Foreground="LightGray" />
                   </StackPanel>
               </Border>
           </DataTemplate>
       </ItemsControl.ItemTemplate>
   </ItemsControl>
   ```

---

### Partie 4 : Conversion pour les Inputs de Type Currency
1. **Création d'un `ValueConverter` pour le formatage monétaire** :
   - Créez une classe `CurrencyConverter` qui implémente `IValueConverter` pour convertir et formater les valeurs de type currency selon les paramètres régionaux de la France.

   **Exemple de `CurrencyConverter` :**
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

2. **Intégration du `ValueConverter`** dans le XAML :
   - Ajoutez l'instance du converter dans les ressources et utilisez-le dans vos bindings.

   **Exemple de binding** :
   ```xml
   <TextBox Text="{Binding Path=Price, Converter={StaticResource CurrencyConverter}, UpdateSourceTrigger=PropertyChanged}" Width="150" />
   ```

---

### Partie 5 : Validation des Entrées
1. **Ajout de `ValidationRule` pour les champs de saisie** :
   - Créez une classe `CurrencyValidationRule` pour garantir que la saisie respecte le format monétaire français.

   **Exemple de `CurrencyValidationRule` :**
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
           return new ValidationResult(false, "Entrée invalide. Utilisez un format monétaire (ex: 1 234,56 €).");
       }
   }
   ```

2. **Utilisation de la validation dans le `TextBox`** :
   ```xml
   <TextBox Width="150">
       <TextBox.Text>
           <Binding Path="Price" UpdateSourceTrigger="PropertyChanged">
               <Binding.ValidationRules>
                   <local:CurrencyValidationRule />
               </Binding.ValidationRules>
           </Binding>
       </TextBox.Text>
   </TextBox>
   ```

---

### Partie 6 : Exemples de Contrôles Customisés
1. **Créer un `Slider` au design flat** avec des couleurs personnalisées.
2. **Concevoir un `ToggleSwitch`** minimaliste pour une expérience utilisateur moderne.

   **Exemple de `ControlTemplate` pour un `Slider` :**
   ```xml
   <ControlTemplate x:Key="FlatSliderTemplate" TargetType="Slider">
       <Grid>
           <Rectangle Fill="#444" Height="4" VerticalAlignment="Center" />
           <Rectangle Fill="#0078D7" Height="4" Width="{TemplateBinding Value}" VerticalAlignment="Center" />
           <Thumb Width="10" Height="10" Background="White" BorderBrush="#0078D7" BorderThickness="1" />
       </Grid>
   </ControlTemplate>
   ```

   **Exemple de `ToggleSwitch`** :
   ```xml
   <ControlTemplate x:Key="FlatToggleSwitchTemplate" TargetType="CheckBox">
       <Grid Width="40" Height="20" Background="Gray" CornerRadius="10">
           <Ellipse Width="18" Height="18" Fill="White" Margin="1">
               <Ellipse.RenderTransform>
                   <TranslateTransform x:Name="toggleTransform" />
               </Ellipse.RenderTransform>
           </Ellipse>
       </Grid>
       <ControlTemplate.Triggers>
           <Trigger Property="IsChecked" Value="True">
               <Setter TargetName="toggleTransform" Property="X" Value="20" />
               <Setter Property="Background" Value="#0078D7" />
           </Trigger>
       </ControlTemplate.Triggers>
   </ControlTemplate>
   ```

---

### Conclusion :
Ce TP vous guide dans la création et la personnalisation de contrôles WPF modernes en utilisant un design flat et minimaliste. Vous avez appris à utiliser `ControlTemplate`, `ItemsControl`, des `ValueConverter` pour formater les valeurs en fonction des paramètres régionaux français, et des validations pour assurer la qualité des entrées.
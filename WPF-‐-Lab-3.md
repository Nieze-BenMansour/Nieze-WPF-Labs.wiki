# Step 1: Create a new WPF Project

1. Open Visual Studio.
2. Create a new WPF App (.NET Core) project.
3. Name the project with WPF.Labs.Lab3 .

# Step 2: Modify MainWindow.xaml

## Description
Replace the existing XAML code in `MainWindow.xaml` with the following code to create the basic layout of the window.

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
        <!-- Center-aligned Menu Buttons -->
        <DockPanel DockPanel.Dock="Top" Background="LightBlue">
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
                <Button Content="Home" Margin="5" Padding="10"/>
                <Button Content="Profile" Margin="5" Padding="10"/>
                <Button Content="Settings" Margin="5" Padding="10"/>
                <Button Content="Help" Margin="5" Padding="10"/>
            </StackPanel>
        </DockPanel>
    </DockPanel>
</Window>
```
✅ Please execute the application and observe how the buttons stretch horizontally and are center-aligned within the top DockPanel.

# Step 3: Add Canvas Elements

## Description
Add canvas elements to the left side of the window to display shapes.

### Code 

```xml
<!-- Canvas Elements -->
<StackPanel x:Name="canvasContainer" DockPanel.Dock="Left" Background="Lavender">
    <!-- First Square Canvas -->
    <Canvas x:Name="firstCanvas" Width="100" Height="100" Background="Red" Margin="5">
        <Rectangle Width="100" Height="100" Fill="Blue"/>
    </Canvas>
    <!-- Circle Canvas -->
    <Canvas x:Name="circleCanvas" Width="100" Height="100" Background="Green" Margin="5">
        <Ellipse Width="100" Height="100" Fill="Yellow"/>
    </Canvas>
    <!-- Second Square Canvas -->
    <Canvas x:Name="secondCanvas" Width="100" Height="100" Background="Orange" Margin="5">
        <Rectangle Width="100" Height="100" Fill="Purple"/>
    </Canvas>
</StackPanel>
```
# Step 4: Add Main Content Area

## Description
Add the main content area with form inputs and a submit button.

### Code 

```xml
<!-- Main Content Area -->
<DockPanel Background="Bisque">
    <!-- Form Grid with Bindings -->
    <Grid Background="LightGreen" Margin="10" DataContext="{StaticResource UserViewModel}">
        <!-- Form Inputs with Bindings -->
        <!-- Name -->
        <TextBlock Grid.Row="0" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Name:</TextBlock>
        <TextBox Grid.Row="0" Grid.Column="1" Margin="5" Style="{StaticResource FlatTextBox}" Text="{Binding Name}"/>
        <!-- Age -->
        <TextBlock Grid.Row="1" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Age:</TextBlock>
        <TextBox Grid.Row="1" Grid.Column="1" Margin="5" Style="{StaticResource FlatTextBox}" Text="{Binding Age}"/>
        <!-- Current State -->
        <TextBlock Grid.Row="2" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold" >Current State:</TextBlock>
        <ComboBox Grid.Row="2" Grid.Column="1" Margin="5" Style="{StaticResource FlatComboBox}">
            <ComboBoxItem>State 1</ComboBoxItem>
            <ComboBoxItem>State 2</ComboBoxItem>
            <ComboBoxItem>State 3</ComboBoxItem>
        </ComboBox>
        <!-- Submit Button -->
        <Button Grid.Row="3" Grid.Column="1" Margin="5" HorizontalAlignment="Right" Width="100" Click="SubmitButton_Click">Submit</Button>
    </Grid>
</DockPanel>

```
# Step 5: Add Responsive Buttons

## Description
Add responsive buttons in two sets, aligned horizontally.

### Code 

```xml
<!-- Grid for Buttons -->
<StackPanel DockPanel.Dock="Top" Orientation="Horizontal" HorizontalAlignment="Stretch">
    <!-- First set of buttons in DockPanel -->
    <DockPanel>
        <!-- Button1 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button1"/>
        <!-- Button2 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button2"/>
        <!-- Button3 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button3"/>
    </DockPanel>
    <!-- Second set of buttons in StackPanel -->
    <StackPanel Orientation="Horizontal" VerticalAlignment="Top">
        <!-- Button4 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button4"/>
        <!-- Button5 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button5"/>
        <!-- Button6 -->
        <Button 
            Height="30px"
            Width="100px"
            Margin="10,10,10,10"
            Content="Button6"/>
    </StackPanel>
</StackPanel>
```
# Step 6: Build and Run the Application 

## Description
Build the solution and run the application to view the MainWindow window.

### Code-behind Part 

```csharp
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media.Animation;

namespace Nieze.WPF.Labs.Lab3
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void SubmitButton_Click(object sender, RoutedEventArgs e)
        {
            // Create a DoubleAnimation to animate the opacity of the canvas elements
            DoubleAnimation animation = new DoubleAnimation();
            animation.From = 1.0; // Fully opaque
            animation.To = 0.0; // Fully transparent
            animation.Duration = TimeSpan.FromSeconds(1); // Animation duration

            // Set the animation to target the Opacity
            firstCanvas.BeginAnimation(Canvas.OpacityProperty, animation);
            circleCanvas.BeginAnimation(Canvas.OpacityProperty, animation);
            secondCanvas.BeginAnimation(Canvas.OpacityProperty, animation);
        }
    }
}
```
# Step 7: Create UserViewModel Class

## Description
Create a `UserViewModel` class to handle data binding

### Code 

```csharp
namespace Nieze.WPF.Labs.Lab3;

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
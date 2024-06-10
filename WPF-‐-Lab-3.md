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

# Step 3: Add Copyright 

## Description
Add Copyright elements next to Center-aligned Menu Buttons DockPanel

### Code 

```xml
<!-- Copyright -->
<TextBlock DockPanel.Dock="Bottom" Background="LightYellow" HorizontalAlignment="Left"   Padding="5">
         <Run Text="Copyright © "/>
         <Run Text="2024"/>
         <Run Text=" Your Company Name. All rights reserved."/>
</TextBlock>
```

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/1a77e3bd-4691-41d1-904a-ec8bd4252631)

# Step 4: Add Canvas Elements

## Description
Add the Canvas elements content next to Copyright text boxes.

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

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/733e5e8d-7b9b-489e-91b7-bce3c8a95253)


# Step 5: Add Responsive Buttons

## Description
Create a main DockPanel and add into it a horizontal buttons. 

### Code 

```xml
<DockPanel Background="Bisque">
    <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" HorizontalAlignment="Stretch">
        <!-- Grid for Buttons -->
        <WrapPanel HorizontalAlignment="Center" VerticalAlignment="Top">
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button1"/>
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button2"/>
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button3"/>
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button4"/>
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button5"/>
            <Button 
             Height="30px"
             Margin="10,10,10,10"
             Content="Button6"/>
        </WrapPanel>

    </StackPanel>
</DockPanel>
```

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/d76f69a8-6d97-465f-aff8-0b0bbef65fce)


# Step 6: Form input with Grid 

## Description
Add the Grid that will contains a form, the form will contains two text boxes and a combo box.

### Code

```xml
 <!-- Form Grid with Bindings -->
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
     <!-- Form Inputs with Bindings -->
     <TextBlock Grid.Row="0" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Name:</TextBlock>
     <TextBox Grid.Row="0" Grid.Column="1" Margin="5" />
     <TextBlock Grid.Row="1" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold">Age:</TextBlock>
     <TextBox Grid.Row="1" Grid.Column="1" Margin="5"  />
     <TextBlock Grid.Row="2" Grid.Column="0" Margin="5" VerticalAlignment="Center" FontWeight="Bold" >Current State:</TextBlock>
     <ComboBox Grid.Row="2" Grid.Column="1" Margin="5">
         <ComboBoxItem>State 1</ComboBoxItem>
         <ComboBoxItem>State 2</ComboBoxItem>
         <ComboBoxItem>State 3</ComboBoxItem>
     </ComboBox>
     <!-- Submit Button -->
     <Button Grid.Row="3" Grid.Column="1" Margin="5" HorizontalAlignment="Right" Width="100" >Submit</Button>
 </Grid>
```

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/5a259be0-ea79-4bd8-81b2-8bad52f12be5)


# Step 7: Create UserViewModel Class

## Description
Create a `UserViewModel` class to handle data binding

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

# Step 8: window resource - DataContext for the form

## Description
Add data binding to UserViewModel in the Grid.   

### Code 

Add window resource to reference the UserViewModel:

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/7c1c467a-0e30-42f1-b5fb-d81d0e7f68bd)

Add the user propreties binding in the text boxes:

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/5e3717c1-3ace-40dc-99cc-1e1389025277)

# Step 9: window resource - style for the form inputs

## Description
Add style for the form inputs via window resources, paste the code below inside the Window.Resources tag.  

### Code 

```xml
 <!-- Style for Flat TextBox -->
 <Style x:Key="FlatTextBox" TargetType="TextBox">
     <Setter Property="BorderThickness" Value="1"/>
     <Setter Property="BorderBrush" Value="Gray"/>
     <Setter Property="Padding" Value="5"/>
     <Setter Property="Margin" Value="5"/>
 </Style>
 <Style x:Key="FlatComboBox" TargetType="ComboBox">
     <Setter Property="BorderThickness" Value="1"/>
     <Setter Property="BorderBrush" Value="Gray"/>
     <Setter Property="Padding" Value="5"/>
     <Setter Property="Margin" Value="5"/>
 </Style>
```

After that we will call the the new style via the x:key in the target ui controls:

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/f35feaa3-0f75-4255-830c-ed0c5e3383f3)

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/bf64b3b3-ab3c-45d6-9e75-40b145517183)

# Step 10: Wrap panel

## Description
Add Wrap panel for a responsive vertical menu before the closing of the main DockPanel tag.

### Code 
```xml
<!-- Grid for Buttons -->
<WrapPanel HorizontalAlignment="Center" VerticalAlignment="Top">
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button1"/>
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button2"/>
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button3"/>
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button4"/>
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button5"/>
    <Button 
            Height="30px"
            Margin="10,10,10,10"
            Content="Button6"/>
</WrapPanel>
````

✅ Now it might looks like 

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/2bde84d0-70d9-40d9-ae02-be81c03c183e)

✅ Execute the app and try resizing the the window in the horizontal way, you will see the menu of buttons on the right changing positions.

# Step 11: Animation

## Description
Add animation to be applied on the canvas after the button submit click.

### Code 

In the code-behind of the main window, write the method below:

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/b35c35db-ee17-4b7e-9fe4-2af1144e71b9)

Now in the submit button tag, add the registration of the click event:

![image](https://github.com/Nieze-BenMansour/Nieze-WPF-Labs/assets/155241795/8540f519-9ad6-46bd-9d9e-e9342955de52)

✅ Now if you press the submit button you will see the animation applied on the canvas in the left.
### 1. **Créez le fichier `ControlTemplates.xaml` :**

![ControlTemplates xaml](https://github.com/user-attachments/assets/f17c810f-85d8-4cbf-aa90-c1937738b311)

### 2. **Modifiez le fichier `CustomWindowChrome.xaml` pour utiliser les templates :**

![CustomWindowChrome xaml](https://github.com/user-attachments/assets/4a2c4080-e4cc-4865-b1e2-1ecd980dd29d)

### 4. **Code-behind (`CustomWindowChrome.xaml.cs`) :**

![image](https://github.com/user-attachments/assets/603a3938-d8bc-46be-bcbb-cbbc455b8938)


### Explication :

- Vous avez déplacé les `ControlTemplate` pour les boutons et les éléments de redimensionnement dans le fichier `ControlTemplates.xaml`.
- Le fichier `CustomWindowChrome.xaml` fait maintenant référence à ces `ControlTemplate` via le dictionnaire de ressources. 
- L'application reste flexible et permet de maintenir la logique de l'interface dans un fichier dédié, rendant votre code plus propre et plus réutilisable.
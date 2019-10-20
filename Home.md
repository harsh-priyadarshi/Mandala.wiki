## Welcome to the Mandala wiki!

### Compatibility
1. Unity Version: Unity 2019.1.2f1 (64-bit) and above

### Setup
1. Install TextMesh Pro.
2. Import Oculus Integration.
3. Import VRExperience_v1.0.0f
4. Open Fordi > ExperienceMachine > Scenes > SampleScene for demo. This can be used as main menu scene.
5. To use and existing scene as a experience scene drop  Fordi > ExperienceMachine > Resources > ExperienceMachine.prefab in it.

### Populating Experience Specific Menu
1. Open Fordi > ExperienceMachine > Resources > ExperienceMachine.prefab
2. Select the particular experience gameobject found under Experiences.
3. Click on the plus button to add a new menu item. Menus can be reordered.

![](https://github.com/harsh-priyadarshi/Mandala/blob/master/Images/Menu.png)

4. Expand the item list and assign menu name, text, command (optional), path (optional) and sprite (optional) for each item.

### Assigning Resources
Each experience has its dependencies. Select each experience to assign the resources required.

![](https://github.com/harsh-priyadarshi/Mandala/blob/master/Images/ResourcesPopulation.png)
1. For mandala experience, enter the mandala scene name in place of mandala name.
2. Enter scene name as location name in location resources.
Note: For each mandala or location resource there must be a scene in the build setting with exact same name. Also, make sure to assign correct type for each resource.

### User Interface Customisation
1. The user interface is fully customizable.
The colours can be customised globally by tweaking the DefaultTheme settings.

![](https://github.com/harsh-priyadarshi/Mandala/blob/master/Images/Theme.png)

This can also be used to create multiple themes for the app.
2. the menu and grid buttons can be customized by tweaking the MenuItem and GridItem prefabs found in Fordi > ExperienceMachine > Resources.

### Scripting API
* **`IOC.cs`:** This is the container class having all core references.
1. `public static T Resolve<T>()` : This can be used to fetch references.

* **`ExperienceDeps.cs`:** This class is mainly used to register dependencies.

* **`MenuSelection.cs`:** This is used to store all resources selected by user while starting a meditation. It can be accessed as:
`IMenuSelection m_menuSelection = IOC.Resolve<MenuSelection>();`

* **`ExperienceMachine.cs`:** This is the main class managing core functionality and different experiences. It should be accessed as:
`IExperienceMachine m_experienceMachine = IOC.Resolve<IExperienceMachine>();`
1. `IExpernenceMachine.CurrentExperience`: It holds the current experience that is running.

* **`Experience.cs`:** This is the class that represents each kind of experience. It is responsible for managing meditation gameplay. There are four experiences currently:
`Home.cs`, `NatureExperience.cs`, `MandalaExperience.cs` and `AbstractExperience.cs`.
1. `OnLoad`: This function is called when an experience is loaded. It can be used to do all shorts of initialisation.
2. `UpdateResourceSelection`: This function is called every time a resource is selected from menu. It should be used to do operations on new resource that was selected from menu.
3. `ExecuteMenuCommand`: This function is called every time a menu item is clicked.

* **`VRMenu.cs`:** This class is responsible for managing the user interface. It can be accessed as:
`IVRMenu` m_vrMenu = IOC.Resolve<IVRMenu>();`
It can be used to open and close menus and check if menu is open:
1. `void OpenMenu(MenuItemInfo[] menuItemInfos);`
2. `void CloseMenu();`
3. `void OpenGridMenu(MenuItemInfo[] menuItemInfos, string title);`
4. `bool IsMenuOpen { get; }`

* **Create New Experience:**
1. Create a class `NewExperience.cs` extending `Gameplay.cs`.
2. Extend the `ExperienceType` enum to include a type for this new experience. Make sure you don't change the order of types.
3. Create an empty gameobject inside Experiences of ExperieinceMachine prefab and attach the `NewExperience.cs` on it.
4. Create a new variable inside `ExperienceMachine.cs` for this new experience. Initialise it in `Awake` and update `GetExperience` methods.

```C#
        public IExperience GetExperience(ExperienceType experience)
        {
            switch (experience)
            {
                case ExperienceType.HOME:
                    return m_home;
                case ExperienceType.NATURE:
                    return m_nature;
                case ExperienceType.MANDALA:
                    return m_mandala;
                case ExperienceType.ABSTRACT:
                    return m_abstract;
                default:
                    return null;
            }
        }

        public IExperience GetExperience(ExperienceType experience)
        {
            switch (experience)
            {
                case ExperienceType.HOME:
                    return m_home;
                case ExperienceType.NATURE:
                    return m_nature;
                case ExperienceType.MANDALA:
                    return m_mandala;
                case ExperienceType.ABSTRACT:
                    return m_abstract;
                default:
                    return null;
            }
        }
```
**Note:** For all new updates it is advised to create new scripts instead of changing the package scripts.

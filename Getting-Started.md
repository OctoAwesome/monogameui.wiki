## Referencing MonogameUI
MonogameUI will probably be available on NuGet, until then you will have to compile it yourself and include the DLL everywhere you need it

## Creating a ScreenManager
To display any Screens you will need a ScreenManager. MonogameUI provides a basic one, called "_BaseScreenComponent_".
Simply create one in your _Game.cs_ and add it to the components.

    BaseScreenComponent screenManager = new BaseScreenComponent(this);
    Components.Add(screenManager);
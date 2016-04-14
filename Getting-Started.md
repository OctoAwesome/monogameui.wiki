## Referencing MonogameUI
MonogameUI will probably be available on NuGet, until then you will have to compile it yourself and include the DLL everywhere you need it

## Creating a ScreenManager
To display any Screens you will need a ScreenManager. First create a new Class and make it inherit from "_BaseScreenComponent_". Create the basic Constructor and override the Method _LoadContent()_. This Method gets called when your ScreenManager initializes and allows you to e.g. set Animations, Skins or navigate to the first Screen.
For now the following will suffice:

    public class ScreenComponent : BaseScreenComponent
    {
        public ScreenComponent(Game game) : base(game){}

        protected override void LoadContent()
        {
            base.LoadContent();
            Frame.Background = new BorderBrush(Color.CornflowerBlue); //Here we set a Background Color.
        }
    }
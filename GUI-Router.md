# GUI Page Navigation

Since Version 1.3 a Router has been implemented. Classes deriving from McGui can be accessed through a URL. With the help of query requests, even methods can be executed. This makes it very easy to Navigate between different GUIs.

## A routed GUI
1. At first a Class needs to be created extending from McGui. A **No-Args-Constructor** is **required**!
2. Use the _@Route_ Annotation to set the URI as a String
3. Now Overload the draw() method from McGui to generate variable Layouts per player, or just initialize the Layout in the super constructor (for static content)
4. Register the GUI at the Router

## A Query
1. Create a method anywhere inside the class. Private methods are recommended.
2. Annotate the method with __@Query(args="queryParameter")__ and add a QueryParameter at the same position. It's also recommended to use the same name
3. Execute a internal Query with a _query()_ method call, or append _?queryParamerter1=1&queryParameter2=2_... during _Navigation.getInstance().push( );_ call.

### Example of a routed GUI with Querymethod
```
@Route(value = "/languages")
public class LanguageList extends McGui {

    public LanguageList() {
        super( TranslatorPlugin.getInstance(), "Languages", new ListLayout( TranslatorPlugin.getInstance(), getElements(), round( Dictionary.getInstance().getLanguages().size() ) / 9 ) );
        query("?lang=de"); //An internal query call that calls the query method of this instance!
    }

   /**
    * This method is used to generate the items for the layout
    */
    private static List<GUIElement> getElements() {
        ArrayList<GUIElement> result = new ArrayList<>();
        for ( Language language : Dictionary.getInstance().getLanguages() ) {
            //Create a GUIPageButton being able to call a query when clicked
            //A GUIPageButton will use the Navigation (no internal query), so a new instance will be created
            GUIPageButton lbl = new GUIPageButton( ChatColor.GOLD + language.getLanguageName(), Material.BOOK, "/languages?lang=" + language.getLanguageKey() );
            lbl.addDescription( "\"" + language.getLanguageKey() + "\"" );
            //Add GUIPageButton
            result.add( lbl );
        }
        return result;
    }

   /**
    * This method is called when a GUIPageButton is clicked.
    * For path "/languages?lang=de":
    * QueryParameter lang = {"de"}
    */
    @Query(args = "lang")
    private void changeLanguage( QueryParameter lang ) {
        //Get the query value for lang
        String key = lang.get( 0 );
        
        //Do some stuff to change the current global language
        Language language = Dictionary.getInstance().getLanguage( key );
        Player player = getPlayer(); //Players are always available when called from query

        if ( player != null && language != null ) {
            if ( !player.hasPermission( "translator.changeLang" ) ) return;
            Dictionary.getInstance().setGlobalLanguage( language );
            Messages.send( player, Translator.tr( lang( player ), "§aChanged global language to ##", language ) );
        }

    }

}
```

### Register a GUI
```
public class TranslatorPlugin extends JavaPlugin {

    @Getter
    private static TranslatorPlugin instance;

    @Override
    public void onEnable() {
        instance = this;
        //Just once register GUI anywhere
        Router.getInstance().registerGUI( LanguageList.class );
    }

}
```
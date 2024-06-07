# File reader

`FileReader` is the class for loading localizable text files from data folder specified in [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration).

* File name should contain language prefix, for example, if you loading file `Menu.xml`, then it should be named `Menu.{language}.xml` in data folder;
* File will be loaded for current language, if current language file does not exist, then the file for default language will be loaded.

## Example

```csharp
public class MyController : Controller
{
    public override ControllerResponse Invoke()
    {
        // It loads Menu.en.xml file
        var myData = FileReader.LoadXDocument("Menu.xml");
        ...
    }
}
```

## If you are loading XML files via LoadXDocument then you can specify file name without extension

```csharp
public class MyController : Controller
{
    public override ControllerResponse Invoke()
    {
        // It loads Menu.en.xml file
        var myData = FileReader.LoadXDocument("Menu");
        ...
    }
}
```

## And just some text files can be loaded (for example, HTML file)

```csharp
public class MyController : Controller
{
    public override ControllerResponse Invoke()
    {
        // It loads Menu.en.xml file
        var myData = FileReader.LoadTextDocument("SomeFile.html");
        ...
    }
}
```

## Files can be cached in memory, that should be specified by the second parameter

```csharp
...
FileReader.LoadTextDocument("SomeFile.html", true);
FileReader.LoadXDocument("Menu", true);
...
```

Files cache can be globally disabled via [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration).


[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/String-table) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Web-context)

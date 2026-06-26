# Views basics

Views are classes specifically designed to generate HTML content.

Each user-created view must be derived from the `View` class.

Views have a limited set of accessible Simplify.Web modules: only modules useful for HTML content generation (to keep code [SOLID](https://en.wikipedia.org/wiki/SOLID)).

## Example

```csharp
public class LoggedUserPanelView : View
{
    public async Task<ITemplate> Get(string userName)
    {
        var tpl = await TemplateFactory.LoadAsync("Shared/LoginPanel/LoggedUserPanel");
        tpl.Add("UserName", userName);
        return tpl;
    }
}
```

## Accessing other views

You can access other views from a view. To do that, use the `GetView<T>()` method.

```csharp
public class LoggedUserPanelView : View
{
    public async Task<ITemplate> Get(string userName)
    {
        var tpl = await TemplateFactory.LoadAsync("Shared/LoginPanel/LoggedUserPanel");
        tpl.Add("SomePanel", await GetView<SomePanelView>().Get());
        return tpl;
    }
}
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Controller-model-binding) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Views-properties)

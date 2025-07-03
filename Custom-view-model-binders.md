# Custom view model binders

To use a custom view model binder, you should register it using `HttpModelHandler.RegisterModelBinder`. It will be added to the binders pipeline, and you should also register it in the IOC container: `DIContainer.Current.Register<MyModelBinder>`.

```csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        ...

        HttpModelHandler.RegisterModelBinder<MyModelBinder>();

        app.UseSimplifyWeb();
    }

    public void ConfigureServices(IServiceCollection services)
    {
        ...

        DIContainer.Current.Register<MyModelBinder>(LifetimeType.Singleton);

        ...
    }
}
```

A binder should be derived from the `IModelBinder` interface.

```csharp
public class MyModelBinder : IModelBinder
{
    public Task BindAsync<T>(ModelBinderEventArgs<T> args)
    {
        // Checking binder applicability
        if (args.Context.Request.ContentType == null || !args.Context.Request.ContentType.Contains("required mime type"))
            return Task.CompletedTask;

        // Deserialization logic
        args.SetModel(/* set deserialized model here to use by controllers */);

        return Task.CompletedTask;
    }
}
```

If you want to use your binder without the default binders, you should clear the binders list first.

```csharp
HttpModelHandler.ModelBindersTypes.Clear();
HttpModelHandler.RegisterModelBinder<MyModelBinder>();
```

One example of a custom model binder is [JsonModelBinder](https://github.com/SimplifyNet/Simplify.Web.Json/blob/master/src/Simplify.Web.Json/Model/Binding/JsonModelBinder.cs).

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Authentication) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-view-model-validators)

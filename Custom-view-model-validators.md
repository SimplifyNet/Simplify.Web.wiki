# Custom view model validators

The model validators are working the same as binders.

To use custom model validator you should register it using `HttpModelHandler.RegisterModelValidator`, it will be added to validators pipeline.

```csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        ...

        HttpModelHandler.RegisterModelValidator<MyModelValidator>();

        app.UseSimplifyWeb();
    }

    public void ConfigureServices(IServiceCollection services)
    {
        ...

        DIContainer.Current.Register<MyModelValidator>(LifetimeType.Singleton);

        ...
    }
}
```

Validator should be deriver from `IModelValidator` interface.

```csharp
public class MyModelValidator : IModelValidator
{
    public void Validate<T>(T model)
    {
        // Validation logic
    }
}
```

If you just want to use your validator without default validators, then you should clear validators list first.

```csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        ...
        HttpModelHandler.ModelValidatorsTypes.Clear();
        HttpModelHandler.RegisterModelValidator<MyModelValidator>();

        app.UseSimplifyWeb();
    }
}
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-view-model-binders)

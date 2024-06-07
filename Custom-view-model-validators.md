# Custom view model validators

Model validators work in the same way as binders.

To use custom model validator you should register it using `HttpModelHandler.RegisterModelValidator`, it will be added to validators pipeline.

```csharp
HttpModelHandler.RegisterModelValidator<MyModelValidator>();

DIContainer.Current.Register<MyModelValidator>(LifetimeType.Singleton);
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
HttpModelHandler.ModelValidatorsTypes.Clear();
HttpModelHandler.RegisterModelValidator<MyModelValidator>();
}
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-view-model-binders)

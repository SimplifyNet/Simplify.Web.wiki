# Custom view model validators

Model validators work in the same way as binders.

To use a custom model validator, you should register it using `HttpModelHandler.RegisterModelValidator`. It will be added to the validators pipeline.

```csharp
HttpModelHandler.RegisterModelValidator<MyModelValidator>();
DIContainer.Current.Register<MyModelValidator>(LifetimeType.Singleton);
```

A validator should be derived from the `IModelValidator` interface.

```csharp
public class MyModelValidator : IModelValidator
{
    public void Validate<T>(T model, IDIResolver resolver)
    {
        // Validation logic
    }
}
```

If you want to use your validator without the default validators, you should clear the validators list first.

```csharp
HttpModelHandler.ModelValidatorsTypes.Clear();
HttpModelHandler.RegisterModelValidator<MyModelValidator>();
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-view-model-binders)

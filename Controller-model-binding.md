# Controller model binding

A view model is an object parsed from the request body (for example, a JSON string) or the query string.

* The view model can be accessed via the controller's `T Model` property;
* To access the view model asynchronously, first, you should call the `ReadModelAsync` method; otherwise, the model will be accessed synchronously on the first `T Model` access.
* The view model will be parsed from the request only on the first `ReadModelAsync` call or on the first `T Model` access.

To work with view models, you should use `Controller2<T>`, `Controller<T>`, or `AsyncController<T>` base classes for your controller, and then specify a model type in the type parameter `T`.

## Example

### View model class

```csharp
public class LoginViewModel
{
    [Required]
    public string UserName { get; set; }

    [Required]
    public string Password { get; set; }

    public bool RememberMe { get; set; }
}
```

### Controller

```csharp
public class LoginController : AsyncController<LoginViewModel>
{
    public override async Task<ControllerResponse> Invoke()
    {
        await ReadModelAsync();

        // Accessing serialized model
        if (Model.Password == ... && Model.UserName == ...)
        {
            ...
        }

        ...
    }
}
```

### Form

```html
<form method="post">
    <input type="text" name="UserName" />
    <input type="Password" name="Password" />
    <input type="checkbox" name="RememberMe"/> Remember me
    <button type="submit">Login</button>
</form>
```

*Note that the model serialization and validation will be executed only on the first `ReadModelAsync` call or `Model` property access.*

By default, the view model will be serialized from the HTTP GET query string or the HTTP POST form data (depending on the current request method).
For a JSON type of data, you can use the [JSON serializer](https://github.com/SimplifyNet/Simplify.Web.Json).

### Property types

Supported view model property types by default: `string`, `bool`, `bool?`, `int`, `int?`, `decimal`, `decimal?`, `DateTime`, `DateTime?`, `long`, `long?`, and enum types.

For `DateTime` serialization, you can use the `Format` attribute (from the `Simplify.Web.Model.Binding.Attributes` namespace).
With this attribute, you can specify the source data format, for example: `[Format("dd.MM.yyyy Hh:mm")]`

### Property validation

All validation attributes can be found in the `Simplify.Web.Model.Validation.Attributes` namespace.

Available property validation attributes by default:

* `[Required]` - indicates that the field is required (can be set for any supported field types);
* `[MaxLength(5)]` - specifies string property maximum length;
* `[MinLength(2)]` - specifies string property minimum length;
* `[EMail]` - string property should be a valid e-mail address;
* `[Regex("^[a-zA-Z]+$")]` - string property should match the specified regular expression;
* `[Max(5)]` - specifies numerical property maximum value;
* `[Min(5)]` - specifies numerical property minimum value;
* `[Range(1, 5)]` - specifies numerical property range of allowed values;

### Custom validation attribute error messages

All validation attributes specified above support custom error messages, either directly from the string table or by specifying a string.

When specifying a custom error message, by default it will try to load the string from `StringTable` by its label ID, for example:

#### The model

```csharp
public class LoginViewModel
{
    [Required("NotifyUserNameIsRequired")]
    public string UserName { get; set; }
}
```

#### The default `StringTable.en.xml` from App_Data

```xml
<?xml version="1.0" encoding="utf-8" ?>

<items>
    <item name="NotifyUserNameIsRequired" value="User name is required" />
</items>
```

If you want to specify an error message without `StringTable`, you should set the second attribute parameter `isMessageFromStringTable` to false, for example:

```csharp
public class LoginViewModel
{
    [Required("User name is required", false)]
    public string UserName { get; set; }
}
```

### Custom validation attributes

You can create your own custom validation attribute by inheriting from `Simplify.Web.Model.Validation.Attributes.ValidationAttribute`.

For validation, in the overridden `Validate(object? value, PropertyInfo propertyInfo, IDIResolver resolver)` method, you should throw an exception if the `value` parameter is invalid.

[Full example](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Classic)

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Controller-properties) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Views-basics)

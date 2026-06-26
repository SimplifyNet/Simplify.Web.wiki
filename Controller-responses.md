# Controller responses

All default controllers responses can be found in `Simplify.Web.Responses` namespace.

## StaticTpl

Loads specified template and puts it to the data collector (template data will be added to the `MainContent` variable of the `DataCollector`).

* StaticTpl(string templateFileName) - just loads and puts template data to the `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
    return StaticTpl("Default");
}
```

* StaticTpl(string templateFileName, string title) - the same as above, but also adds a site title into the `Title` variable of `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
    return StaticTpl("MyPageTemplate", StringTable.MyPageTitle);
}
```

## Tpl

Puts a string into the `MainContent` variable of the `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
    return Tpl("Some text");
}
```

```csharp
public override ControllerResponse Invoke()
{
    return Tpl("Some text", StringTable.MyPageTitle);
}
```

```csharp
public override ControllerResponse Invoke()
{
    return Tpl(TemplateFactory.Load("MyPageTemplate").Get(), StringTable.MyPageTitle);
}
```

## InlineTpl

The same as `Tpl`, but at first parameter you can specify exact `DataCollector` variable name.

```csharp
public override ControllerResponse Invoke()
{
    return InlineTpl("LoginControl", TemplateFactory.Load("LoginControlTemplate").Get());
}
```

## Redirect

Redirects the client to an URL or by specifying a redirection type.

```csharp
public override ControllerResponse Invoke()
{
    return Redirect("http://somelink.com");
}
```

```csharp
public override ControllerResponse Invoke()
{
    return Redirect(RedirectionType.PreviousPage);
}
```

## Content

Sends a string to the client and HTML page will not be generated.

```csharp
public override ControllerResponse Invoke()
{
    return Content("Some string");
}
```

## StatusCode

Same as `Content` response, just semantically different. You can clearly specify the HTTP response status code with optional response.

```csharp
public override ControllerResponse Invoke()
{
    return StatusCode(204);
}
```

## NoContent

Same as `StatusCode` with HTTP status code equals to 204.

```csharp
public override ControllerResponse Invoke()
{
    return NoContent();
}
```

## Json

Sends a JSON to the client and HTML page will not be generated. The object to serialize is required.

```csharp
public override ControllerResponse Invoke()
{
    return Json(myObject);
}
```

## File

Sends a file to the client

```csharp
public override ControllerResponse Invoke()
{
    return new File("MyFile.txt", "text/plain", Encoding.UTF8.GetBytes("My file content"));
}
```

## ViewModel<T>

Serializes a view model and puts it into a template, then that template will be put into the `MainContent` variable of the `DataCollector`.

```csharp
public class LoginViewModel
{
    [Required]
    public string UserName { get; set; }

    [Required]
    public string Password { get; set; }

    public bool RememberMe { get; set; }
}

public override ControllerResponse Invoke()
{
    var model = new LoginViewModel {UserName = "Foo"};
    return new ViewModel<LoginViewModel>("LoginPage", model);
}

```

## Json serializers

There are two types of JSON responses: the [built-in](https://github.com/SimplifyNet/Simplify.Web/blob/master/src/Simplify.Web/Responses/Json.cs) one using `System.Text.Json`, and an external one using `Newtonsoft.Json`. The external version lives in its own [repository](https://github.com/SimplifyNet/Simplify.Web.Json).

## Aliases

For each response there is a method in controllers base class with the same name as the name of the controller response class, so you don't need to specify `new` keyword for built-in controller responses.

### Example

```csharp
public override ControllerResponse Invoke()
{
    return StatusCode(204);
}
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Controller-routing) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Controller-properties)

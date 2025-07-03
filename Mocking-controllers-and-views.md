# Mocking controllers and views

Mocking of views and controllers is available by default because all controller base properties are virtual. You can use mocking frameworks such as [Moq](https://github.com/Moq/moq4) to do mocking.

## Mocking example

Testing that the default controller returns `StaticTpl` with the "Default" template name to load.

### Source controller

```csharp
[Get("/")]
public class DefaultController : Controller
{
    public override ControllerResponse Invoke()
    {
        return new StaticTpl("Default");
    }
}
```

### Test

```csharp
[TestFixture]
public class DefaultPageControllerTests
{
    [Test]
    public void Invoke_Default_MainContentSet()
    {
        // Arrange
        var c = new Mock<DefaultController> { CallBase = true };

        // Act
        var result = c.Object.Invoke();

        // Assert
        Assert.AreEqual("Default", ((StaticTpl)result).TemplateFileName);
    }
}
```

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-controller-response) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Authentication)

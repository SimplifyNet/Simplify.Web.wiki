# Dependency injection

Dependency injection is used by default via the [Simplify.DI](https://github.com/SimplifyNet/Simplify/wiki/Simplify.DI) IOC container for all classes in Simplify.Web, including user controllers and views.

* Controllers and views are registered automatically in the IOC container when the framework starts by passing the `true` parameter to `UseSimplifyWeb` or `UseSimplifyWebNonTerminal` methods, or by manually calling `RegisterSimplifyWeb` on the `IDIRegistrator` interface of the IOC container.
* If your controllers or views use constructor injection, you should register those dependencies before the web application starts or before manually calling the IOC container's `Verify` method.

Please refer to [Simplify.DI](https://github.com/SimplifyNet/Simplify/wiki/Simplify.DI) for registration details.

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Lists-generator) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Custom-Simplify.Web-bootstrapper)

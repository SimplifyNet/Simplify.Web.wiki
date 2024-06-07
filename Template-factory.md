# Template factory

`TemplateFactory` is the class for loading HTML templates.

* You can load templates by `Load("template name")` or `LoadAsync("template name")` methods;
* Templates loads from specified templates folder in [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration) or from current assembly (this option can also be enabled in [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration));
* Templates can be cached in memory (this option can also be enabled in [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration));
* For static pages it is recommended to use respective `StaticTpl` controller response instead of `TemplateFactory`.

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Static-content) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Data-collector)

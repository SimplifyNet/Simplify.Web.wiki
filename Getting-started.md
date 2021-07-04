# Getting Started

To create your first Simplify.Web application you can first install the templates package from nuget.org:

```console
dotnet new -i Simplify.Web.Templates
```

| Template | Short Name |
| :------ | :------ |
| Angular template | sweb.angular |
| Api template | sweb.api |
| Minimal template | sweb.minimal |
| Windows service hosted api template | sweb.api.windowsservice |
| Simplify.Scheduler hosted api template | sweb.api.scheduler   |

Use the short name to create a project based on selected template:

```console
dotnet new sweb.angular -n HelloWorldApplication
```

Then just run it (it will download required nuget and npm packages at first build).

## Examples

Below is the list of sample applications showing different variations of Simplify.Web usage:

* [Only as an API backend with Angular + Bootstrap UI SPA](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Angular)
* [Simple Kestrel-based Application with backend page](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Kestrel)
* [Kestrel-based Application with backend HTML generation, localization, authentication](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Classic)
* [Only as an API backend with Vue.js + Bootstrap UI SPA](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Vue)
* [Only as an API backend with Vue.js + Element UI SPA](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Vue.Element)
* [Simple Kestrel-based Application hosted as windows-service](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.WindowsServiceHosted)

[Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Main-Simplify.Web-principles)

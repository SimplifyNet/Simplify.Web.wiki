# Getting Started

To create your first Simplify.Web application, first install the templates package from nuget.org:

```console
dotnet new -i Simplify.Web.Templates
```

| Template | Short Name |
| :------ | :------ |
| Angular template | sweb.angular |
| API template | sweb.api |
| Minimal template | sweb.minimal |
| Windows service hosted API template | sweb.api.windowsservice |
| Simplify.Scheduler hosted API template | sweb.api.scheduler |

Use the short name to create a project based on the selected template:

```console
dotnet new sweb.angular -n HelloWorldApplication
```

Then just run it (it will download required NuGet and npm packages at the first build).

## Examples

Below is a list of sample applications showing different variations of Simplify.Web usage:

* [API backend with Angular + Bootstrap UI SPA](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Angular)
* [API only](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Api)
* [Kestrel-based application with backend HTML generation, localization, authentication](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.Classic)
* [Simple Kestrel-based application hosted as a Windows service](https://github.com/SimplifyNet/Simplify.Web/tree/master/src/SampleApps/SampleApp.WindowsServiceHosted)

[Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Main-Simplify.Web-principles)

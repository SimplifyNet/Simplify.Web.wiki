# Language manager

`LanguageManager` is the class which provides current language info, functionality to change current request/user language.

## Properties and methods

* `Language` - current request language;
* `SetCookieLanguage("en")` - creates cookie language variable, which will be used on a next requests and will set user request language;
* `SetCurrentLanguage("en")` - sets language only for the current request.

## Logic of setting language by framework

On begin request:

1. Set language from cookie if `AcceptCookieLanguage` settings is set to `true`;
1. If there is no cookie language and [Simplify.Web configuration](https://github.com/SimplifyNet/Simplify.Web/wiki/Simplify.Web-configuration) `AcceptHeaderLanguage` is set to `true` then HTTP request header language will be used;
1. If header language usage is disabled, then the default language from Simplify.Web configuration will be used instead.
1. If there is an error setting default language then invariant language will be used instead.

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Dynamic-environment) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Redirector)

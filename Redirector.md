# Redirector

`Redirector` is the class which providers a client redirection.

You can redirect client to a specified URL or by specifying a redirection type.

## Available redirection types

* `RedirectUrl` - redirects client to a specified URL: `Redirector.Redirect(RedirectionType.RedirectUrl, "http://someurl")`;
* `LoginReturnUrl` - redirects client to an URL stored on unauthorized page access after which client was redirected to login page;
* `PreviousPage` - redirects client to a previous visited page (after each request framework stores current visited URL in a client cookie(until session ends)). If there is no previous page URL, then the client will be redirected to a default page;
* `PreviousPageWithBookmark` - the same as `PreviousPage` but you can also specify a bookmark on that page;
* `CurrentPage` - redirects client to the current page (refreshes the page);
* `DefaultPage` - redirects client to the default page (site root).

* It is recommended to use respective `Redirect` controller response instead of `Redirector` directly.

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Language-manager) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/Lists-generator)

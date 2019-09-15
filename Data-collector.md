# Data collector

`DataCollector` is a class which combines all HTML page data together.

* All user controllers should put HTML data to it;
* When a page build starts, the master template will be loaded, data from `DataCollector` will be inserted to it and sent to client;
* It is recommended to use respective `Tpl`, `StaticTpl` controller responses instead of `DataCollector` directly.

[<< Previous page](https://github.com/SimplifyNet/Simplify.Web/wiki/Template-factory) [Next page >>](https://github.com/SimplifyNet/Simplify.Web/wiki/String-table)

# Security maintenance

GroceryShop dependencies updated: jQuery 3.7.1, jQuery.Validation 1.21.0, Newtonsoft.Json 13.0.3. Vendored jQuery scripts were replaced with the official NuGet package files. Generated build output, IDE caches and restored NuGet packages are no longer tracked.

Before building, restore NuGet packages for GroceryShop/GroceryShop/GroceryShop.sln in Visual Studio with the .NET Framework 4.7.2 targeting pack. A complete build was not available on the remediation machine. Review and test this old learning application before deploying it.

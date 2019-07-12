The following settings will be installed at the following location: /sitecore/system/Settings/Foundation/Speedy/Speedy Global Settings

| Field Name | Example Values     | Notes |
| ------------- |:------------------------:|:-----:|
| EndpointURL         | https://nodeapicritical.azurewebsites.net/critical/ |  This URL points to your hosted version of the node JS web application that run the critical script. [Read more about production mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode) |
| ShouldRegenerateOnEverySaveEvent  | true/false      |  Attempt to generate critical on save of each page. Critical must be enabled on a page for this to kick in. |
| CookieExpirationDays | 10      |  When first pass only mode is enabled this controls how long the cookie is valid for.  [Read More](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode) |
| DeferJSLoadForMilliseconds  |   4000    |  This value is in milliseconds. [Read More](https://github.com/Aceik/Sitecore-Speedy/wiki/Extra-Info------Deferred-Javascript) |
| DeferCSSLoadForMilliseconds |  5500    | Value in milliseconds.   We are using Critical CSS to make sure FCP happens nice and early without the need for external CSS assets.  This value controls how long we wait until the external assets are asked to kick into gear.  | 
| DeferFallbackForMilliseconds  |   5000   |  Value in milliseconds.  [Read about first pass mode](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode)  |
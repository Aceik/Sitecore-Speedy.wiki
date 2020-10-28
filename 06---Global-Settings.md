The following settings will be installed at the following location: /sitecore/system/Settings/Foundation/Speedy/Speedy Global Settings

| Field Name | Example Values     | Notes | Version |
| ----|:----------------:|:-----:|:-----:|
| EndpointURL         | https://myapidomain/critical/ |  This URL points to your hosted version of the node JS web application that run the critical script. [Read more about production mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode) | V9 |
| CookieExpirationDays | 10      |  When first pass only mode is enabled this controls how long the cookie is valid for.  [Read More](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode) | V9, V10|
| DeferJSLoadForMilliseconds  |   4000    |  This value is in milliseconds. [Read More](https://github.com/Aceik/Sitecore-Speedy/wiki/Extra-Info------Deferred-Javascript) | V9, V10 |
| DeferCSSLoadForMilliseconds |  5500    | Value in milliseconds.   We are using Critical CSS to make sure FCP happens nice and early without the need for external CSS assets.  This value controls how long we wait until the external assets are asked to kick into gear.  | V9, V10|
| DeferFallbackForMilliseconds  |   5000   |  Value in milliseconds.  [Read about first pass mode](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode)  | V9, V10|
| ShouldRegenerateOnEverySaveEvent  | true/false      |  Generate critical on save of each page. Critical must be enabled on a page for this to kick in. **Use with caution.** | V9 |
| ShouldGenerateOnScheduledTask  | true/false      |  Attempt to generate critical on scheduled Task. Critical must be enabled on a page for this to kick in. The Configuration Role for the server must be set to ContentManagement OR ContentDelivery | V9 |
| DefaultCriticalWidth | pixels | If no width for the critical generation is specified for an individual Item, this global setting will be used instead.  | V9 |
| DefaultCriticalHeight | pixels | If no height for the critical generation is specified for an individual Item, this global setting will be used instead.  | V9 |
| RemoteFontMap | JSON (See [/scripts/Critical.json](https://github.com/Aceik/Sitecore-Speedy/blob/master/src/Foundation/Speedy/code/Scripts/Critical.json) for example JSON) | On a production environment (Configuration Role = CM or CD) this setting provides a set of find and replace values in order to correct the Fonts issue. See /scripts/Critical.json for example JSON  | V9 |
| Enable Debug | True/Fale | Turns off all the programmatic cache that is used by the Asset Link Renderer to build the Critical CSS block from SXA assets and asset lists for dynamic load  | V10 |
The following settings will be located in the 'Speedy' section on each page.

| Field Title| Example Values     | Notes |
| ------------- |:------------------------:|:-----:|
| Enable Speedy for this Page | true/false |  Enable all Speedy Layout features for this page. |
| Enable Stylesheet Defer| true/false      | Enable deferred CSS asset technique on this page.   Enable Speedy for this Page must also be true. |
| Use cookies to detect first pass | true/false      | [read more](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode) |
| SpecialCaseCriticalCSS | Text | Allows you to enter CSS styles that will be inlined especially for this page during critical display |
|Critical View Port Width| 1800 | In [production mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode) this will be sent the Critical API. |
|Critical View Port Height| 1200 | In [production mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode) this will be sent the Critical API. |
|CSS Fallback Experience Selector| **See Example Below Table** | This setting allows us to provide a basic [fallback experience](https://github.com/Aceik/Sitecore-Speedy/wiki/11---Fallback-Experience) without writing extra JS code. It is a CSS selector.  The DOM elements selected will by hidden and then shown again when deferred asset load completed. 



# CSS Fallback Experience Selector
`{
	'display_unset' : { 'selector': 'div.component.contact-dropdown, div.component.search-button, div.component.myaccount-dropdown' },
	'display_block' : {}
}`
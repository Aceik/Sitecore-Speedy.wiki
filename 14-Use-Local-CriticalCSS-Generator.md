From V10 onwards this is not supported. 

***

**_Available in the 9.3 version of Speedy.**

* Use the main.js in the scripts folder to run as local CriticalCSS Generator (node application), Follow the below instructions
* Default port that the main.js is setup is 3000. It can be updated in critical.json in the scripts folder.
* Run `node main.js` to launch the CriticalCSS generator node application.
* Update the setting Speedy.UseLocalCriticalCssGenerator in the below config file to `true`.
> App_Config\Include\Speedy\Foundation\Foundation.Speedy.Settings.config
* Update the Endpoint URL at `/sitecore/system/Settings/Foundation/Speedy/Speedy Global Settings` _(Default : http://localhost:3000)_

Once the configuration changes are deployed, you should now be able to use the Generate Critical Ribbon command in local development Envrionment
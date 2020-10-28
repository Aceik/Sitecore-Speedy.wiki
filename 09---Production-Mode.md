The following documentation is **not** relevant **for versions v10 and later.** From V10 onwards the same installation process can be used for all environments.

***

   - For production the process of generation critical can be automated. As your application is likely public facing it will likely have a public URL that can be used by another application to ready the HTML/CSS and generate that critical for any page on your website.
   - We achieve this via a OnSave event in Sitecore that will restore the Critical HTML on the item when that Item is saved.

   - The OnSave event is patched in via:  
   > App_Config\Include\Speedy\Foundation\Foundation.Speedy.Events.config

   - On save this will call an external API that will run "npm critical" and pass back the critical CSS in a JSON object. 

   - [API Example:](https://nodeapicritical.azurewebsites.net/critical/?url=https%3A%2F%2Fwww.australia.com%2Fen&width=1900&height=1800) 

   - This is a hosted node script that is availabe in this repostory [in a seperate repository](https://github.com/TomTyack/CriticalCSSAPI.git)
   - It can be easily hosted on a free tier of Azure Webapps.

   - The Hosted Node API uses https://www.browserless.io/ which is essentially a service that will run the chromium npm tool.  This is a little difficult to host on Azure at present although has been raised as a feature request in the future. https://www.browserless.io/ has limits on the free APIs so if you need a lot of Critical generation calls you may need to purchase a higher tier.

### Node Settings  (Production Mode)

| Setting Name  | Example Values           | Notes |
| ------------- |:------------------------:|:-----:|
| url      | https%3A%2F%2Fwww.australia.com%2F |  This is an encoded URL that Critical will scan to produce a Critical CSS result.  This URL should be publicly accessable or the generation will fail. |
| width  | 1800      |  Width in pixels that Critical will use to generate the critical viewport CSS for |
| height | 1100      |  Height in pixels that Critical will use to generate the critical viewport CSS for |
| fontmap (To be implemented in production mode) |    See /scripts/Critical.json for example JSON      | Critical has issues dealing with Font Paths. So after we have generated with a first pass/run  we inspect the generated Critical CSS.  You can then create an array of values to find and replace invalid paths so that the issue is corrected.    |
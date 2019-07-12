After following the above instructions its time to run the Lighthouse Audit in your browser and check your page speed score. 

Different pages will have different features, javascript and appearance. The end result that you get using these techniques can be different on every page.

At the end of the day what your trying to achieve is something like this:

- Display the HTML and CSS of the viewport so that First Contentful Paint happens as soon as possible.  Hide DOM object that require javascript to be full loaded. 

- After a certain period start loading external resources. 

- After loading resources begin to show DOM object that require all the javascript to be loaded and parsed by the browser. These resources are original hidden using Vanilla JS and are now made visible. [Fallback Experience](https://github.com/Aceik/Sitecore-Speedy/wiki/11---Fallback-Experience)

##### NOTE:  Javascript by far has the most impact on this whole process as it is the most expensive asset a users browser will download, parse (code parse) and ultimately run. [Read More](https://github.com/Aceik/Sitecore-Speedy/wiki/Extra-Info------Deferred-Javascript)

This module has some options available for tweaking and retesting. 

* Defer JS Load For Milliseconds [global settings](https://github.com/Aceik/Sitecore-Speedy/wiki/06---Global-Settings)
* Defer CSS Load For Milliseconds [global settings](https://github.com/Aceik/Sitecore-Speedy/wiki/06---Global-Settings)
* Defer Fallback Load For Milliseconds [global settings](https://github.com/Aceik/Sitecore-Speedy/wiki/06---Global-Settings)
* CSS Fallback Experience Selector  [pagesettings](https://github.com/Aceik/Sitecore-Speedy/wiki/07---Page-Settings)

If you experience flashing or jumping content after page load, [see our tips on](https://github.com/Aceik/Sitecore-Speedy/wiki/12---Troubleshooting) dealing with Critical display issues. 

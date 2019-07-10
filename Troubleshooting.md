# Issue 1: Flashing, expanding and moving content when the Deferred stylesheets kick in. 

The critical CSS generator isn't perfect. Your likely to have multiple stylesheets competing for stylesheet priority. As a result, some tweaks need to be made if you hit major loading issues.  

## Background Information
* When loading in deferred mode the order that the stylesheets load can uncover some unexpected styling results.
* Particularly when you have multiple stylesheets that have styles affecting the same DOM elements. If the stylesheets have slightly different CSS properties than this can cause some unwanted flashing and dynamic resizing. 
* At the end of loading, this all sorts itself out the styles with the highest priority will win out.  Its the process of loading these stylesheets one by one that can cause the unwanted visual load affects. 
* Use tip 1, followed by Tip 2 below to identify the offending style in each case. Then use Tip 3 to save the fixes into your page load process.

# Debugging Tip 1 - Technique:  A quick way to debug load issues is to:
* View the source of the page you want to fix.
* Copy the source into a file called index.html in the webroot so that you can load the file via www.yourdomain.com.au/index.html
* Make changes to the raw HTML structure in the index.html file to see how it impacts the page load. 
* Try removing the Script load feature at the top of the CSS loading feature at the bottom to see how it impacts. 
* Change the order of the deferred CSS assets as this can also highlight CSS issues. 

# Debugging Tip 2: 
* You may need to identify which css class is causing a particular load issue. Try using the web developer console in chrome to remove styles one-by-one to identify the offending style.
* Identify the location, and classes that might be responsible. 

# Fix CSS - Tip 3: 
* Using the debugging tips above you can identify which CSS styles may be causing unwanted load time display issues.
* Take the highest priority CSS properties after all loading is complete. These will likely be the styles at the top of the list in the Web Developer Tools within chrome. 
* Re-apply these high priority CSS properties via the field in the CMS on each page called 'SpecialCaseCriticalCSS'. 
* To make these special cases the highest priority try more specific CSS targeting or the !important flag.
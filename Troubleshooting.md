### Issue 1: Flashning content when the Deferred stylesheets kick in

* This can be due to the Critical CSS being slightly different to the CSS that the stylesheets load in later on.
* Use tip 1, followed by Tipe 2 below to identify the offending style in each case. 

Debugging Tip 1 - Technique:  A quick way to debug load issues is to:
* View the source of the page you want to fix.
* Copy the source into a file called index.html in the webroot so that you can load the file via www.yourdomain.com.au/index.html
* Make changes to the raw HTML structure in the index.html file to see how it impacts the page load. 
* Try removing the Script load feature at the top of the CSS loading feature at the bottom to see how it impacts. 
* Change the order of the deferred CSS assets as this can also highlight CSS issues. 

Debugging Tip 2: 
* You may need to identify which css class is causing a particular load issue. Try using the web developer console in chrome to remove styles one-by-one to identify the offending style.

Debugging Tip 3: 
* When loading in deferred mode the order that the stylesheets load can uncover some unexpected styling results. 
Two points before we dive into a full explanation on First Pass Mode. 

1) It seems as though Google Page Speed Insights doesn't pay attention to cookies etc. 
2) With correct Cache Headers set for Javascript and CSS external assets, the user's browser will normally cache assets in the browser's cache.  

Armed with the above knowledge the techniques it seems like deferred asset load is really only necessary the very first time a user hits a page. 

* First Pass = Give them the fastest page load experience we can by using Critical CSS and Deferred asset loading techniques in the layout.  During the first pass we provide a fallback experience. [Read more ...](https://github.com/Aceik/Sitecore-Speedy/wiki/11---Fallback-Experience)
* Second Pass + = Old school HTML structure can now be used as browser cache give us all the same speed benefits. 


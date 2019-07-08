### Issue 1: Flashning content when the Deferred stylesheets kick in

* This can be due to the Critical CSS being slightly different to the CSS that the stylesheets load in later on.
* Use tip 1, followed by Tipe 2 below to identify the offending style in each case. 

Debugging Tip 1: 
* You may need to identify which css class is cauing the issue. Try using the web developer console in chrome to remove styles one-by-one to identify the offending style.

Debugging Tip 2: 
* When loading in deferred mode the order that the stylesheets load can uncover some unexpected styling results. 
* To change the ordering that stylesheets are rendered, go into Sitecore and adjust the SortOrder field that is under the "Appearance" Tab.  The Standard Values box will need to be checked to do so.
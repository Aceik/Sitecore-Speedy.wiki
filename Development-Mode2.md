 For development mode you can find the critical generation node script in /scripts/Critical.js

   - on the command line run "npm install" in the folder \src\Foundation\Speedy\code\ of this repository once checked out.
   - Update the setting file \src\Foundation\Speedy\code\Critical.json
      -- itemid = Set the Sitecore item ID of the page in Sitecore
	  -- host = Set this to your local development environment URL
	  -- width = The viewport width of the Critical CSS you require
	  -- height = The viewport height of the Critical CSS you require
	  -- fontmap -- The critical generator sometimes makes a mess of the font paths.  Once you have done a first critical Generation you can fix these by supplying an array of find and replace objects.  See the default examples. 
   - From the same folder (\src\Foundation\Speedy\code) on the command line run 
		> "node ./Scripts/Critical.js main"
   - Now login to Sitecore to verify the Critcal CSS field has been populated.  The field with the title "Generated Critical HTML" under the Critical section.
Javascript is expensive. 

This is [well documented](https://medium.com/@addyosmani/the-cost-of-javascript-in-2018-7d8950fbb5d4).

It's a programming language run on the client side.  

A users browser must parse all non-deferred javascript before First Contentful Paint (FCP) can occur. For Page Speed scores, this has major implications.  

We still want Javascript to run but to get good scores we must defer it until after FCP occurs to get a good score.

After trialling many techniques I came [across this fantastic blog](https://www.html5rocks.com/en/tutorials/speed/script-loading/) on HTML Rocks. It seems to deliver the best results while also allowing the scripts to load in a particular order, which is very important for a lot of existing pages. The blog was written in 2013 but still seems very relevant. Nice work Jake Archibald. 


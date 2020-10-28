In reality there is nothing simple about getting Critical and Javascript to play together. 

This process will take some trial and error, the aim of which is to present the user with an experience that is so quick that they don't notice any strange behaviour at all.

Strange behaviour usually includes flashing or mutating elements (in the blink of an eye) as the deferred page load assets are loaded into the DOM.  This is due to the fact 
that these assets are delayed and once they are loaded they each impact the DOM in turn.

So how do we handle this?

### Flashing **(Less of a problem in V10 and later)**

Hide components/features that require complex Javascript interactions until the Javascript library is ready.  After which we reshow the component.  [Read more about how to implement](https://github.com/Aceik/Sitecore-Speedy/wiki/11---Fallback-Experience)

### Font Replacement **(not available in V10 and later)**

It seems that critical npm has some issues with font paths. The critical node script in this repository does have a feature to fix this.

[See the fontmap setting in development mode](https://github.com/Aceik/Sitecore-Speedy/wiki/08---Development-Mode)

[See fontmap setting in production mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode)

The following documentation is **not** relevant **for versions v10 and later. **

***

In order to grab the critical CSS for the viewport, we use an NPM tool.  https://www.npmjs.com/package/critical

Included in this repository are two scripts, one that can be hosted and one that can be run on a local development environment by developers. 

Two modes are available to run the NPM Critical tool depending on what sort of environment your running.
1) [Production Mode](https://github.com/Aceik/Sitecore-Speedy/wiki/09---Production-Mode) -- For public facing websites that are accessible via a public domain. This mode reads from a remote API to generate the Critical CSS. 
2) [Development Mode](https://github.com/Aceik/Sitecore-Speedy/wiki/08---Development-Mode) -- For development machines that have a development URL like localhost. This mode uses your local Node install to generate the Critical CSS.

Use one of the above modes to ensure that Critical CSS is stored against your page in Sitecore.
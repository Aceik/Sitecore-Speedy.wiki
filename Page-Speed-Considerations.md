Optimising your site for great page speed scores could involve:

1) Server Side caching  (impact the Time to First Byte (TTFB) metric)
	* Performance tuning the server side is well covered in Sitecore documentation. We suggest at the very least you do a HTML Caching Strategy. [Read more here.](https://aceik.com.au/2017/11/20/dont-forget-your-sitecore-caching-strategy/)
2) Image optimiisation (Loseless compression), Image Lazy Loading, Responsive images
	* [Dianoga](https://github.com/kamsar/Dianoga)
	* [Image Lazy Loading](https://isaadansari.wordpress.com/2018/07/02/progressive-and-optimized-loading-images-with-sxa-how-to-implement-series/)
	* [Image Lazy Loading Responsive Images](https://www.andreaverlicchi.eu/lazy-load-responsive-images-in-2019-srcset-sizes-more/)
3) HTTP2 - Also enalbed on the server side.
4) Critical CSS and Defered external asset files
	* Is the focus of this module. :)
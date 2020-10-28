From V10 onwards for desktop devices we don't delay CSS and JS loading. The lighthouse algorithm doesn't care as much about asset deferral for desktop as compared to mobile devices. 

For Mobile devices we delay these resource and provide a loading splash option during this time. 

***

Deferring all JS and CSS can cause some visual issues that we need to adjust while loading is waiting or taking place. 

The fallback experience could be referred to as the following process:

1) Use Vanilla Javascript to perform a certain action as soon as possible on the page.
-- This could be in the form of hiding certain DOM elements or performing a certain action to prepare the page or make it look normal/acceptable to the user until all deferred assets have kicked in. 
-- A good example could be an Extended navigation menu drop down that requires a Javascript library to function. Due to the Javascript not being available you might hide a down arrow on a link or something along those lines. 

2) Deferred Asset loading takes place.

3) Use Vanilla Javascript to perform a certain action after all external assets are loaded.
-- For example, it's now to show certain DOM elements that we initially hide at the very start. 

## First Pass

The above need only happen on the first page load, the first time a user visits your site. [Read More ...](https://github.com/Aceik/Sitecore-Speedy/wiki/10---Page-Speed---First-Pass-Mode)

## Where do I add my javascript

\src\Foundation\Speedy\code\Views\Speedy\SpeedyJavascriptLoader.cshtml

### Before Deferred Load
`Speedy.fallbackExperienceBeforeLoad = function () {`
		`setTimeout(function () {`

			`var el = document.querySelectorAll(Speedy.settings.fallbackHideSelector);`

			`if(el)`
				`el.forEach(function(item) {`
				  `item.style.display = 'none';`
				`});`

`INSERT YOUR FALLBACK EXPERIENCE CODE HERE`

		`}, 100);`
`};`


### After Deferred Load

`Speedy.fallbackExperienceAfterLoad = function () {`

		`setTimeout(function () {`
			`var el = document.querySelectorAll(Speedy.settings.fallbackHideSelector);`
			`if(el)`
				`el.forEach(function(item) {`
				  `item.style.display = 'unset';`
				`});`

`INSERT YOUR FALLBACK EXPERIENCE CODE HERE`

		`}, Speedy.settings.fallBackExperienceDelay);`
`};`

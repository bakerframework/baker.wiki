Baker supports two events that are triggered when the page gets visualized on the screen and goes away.

The events behave like the standard window `focus` and `blur` functions in standard browsers.

Window Focus: the page is now visible
-------------------------------------

The `focus` event is fired when the page gets visualized on the screen. It's useful to trigger animations and event exactly when the user starts looking at the page.

    window.addEventListener("focus", function() { ... }, true);


Window Blur: the page is not visible anymore
--------------------------------------------

The `blur` event is fired when the page goes off-screen and is not visible anymore. It's useful to disable animations, sounds and videos that might be playing in the background at the right moment.

    window.addEventListener("blur", function() { ... }, true);
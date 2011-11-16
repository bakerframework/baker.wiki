
### I looked at the code and there's delay in the page load event. Could I remove it?

You might try, but it's there for a very specific reason: the delay we have there is exactly the time it takes to complete the animation. This means that if you remove that delay the user won't see the page before that time and also will get a very bad jittery animation because it will try to load the page at the same time of the animation (in the end, effectively delaying the loading).

### Does the framework only support iOS?

A few developers are trying to port Baker to Android, but it's still no there. You could however join forces with an existing developer here: https://github.com/mbharadwaj/BakerAndroid

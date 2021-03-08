# preconfiguration of scripts and action buttons

this page explains how to preconfigure action buttons or even javascripts which may run in background whithin the URL of vc64web.

configuration is done with a JSON-String within the URL when vc64web is called

### action button examples

{"position":"bottom:0vh;left:0vw","title":"[w]eapon","key":"w","script":"action('Space')"}
defines an action button in the bottom left corner, script is javascript language (default). 

{"position":"top:0vh;right:0vw","title":"[w]eapon","key":"w","lang":"actionscript","script":"Space"}
defines an action button in the bottom left corner, script is vc64web propriety actionscript language.

### scripts without a button (background tasks)

{"run":"true","script":"$('#alert_wait').show();await action('3000ms');$('#alert_wait').hide();"}
shows a progress bar right after start and hides it after 3 seconds.



### how to express json in URLs 
JSON Strings go like this { "wide": "true" } for example expresses the property wide with the value true. 
For buttons and scripts there is the property { "buttons": [] }
You see it is empty and buttons can be placed into the brackets. Lets do.

{ "buttons": [{"run":"true","script":"alert('hello world !')"}] }

let's try
https://dirkwhoffmann.github.io/virtualc64web/#{"buttons":[{"run":"true","script":"alert('hello%20world!')"}]}

did you notice th %20 between hello and world ? This is the url encoding for a space. 
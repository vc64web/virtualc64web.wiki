# preconfiguration of scripts and action buttons

this page explains how to preconfigure action buttons or even javascripts which may run in background within the URL of vc64web.

configuration is done with a JSON-String within the URL when vc64web is called

### action button examples

`{"position":"bottom:0vh;left:0vw", "title":"[w]eapon", "key":"w", "script":"action('Space')"}`

defines an action button in the bottom left corner, script is javascript language (default). 

`{"position":"top:0vh;right:0vw", "title":"[w]eapon", "key":"w", "lang":"actionscript", "script":"Space"}`

defines an action button in the top right corner, script is the vc64web propriety actionscript language.

lets have a look at this example (key w is remapped to space)

https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"position":"bottom:0vh;left:0vw","title":"[w]eapon","key":"w","script":"action('Space')"}]}

lets have a look at this example (key a is remapped to b, button is not visible)

https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"key":"a","lang":"actionscript","script":"'HELLO'"}]}

### scripts without a button (background tasks)

`{"run":true, "script":"$('#alert_wait').show();await action('3000ms');$('#alert_wait').hide();"}`

shows a progress bar right after start and hides it after 3 seconds.



### how to express json in URLs 
JSON Strings go like this { "wide": true } for example expresses the property wide with the value true. 
For buttons and scripts there is the property { "buttons": [] }
You see it is empty and buttons can be placed into the brackets. Lets do.

`{ "buttons": [{"run":true,"script":"alert('hello world !')"}] }`

let's try

https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"run":true,"script":"alert('hello%20world!')"}]}

did you notice the %20 between hello and world ? This is the url encoding for a space. 

what if you have big scripts? Scripts with a lot of lines ... formatted lines ... 

Well, in that case you go with the script_base64 property instead of script.

the above example becomes this.

https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"run":true,"script_base64":"YWxlcnQoJ2hlbGxvIHdvcmxkIScp"}]}


if you don't know how to encode you may just put your script into here https://www.base64encode.org/
which will convert it for you. Then copy the encoded script into the script_base64.


run a more complex background script which interacts with the C64 hardware via peek and pokes accompanied with two visual action buttons for "next rss item" and "refresh latest rss content".

[C64 rss reader on german forum64.de website](https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"position":"bottom:0vh;right:0vw","title":"weiter","script":"action('Space')"},{"run":true,"script_base64":"ZnVuY3Rpb24gcmVhZF9zY3JlZW5fY2hhcnMobGluZSwgeCwgbGVuKQp7CiAgbGV0IHJlc3VsdCA9ICcnOwogIGZvcig7eDxsZW47eCsrKQogICAgcmVzdWx0ICs9U3RyaW5nLmZyb21DaGFyQ29kZSg2NCt3YXNtX3BlZWsoMHg0MDArNDAqbGluZSt4KSk7CiAgcmV0dXJuIHJlc3VsdDsKfQpmdW5jdGlvbiB3cml0ZV9zY3JlZW5fY2hhcnMobGluZSwgeCwgc3RyKQp7CiAgZm9yKGxldCBpPTA7aTxzdHIubGVuZ3RoO2krKykKICB7CiAgICBsZXQgY29kZSA9IHN0ci5jaGFyQ29kZUF0KGkpOwogICAgd2FzbV9wb2tlKDB4NDAwKzQwKmxpbmUreCtpLCBjb2RlPT0zMj8gY29kZTogY29kZS02NCk7CiAgfQp9CmFzeW5jIGZ1bmN0aW9uIGNsZWFyX3NjcmVlbl9hbmltYXRpb24oKQp7CiAgZm9yKGxldCB6ID0gMDsgeiA8IDI0OyB6KyspCiAgewogICAgYXdhaXQgYWN0aW9uKCI1MG1zIik7IAogICAgd3JpdGVfc2NyZWVuX2NoYXJzKHosMCwiICIucmVwZWF0KDQwKSk7ICAKICB9Cn0KYXN5bmMgZnVuY3Rpb24gbG9hZF9yc3MocmVzcG9uc2UpewogIHRyeXsKICAgIGxldCBmaWxlX2J1ZmZlciA9IG5ldyBVaW50OEFycmF5KGF3YWl0IHJlc3BvbnNlLmFycmF5QnVmZmVyKCkpOwogICAgbGV0IGZpbGVfdXJsX3BhdGggPSByZXNwb25zZS51cmwuc3BsaXQoJy8nKTsKICAgIGxldCBmaWxlX25hbWUgPSBmaWxlX3VybF9wYXRoW2ZpbGVfdXJsX3BhdGgubGVuZ3RoLTFdOwogICAgbGV0IGZpbGVfdHlwZSA9IHdhc21fbG9hZGZpbGUoZmlsZV9uYW1lLCBmaWxlX2J1ZmZlciwgZmlsZV9idWZmZXIuYnl0ZUxlbmd0aCk7ICAgIAogIH0gY2F0Y2goZSkgeyBhbGVydChlKTsgfSAgCn0KYXdhaXQgd2FzbV9yZWFkeV9hZnRlcl9yZXNldCgpOwp3aGlsZShub3Rfc3RvcHBlZCh0aGlzX2lkKSkKewogIGF3YWl0IGNsZWFyX3NjcmVlbl9hbmltYXRpb24oKTsKICB3cml0ZV9zY3JlZW5fY2hhcnMoMTAsNSwiTEFERSBORVVFTiBSU1MgQ09OVEVOVCIpOwogIGF3YWl0IGFjdGlvbigiMjAwMG1zIik7CiAgYXdhaXQgZmV0Y2goYGh0dHBzOi8vcmV0cm9zdHVmZi5jYWZlb2Jza3VyLmRlL3JzczJwcmcucGhwP3Q9JHtuZXcgRGF0ZSgpLmdldFRpbWUoKX0mZG93bmxvYWQ9ZjY0cnNzX2M2NC5wcmdgKS50aGVuKGxvYWRfcnNzKTsgIAogIGF3YWl0IGFjdGlvbigiJ3J1bic9PkVudGVyIik7IAogIHdoaWxlKG5vdF9zdG9wcGVkKHRoaXNfaWQpKXsKICAgICAgIGlmKHJlYWRfc2NyZWVuX2NoYXJzKDIzLDAsNik9PSJSRUFEWW4iKQogICAgICAgICBicmVhazsgICAKICAgIGF3YWl0IGFjdGlvbigiNjBtcyIpOwogIH0KfQ=="},{"position":"bottom:0vh;left:0vw","title":"[a]ktualisieren","key":"a","script_base64":"ZnVuY3Rpb24gd3JpdGVfc2NyZWVuX2NoYXJzKGxpbmUsIHgsIHN0cikKewogIGZvcihsZXQgaT0wO2k8c3RyLmxlbmd0aDtpKyspCiAgewogICAgbGV0IGNvZGUgPSBzdHIuY2hhckNvZGVBdChpKTsKICAgIHdhc21fcG9rZSgweDQwMCs0MCpsaW5lK3graSwgY29kZT09MzI/IGNvZGU6IGNvZGUtNjQpOwogIH0KfQphc3luYyBmdW5jdGlvbiBjbGVhcl9zY3JlZW5fYW5pbWF0aW9uKCkKewogIGZvcihsZXQgeiA9IDA7IHogPCAyNDsgeisrKQogIHsKICAgIGF3YWl0IGFjdGlvbigiMjBtcyIpOyAKICAgIHdyaXRlX3NjcmVlbl9jaGFycyh6LDAsIiAiLnJlcGVhdCg0MCkpOyAgCiAgfQp9CmFzeW5jIGZ1bmN0aW9uIGxvYWRfcnNzKHJlc3BvbnNlKXsKICB0cnl7CiAgICBsZXQgZmlsZV9idWZmZXIgPSBuZXcgVWludDhBcnJheShhd2FpdCByZXNwb25zZS5hcnJheUJ1ZmZlcigpKTsKICAgIGxldCBmaWxlX3VybF9wYXRoID0gcmVzcG9uc2UudXJsLnNwbGl0KCcvJyk7CiAgICBsZXQgZmlsZV9uYW1lID0gZmlsZV91cmxfcGF0aFtmaWxlX3VybF9wYXRoLmxlbmd0aC0xXTsKICAgIGxldCBmaWxlX3R5cGUgPSB3YXNtX2xvYWRmaWxlKGZpbGVfbmFtZSwgZmlsZV9idWZmZXIsIGZpbGVfYnVmZmVyLmJ5dGVMZW5ndGgpOyAgICAKICB9IGNhdGNoKGUpIHsgYWxlcnQoZSk7IH0gIAp9Cgphd2FpdCBjbGVhcl9zY3JlZW5fYW5pbWF0aW9uKCk7ICAKd3JpdGVfc2NyZWVuX2NoYXJzKDEwLDUsIkxBREUgTkVVRU4gUlNTIENPTlRFTlQiKTsKYXdhaXQgZmV0Y2goYGh0dHBzOi8vcmV0cm9zdHVmZi5jYWZlb2Jza3VyLmRlL3JzczJwcmcucGhwP3Q9JHtuZXcgRGF0ZSgpLmdldFRpbWUoKX0mZG93bmxvYWQ9ZjY0cnNzX2M2NC5wcmdgKS50aGVuKGxvYWRfcnNzKTsgIAphd2FpdCBhY3Rpb24oIjIwMDBtcyIpOwp3YXNtX3J1bnN0b3BfcmVzdG9yZSgpOwphd2FpdCBhY3Rpb24oIidydW4nPT5FbnRlciIpOyA="}]})


 
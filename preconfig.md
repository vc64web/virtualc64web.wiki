# preconfiguration of scripts and action buttons

this page explains how to preconfigure action buttons or even javascripts which may run in background within the URL of vc64web.

configuration is done with a JSON-String within the URL when vc64web is called

### action button examples

`{"position":"bottom:0vh;left:0vw", "title":"[w]eapon", "key":"w", "script":"action('Space')"}`

defines an action button in the bottom left corner, script is javascript language (default). 

`{"position":"top:0vh;right:0vw", "title":"[w]eapon", "key":"w", "lang":"actionscript", "script":"Space"}`

defines an action button in the top right corner, script is the vc64web propriety actionscript language.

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

[C64 rss reader on german forum64.de website](https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"position":"bottom:0vh;right:0vw","title":"weiter","script":"action('Space')"},{"run":true,"script_base64":"ZnVuY3Rpb24gcmVhZF9zY3JlZW5fY2hhcnMobGluZSwgeCwgbGVuKQp7CiAgbGV0IHJlc3VsdCA9ICcnOwogIGZvcig7eDxsZW47eCsrKQogICAgcmVzdWx0ICs9U3RyaW5nLmZyb21DaGFyQ29kZSg2NCt3YXNtX3BlZWsoMHg0MDArNDAqbGluZSt4KSk7CiAgcmV0dXJuIHJlc3VsdDsKfQpmdW5jdGlvbiB3cml0ZV9zY3JlZW5fY2hhcnMobGluZSwgeCwgc3RyKQp7CiAgZm9yKGxldCBpPTA7aTxzdHIubGVuZ3RoO2krKykKICB7CiAgICBsZXQgY29kZSA9IHN0ci5jaGFyQ29kZUF0KGkpOwogICAgd2FzbV9wb2tlKDB4NDAwKzQwKmxpbmUreCtpLCBjb2RlPT0zMj8gY29kZTogY29kZS02NCk7CiAgfQp9CmFzeW5jIGZ1bmN0aW9uIGNsZWFyX3NjcmVlbl9hbmltYXRpb24oKQp7CiAgZm9yKGxldCB6ID0gMDsgeiA8IDI0OyB6KyspCiAgewogICAgYXdhaXQgYWN0aW9uKCI1MG1zIik7IAogICAgd3JpdGVfc2NyZWVuX2NoYXJzKHosMCwiICIucmVwZWF0KDQwKSk7ICAKICB9Cn0KYXN5bmMgZnVuY3Rpb24gbG9hZF9yc3MocmVzcG9uc2UpewogIHRyeXsKICAgIGxldCBmaWxlX2J1ZmZlciA9IG5ldyBVaW50OEFycmF5KGF3YWl0IHJlc3BvbnNlLmFycmF5QnVmZmVyKCkpOwogICAgbGV0IGZpbGVfdXJsX3BhdGggPSByZXNwb25zZS51cmwuc3BsaXQoJy8nKTsKICAgIGxldCBmaWxlX25hbWUgPSBmaWxlX3VybF9wYXRoW2ZpbGVfdXJsX3BhdGgubGVuZ3RoLTFdOwogICAgbGV0IGZpbGVfdHlwZSA9IHdhc21fbG9hZGZpbGUoZmlsZV9uYW1lLCBmaWxlX2J1ZmZlciwgZmlsZV9idWZmZXIuYnl0ZUxlbmd0aCk7ICAgIAogIH0gY2F0Y2goZSkgeyBhbGVydChlKTsgfSAgCn0KbGV0IG1lZ2Ffcm9tcz1KU09OLnBhcnNlKHdhc21fcm9tX2luZm8oKSkua2VybmFsLnN0YXJ0c1dpdGgoIm1lZ2EiKTsKd2hpbGUod2FzbV9nZXRfY3B1X2N5Y2xlcygpPCAobWVnYV9yb21zPzUwMDAwMDoyNzAwMDAwKSkgYXdhaXQgYWN0aW9uKCI2MG1zIik7CndoaWxlKG5vdF9zdG9wcGVkKHRoaXNfaWQpKQp7CiAgYXdhaXQgY2xlYXJfc2NyZWVuX2FuaW1hdGlvbigpOyAgCiAgd3JpdGVfc2NyZWVuX2NoYXJzKDEwLDUsIkxBREUgTkVVRU4gUlNTIENPTlRFTlQiKTsKICBhd2FpdCBhY3Rpb24oIjIwMDBtcyIpOwogIGF3YWl0IGZldGNoKGBodHRwczovL3JldHJvc3R1ZmYuY2FmZW9ic2t1ci5kZS9yc3MycHJnLnBocD90PSR7bmV3IERhdGUoKS5nZXRUaW1lKCl9JmRvd25sb2FkPWY2NHJzc19jNjQucHJnYCkudGhlbihsb2FkX3Jzcyk7ICAKICBhd2FpdCBhY3Rpb24oIidydW4nPT5FbnRlciIpOyAKICB3aGlsZShub3Rfc3RvcHBlZCh0aGlzX2lkKSl7CiAgICAgICBpZihyZWFkX3NjcmVlbl9jaGFycygyMywwLDYpPT0iUkVBRFluIikKICAgICAgICAgYnJlYWs7ICAgCiAgICBhd2FpdCBhY3Rpb24oIjYwbXMiKTsKICB9Cn0="},{"position":"bottom:0vh;left:0vw","title":"aktualisieren","script_base64":"ZnVuY3Rpb24gd3JpdGVfc2NyZWVuX2NoYXJzKGxpbmUsIHgsIHN0cikKewogIGZvcihsZXQgaT0wO2k8c3RyLmxlbmd0aDtpKyspCiAgewogICAgbGV0IGNvZGUgPSBzdHIuY2hhckNvZGVBdChpKTsKICAgIHdhc21fcG9rZSgweDQwMCs0MCpsaW5lK3graSwgY29kZT09MzI/IGNvZGU6IGNvZGUtNjQpOwogIH0KfQphc3luYyBmdW5jdGlvbiBjbGVhcl9zY3JlZW5fYW5pbWF0aW9uKCkKewogIGZvcihsZXQgeiA9IDA7IHogPCAyNDsgeisrKQogIHsKICAgIGF3YWl0IGFjdGlvbigiMjBtcyIpOyAKICAgIHdyaXRlX3NjcmVlbl9jaGFycyh6LDAsIiAiLnJlcGVhdCg0MCkpOyAgCiAgfQp9CmFzeW5jIGZ1bmN0aW9uIGxvYWRfcnNzKHJlc3BvbnNlKXsKICB0cnl7CiAgICBsZXQgZmlsZV9idWZmZXIgPSBuZXcgVWludDhBcnJheShhd2FpdCByZXNwb25zZS5hcnJheUJ1ZmZlcigpKTsKICAgIGxldCBmaWxlX3VybF9wYXRoID0gcmVzcG9uc2UudXJsLnNwbGl0KCcvJyk7CiAgICBsZXQgZmlsZV9uYW1lID0gZmlsZV91cmxfcGF0aFtmaWxlX3VybF9wYXRoLmxlbmd0aC0xXTsKICAgIGxldCBmaWxlX3R5cGUgPSB3YXNtX2xvYWRmaWxlKGZpbGVfbmFtZSwgZmlsZV9idWZmZXIsIGZpbGVfYnVmZmVyLmJ5dGVMZW5ndGgpOyAgICAKICB9IGNhdGNoKGUpIHsgYWxlcnQoZSk7IH0gIAp9Cgphd2FpdCBjbGVhcl9zY3JlZW5fYW5pbWF0aW9uKCk7ICAKd3JpdGVfc2NyZWVuX2NoYXJzKDEwLDUsIkxBREUgTkVVRU4gUlNTIENPTlRFTlQiKTsKCmF3YWl0IGZldGNoKGBodHRwczovL3JldHJvc3R1ZmYuY2FmZW9ic2t1ci5kZS9yc3MycHJnLnBocD90PSR7bmV3IERhdGUoKS5nZXRUaW1lKCl9JmRvd25sb2FkPWY2NHJzc19jNjQucHJnYCkudGhlbihsb2FkX3Jzcyk7ICAKCmF3YWl0IGFjdGlvbigiMjAwMG1zIik7CgovL3ByZXNzCndhc21fc2NoZWR1bGVfa2V5KDcsIDcsIDEsIDApOyAvL3J1bnN0b3AKd2FzbV9zY2hlZHVsZV9rZXkoOSwgOSwgMSwgMik7IC8vcmVzdG9yZQovL3JlbGVhc2UKd2FzbV9zY2hlZHVsZV9rZXkoOSwgOSwgMCwgNCk7IAp3YXNtX3NjaGVkdWxlX2tleSg3LCA3LCAwLCA2KTsKCmF3YWl0IGFjdGlvbigiJ3J1bic9PkVudGVyIik7IA=="}]})


 
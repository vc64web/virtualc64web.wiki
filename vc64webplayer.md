We created a separate web component which renders an iframe over an existing HTML element for example an image element and loads the emulator into it. Or in other words the vc64webplayer can exchange an existing HTML element a `<div>` or `<img>` element with an `<iframe>` element in which it loads the emulator. 

**This technique allows you to embed vc64web into an existing HTML page without even serving any emulator file at all.**

How it works ...

to integrate the player three steps have to be done
 
### (1) add a reference to the vc64web_player.js file  
locate the end of the `<head>` element of your webpage and insert the following script element

```html
<script src="https://dirkwhoffmann.github.io/virtualc64web/js/vc64web_player.js"></script>
```

### (2) add styles right after the script element and modify colors to your needs

```html
<style>
        #player_container {
            background-color: black;
        }
        #vc64web {
            border:none;
        }
        .player_icon_btn {
            background-color: transparent;
            color: white;
            margin-right: 15px;
            cursor: pointer;
        }
        .btn_play {
            color: #2575ff;
            cursor: pointer;
        }
</style>
```

### (3) locate the element in which the player has to be rendered into ... 


```html
<-- image to be exchanged -->
<img id="my_preview_pic_123" src="..." />
```

we want now to load the emulator into the aboves pics screen space when the visitor clicks the image

we do this by adding a `onclick=" ... do some stuff ..."` attribute to the image element

```html
<img 
  id="my_preview_pic_123" 
  src="..." 
  onclick="vc64web_player.load(this, '#openROMS=true#navbar=hidden#wide=true#border=0.3#port2=true', 'http://dirkwhoffmann.github.io/virtualc64web/doc/media/wolfling14.prg');return false;" 
/>
```

lets try this example in a browser 

https://dirkwhoffmann.github.io/virtualc64web/doc/wiki/player_example.html


that was the most straight forward integration. The joystick port 2 has been linked to the cursor direction keys and the space key for joystick fire. (_hint: You can try yourself when saving that html page on your filesystem editing it as you like and open it with your browser._) 

What about `touchscreen devices` ? Here we want to be able to control with a virtual joystick on the touch surface. 

Let's do ...

strategy: we need to know whether we have been asked to start the player by a touch or a mouse click

we do this by adding a `ontouchstart="... do some stuff..."` attribute to the image element


```html
<img 
  id="my_preview_pic_123" 
  src="..." 
  ontouchstart="touched=true"
  onclick="let touch=(typeof touched!='undefined')?touched:false;touched=false;let config={touch:touch,openROMS:true,navbar:false,wide:true,border:0.3,port2:true,url:'http://dirkwhoffmann.github.io/virtualc64web/doc/media/wolfling14.prg'}; vc64web_player.load(this,encodeURIComponent(JSON.stringify(config)));return false;"		
/>
```

lets try this now on a touchscreen browser 

https://dirkwhoffmann.github.io/virtualc64web/doc/wiki/player_example2.html
 



Out of the box the player can start any title in the csdb.dk although they are resident on a different origin. This because the guys at csdb explicitely granted us CORS (Cross Origin Resource Sharing). 

But when you want to load the c64 app from your own server its likely that it is not granted yet. 

First it is easy to grant CORS if you can alter the http-response header when serving the c64 program. 

`Access-Control-Allow-Origin: *` 

or 

`Access-Control-Allow-Origin: https://dirkwhoffmann.github.io/`

Alternate way of loading a c64 program without need of CORS. 
If you can not grant CORS then there is another way to load an arbritary program from your web page. 
+simply load a same site stored c64 app into the emulator after it has been started via javascript

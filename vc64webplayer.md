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

lets look this example in a browser 

https://dirkwhoffmann.github.io/virtualc64web/doc/wiki/player_example.html


that was the most straight forward integration. The joystick port 2 has been linked to the cursor direction keys and the space key for joystick fire. 

What about `touchscreen devices` ? Here we want to be able to control with a virtual joystick on the touch surface. 

Let's do ...

strategy: we need to know whether we have been asked to start the player by a touch or a mouse click

we do this by adding a `ontouchstart="... do some stuff..."` attribute to the image element


```html
<img 
  id="my_preview_pic_123" 
  src="..." 
  ontouchstart="touched=true"
  onclick="let touch=(typeof touched!='undefined')?touched:false;touched=false;let config={touch:touch,openROMS:true,navbar:false,wide:true,border:0.3,port2:true,url:'http://dirkwhoffmann.github.io/virtualc64web/doc/media/wolfling14.prg'}; vc64web_player.load(this,encodeURIComponent(JSON.stringify(config)));return false;">			
/>
```


and then there is CORS your browser police men...



ways get loading a c64 app without CORS
+load same site stored c64 app into the emulator after it has been started via javascript
+ 
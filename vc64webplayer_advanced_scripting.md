
```html
<script>
async function write_with_type_errors() { 
 await action(`'l'=>600ms=>'o'=>1400ms=>'a'=>800ms=>'f'`);
 let orig_color = wasm_peek(0xD020);
 for(let i=0;i<16;i++)
 {
   wasm_poke( 0xD020, i%2==1 ? orig_color:2);
   await action("100ms");
 } 
 await action(`'"'=>400ms=>'$"'=>500ms=>',8'=>800ms=>loop6{ArrowLeft=>99ms}=>'d'=>loop5{ArrowRight=>99ms}=>Enter`);
 await action(`3000ms=>'r'=>800ms=>'u'=>400ms=>'n'=>Enter`);
};
</script>
<a href="#" onclick="vc64web_player.exec(schreib_mit_fehlern);"> type with a type error </a>
```
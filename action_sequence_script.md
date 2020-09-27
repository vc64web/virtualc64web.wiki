# action sequence script

## single actions

### a single keyboard action 
simulates a keyboard press, 
for example **B** for drop a bomb

### a keyboard action sequence 
enclosed in single quotes like 'load"$",8,1' 

### joystick controller
 j<number><direction><press/release>
for example j1fire1 or j2down1 followed somewhen by a j2down0 



## you can chain actions together with the => operator
examples:
j1fire1=>100ms=>j1fire0

## simple loops
simple loops expressed this way: loop5{j1fire1=>100ms=>j1fire0=>150ms} 

the number directly after the keyword loop expresses how often the loop has to be repeated 
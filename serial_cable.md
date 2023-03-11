vc64web features a virtual serielles RS232 cabel which is connected with the user port of the emulated c64 ... on the host sidethis cable is connected to javascript

to configure the speed use
```javascript
wasm_configure('OPT_SER_SPEED',600);
```

To send bytes via the serial cable into the c64 use:

```javascript
wasm_write_string_to_ser('hello commodore');

```

the outgoing serial byte/textbuffer from the c64 is copied into a javascript variable

```javascript
rs232_message
```
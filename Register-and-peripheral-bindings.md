By importing the `avr_io` module, you get access to the register and peripheral bindings for the specified microcontroller. 
Note that the only bindings that will be compiled will be the ones related to the MCU you provided to the compiler.

A number of port and peripheral constant objects are available depending on the specific chip, and can be used without a need to build them manually.

For example, if your MCU of choice has a PORTA and PORTB IO ports, then, by importing the `avr_io` module you will have a `portA` and a `portB` objects in scope, ready to be used. 

## Register bindings

To interact with the registers directly, you can dereference them through the `[]` and `[]=` operators:

```nim
import avr_io

when isMainModule:
  DDRA[] = 1
  PORTA[] = 0
  PORTA.setBit(1) # You can also set individual bits with the setBit function
  while true: 
    discard
```

## Using Port objects

In order to interface with ports in a simpler way, a number of ```Port``` 
objects are available for each microcontroller. 

```Port``` objects are simple objects containing the direction, input and 
output register for a specific port.

A series of templates are defined to simplify access in write and read mode 
to the specific port or a specific pin of a port, so that the operations can 
both be easy to use and performant:

```nim
import avr_io

const 
  blinkPin = 1'u8
  ctlPin = 2'u8

proc loop = 
  ## Assuming this MCU has a "portA" and a "portB" port
  portA.asOutputPin(blinkPin)
  portB.asOutputPin(ctlPin)
  portB.setPin(ctlPin)
  while true:
    portA.togglePin(blinkPin)
    # some delay
```

### Complete Port APIs

The following is the current complete Port API:

- ```asOutputPin*(p: Port, pin: uint8)```
- ```asInputPin*(p: Port, pin: uint8)```
- ```asOutputPort*(p: Port)```
- ```asInputPort*(p: Port)```
- ```setupWithMask*(p: Port, mask: uint8)```
- ```setupWithClearedMask*(p: Port, mask: uint8)```
- ```asInputPullupPin*(p: Port, pin: uint8)```
- ```disablePullup*(p: Port, pin: uint8)```
- ```setPin*(p: Port, pin: uint8)```
- ```clearPin*(p: Port, pin: uint8)```
- ```togglePin*(p: Port, pin: uint8)```
- ```readPin*(p: Port, pin: uint8): uint8```
- ```setPort*(p: Port)```
- ```clearPort*(p: Port)```
- ```setPortValue*(p: Port, val: uint8)```
- ```readPort*(p: Port): uint8```
- ```setMask*(p: Port, mask: uint8)```
- ```clearMask*(p: Port, mask: uint8)```
- ```readMask*(p: Port, mask: uint8): uint8```

## USART peripheral 

The `avr_io` module exposes a `Usart` type and a thorough series of APIs that can be used to interact with Usart peripherals.
It also defines a series of Usart objects as constants, depending on the number of peripherals actually available on the specified MCU:


```nim
import avr_io

proc loop = 
  const baud = baudRate(9600'u32) 
  usart0.initUart(baud, {}, {txen, rxen}, {ucsz1, ucsz0})
  portB.asOutputPin(builtinLed)
  
  var buf: array[100, cchar]
  while true:
    discard usart0.readLine(buf) # Read the data using `buf` as a buffer
    usart0.sendString(buf)       # Send the 0-terminated string back
    usart0.sendByte('\n')        # Let us use `\n` as a terminator 

when isMainModule:
  loop()
```


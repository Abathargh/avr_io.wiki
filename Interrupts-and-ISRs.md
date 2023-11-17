The `avr_io/interrupt` module provides a series of utilities that can be used to implement interrupt service routines and to easily interact with the interrupt-related capabilities of the microcontroller.

## Defining interrupt service routines

When defining an ISR, you must associate your procedure with the specific 
interrupt, defined in ```avr_io/interrupt/private/{mcu_part_number}```. 

Every module tied to an MCU defines an enum type that describes each 
interrupt implemented by the MCU and maps it to the C name expected by 
avr-gcc. In order to map the interrupt to the avr-gcc handle, you can use 
the ```isr``` macro defined in ```avr_io/interrupt```.

The following example defines an ISR that handles the CompareA interrupt for 
Timer0 in an ATMega644:

```nim
import avr_io/interrupt

proc timer0_compa_isr() {.isr(Timer0CompAVect).} =
  discard
```

You can also write the same function with the following alternative syntax:

```nim
import avr_io/interrupt

isr(Timer0CompAVect):
  proc timer0_compa_isr() =
    discard
```


## Enabling/disabling interrupts

The ```sei``` and ```cli``` procedures can be used to respectively enable 
and disable interrupts.

```nim
import volatile
import avr_io/interrupt

ctr: uint16 = 0

proc timer0_compa_isr() {.isr(Timer0CompAVect).} =
  let c = volatileLoad(addr ctr)
  volatileStore(addr ctr, c + 1)
  

proc loop() =
  sei()
  while true:
    let c = volatileLoad(addr ctr)
    if c > 250:
      cli()
```
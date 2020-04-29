The PIA is a 8 bit databus. It is originally used to communicate with other hardware.

However we can use it to test the states in a GPIO-ish fashion.

![Image of PIA](http://i.epvpimg.com/ut0saab.png)

The PIA is attached to the memory bus at the indicated address (the screenshot address may differ from the actual one in the UI!).  
The following memory addresses ($XX) are relative to the given one. So when you see e.g. `$01` it acually means `$D020 + $01` » `$D0201`.

## Setting up the ports

The PIA can only set each port at once. It is configured at `$02` (called DDR). Bit 0 is here for port a and bit 1 for port b.
A set bit means that this particular port is used for output. Otherwise (and by default) it is for input.

DDR (`$02`)

| 7  | 6  | 5  | 4  | 3  | 2  | 1         | 0         |
|----|----|----|----|----|----|-----------|-----------|
| NC | NC | NC | NC | NC | NC | Mode of B | Mode of A |

## Writing and reading ports

Depending on the configurations the following registers can be used to set/read individual bits.

PORTA at `$00`
PORTB at `$01`

The ports can only be read when they are set to input/read. Otherwise they'll just appear to be 0x00.

## Example

```asm
PORTA =	$D020
PORTB =	$D021
DDR =	       $D022	; Pin mode
RDY =  	$D023	; Also available but of less importance

LDA	       #$01	; A = Out ; B = In
LDX	       #$11	; PORT A = 0 0 0 1 0 0 0 1

STA 	       DDR    ; A to DDR
STX	       PORTA  ; X to PORTA
```

Results in:

![Result of example](http://i.epvpimg.com/93Luaab.png)

## More

The fully behavior can be seen [here](https://github.com/LinusCDE/6502-Emulator/blob/master/Lib6502/src/me/emu6502/lib6502/PIA.kt).
The screen is a custom component to draw pixels from the 6502.

![Image of screen](http://i.epvpimg.com/SDoGbab.png)

The screen has a resolution of **160 by 120 pixels**.

## How to draw a pixel

Each pixels is a single draw call.

First you need to specifiy where and how bright you want your pixel.
The X-Coordinate is at `$00`/`$0000` in memory and the Y-Coordinate at `$01`/`$0001`.  
The brightness (ranging from $00 for black to $FF for white) is at `$02`/`$0002`.

When these values are set, you can call the subroutine at `$F000`.

The program usually starts with an example that puts a white pixel into the middle when executed.

Here is the same example with some additional descriptions.

```asm
DRAW =       $F000  ; Location of subroutine
X_POS =      #$50   ; = 80 (= 81th pixel)
Y_POS =      #$3C   ; = 60 (= 61th pixel)
BRIGHTNESS = #$FF   ; Aka. white
LDA X_POS
STA $00
LDA Y_POS
STA $01
LDA BRIGHTNESS
STA $02
JSR DRAW
```
To get started you can [try it out online](https://josephabbey.github.io/customasm/) right now or download the latest [![Latest Release](https://img.shields.io/github/v/release/josephabbey/customasm)](https://github.com/josephabbey/customasm/releases) on GitHub.

When you download the release you will get 3 files:
 - `customasm` is the linux build to use on MacOS and Unix
 - `customasm.exe` is the windows build
 - `customasm.html` is a portable standalone version of the online editor (you only need that file and a browser, no need for internet)

To start off you first must define your instruction set:
```asm
#ruledef
{
    add {r1} {r2} => 0x10 @ r1`4 @ r2`4
}
```
Here it will look for `add [register 1] [register 2]` and produce `0x10, 0b[4 bits of register 1], 0b[4 bits of register 2]`.
For example `add 1 2` will produce `0x10, 0x1, 0x2`.

If you need more than or fewer than 8 bits per instruction add `#bits [bits]` to your file (this allows labels to match to instructions.

Now you can write some assembly:
```asm
#ruledef
{
    load r1, {value} => 0x11 @ value`8
    load r2, {value} => 0x12 @ value`8
    load r3, {value} => 0x13 @ value`8
    add  r1, r2      => 0x21
    sub  r3, {value} => 0x33 @ value`8
    jnz  {address}   => 0x40 @ address`16
    ret              => 0x50
}


multiply3x4:
    load r1, 0
    load r2, 3
    load r3, 4
    
    .loop:          ; loop is a label
        add r1, r2
        sub r3, 1
        jnz .loop   ; jump to the loop label
    
    ret
```
That part is pretty self explanatory.

You can view your output by:
 - In the browser chose an output mode from the dropdown and click Assemble or hit <kbd>CTRL</kbd> + <kbd>Enter</kbd>
 - In the terminal run `customasm <file> -p -f <format>`
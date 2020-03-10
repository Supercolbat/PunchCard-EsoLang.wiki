- [How it Works](#how-it-works)
  * [Push (.  . . .)](#push-----)
  * [Pop ( .. . . )](#pop-----)
  * [Fwd (      ..)](#fwd-------)
  * [Bak (..      )](#bak-------)
# How it Works

PunchCard reads `.pc` files. The data inside it must be 8 characters wide. PunchCard will ignore any characters other than spaces and periods. If a line is larger than 8 characters, the rest of the line will be ignored, leaving only the first 8 characters. To those experienced with stacks, this one is different. Instead of only being able to store numbers, it can also store characters and strings.
| Command     | What it does           |
| :-: | --- |
|.&nbsp;&nbsp;.&nbsp;.&nbsp;.| push next line to cell in stack|
|&nbsp;&nbsp;..&nbsp;.&nbsp;.&nbsp;| pop cell |
|..&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| go back one cell |
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;..| go forward one cell |
|&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| ascii to chr |
|&nbsp;&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| ascii to dec |
|.&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| sum next line to cell |
|&nbsp;.&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;| sub next line to cell |
|.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| output data in cell |
|.&nbsp;&nbsp;..&nbsp;..| merge all cells after pointer to pointer (inclusive)|
|..&nbsp;..&nbsp;&nbsp;.| merge all cells before pointer to pointer (inclusive)|
|..&nbsp;..&nbsp;..| merge all cells to pointer|

This language relies on a stack. The top row is the cell number and the bottom row is the value. There is another part to this, which is called the pointer. The pointer tells the code which cell it will affect.

| 0 | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

P.S. comments are put right next to the end of the code to make finding the end of the command easier

## Push (.  . . .)
The `push` command requires to lines of code. The first line is the command itself, and the second line is the data (binary) it will push.

`Push` sets the data the pointer is pointing at to any number.
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |
    .  . . .;push
           .;1
| `0` | 1 | 2 |
| --- | --- | --- |
| 1 | 0 | 0 |

## Pop ( .. . . )
The `pop` command clears the data in the cell the pointer is pointing at..
| `0` | 1 | 2 |
| --- | --- | --- |
| 5 | 0 | 0 |
     .. . . ;pop
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

## Fwd (      ..)
The `fwd` command moves the pointer to the right once.
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |
          ..;fwd
| 0 | `1` | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

## Bak (..      )
The `bak` command moves the pointer to the left once.
| 0 | `1` | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |
    ..      ;bak
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

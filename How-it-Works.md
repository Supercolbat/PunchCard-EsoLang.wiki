- [How it Works](#how-it-works)
  * [Push (.&nbsp;&nbsp;.&nbsp;.&nbsp;.)](#push-----)
  * [Pop (&nbsp;..&nbsp;.&nbsp;.&nbsp;)](#pop-----)
  * [Fwd (&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;..)](#fwd-------)
  * [Bak (..&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)](#bak-------)
  * [Asc->Chr (&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)](#asc---chr-)
  * [Asc->Dec (&nbsp;&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)](#asc---dec-)
# How it Works

PunchCard reads `.pc` files. The data inside it must be 8 characters wide. PunchCard will ignore any characters other than spaces and periods. If a line is larger than 8 characters, the rest of the line will be ignored, leaving only the first 8 characters. To those experienced with stacks, this one is different. Instead of only being able to store numbers, it can also store characters and strings.
| Command     | What it does           |
| :-: | --- |
|<pre>`.  . . .`</pre>| push next line to cell in stack|
|<pre>` .. . . `</pre>| pop cell |
|<pre>`..      `</pre>| go back one cell |
|<pre>`      ..`</pre>| go forward one cell |
|<pre>` .      `</pre>| ascii to chr |
|<pre>`  .     `</pre>| ascii to dec |
|<pre>`. .     `</pre>| sum next line to cell |
|<pre>` . .    `</pre>| sub next line to cell |
|<pre>`.       `</pre>| output data in cell |
|<pre>`.  .. ..`</pre>| merge all cells after pointer to pointer (inclusive)|
|<pre>`.. ..  .`</pre>| merge all cells before pointer to pointer (inclusive)|
|<pre>`.  ..  .`</pre>| merge all cells to pointer|
|<pre>`.    . .`</pre>| for loop |
|<pre>`;comment ...`</pre>| comment |

This language relies on a stack. The top row is the cell number and the bottom row is the value. There is another part to this, which is called the pointer. The pointer tells the code which cell it will affect.

| 0 | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

P.S. comments are put right next to the end of the code to make finding the end of the command easier

## Push (.&nbsp;&nbsp;.&nbsp;.&nbsp;.)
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

## Pop (&nbsp;..&nbsp;.&nbsp;.&nbsp;)
The `pop` command clears the data in the cell the pointer is pointing at.
| `0` | 1 | 2 |
| --- | --- | --- |
| 5 | 0 | 0 |
     .. . . ;pop
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

## Fwd (&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;..)
The `fwd` command moves the pointer to the right once.
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |
          ..;fwd
| 0 | `1` | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

## Bak (..&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
The `bak` command moves the pointer to the left once.
| 0 | `1` | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |
    ..      ;bak
| `0` | 1 | 2 |
| --- | --- | --- |
| 0 | 0 | 0 |

## Asc -> Chr (&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
This command turns the data in the cell the pointer is pointing at into characters.
[ASCII Table](http://www.asciitable.com/)
| `0` | 1 | 2 |
| --- | --- | --- |
| 65 | 0 | 0 |
     .      ;asc->chr
| `0` | 1 | 2 |
| --- | --- | --- |
| A | 0 | 0 |

## Asc -> Dec (&nbsp;&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
This command turns the data in the cell the pointer is pointing at into decimals (integers).
[ASCII Table](http://www.asciitable.com/)
| `0` | 1 | 2 |
| --- | --- | --- |
| 49 | 0 | 0 |
     .      ;asc->dec
| `0` | 1 | 2 |
| --- | --- | --- |
| 1| 0 | 0 |

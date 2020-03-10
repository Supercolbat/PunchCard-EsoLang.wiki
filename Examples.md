# Code Examples


### Add 1 and 2
    .  . . .   ;push
           .   ;1
          ..   ;move 1 cell right
    . .        ;add
          .    ;2
    .          ;output
---
### Output "ABC"
    .  . . .   ;push
         ..    ;6
          ..   ;move 1 cell right
    .  . . .   ;push
         ...   ;7
    ..         ;move 1 cell left
    .  .. ..   ;merge all cells from right to pointer
          ..   ;move 1 cell right
    .  . . .   ;push
         ..    ;6
          ..   ;move 1 cell right
    .  . . .   ;push
         ..    ;6
    ..         ;move 1 cell left
    .  .. ..   ;merge all cells from right to pointer
          ..   ;move 1 cell right
    .  . . .   ;push
         ..    ;6
          ..   ;move 1 cell right
    .  . . .   ;push
         . .   ;5
    ..         ;move 1 cell left
    .  .. ..   ;merge all cells from right to pointer
     .         ;ascii to char
    .          ;output A
    ..         ;move 1 cell left
     .         ;ascii to char
    .          ;output B
    ..         ;move 1 cell left
     .         ;ascii to char
    .          ;output C
    ;will be simplified when i add for loops
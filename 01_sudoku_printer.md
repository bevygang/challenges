# Challenge 1

In den ersten Challenges werden wir uns erst einmal auf Rust konzentrieren. Für Bevy brauchen wir zumindest grundlegende Rust-Skills. Und die werden wir uns nun erarbeiten.

## ASCII Art Greeter

Zuerst werden wir uns ein wenig mit ASCII-Art beschäftigen. Frei nach dem Vorbild der Rust-Crate `ferris-says` das ASCII-Bilder mit dem Rust-Maskottchen Ferris generiert, wollen wir ASCII-Art verwenden, um ein Programm zu schreiben, das Grüße generiert.

```
 ______________
< Hi Bevygang! >
 --------------
        \
         \
            _~^~^~_
        \) /  o o  \ (/
          '_   -   _'
          / '-----' \
```

Man könnte beispielsweise eine ASCII Art von Cartman verwenden um ein `cartmann-says` Programm zu schreiben (Quelle: [www.asciiart.eu](https://www.asciiart.eu/)). 

```
               _._
           __.{,_.).__
        .-"           "-.
      .'  __.........__  '.
     /.-'`___.......___`'-.\
    /_.-'` /   \ /   \ `'-._\
    |     |   '/ \'   |     |
    |      '-'     '-'      |
    ;                       ;
    _\         ___         /_
   /  '.'-.__  ___  __.-'.'  \
 _/_    `'-..._____...-'`    _\_
/   \           .           /   \
\____)         .           (____/
    \___________.___________/
      \___________________/
     (_____________________)
```

Ihr könnt die ASCII Art aus dem Internet kopieren oder auch sebst kreativ werden und ein eigenes ASCII Artwork erstellen.

## Sudoku Printer

Ein Sudoku wird in einem String-Slice gespeichert. Dabei bilden jeweils neun Zeichen des Strings eine Reihe. Da ein Sudoku aus neun Reihen mit neun Spalten besteht, kann das gesamte Sudoku in einem String mit genau 81 Zeichen abgelegt werden. Wenn ein Sudoku Feld eine Ziffer enthält, dann enthält der String-Slice an der entsprechenden Stelle eine Ziffer. Wenn ein Sudoku Feld noch frei ist, dann enthält der String-Slice dort das Punkt-Zeichen `.`. Ein Beispiel für ein Sudoku-Slice ist

```
12..5..9..3...........2....8.........4..3......7........9.6....6.........5.......
```

Wir wollen nun ein Programm schreiben, das ein solches Sudoku als ASCII Bild ausgibt. Das soll dann für Das Beispiel-Slice so aussehen:

```
+---+---+---+---+---+---+---+---+---+
| 1 + 2 +   |   + 5 +   |   + 9 +   |
|   + 3 +   |   +   +   |   +   +   |
|   +   +   |   + 2 +   |   +   +   |
+---+---+---+---+---+---+---+---+---+
| 8 +   +   |   +   +   |   +   +   |
|   + 4 +   |   + 3 +   |   +   +   |
|   +   + 7 |   +   +   |   +   +   |
+---+---+---+---+---+---+---+---+---+
|   +   + 9 |   + 6 +   |   +   +   |
| 6 +   +   |   +   +   |   +   +   |
|   + 5 +   |   +   +   |   +   +   |
+---+---+---+---+---+---+---+---+---+
```


# Codebreaker

Vorbild für dieses Spiel ist ein Brettspiel namens 'Mastermind' oder 'Superhirn' in der deutschen Fassung. Anstelle von farbigen Pins verwenden wir einfach Zahlen. Der Computer generiert den Code zufällig und der Spieler mus den Code in möglichst wenigen Zügen erraten. 

Im Originalspiel werden sechs Farben und vier Stellen für das Codewort verwendet. Statt Farben verwenden wir die Ziffern `1` bis `6` und vierstellige daraus gebildete Zahlen.

## Spielablauf

Nachdem der Computer das Codewort zufällig erzeugt hat, kann der Spieler eine beliebige gültige Zahl eingeben. Eine ungültige Eingabe wird mit einem Fehler quittiert und der Spieler kann seine Eingabe wiederholen. Bei Eingabe eines speziellen Codes wie beispielsweise `Ende` kann der Spieler das Spiel vorzeitig beenden.

Hat der Spieler eine gültige Eingabe gamacht, antwortet der Computer mit einer Bewertung des Codes. Im Originalspiel erfolgt das mit weißen und schwarzen Pins. Diese werden gemäß der folgenden Regeln abgegeben.

1. Wenn eine Ziffer der Eingabe an der gleichen Stelle im Codewort auftritt, dann wird dafür ein schwarzer Pin gesetzt.
2. Wenn eine Ziffer der Eingabe an einer anderen Stelle im Codewort auftaucht und diese andere Stelle nicht bereits für einen anderen Pin verwendet wurde, dann wird ein weißer Pin gesetzt.

Wenn eine Ziffer also zwei Mal in der Eingabe auftaucht, aber nur ein Mal im Codewort, dann wird nur für eine der beiden Ziffern ein Pin generiert. Schwarze Pins sind gegenüebr Weißen Pins zu bevorzugen, wenn beides möglich wäre.

Statt weißer oder schwarzer Pins verwenden wir Buchstaben. `W` für Weiß und `S` für Schwarz. Es werden immer zuerst alle Schwarzen und dann alle Weißen Pins ausgegeben.

## Erweiterungen

Man könnte für das Spiel noch zusätzliche Features einbauen:

- Die Anzahl der verwendeten Ziffern und die Anzahl der Stellen im Codewort können beliebig erhöht werden.
- Ein *Cheat*-Kommando könnte den Computer die verbleibenden Möglichkeiten für das Codewort ausgeben lassen. Dabei werden alle möglichen Codes, die nicht zu den Antworten des Computers passen, ausgegeben. Da dies eine lange Liste von Codes erzeugen kann, sollten mehrere mögliche Codes in einer Zeile ausgegeben werden.
- Mit der Strategie aus dem Literaturverweis kann man einen Modus implementieren, der automatisch eine Lösung in maximal fünf Zügen erzeugt.

## Literatur

Ein Paper aus dem Jahr 1976 vom berühmten Informatik-Professor *Donald E. Knuth* beschreibt eine Strategie, wie man bei dem Originalspiel immer mit maximal fünf Zügen gewinnen kann: [Donald E. Knuth, The Computer as Mastermind](https://www.cs.uni.edu/~wallingf/teaching/cs3530/resources/knuth-mastermind.pdf).
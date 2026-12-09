# 5. Dezember: Jingle Bells

**Heute neu:** passiver und aktiver Summer

Im Kit liegen zwei Summer, die fast gleich aussehen. Dreh sie um: Beim **passiven** siehst du unten eine grüne
Platine, der **aktive** ist unten schwarz vergossen und hat oft einen Aufkleber.

## Aufbau

Den **passiven** Summer quer stecken: das längere Bein (+) in **i25**, das kürzere direkt in die rechte blaue
**−**-Schiene in derselben Reihe. Das Gehäuse liegt dann über dem Rand des Steckbretts und verdeckt nichts. Dazu eine
Steckbrücke von **Pin 9** nach **f25**.

## Programm

[`tag05_melodie.ino`](../sketches/tag05_melodie/tag05_melodie.ino)

## Was passiert

Jingle Bells, einmal. Für eine Zugabe den Reset-Knopf auf dem Uno drücken.

## Probier mal

Steck jetzt den **aktiven** Summer an dieselbe Stelle und drück Reset. Je nach Modell schnarrt er nur in einer
Tonhöhe, oder er spielt die Melodie kratzig und mit einem Brummen darunter. Der aktive hat einen eigenen Tongeber
eingebaut und piept, sobald Strom fließt. Der Arduino kann ihn nur schnell an- und ausschalten, darum klingt es
schief. Der passive ist nur eine Membran, die genau so schnell schwingt, wie der Arduino sie anschubst. Danach
wieder den passiven einstecken, den brauchst du noch oft.

**Kein passiver Summer da?** Eine **Piezo-Scheibe** (die flache Messingscheibe mit zwei Drähten, oft aus alten
Grußkarten oder Weckern) funktioniert genauso: roter Draht an f25 bzw. Pin 9, schwarzer an Minus. Sie ist etwas
leiser. Im Notfall tut es auch der aktive Summer, dann klingt die Musik eben schräg.

**Hohe Töne hörst du schlecht?** Ein Tipp aus der Leserschaft (von uns selbst nicht getestet): Statt des Summers
einen alten **Magnetkopfhörer mit 2000 oder 4000 Ω** anschließen, ein Draht an f25 bzw. Pin 9, der andere an
Minus. Der Arduino wird dabei nur mit wenigen Milliampere belastet, der Klang ist weicher, und die Familie wird
geschont. Moderne Handy-Kopfhörer haben dagegen nur 16 bis 32 Ω. Die bitte nur mit einem Widerstand von
mindestens 1 kΩ in Reihe anschließen, sonst wird der Pin überlastet, und vorsichtig mit der Lautstärke. Der
Kopfhörer funktioniert an allen Tagen, an denen der Summer spielt, auch beim Theremin morgen und beim Morsen.

## Übrigens

`tone(SUMMER, 659)` lässt Pin 9 659-mal pro Sekunde an- und ausgehen. Das ist der Ton E. 659 Schwingungen pro
Sekunde heißen 659 Hertz (Hz). Diese Einheit begegnet dir im Kalender noch oft, auch bei Funk.


Aufgabe:
    Beyond implementing the functionality, to be acceptable your solution must include a somewhat detailed comment (at least 50 lines or so) at the beginning that explains how you made use of the object-oriented techniques you learned in class. This should include an explanation of your decomposition of the problem into classes and methods, how you applied the MVC pattern, the appropriate choice of visibility (eg. public or private), and the rationale for using instance or class variables instead of local variables. For passing the project course, your MVC implementation should at least decompose the model and the view in a meaningful way. Also, in your detailed comment, explain which parts of your program correspond to which MVC aspects.




explanation of your decomposition of the problem into classes and methods:

Es gibt 4 wichtige Klassen, die das Grundgerüst bilden:
    - main
    - BreakoutModel
    - View
    - BreakoutController
    
Das Programm wird in der Klasse main gestartet.
Hier wird zuerst eine neue View erstellt und dann eine Schleife
gestartet, die in jedem Durchlauf erst den BreakoutController und dann die View aktuallisiert.  

Sowohl der BreakoutController als auch die View greifen auf dieselbe Instanz von BreakoutModel zu,
in dem der aktuelle Status des Programms gespeichert ist.
Der BreakoutController füllt die Attribute des BreakoutModels, wie z.B. die Position und die Geschwindigkeit des Balls oder die Position des Paddles.
Die View greift daraufhin auf diese Attribute zu, und zeigt die Elemente auf der Zeichenfläche (GCanvas...) den Werten entsprechend an.

Der Controller ist dadurch nicht davon abhängig,  wie die Anzeige des Programms aussieht
und die View nicht davon, wie die Werte im Model zustande kommen.

made use of the object-oriented techniques:
Vererbung...
Vererbung wird von den Klassen View, Ball, Paddle und Bricks genutzt.
Die View wird von GraphicsProgram abgeleitet, erbt dessen Methoden und Attribute.
Außerdem wurden noch jene Methoden hinzugefügt bzw. überschrieben, die für das Breakout-Programm benötigt werden.
Die anderen drei Klassen sind alle von einer Unterklasse von GObject abgeleitet ( z.B. GRect).
Zusätzlich wurden bei diesen Klassen die Konstruktoren so angepasst, sodass beim Instanzieren das Object automatisch die entsprechenden Eigenschaften hat.

Kapselung...(+ appropriate choice of visibility)
Kapselung ist besonders in der Klasse BreakoutModel zu sehen.
Hier sind die meisten Attribute nicht direkt zugänglich und nur durch einen GETTER abrufbar bzw. über einen SETTER veränderbar.
In unseren Klassen sind sind die Attrubute und Methoden grundsätzlich auf private gesetzt. Nur wenn eine andere Klasse darauf zugreifen muss und wir uns entschieden haben,
keine Get- und Setmethoden zu schreiben, haben diese die Sichtbarkeit public.

Statische Methoden...
Da von jeder Klasse Objekte erstellt werden, deren Zustand jeweils durch die Eigenschaften abgebildet ist, wäre es nicht sinnvoll gewesen statische Methoden anzulegen.

the rationale for using instance or class variables instead of local variables:
Einige Werte müssen auch von außerhalb der Klasse erreichbar für andere Objekte sein (z.B. die Werte in den Klassen BreakoutModel oder Settings)
Diese Attribute sind deshalb als Instanzvariablen angelegt.









----------------------------- 50!  :)
### Mathematik

Wie man sich schon vorstellen kann, steckt eine mathematische Erarbeitung hinter diesem Projekt. Schon auf der Home-Seite wurde auf die Quelle hingewiesen, die eine Polynomregression mathematisch erklärt.
Hierbei war es nur meine Aufgabe, die bereits entwickelte Mathematik in Code umzuwandeln. Was ich bis dato noch nicht gefunden hatte, war eine Möglichkeit, zu berechnen, ob eine durch die Regression gefundene Funktion auch zu den Punkten passt. Wie in diesem [Issue](https://github.com/JayPi4c/Polynomial-Regression/issues/1) erklärt, zeigt das folgende Bild eine Lösung hierfür:
![whiteBoard](https://user-images.githubusercontent.com/32594337/50588814-0db5c900-0e84-11e9-99f2-589966eeab95.jpg)

Aber was passiert hier eigentlich genau? Und gibt es nicht vielleicht einen besseren Weg dies zu erreichen?

## Weg 1

Angenommen wir suchen den Abstand eines Punktes P(xₚ = 1,yₚ = 1) zu der Funktion a(x) = 0, wie würden wir vorgehen?
Zunächst einmal schreiben wir die Funktion um in y = 0. Würden wir diese Funktion zeichnen, würden wir eine Linie auf der X-Achse sehen. Der kürzeste Abstand in diesem Fall wäre eine senkrechte Linie zu ziehen, die durch unseren Punkt geht und im rechten Winkel durch die X-Achse. Mathematisch müssten wir also nur den absoluten Wert der Differenz der Y-Werte betrachten. Also: |yₚ-a(xₚ)| = |1-0| = 1. Hier sehen wir, dass der kürzeste Abstand des Punktes zu der Funktion also 1 ist. Soweit so gut.
Betrachten wir nun eine andere Funktion: b(y) = 0. Würde man diese Funktion zeichnen, würde man eine Linie sehen, die auf der Y-Achse liegt. Würden wir nun versuchen eine Linie zu ziehen, die senkrecht verläuft und durch unseren Punkt geht, dann werden wir feststellen, dass wir niemals durch unsere neue Funktion streifen werden. Mathematisch gesehen haben wir die Funktion f(y) = 1 aufgestellt und wenn man nun versuchen würde den Punkt zu finden, an dem die beiden sich schneiden, also die Funktionen gleichstellen (b(x) = f(x) => 0 = 1), dann werden wir sehen, dass dies nicht möglich ist, denn 0 ist nicht gleich 1. In diesem Fall wäre es angemessen, eine waagerechte Linie zu ziehen, die es ermöglicht einen Abstand zu errechnen. Also wiederholen wir das Prozedere von gerade nur mit dem Unterschied, dass wir diesesmal nicht die Y-Werte vergleichen, sondern die X-Werte. Also: |xₚ-b(yₚ)| = |1-0| = 1. Auch hier ist der Abstand 1. Was machen wir nun aber, wenn wir keine waagerechte oder senkrechte Gerade haben, sondern eine Gerade, mit der Steigung 1? Als Beispiel sei hier einmal die Funktion c(x) = x + 1 genannt. Hierbei handelt es sich um eine Gerade, die im 45° Winkel dem Himmel entgegensteigt. Versuchen wir nun unsere gerade aufgestellten Methoden zu verwenden: Methode 1: |yₚ-c(xₚ)| = |1-2| = |-1| = 1
Methode 2: Bevor wir anfangen können zu rechnen müssen wir erst die Funktion etwas umschreiben: c(x) = x+1 = y => x = y - 1 = c(y). Nun können wir einsetzten: |xₚ-c(yₚ)| = |1 - 0| = 1
Wir sehen, dass bei beiden Methoden die selbe Antwort gekommen ist. Das dürfen wir aber nicht als falsche Bestätigung missinterpretieren. Betrachten wir den Graphen etwas genauer, dann wird es nicht schwer sein zu erkenne, dass der wirkliche Abstand geringer sein muss als 1.
Weiterhelfen tut uns da der alte Pythagoras mit seinem bekannten Satz: a² + b² = c².


## Weg 2

Hier wird ein Weg beschrieben mit dem Quadrat des Abstands.
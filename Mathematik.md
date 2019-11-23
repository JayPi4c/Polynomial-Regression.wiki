# Mathematik

Wie man sich schon vorstellen kann, steckt eine mathematische Erarbeitung hinter diesem Projekt. Schon auf der Home-Seite wurde auf die Quelle hingewiesen, die eine Polynomregression mathematisch erklärt.
Hierbei war es nur meine Aufgabe, die bereits entwickelte Mathematik in Code umzuwandeln. Was ich bis dato noch nicht gefunden hatte, war eine Möglichkeit, zu berechnen, ob eine durch die Regression gefundene Funktion auch zu den Punkten passt. Wie in diesem [Issue](https://github.com/JayPi4c/Polynomial-Regression/issues/1) erklärt, zeigt das folgende Bild eine Lösung hierfür:
![whiteBoard](https://user-images.githubusercontent.com/32594337/50588814-0db5c900-0e84-11e9-99f2-589966eeab95.jpg)

Aber was passiert hier eigentlich genau? Und gibt es nicht vielleicht einen besseren Weg dies zu erreichen?

## Weg 1

Angenommen wir suchen den Abstand eines Punktes ![P](https://user-images.githubusercontent.com/32594337/69480297-9e7ff500-0e06-11ea-9534-837a803c1f9f.gif) zu der Funktion ![a(x)](https://user-images.githubusercontent.com/32594337/69480305-b6577900-0e06-11ea-8a92-5a8785878d05.gif), wie würden wir vorgehen?
Zunächst einmal schreiben wir die Funktion um in y = 0. Würden wir diese Funktion zeichnen, würden wir eine Linie auf der X-Achse sehen. Der kürzeste Abstand in diesem Fall wäre eine senkrechte Linie zu ziehen, die durch unseren Punkt geht und im rechten Winkel durch die X-Achse. Mathematisch müssten wir also nur den absoluten Wert der Differenz der Y-Werte betrachten. Also: ![equation1](https://user-images.githubusercontent.com/32594337/69480324-e99a0800-0e06-11ea-8445-b4cf8875b4c1.gif). Hier sehen wir, dass der kürzeste Abstand des Punktes zu der Funktion also 1 ist. Soweit so gut.
Betrachten wir nun eine andere Funktion: ![b(y)](https://user-images.githubusercontent.com/32594337/69480334-fdde0500-0e06-11ea-82fa-2379eee2a812.gif). Würde man diese Funktion zeichnen, würde man eine Linie sehen, die auf der Y-Achse liegt. Würden wir nun versuchen eine Linie zu ziehen, die senkrecht verläuft und durch unseren Punkt geht, dann werden wir feststellen, dass wir niemals durch unsere neue Funktion streifen werden. Mathematisch gesehen haben wir die Funktion ![f(y)](https://user-images.githubusercontent.com/32594337/69480352-0e8e7b00-0e07-11ea-9358-98e67e74a242.gif) aufgestellt und wenn man nun versuchen würde den Punkt zu finden, an dem die beiden sich schneiden, also die Funktionen gleichstellen (![b=f](https://user-images.githubusercontent.com/32594337/69480372-1fd78780-0e07-11ea-8445-be12a79bd1e6.gif)), dann werden wir sehen, dass dies nicht möglich ist, denn 0 ist nicht gleich 1. In diesem Fall wäre es angemessen, eine waagerechte Linie zu ziehen, die es ermöglicht einen Abstand zu errechnen. Also wiederholen wir das Prozedere von gerade nur mit dem Unterschied, dass wir diesesmal nicht die Y-Werte vergleichen, sondern die X-Werte. Also: ![equation2](https://user-images.githubusercontent.com/32594337/69480386-45649100-0e07-11ea-9f95-8673b92c57b5.gif). Auch hier ist der Abstand 1. Was machen wir nun aber, wenn wir keine waagerechte oder senkrechte Gerade haben, sondern eine Gerade, mit der Steigung 1? Als Beispiel sei hier einmal die Funktion ![c(x)](https://user-images.githubusercontent.com/32594337/69480403-6dec8b00-0e07-11ea-961b-c6811f5457e8.gif) genannt. Hierbei handelt es sich um eine Gerade, die im 45° Winkel dem Himmel entgegensteigt. Versuchen wir nun unsere gerade aufgestellten Methoden zu verwenden:

 Methode 1:

 ![equation3](https://user-images.githubusercontent.com/32594337/69480414-8ceb1d00-0e07-11ea-897a-07f185d43bfe.gif)

Methode 2:
 Bevor wir anfangen können zu rechnen müssen wir erst die Funktion etwas umschreiben: 

![c(y)](https://user-images.githubusercontent.com/32594337/69480433-a8eebe80-0e07-11ea-9976-45236316b899.gif)

Nun können wir einsetzten: 

![equation4](https://user-images.githubusercontent.com/32594337/69480440-bc9a2500-0e07-11ea-8baf-7aaedcf0f9d5.gif)

Wir sehen, dass bei beiden Methoden die selbe Antwort gekommen ist. Das dürfen wir aber nicht falsch als Bestätigung missinterpretieren. Betrachten wir den Graphen etwas genauer, dann wird es nicht schwer sein zu erkenne, dass der wirkliche Abstand geringer sein muss als 1.

![Beispiel](https://user-images.githubusercontent.com/32594337/69480727-5fec3980-0e0a-11ea-9814-64a99c350a0c.png)

Weiterhelfen tut uns da der alte Pythagoras mit seinem bekannten Satz: ![a²+b²=c²](https://user-images.githubusercontent.com/32594337/69480451-ce7bc800-0e07-11ea-9a10-f6a4aef0ba68.gif).

Aber wie kann der uns weiterhelfen?
Betrachten wir einmal genau unsere Situation:
![Situation](https://user-images.githubusercontent.com/32594337/69480736-709caf80-0e0a-11ea-8d5d-1a9e528d1c50.png)

Was wir wissen wollen ist die Länge der Strecke i. Und was wir gerade konstruiert haben ist ein rechtwinckliges Dreieck, welches wir mit genau dem Satz des Pythagoras lösen können. Wir müssen nämlich nur die Wurzel der Summen der Quadrate der Differenzen der X- und Y-Werte berechnen und erhalten die Länge. Unsere Formel sähe dann ungefähr so aus: ![umgef](https://user-images.githubusercontent.com/32594337/69480937-74c9cc80-0e0c-11ea-9cd3-c8c37112d17a.gif). Wir können nun sehr leicht unsere Zahlen einsetzen und eine Entfernung ermitteln: 

![Approx](https://user-images.githubusercontent.com/32594337/69480946-a0e54d80-0e0c-11ea-816f-40005f375525.gif)

Doch jetzt kommt das große ABER. Woher wussten wir, was wir einsetzen mussten? Die Koordinaten vom Punkt sind uns bekannt, die stehen fesst, aber wer hat uns verraten, das wir für x in der Funktion f 0.5 einsetzen mussten und nicht 0.6? Nun, die Sache ist die. Bei einer so "vorhersehbaren" Funktion kann man sehr leicht erkennen, welch Werte man einsetzen muss, um die richtige Antwort zu erhalten. Das funktioniert aber nicht immer und der Computer hat nicht so ein Bauchgefühl, das ihm verrät, welche Zahlen er benutzen muss. Da müssen wir nachhelfen, aber wir haben schon den Grundstein gelegt, um ihm dabei zu helfen. Und jetzt beginnt das Abenteuer.
Wir wollen die Funktion so generisch wie möglich halten, d.h. wir wollen sie in so vielen Situationen benutzen können, wie nur möglich, weshalb wir die Funktion möglichst allgemein formulieren wollen. Also, definieren wie eine Funktion:
Fragen wir uns zuerst, welche Daten bekommen wir und welche wollen wir wissen. Uns bekannt sind die Koordinaten des Punktes dessen Abstand zur Funktion f wir wissen wollen. Auch bekannt ist uns die Funktion f. Und wir wollen wissen, was der minimalste Abstand des Punktes zur Funktion f ist.
Mit Rückbezug auf unsere vorherigen Erarbeitungen mit Pythagoras uns so weiter definieren wir also folgende Funktion:
![DistanceFunction](https://user-images.githubusercontent.com/32594337/69481069-143b8f00-0e0e-11ea-9778-bb77ee8cc97d.gif)
Nicht erschrecken! Ja, wir haben eine Funktionenschar definiert und ja, sie hat zwei Parameter und ja in der Definition ist auch eine andere Funktion genannt, aber das ist alles halb so wild. Die Parameter stehen in diesem Fall für die Koordinaten des Punktes P, also a = x und b = y. Mehr steckt nicht hinter den Parametern. Die Funktion f steht in der Definition, damit wir eine Variable weniger verwendet haben und später einfacher rechnen können. Man könnte genausogut y für f(x) schreiben, aber das würde später noch zu großer Verwirrung führen. f(x) macht einfach deutlicher, dass sich hinter dieser Funktion jede andere Funktion verstecken kann.
Was wir jetzt also erstellt haben ist eine Funktion, die uns die Distanz eines Punktes P(a=x|b=y) zu jedem Punkt auf einer beliebigen Funktion f(x) verraten kann.
Um nun die kürzeste Distanz des Punktes P zur Funktion f zu erhalten müssen wir, man ahnt es schon, das Minimum finden. Also Bleistift angespitzt und ab geht die Party.
Wie legen wir los?
Wer in der Schule gut aufgepasst hat, der weiß: Minimum => Extrema => Ableitung = 0. Und an dieser Stelle musste ich auch ersteinmal schlucken. Die Funktion zu definieren und damit ein, zwei Sachen zu berechnen ist eine Sache, aber sie dann abzuleiten und noch weiteren Schabernack mit ihr zu treiben, das ist eine ganz andere Liga. An dieser Stelle möchte ich auch ausdrücklich betonen, dass ich zuerst auch keine Lust hatte das zu machen und nach anderen Alternativen gesucht habe. Falls dir eine einfällt, immer her damit. Aber nach einem Jahr prokrastinieren und aufschieben der Aufgabe habe ich mich dann doch noch dazu überwinden können mich daran zumachen dieses Monstrum abzuleiten und damit weiterzuspielen. Meine originalen Notizen sind auf dem ersten Bild weiter oben zu sehen. Also, was genau passiert da eigentlich?
Wir fangen an mit der normalen Formel, die wir gerade aufgestellt haben:
![distanceFunction](https://user-images.githubusercontent.com/32594337/69481069-143b8f00-0e0e-11ea-9778-bb77ee8cc97d.gif)

Eine Wurzel beim Ableiten ist nie schön, also wird der Ausdruck erstmal umgeschrieben:

![step2](https://user-images.githubusercontent.com/32594337/69481610-0fc5a500-0e13-11ea-814d-0cfe4bf17bd8.gif)

Nun noch die binomischen Formeln auflösen:

![step2](https://user-images.githubusercontent.com/32594337/69481619-27049280-0e13-11ea-8e4d-339f9544b978.gif)

Und jetzt ganz in Ruhe mit Kettenregel und Produktregel nach allen Regeln der Kunst die Funktion ableiten. Und bloß keine falsche Scheu vor den Parametern der Schar:
![step3](https://user-images.githubusercontent.com/32594337/69481671-69c66a80-0e13-11ea-86e5-d29fccbacb05.gif)

Wir sehen, dass die Ableitung ein Produkt ist. Nun wissen wir, dass bei einem Produkt nur ein Faktor gleich 0 sein muss, damit das Endergebnis auch = 0 ist. Also mache wir uns das Leben etwas einfacher und teilen diese Funktion in zwei Funktionen auf und suchen für diese jeweils die Nullstelle.

*(Anmerkung: Die folgenden Funktionen haben keinen Strich in der Bezeichnung, sie sind ja keine Ableitungen. Fehler wird in bälde korrigiert)*

![part1](https://user-images.githubusercontent.com/32594337/69482048-e0189c00-0e16-11ea-8803-ad5779378b6f.gif)

Da wir in diesem Teil auch nur nach Nullstellen suchen, können wir die Faktor 1/2 und den Exponenten -1/2 weglassen, da sie Konstanten sind. Für die Leute, die sich der Zahlen mathematisch entledigen wolle, erst mal zwei rechnen und dann den Logarithmus (?) anwenden. Danach sieht dieser Teil dann wie folgt aus.

![part1Vereinfacht](https://user-images.githubusercontent.com/32594337/69482110-9b413500-0e17-11ea-9833-33dd42e8b427.gif)

Und jetzt der selbe Spaß für den zweiten Teil.

![part2](https://user-images.githubusercontent.com/32594337/69482167-20c4e500-0e18-11ea-9ea2-d0d7136e26ed.gif)

Auch hier können wir etwas vereinfachen.

![part2Vereinfacht](https://user-images.githubusercontent.com/32594337/69482179-3fc37700-0e18-11ea-90dc-fa79771fbd19.gif)


Nun da wir für beide Faktoren die Funktionen aufgestellt und vereinfacht haben müssen wir diese nur noch = 0 setzten und nach x umstellen. Jetzt ist es dann auch an der Zeit nicht mehr von f(x) zu sprechen, sondern von der anderen Seite der Gleichung, also in unserem Beispiel: x + 1.

Nun müssen wir also für die Gleichungen g und h die Nullstellen finden und die damit ermittelte Distanz kann als Distanz des Punktes zu unserer Funktion gesehen werden. Aber wir müssen im hinterkopf behalten, dass wir zwei Funktionen haben, die einen Wert liefern können. (Wobei das nicht ganz stimmt, im anschließenden [Unterkapitel](https://github.com/JayPi4c/Polynomial-Regression/wiki/Mathematik/_edit#erweiterung-des-horizonts) wird da noch weiter drauf eingegangen.) Was machen wir also, wenn beide Funktionen ein Ergebnis liefern? Sollte dieser Fall eintreten, was ja vorstellbar ist, sind wir so dreist und nehmen einfach die kürzere Distanz, weil es uns ja um die Minimaldistanz geht und nicht um eine fast Minimaldistanz.

Machen wir an dieser Stelle einmal ein Beispiel:
Gegeben sind:

![c(x)](https://user-images.githubusercontent.com/32594337/69480403-6dec8b00-0e07-11ea-961b-c6811f5457e8.gif)

und

![P](https://user-images.githubusercontent.com/32594337/69480297-9e7ff500-0e06-11ea-9534-837a803c1f9f.gif)

Setzen wir die Werte in die Funktionen ein:
(I)

![exampleG](https://user-images.githubusercontent.com/32594337/69482519-d85bf600-0e1c-11ea-9b84-a5120b3424f6.gif)

(II)

![exampleH](https://user-images.githubusercontent.com/32594337/69482521-e3168b00-0e1c-11ea-8c52-a30812a88294.gif)

Und schon sehen wir, dass wir eine Lösung bekommen haben, die wir schon von weiter oben kennen. Nämlich: die kürzeste Distanz von unserem Punkt zu der Funktion geht von xₚ zu x=0.5 und yₚ zu c(0.5). Der Unterschied zu vorher ist, das wir jeden Punkt und jeden Polynom einsetzen können und mit Sicherheit die kürzeste Distanz finden werden.

### Erweiterung des Horizonts

Nun haben wir also zwei Funktionen, die uns immer zum richtigen Ergebnis bringen, richtig? Nun, die Antwort hierauf ist nicht einfacher als das vorherige Kapitel, also schnall dich an und genieße den Erguß von wunderschöner Mathematik. (Wie ein ehemaliger Lehrer mal gesagt hat: "Mathe für Genießer".)

Vielleicht mag es dir schon aufgefallen sein, aber es gabe bei den zwei Funktionen nur eine Lösung, die andere Funktion (g(x)) hatte nur eine leere Lösungsmenge zu bieten. Ich könnte jetzt sagen, das lag an dem Beispiel und bei einem anderen Beispiel würde es umgekehrt sein, oder beide würden ein Ergebnis haben, aber ist dem wirklich so? Ich habe mir jedenfalls mal die Zeit genommen und ein paar andere Beispiele angeguckt und kam zu einem interessanten Ergebnis. So viel sei gesagt, es gibt einen schönen mathematischen Beweis, der meine Ahnung untermauert. Vielleicht kannst du, bis ich hier weiterschreibe selbst eine Lösung oder Hypothese entwickeln.

## Weg 2

Hier wird ein Weg beschrieben mit dem Quadrat des Abstands.

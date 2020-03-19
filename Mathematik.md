# Mathematik

Wie man sich schon vorstellen kann, steckt eine mathematische Erarbeitung hinter diesem Projekt. Schon auf der Home-Seite wurde auf die Quelle hingewiesen, die eine Polynomregression mathematisch erklärt.
Hierbei war es nur meine Aufgabe, die bereits entwickelte Mathematik in Code umzuwandeln. Was ich bis dato noch nicht gefunden hatte, war eine Möglichkeit, zu berechnen, ob eine durch die Regression gefundene Funktion auch zu den Punkten passt. Wie in diesem [Issue](https://github.com/JayPi4c/Polynomial-Regression/issues/1) erklärt, zeigt das folgende Bild eine Lösung hierfür:
![whiteBoard](https://user-images.githubusercontent.com/32594337/50588814-0db5c900-0e84-11e9-99f2-589966eeab95.jpg)

Das Bild zeigt meine Formel, mit der ich den kürzesten Abstand eines Punktes zu einer beliebigen Polynom-Funktion f bestimmen kann. Die Parameter der Funktion d stehen hierbei für die Koordinaten des Punktes.

Aber was passiert hier eigentlich genau? Und gibt es nicht vielleicht einen besseren Weg dies zu erreichen?

## Weg 1

Angenommen wir suchen den Abstand eines Punktes <img src="http://latex.codecogs.com/svg.latex?P(x_p = 1 | y_p = 1)" border="0"/> zu der Funktion <img src="http://latex.codecogs.com/svg.latex?a(x) = 0" border="0"/>, wie würden wir vorgehen?
Zunächst einmal schreiben wir die Funktion um in <img src="http://latex.codecogs.com/svg.latex?y = 0" border="0"/>. Würden wir diese Funktion zeichnen, würden wir eine Linie auf der X-Achse sehen. Der kürzeste Abstand in diesem Fall wäre eine senkrechte Linie zu ziehen, die durch unseren Punkt geht und im rechten Winkel durch die X-Achse. Mathematisch müssten wir also nur den absoluten Wert der Differenz der Y-Werte betrachten. Also: <img src="http://latex.codecogs.com/svg.latex?|y_p -a(x_p)| = |1-0| = 1" border="0"/>. Hier sehen wir, dass der kürzeste Abstand des Punktes zu der Funktion also 1 ist. Soweit so gut.
Betrachten wir nun eine andere Funktion: <img src="http://latex.codecogs.com/svg.latex?b(y) = 0" border="0"/>. Würde man diese Funktion zeichnen, würde man eine Linie sehen, die auf der Y-Achse liegt. Würden wir nun versuchen eine Linie zu ziehen, die senkrecht verläuft und durch unseren Punkt geht, dann werden wir feststellen, dass wir niemals durch unsere neue Funktion streifen werden. Mathematisch gesehen haben wir die Funktion <img src="http://latex.codecogs.com/svg.latex?f(y) = 1" border="0"/> aufgestellt und wenn man nun versuchen würde den Punkt zu finden, an dem die beiden sich schneiden, also die Funktionen gleichstellen,<img src="http://latex.codecogs.com/svg.latex?b(y) = f(y) \rightarrow 0 = 1" border="0"/>, dann werden wir sehen, dass dies nicht möglich ist, denn 0 ist nicht gleich 1. In diesem Fall wäre es angemessen, eine waagerechte Linie zu ziehen, die es ermöglicht einen Abstand zu errechnen. Also wiederholen wir das Prozedere von gerade nur mit dem Unterschied, dass wir diesesmal nicht die Y-Werte vergleichen, sondern die X-Werte.

Also: <img src="http://latex.codecogs.com/svg.latex?|x_p-b(y_p)|=|1-0|=1" border="0"/>

Auch hier ist der Abstand 1. Was machen wir nun aber, wenn wir keine waagerechte oder senkrechte Gerade haben, sondern eine Gerade, mit der Steigung 1? Als Beispiel sei hier einmal die Funktion <img src="http://latex.codecogs.com/svg.latex?c(x)=x+1" border="0"/> genannt. Hierbei handelt es sich um eine Gerade, die im 45° Winkel dem Himmel entgegensteigt. Versuchen wir nun unsere gerade aufgestellten Methoden zu verwenden:

**Methode 1:**

<img src="http://latex.codecogs.com/svg.latex?|y_p-c(x_p)|=|1-2|=|-1|=1" border="0"/>

**Methode 2:**

Bevor wir anfangen können zu rechnen müssen wir erst die Funktion etwas umschreiben: 

<img src="http://latex.codecogs.com/svg.latex?c(x)=x+1=y\Leftrightarrow x=y-1=c(y)" border="0"/>

Nun können wir einsetzten: 

<img src="http://latex.codecogs.com/svg.latex?|x_p-c(y_p)|=|1-0|=1" border="0"/>

Wir sehen, dass bei beiden Methoden die selbe Antwort gekommen ist. Das dürfen wir aber nicht falsch als Bestätigung missinterpretieren. Betrachten wir den Graphen etwas genauer, dann wird es nicht schwer sein zu erkenne, dass der wirkliche Abstand geringer sein muss als 1.

![Beispiel](https://user-images.githubusercontent.com/32594337/69480727-5fec3980-0e0a-11ea-9814-64a99c350a0c.png)

Weiterhelfen tut uns da der alte Pythagoras mit seinem bekannten Satz: <img src="http://latex.codecogs.com/svg.latex?a^2+b^2=c^2" border="0"/>.

Aber wie kann der uns weiterhelfen?
Betrachten wir einmal genau unsere Situation:
![Pythagoras](https://user-images.githubusercontent.com/32594337/77065373-75045e00-69e1-11ea-8c50-1fb164fcb378.png)

Was wir wissen wollen ist die Länge der Strecke c. Und was wir gerade konstruiert haben ist ein rechtwinkliges Dreieck, welches wir mit genau dem Satz des Pythagoras lösen können. Den Pythagoras sagt uns, wenn wir die Längen der Strecken a und b quadrieren und dann die Summe daraus bilden, so kommen wir genau auf das Quadrat der Länge der Strecke c. Was wir nun also brauchen sind die Punkte B und C, um die Längen der Strecken a und b ermitteln zu können. Nun wissen wir, dass der Punkt B auf der Funktion f liegen muss, daraus folgern wir, dass der Punkt die Koordinaten <img src="http://latex.codecogs.com/svg.latex?B(x_f | y_f)" border="0"/> haben muss. Für den Punkt C wissen wir, dass er A's Y- und B's X-Koordinate haben muss, weshalb er bei <img src="http://latex.codecogs.com/svg.latex?C(x_f|y_p)" border="0"/> liegen muss. Da die X-Koordinaten der Punkte C und B identisch sind, ist die Länge Strecke a gleich dem Betrag der Differenz der Y-Koordinaten: <img src="http://latex.codecogs.com/svg.latex?a=|y_f-y_p|" border="0"/>, für die Strecke b trifft selbiges entsprechend für die X-Koordinate zu:<img src="http://latex.codecogs.com/svg.latex?b=|x_f-x_p|" border="0"/>

Um das nun in den Satz des Pythagoras einsetzen zu können, müssen wir diesen erst noch etwas umformen, damit wir auch direkt die Länge von c erhalten:

<img src="http://latex.codecogs.com/svg.latex?a^2+b^2=c^2\Leftrightarrow\sqrt{a^2+b^2}=c" border="0"/>

Nun können wir unsere Längen der Strecken einsetzen und erhalten endlich die richtige Entfernung des Punktes zur Funktion f:

<img src="http://latex.codecogs.com/svg.latex?\sqrt{a^2+b^2}=c\Leftrightarrow\sqrt{(y_f-y_p)^2+(x_f-x_p)^2}=c" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?\sqrt{(1.5-1)^2+(0.5-1)^2}=\sqrt{0.25+0.25}\approx 0.7071=c" border="0"/>

Doch jetzt kommt das große ABER. Woher wussten wir, was wir einsetzen mussten? Die Koordinaten vom Punkt sind uns bekannt, die stehen fest, aber wer hat uns verraten, was wir für <img src="http://latex.codecogs.com/svg.latex?x_f" border="0"/> und <img src="http://latex.codecogs.com/svg.latex?y_f" border="0"/> nehmen mussten? Zunächst einmal sei an dieser Stelle darauf hingewiesen, dass <img src="http://latex.codecogs.com/svg.latex?y_f=f(x_f)" border="0"/>, was bedeutet, dass uns nur <img src="http://latex.codecogs.com/svg.latex?x_f" border="0"/> bekannt sein muss. Aber auch hier stellt sich die Frage, wie ich nun auf 0.5 und nicht 0.6 oder <img src="http://latex.codecogs.com/svg.latex?\pi" border="0"/> oder Drölfzig gekommen bin. Nun, die Sache ist die. Bei einer so "vorhersehbaren" Funktion kann man sehr leicht erkennen, welch Werte man einsetzen muss, um die richtige Antwort zu erhalten. Das funktioniert aber nicht immer und der Computer hat nicht so ein Bauchgefühl, das ihm verrät, welche Zahlen er benutzen muss. Da müssen wir nachhelfen, aber wir haben schon den Grundstein gelegt, um ihm dabei zu helfen. Und jetzt beginnt das Abenteuer.
Wir wollen die Funktion so generisch wie möglich halten, d.h. wir wollen sie in so vielen Situationen benutzen können, wie nur möglich, weshalb wir die Funktion möglichst allgemein formulieren wollen. Also, definieren wie eine Funktion:
Fragen wir uns zuerst, welche Daten bekommen wir und welche wollen wir wissen. Uns bekannt sind die Koordinaten des Punktes dessen Abstand zur Funktion f wir wissen wollen. Auch bekannt ist uns die Funktion f. Und wir wollen wissen, was der minimalste Abstand des Punktes zur Funktion f ist.
Mit Rückbezug auf unsere vorherigen Erarbeitungen mit Pythagoras uns so weiter definieren wir also folgende Funktion:

<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)=\sqrt{(a-x)^2+(b-f(x))^2}" border="0"/>

Nicht erschrecken! 

Ja, wir haben eine Funktionsschar definiert und ja, sie hat zwei Parameter und ja in der Definition ist auch eine andere Funktion genannt, aber das ist alles halb so wild. Die Parameter stehen in diesem Fall für die Koordinaten des Punktes <img src="http://latex.codecogs.com/svg.latex?P" border="0"/>, also <img src="http://latex.codecogs.com/svg.latex?a = x_p" border="0"/> und <img src="http://latex.codecogs.com/svg.latex?b = y_p" border="0"/>. Mehr steckt nicht hinter den Parametern. Die Funktion <img src="http://latex.codecogs.com/svg.latex?f" border="0"/> steht in der Definition, damit wir eine Variable weniger verwendet haben und später einfacher rechnen können. Man könnte genausogut <img src="http://latex.codecogs.com/svg.latex?y" border="0"/> für <img src="http://latex.codecogs.com/svg.latex?f(x)" border="0"/> schreiben, aber das würde später noch zu großer Verwirrung führen. <img src="http://latex.codecogs.com/svg.latex?f(x)" border="0"/> macht einfach deutlicher, dass sich hinter dieser Funktion jede andere Funktion verstecken kann.
Was wir jetzt also erstellt haben ist eine Funktion, die uns die Distanz eines Punktes <img src="http://latex.codecogs.com/svg.latex?P(a=x_p|b=y_p)" border="0"/> zu jedem Punkt auf einer beliebigen Funktion <img src="http://latex.codecogs.com/svg.latex?f(x)" border="0"/> verraten kann.
Um nun die kürzeste Distanz des Punktes <img src="http://latex.codecogs.com/svg.latex?P" border="0"/> zur Funktion <img src="http://latex.codecogs.com/svg.latex?f" border="0"/> zu erhalten müssen wir, man ahnt es schon, das Minimum finden. Also Bleistift angespitzt und ab geht die Party.
Wie legen wir los?
Wer in der Schule gut aufgepasst hat, der weiß: Minimum => Extrema => Ableitung = 0. Und an dieser Stelle musste ich auch erst einmal schlucken. Die Funktion zu definieren und damit ein, zwei Sachen zu berechnen ist eine Sache, aber sie dann abzuleiten und noch weiteren Schabernack mit ihr zu treiben, das ist eine ganz andere Liga. An dieser Stelle möchte ich auch ausdrücklich betonen, dass ich zuerst auch keine Lust hatte das zu machen und nach anderen Alternativen gesucht habe. Falls dir eine einfällt, immer her damit. Aber nach einem Jahr prokrastinieren und aufschieben der Aufgabe habe ich mich dann doch noch dazu überwinden können mich daran zumachen dieses Monstrum abzuleiten und damit weiterzuspielen. Meine originalen Notizen sind auf dem ersten Bild weiter oben zu sehen. Also, was genau passiert da eigentlich?
Wir fangen an mit der normalen Formel, die wir gerade aufgestellt haben:

<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)=\sqrt{(a-x)^2+(b-f(x))^2" border="0"/>

Eine Wurzel beim Ableiten ist nie schön, also wird der Ausdruck erstmal umgeschrieben:

<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)=((a-x)^2+(b-f(x))^2)^\frac{1}{2}" border="0"/>

Nun noch die binomischen Formeln auflösen:

<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)=(a^2-2ax+x^2+b^2+2bf(x)+f(x)^2)^\frac{1}{2}" border="0"/>

Und jetzt ganz in Ruhe mit Kettenregel und Produktregel nach allen Regeln der Kunst die Funktion ableiten. Und bloß keine falsche Scheu vor den Parametern der Schar:

<img src="http://latex.codecogs.com/svg.latex?d'_{a,b}(x)=\frac{1}{2}(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2)^\frac{-1}{2}*" border="0"/>
<img src="http://latex.codecogs.com/svg.latex?(-2a+2x-2bf'(x)+2f(x)f'(x))" border="0"/>

Wir sehen, dass die Ableitung ein Produkt ist. Nun wissen wir, dass bei einem Produkt nur ein Faktor gleich 0 sein muss, damit das Endergebnis auch = 0 ist. Also mache wir uns das Leben etwas einfacher und teilen diese Funktion in zwei Funktionen auf und suchen für diese jeweils die Nullstelle.

<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{2}(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2)^\frac{-1}{2}" border="0"/>

Da wir in diesem Teil auch nur nach Nullstellen suchen, können wir den Faktor <img src="http://latex.codecogs.com/svg.latex?\frac{1}{2}" border="0"/> weglassen, da er konstant ist. Für die Leute, die sich der Zahl mathematisch entledigen wollen, einfach mal 2 rechnen. Danach sieht dieser Teil dann wie folgt aus:

<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{2}(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2)^\frac{-1}{2}=0" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{a,b}(x)=(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2)^\frac{-1}{2}=0" border="0"/>

Das können wir nun noch weiter umformen:

<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{a,b}(x)=\frac{1}{\sqrt{a^2-2ax+x^2+b^2-2bf(x)+f(x)^2}}=0" border="0"/>


Und jetzt der selbe Spaß für den zweiten Teil.

<img src="http://latex.codecogs.com/svg.latex?h_{a,b}(x)=-2a+2x-2bf'(x)+2f(x)f'(x)" border="0"/>

Auch hier können wir etwas vereinfachen.

<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{a,b}(x)=-a+x-bf'(x)+f(x)f'(x)=0" border="0"/>

<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{a,b}(x)=-a+x-(b-f(x))f'(x)=0" border="0"/>

Nun da wir für beide Faktoren die Funktionen aufgestellt und vereinfacht haben müssen wir diese nur noch nach <img src="http://latex.codecogs.com/svg.latex?x" border="0"/>
 umstellen. Jetzt ist es dann auch an der Zeit nicht mehr von <img src="http://latex.codecogs.com/svg.latex?f(x)" border="0"/>
 zu sprechen, sondern von der anderen Seite der Gleichung, also in unserem Beispiel: <img src="http://latex.codecogs.com/svg.latex?x+1" border="0"/>
.

Nun müssen wir also für die Gleichungen <img src="http://latex.codecogs.com/svg.latex?g" border="0"/>
 und <img src="http://latex.codecogs.com/svg.latex?h" border="0"/>
 die Nullstellen finden und die damit ermittelte Distanz kann als Distanz des Punktes zu unserer Funktion gesehen werden. Aber wir müssen im Hinterkopf behalten, dass wir zwei Funktionen haben, die einen Wert liefern können. (Wobei das nicht ganz stimmt, im anschließenden [Unterkapitel](#erweiterung-des-horizonts) wird da noch weiter drauf eingegangen.) Was machen wir also, wenn beide Funktionen ein Ergebnis liefern? Sollte dieser Fall eintreten, was ja vorstellbar ist, sind wir so dreist und nehmen einfach die kürzere Distanz, weil es uns ja um die Minimaldistanz geht und nicht um eine fast Minimaldistanz.

Machen wir an dieser Stelle einmal ein Beispiel:
Gegeben sind:

<img src="http://latex.codecogs.com/svg.latex?c(x)=x+1" border="0"/>

und

<img src="http://latex.codecogs.com/svg.latex?P(x_p=1|y_p=1)" border="0"/>

Setzen wir die Werte in die Funktionen ein:
<br>(I)

<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{\sqrt{a^2-2ax+x^2+b^2-2bf(x)+f(x)^2}}" border="0"/>
<img src="http://latex.codecogs.com/svg.latex?\Rightarrow g_{1,1}(x)=\frac{1}{\sqrt{1^2-2*1*x+x^2+1^2-2*1*(x+1)+(x+1)^2}}=0" border="0"/>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=\frac{1}{\sqrt{1-2x+x^2+1-2x-2+x^2+2x+1}}=0" border="0"/>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=\frac{1}{\sqrt{1-2x+2x^2}}=0 | *\sqrt{1-2x+2x^2}" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=1=0" border="0"/>

(II)

<img src="http://latex.codecogs.com/svg.latex?h_{a,b}(x)=-a+x-(b-f(x))*f'(x)" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Rightarrow h_{1,1}(x)=-1+x-(1-(x+1))*1=0" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{1,1}(x)=-1+x-1+x+1=0" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{1,1}(x)=2x-1=0" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{1,1}(x)=2x=1" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow h_{1,1}(x)=x=\frac{1}{2}" border="0"/>


Und schon sehen wir, dass wir eine Lösung bekommen haben, die wir schon von weiter oben kennen. Nämlich: die kürzeste Distanz von unserem Punkt zu der Funktion geht von <img src="http://latex.codecogs.com/svg.latex?x_p=1" border="0"/> zu <img src="http://latex.codecogs.com/svg.latex?x_f=0.5" border="0"/> und <img src="http://latex.codecogs.com/svg.latex?y_p=1" border="0"/> zu <img src="http://latex.codecogs.com/svg.latex?y_f =c(x_f=0.5)=1.5" border="0"/>. Setzen wir diese Punkte, bzw. Koordinaten nun in die Funktion <img src="http://latex.codecogs.com/svg.latex?d" border="0"/> ein, so erhalten wir: <br>
<img src="http://latex.codecogs.com/svg.latex?d_{1,1}(\frac{1}{2})=\sqrt{(1-\frac{1}{2})^2+(1-c(\frac{1}{2}))^2}\approx 0.7071" border="0"/>
<br>
Der Unterschied zu vorher ist, das wir jeden Punkt und jeden Polynom einsetzen können und mit Sicherheit die kürzeste Distanz finden werden, da wir die Koordinaten mathematisch berechnen.

### Erweiterung des Horizonts

Nun haben wir also zwei Funktionen, die uns immer zum richtigen Ergebnis bringen, richtig? Nun, die Antwort hierauf ist nicht einfacher als das vorherige Kapitel, also schnall dich an und genieße den Erguß von wunderschöner Mathematik. (Wie ein ehemaliger Lehrer mal gesagt hat: "Mathe für Genießer".)

Vielleicht mag es dir schon aufgefallen sein, aber es gab bei den zwei Funktionen nur eine Lösung, die andere Funktion (g(x)) hatte nur eine leere Lösungsmenge zu bieten. Ich könnte jetzt sagen, das lag an dem Beispiel und bei einem anderen Beispiel würde es umgekehrt sein, oder beide würden ein Ergebnis haben, aber ist dem wirklich so? Ich habe mir jedenfalls mal die Zeit genommen und ein paar andere Beispiele angeguckt und kam zu einem interessanten Ergebnis. So viel sei gesagt, es gibt einen schönen mathematischen Beweis, der meine Ahnung untermauert.

So setzte ich mich also eines Tages vor GeoGebra und habe ein paar Funktionen eingetipp:

![GeoGebraDemo](https://user-images.githubusercontent.com/32594337/69913832-72372a80-143d-11ea-9b9b-45ecc51f1f84.gif)

Also, was sehen wir hier? Zunächst einmal habe ich die Funktion f mit f(x) = x²+1 definert, damit wir eine Funktion haben, zu der wir den Abstand des Punktes P ermittelt haben möchten. Des Weiteren ist der Punkt P mit den Variablen a und b ausgestattet, sodass dieser mit den Schiebereglern immer frei bewegt werden kann. Die Funktion g kennen wir schon aus dem ersten Weg: g(x) = a²-2ax+x²+b²-2bf(x)+(f(x))²

Meine Vermutung ist jetzt, dass die Funktion g(x) immer > 0 ist, egal, welchen Wert a und b haben, oder wie die Funktion f(x) definiert ist und wir diese Funktion somit nicht in unserer Gleichung brauchen, da sie das Produkt für d'(x) niemals auf 0 bringen kann.

Was beim Bewegen des Punktes schnell auffällt ist, dass die Funktion g(x) nicht < 0 wird. In nur ganz bestimmten Situationen kann die Funktion = 0 werden, was in dem Filmchen oben recht deutlich wird. Nämlich, nur wenn der Punkt P auf der Funktion f(x) liegt, dann hat die Funktion g(x) einen Tiefpunkt auf 0. 

Ich musste meine Vermutung somit leider ad acta legen, aber trotzdem bin ich da etwas auf der Spur. Dieses Beispiel zeigt nämlich, dass der Abstand des Punktes zur Funktion f(x) gleich 0 ist, der Punkt also auf der Funktion liegt, wenn die Funktion g(x) gleich 0 ist. In allen anderen Fällen ist die Funktion vermutlich > 0 und kann somit gestrichen werden.

Wenn diese Vermutung stimmt, dann können wir mit der Funktion g(x) also feststellen, ob ein Punkt auf einer Funktion f liegt oder nicht, was uns unter Umständen eine Menge Rechenaufwand erspraren kann. Ist diese Bedingung nämlich wahr, dann müssen wir gar nicht mehr h(x) und d(x) berechnen, da wir ohnehin schon wissen, dass der Abstand 0 sein muss.

Aber wie können wir beweisen, dass g(x), bis auf diese Spezialfälle immer > 0 ist? Nun, bei einer Normal Funktion müsste man nur gucken, ob der Tiefpunkt der Funktion > 0 ist und für welche Fälle der Tiefpunkt bei = 0 liegt. Zu unserem Glück kann man so etwas ähnliches auch mit Funktionsscharen machen.

Der einfachheitshalber trenne ich die Funktion g(x) nochmal in zwei kleiner Funktionen, nämlich in die Summanden c(x) = a²-2ax+x² und e(x) = b²-2bf(x)+(f(x))². Dies können wir machen, da wir gucken wollen, ob die Summe immer psoitiv bleibt. Bleiben die beiden Summanden c(x) und e(x) immer positiv, dann muss auch die Summe der beiden immer positiv bleiben. Geht einer der beiden Summanden ins negative ist zwar nicht ausgeschlossen, dass die Summe immer positiv bleibt, aber dass bedürfte dann eines weiteren Beweises. Hoffen wir einfach mal, dass die einzelnen Summanden immer positiv bleiben und wir uns entsprechend keine Sorgen machen müssen.

Fangen wir also an mit c(x). Um zu wissen, wo hier der Tiefpunkt liegt, müssen wir erst einmal die Funktion ableiten: c'(c) = -2a+2x.

Um jetzt zu erfahren, wo der Tiefpunkt liegt, gleich 0 setzten: -2a+2x = 0.

Nach a Umstellen <=> a = x

Einsetzten in die Funktionsschar c(x):

c(a) = x²-2x²+x² = 0

Wie wir sehen ist der Tiefpunkt der Funktionsschar c(x) immer bei 0. Und das können wir auch bei GeoGebra sehen:

![c(x)Demo](https://user-images.githubusercontent.com/32594337/69914286-c690d900-1442-11ea-827d-74ec62b95b76.gif)

Wie wir hier deutlich sehen ist der Tiefpunkt der Funktion immer auf 0, genau wie wir es uns eben hergeleitet haben.

Nun müssen wir nur noch beweisen, dass es sich hierbei auch wirklich immer um einen Tiefpunkt handelt, aber das können wir ganz schnell mit der zweiten Ableitung machen. c''(a) = 2 | 2 > 0 ==> Tiefpunkt. Da die zweite Ableitung > 0 ist, können wir mit Gewissheit sagen, dass wir immer eine Tiefpunkt haben.

Fehlt nur noch der zweite Summand: e(x).

Auch hier machen wir das selbe Spiel:

Ableiten: e'(x) = 2f(x)*f'(x)-2bf'(x)

Gleich 0 setzen: 2*f(x)*f'(x)-2*b*f'(x) = 0

Nach b umstellen: b = f(x)

Einsetzten in die Funktionsschar e(x):

e(b) = (f(x))²-2(f(x))²+(f(x))² = 0

Wie wir hier sehen können ist der Tiefpunkt der Schar e(x) auch immer bei 0. (Was nicht ganz stimmt, da muss ich noch nacharbeiten und recherchieren, wie das zustande kommt, was nämlich auffällt ist, dass wenn b kleiner wird, als die Funktion f(x), dann gibt es nur eine Tiefpunkt und der liegt nicht auf 0, ist aber positiv. Den mathematischen Beweis werde ich nachliefern, sobald ich ihn hergeleitet habe.)

![e(x)Demo](https://user-images.githubusercontent.com/32594337/69915071-360ac680-144b-11ea-8759-3bf5269fc4d4.gif)

(Die Tiefpunkte bewegen sich auf einer geraden Linie (der X-Achse), außer wenn b < f(x_min). Das heißt, dass die Tiefpunkte in dem Bereich b < f(x_min) anders beschrieben werden müssen, nur weiß ich leider zum aktuellen Zeitpunkt nicht wie. Wo ich mir aber eigentlich ziemlich sicher bin ist die Tatsache, dass auch in dem aktuelle unbekannten Bereich die Tiefpunkte der Funktion immer >= 0 bzw. vielleicht sogar > 0.)

Auch hier können wir noch beiweisen, dass es sich immer um Tiefpunkte handelt:

e''(x) = -2bf''(x) + 2*((f'(x))² + f(x) + f''(x)) <=> -2bf''(x) + 2f'(x)² + 2f(x)f''(x)

Unseren Tiefpunktwert (b = f(x)) einsetzen:

e''(b) = -2f(x)f''(x) + 2f'(x)² + 2f(x)f''(x) = 2f'(x)² > 0

Egal, was das Ergebnis von f'(x) ist, es wird quadriert und somit positiv, der Faktor 2 spielt entsprechend auch keine Rolle. Somit ist bewiesen, dass die ermittelten Punkte immmer Tiefpunkte sind.


Da wir nun wissen, dass der erste Summand nur an der Stelle = 0 ist, an der der Punkt seinen X-Wert hat und der zweite Summand nur an der Stelle = 0 ist, an dem die Funktion f(x) den selben Y-Wert hat, wie der Punkt P können wir folgern, dass nur dann die Funktion g(x) = 0 ist, wenn der Punkt P auf der Funktion liegt. In allen anderen Fällen addiert sich die Summe, sodass ein Wert > 0 entsteht, der für die Ableitung der Funktion d(x) nicht von Bedeutung ist. Entsprechend ist der Faktor g(x) vernachlässigbar und die für uns interessante Ableitungsfunktion d'(x) begrenzt sich auf **d'(x) = x-a+f(x)*f'(x)-bf'(x)**.


## Weg 2

Im ersten Weg wurde eine Variante beschrieben, die ich so in der Schule gelernt habe. Meines Erachtens ist diese Variante auch sehr gut nachvollziehbar und verdient es entsprechend auch im Lehrplan eingegliedert zu sein. Nichtsdestotrotz bin ich bei meinen Recherchen auch auf andere Varianten gestoßen. Unter anderem die, dass man die Funktion auch erst quadrieren kann, ehe man sie ableitet, was dann die Wurzel beim Ableiten erspart und die gesamten Berechnungen um einiges vereinfacht. Ein solcher Ansatz war mir schon vor den Recherchen bekannt (insbesondere aus dem Physik LK), es erschien mir aber immer verrückt, warum man grundlos einfach eine Funktion quadrieren sollte. Mathematisch ist es natürlich vollkommen legitim soetwas zu machen, aber diese Weitsicht, dass es in fünf weiteren Schritten wesentliche Vorteile mit sich bringt, wenn man die Funktion vorher noch etwas bearbeitet, dass wollte mir einfach nicht einleuchten.

Dennoch habe ich diese Variante einmal ausprobiert und konnte voller erstaunen feststellen, dass es wirklich einen großen Vorteil hat, dies zu machen. Also: sehen wir's uns an!

Die Funktion d a,b(x) = sqrt((x-a)²+(f(x)-b)²) gilt immernoch als gegeben.

quadrieren wir diese, so erhalten wir:

d² = (x-a)²+(f(x)-b)²

An dieser Stelle sei noch einmal betont, dass durch ein quadrieren der Funktion sich die Eigenschafte, also wo sich die Extremstellen, Sattelpunkt, Nullstellen und so weiter befinden, nicht verschieben, was bedeutet, dass wir ohne Probleme unser Minimum auch mit der quadrierten Funktion suchen können.

Leiten wir die neue Funktion nun ab, so erhalten wir d'(x) = 2(x-a)+2(f(x)-b)*f'(x)
und das vereinfacht ergibt dann: d'(x) = x-a+f(x)*f'(x)-bf'(x)

Wie wir sehen kommen wir auf genau das selbe Ergebnis, welches wir auch schon im Unterkapitel _Erweiterung des Horizonts_ erhalten haben, nur diesmal ohne Probleme mit dem Beweis, dass wir den einen Teil nicht brauchen und ohne einen langen und komplizierten Weg. 

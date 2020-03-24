# Mathematik

Wie man sich schon vorstellen kann, steckt eine mathematische Erarbeitung hinter diesem Projekt. Schon auf der Home-Seite wurde auf die Quelle hingewiesen, die eine Polynomregression mathematisch erklärt.
Hierbei war es nur meine Aufgabe, die bereits entwickelte Mathematik in Code umzuwandeln. Was ich bis dato noch nicht gefunden hatte, war eine Möglichkeit, zu berechnen, ob eine durch die Regression gefundene Funktion auch zu den Punkten passt. Wie in diesem [Issue](https://github.com/JayPi4c/Polynomial-Regression/issues/1) erklärt, zeigt das folgende Bild eine Lösung hierfür:
![whiteBoard](https://user-images.githubusercontent.com/32594337/50588814-0db5c900-0e84-11e9-99f2-589966eeab95.jpg)

Das Bild zeigt meine Formel, mit der ich den kürzesten Abstand eines Punktes zu einer beliebigen Polynom-Funktion <img src="http://latex.codecogs.com/svg.latex?f" border="0"/> bestimmen kann. Die Parameter der Funktion <img src="http://latex.codecogs.com/svg.latex?d" border="0"/> stehen hierbei für die Koordinaten des Punktes.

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

<img src="http://latex.codecogs.com/svg.latex?c(x)=x+1=y" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow x=y-1=c(y)" border="0"/>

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

<img src="http://latex.codecogs.com/svg.latex?\sqrt{a^2+b^2}=c" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Rightarrow\sqrt{(y_f-y_p)^2+(x_f-x_p)^2}=c" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Rightarrow\sqrt{(1.5-1)^2+(0.5-1)^2}=\sqrt{0.25+0.25}=c\approx 0.7071" border="0"/>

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

<img src="http://latex.codecogs.com/svg.latex?d'_{a,b}(x)=\frac{1}{2}\left(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2\right)^\frac{-1}{2}*" border="0"/>
<img src="http://latex.codecogs.com/svg.latex?(-2a+2x-2bf'(x)+2f(x)f'(x))" border="0"/>

Wir sehen, dass die Ableitung ein Produkt ist. Nun wissen wir, dass bei einem Produkt nur ein Faktor gleich 0 sein muss, damit das Endergebnis auch = 0 ist. Also mache wir uns das Leben etwas einfacher und teilen diese Funktion in zwei Funktionen auf und suchen für diese jeweils die Nullstelle.

<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{2}\left(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2\right)^\frac{-1}{2}" border="0"/>

Da wir in diesem Teil auch nur nach Nullstellen suchen, können wir den Faktor <img src="http://latex.codecogs.com/svg.latex?\frac{1}{2}" border="0"/> weglassen, da er konstant ist. Für die Leute, die sich der Zahl mathematisch entledigen wollen, einfach mal 2 rechnen. Danach sieht dieser Teil dann wie folgt aus:

<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{2}\left(a^2-2ax+x^2+b^2-2bf(x)+f(x)^2\right)^\frac{-1}{2}=0" border="0"/>
<br>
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
<br>
<img src="http://latex.codecogs.com/svg.latex?g_{a,b}(x)=\frac{1}{\sqrt{a^2-2ax+x^2+b^2-2bf(x)+f(x)^2}}" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Rightarrow g_{1,1}(x)=\frac{1}{\sqrt{1^2-2*1*x+x^2+1^2-2*1*(x+1)+(x+1)^2}}=0" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=\frac{1}{\sqrt{1-2x+x^2+1-2x-2+x^2+2x+1}}=0" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=\frac{1}{\sqrt{1-2x+2x^2}}=0 | *\sqrt{1-2x+2x^2}" border="0"/>
<br>
<img src="http://latex.codecogs.com/svg.latex?\Leftrightarrow g_{1,1}(x)=1=0" border="0"/>
<br>
(II)
<br>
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
<img src="http://latex.codecogs.com/svg.latex?d_{1,1}\left(\frac{1}{2}\right)=\sqrt{\left(1-\frac{1}{2}\right)^2+\left(1-c\left(\frac{1}{2}\right)\right)^2}\approx 0.7071" border="0"/>
<br>
Der Unterschied zu vorher ist, das wir jeden Punkt und jeden Polynom einsetzen können und mit Sicherheit die kürzeste Distanz finden werden, da wir die Koordinaten mathematisch berechnen.

### Erweiterung des Horizonts

Nun haben wir also zwei Funktionen, die uns immer zum richtigen Ergebnis bringen, richtig? Nun, die Antwort hierauf ist tatsächlich einfacher als ich es erst gedacht habe. Nichtsdestotrotz passiert hier wunderschöne Mathematik. (Wie ein ehemaliger Lehrer mal gesagt hat: "Mathe für Genießer".)

Vielleicht mag es dir schon aufgefallen sein, aber es gab bei den zwei Funktionen nur eine Lösung, die andere Funktion, <img src="http://latex.codecogs.com/svg.latex?g(x)" border="0"/>, hatte nur eine falsche Aussage zu bieten. Ich könnte jetzt sagen, das lag an dem Beispiel und bei einem anderen Beispiel würde es umgekehrt sein, oder beide würden ein Ergebnis haben, aber ist dem wirklich so? Ich habe mir jedenfalls mal die Zeit genommen und ein paar andere Beispiele angeguckt und kam zu einem interessanten Ergebnis.

Schon in [Weg 1](#weg-1) habe ich erklärt, dass wir in einem Produkt nur einen Faktor brauchen, der 0 sein muss, um das Produkt auf Null zu bekommen. Da wir jetzt ja schon an einem Beispiel gesehen haben, dass die Funktion <img src="http://latex.codecogs.com/svg.latex?g(x)" border="0"/> nicht immer eine Lösung liefert, stellt sich mir die Frage, ob sie das überhaupt kann. Genauer gesagt habe ich mich gefragt, ob die Funktion <img src="http://latex.codecogs.com/svg.latex?g(x)" border="0"/> überhaupt 0 werden kann, oder ob sie immer <img src="http://latex.codecogs.com/svg.latex?\neq 0" border="0"/> ist und entsprechend bei unseren Berechnungen vernachlässigt werden kann.

Und in der Tat kann man das relativ leicht beweisen: Da es sich bei der Funktion um einen Bruch handelt, der nur im Nenner Variablen hat, haben wir auf eine gewisse Weise die Funktion<br><img src="http://latex.codecogs.com/svg.latex?y=\frac{1}{x}" border="0"/><br> definiert und diese Funktion kann nicht 0 werden, sie nähert sich nur asymptotisch an die Y-Achse an, wird sie aber niemals erreichen egal, was <img src="http://latex.codecogs.com/svg.latex?a" border="0"/>, <img src="http://latex.codecogs.com/svg.latex?b" border="0"/> oder <img src="http://latex.codecogs.com/svg.latex?x" border="0"/> für Werte haben. Daraus können wir folgern, dass der Faktor immer <img src="http://latex.codecogs.com/svg.latex?\neq 0" border="0"/> ist und wir ihn in den Berechnungen der Nullstelle vernachlässigen können. Unsere Funktion zur Ermittlung der Extrempunkte, an denen die Ableitungsfunktion also <img src="http://latex.codecogs.com/svg.latex?=0" border="0"/> ist beschränkt sich also auf:

<img src="http://latex.codecogs.com/svg.latex?d'_{a,b}(x)=h_{a,b}(x)=-a+x-(b-f(x))*f'(x)" border="0"/>


## Weg 2

Im ersten Weg wurde eine Variante beschrieben, die ich so in der Schule gelernt habe. Meines Erachtens ist diese Variante auch sehr gut nachvollziehbar und verdient es entsprechend auch im Lehrplan eingegliedert zu sein. Nichtsdestotrotz bin ich bei meinen Recherchen auch auf andere Varianten gestoßen. Unter anderem die, dass man die Funktion auch erst quadrieren kann, ehe man sie ableitet, was dann die Wurzel beim Ableiten erspart und die gesamten Berechnungen um einiges vereinfacht. Ein solcher Ansatz war mir schon vor den Recherchen bekannt (insbesondere aus dem Physik LK), es erschien mir aber immer verrückt, warum man grundlos einfach eine Funktion quadrieren sollte. Mathematisch ist es natürlich vollkommen legitim so etwas zu machen, aber diese Weitsicht, dass es in fünf weiteren Schritten wesentliche Vorteile mit sich bringt, wenn man die Funktion vorher noch etwas bearbeitet, dass wollte mir einfach nicht einleuchten.

Dennoch habe ich diese Variante einmal ausprobiert und konnte voller erstaunen feststellen, dass es wirklich einen großen Vorteil hat, dies zu machen. Also, sehen wir's uns an!

Die Funktion<br>
<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)=\sqrt{(a-x)^2+(b-f(x))^2}" border="0"/><br>
gilt immer noch als gegeben.

Quadrieren wir diese, so erhalten wir die Funktion:<br>
<img src="http://latex.codecogs.com/svg.latex?d_{a,b}(x)^2=(a-x)^2+(b-f(x))^2" border="0"/><br>
An dieser Stelle sei noch einmal betont, dass durch ein quadrieren der Funktion sich die Eigenschaften, also wo sich die Extremstellen, Sattelpunkt, Nullstellen und so weiter befinden, nicht verschieben, was bedeutet, dass wir ohne Probleme unser Minimum auch mit der quadrierten Funktion suchen können.

Leiten wir die neue Funktion nun ab, so erhalten wir<br>
<img src="http://latex.codecogs.com/svg.latex?d'_{a,b}(x)^2=2(a-x)+2(b-f(x))*f'(x)" border="0"/><br>
und das vereinfacht ergibt dann:<br>
<img src="http://latex.codecogs.com/svg.latex?d'_{a,b}(x)^2=x-a+f(x)*f'(x)-bf'(x)" border="0"/><br>
Und von hier ist es dann auch nicht mehr weit zu der uns bekannten Funktion:
<br>
<img src="http://latex.codecogs.com/svg.latex?h_{a,b}(x)=-a+x-(b-f(x))*f'(x)" border="0"/>.

Wie wir sehen kommen wir auf genau das selbe Ergebnis, welches wir auch schon im Unterkapitel _Erweiterung des Horizonts_ erhalten haben, nur diesmal ohne Probleme mit dem Beweis, dass wir den einen Teil nicht brauchen und ohne einen langen und komplizierten Weg.
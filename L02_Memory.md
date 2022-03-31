# Aufgabe
Konzipiere ein Memoryspiel als Web-App für Desktoprechner, Tablets und Smartphones.

Die Anzahl der Kartenpaare (5 - 25) wird vom Spieleri zu Spielbeginn angegeben. Die Karten werden als kleine Quadrate dargestellt, die alle die gleiche einfarbige Rückseite zeigen. Die Inhalte der Karten, sozusagen deren Vorderseite, können einfach Zahlen, Buchstaben oder Begriffe sein. Damit werden die Paare gebildet, jedes Paar darf aber nur einmal im Spiel auftauchen. Die Karten werden wie beim richtigen Memory bei jedem Spiel zufällig neu verteilt. Sie ändern während des Spiels nicht ihre Position, werden gegebenenfalls aber entfernt. Das Spieleri kann zwei Karten aktivieren, woraufhin deren Vorderseite dargestellt wird. Während zwei Karten aufgedeckt sind, ist keine weitere Interaktion möglich. Dieser Zustand soll etwa zwei Sekunden dauern. Dann verschwinden die Karten, sofern ihre Inhalte gleich sind. Bei Ungleichheit werden wieder die Rücken angezeigt. Sind alle Karten verschwunden, erscheint eine Gratulation und die benötigte Zeit zum Beenden des Spiels.

# Konzeption
Halte dich strikt an die in der Lektion geübte Reihenfolge und Syntax der Konzeption, also  
1. Anwendungsfalldiagramm, welches einen Überblick über alle Interaktionen mit dem User und die wesentlichsten Vorgänge innerhalb des Systems darstellt,
2. UI-Skizze mit Angaben zu HTML-Tags, CSS-Selektoren, Signalen und Listeners, 
3. Aktivitätsdiagramme, mit Datenstrukturen, den wesentlichsten Algorithmen, Listener-Registrierungen, Signalverarbeitungen und Subaktivitäten.  

Achte sehr darauf, dass Du nicht lediglich die Aufgabenstellung in anderer Form wiederholst, sondern dass Du eine klare und mit der bislang in dieser Modulreihe geübten Technik durchführbare Lösung konzipierst. Eine andere mit der Technik vertraute Person muss anhand deiner Konzeption das Programm kodieren können, ohne über viel mehr als die reine Umsetzung in Code nachzudenken.

# Implementation/Prüfung
Suche dir eine Person im Kurs, mit der Du Konzepte tauschst. Jedes von euch versucht nun das Konzept der anderen Person in Code zu übersetzen. Bleibt miteinander in regem Kontakt um euch Rückmeldung zu der Qualität des Konzepts geben zu können. Schlüpft dabei in die Rolle eines Programmiereris, das die Aufgabenstellung nicht kennt und daran auch nicht interessiert ist, sondern eine gute Konzeption erwartet, die es einfach "heruntercoden" kann. Das bedeutet, dass ihr Lücken im Konzept nicht durch eigene Lösungsfindung stopft, sondern das Konzepteri um entsprechende Ergänzung und Korrektur bittet. Diese muss dann tatsächlich im Konzept umgesetzt werden, nicht nur mündlich überliefert. Am Ende sollen alle Datenstrukturen und Algorithmen auch im Konzept ausreichend weit herunter gebrochen sein.  

# Abgabe
Gebt beide Konzepte ab, das ursprüngliche und das korrigierte, bitte in einem PDF zusammengefasst. Vermerkt in dem Dokument auch, mit wem ihr getauscht hattet und welche Probleme bei der Prüfung vordringlich deutlich wurden. Wenn ihr möchtet, könnt ihr auch gerne eure Implementationen abgeben, im Vordergrund steht aber ganz klar die gute Konzeption. Sie wird in der Folge noch erweitert und Du kannst dann dein eigenes Konzept selbst unter Beweis stellen und implementieren.

# Recherche
Es könnte sehr hilfreich sein, wenn Du folgende Methoden und Attribute einiger Javascript-Objekte näher untersuchst:
- prompt
- TouchEvent und PointerEvent
- "Accept Time Event" im Booklet unter 1.2.5
- Date-Objekt von Javascript und/oder Performance
- setTimeout
- setInterval
- Math.random()
- Array.splice(...)
- Element.className
- String.split oder Klammersyntax bei String
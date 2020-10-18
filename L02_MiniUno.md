# Mini-Uno

Konzipiere und implementiere eine rudimentäre Form des Kartenspiels "Uno" für einen Spieler (m/w/d) gegen einen sehr wenig intelligenten Computer. Die darzustellenden und funktionalen Bestandteile sind Ablage- und Nachziehstapel, sowie die Handkarten des Spielers offen, diejenigen des Computers verdeckt.

Nach Aufruf der Webseite kann der Spieler die Anzahl der Handkarten eingeben, die beide Spieler zu Spielbeginn erhalten soll. Nach Bestätigung wird das Bild aufgebaut und der Nachziehstapel so wie die Handkarten dargestellt. Die Handkarten werden dabei zufällig aus der Gesamtmenge der Uno-Karten ausgewählt, zur Vereinfachung ist die Reduktion auf die Zahlenkarten möglich, die Karten zum Nachziehen und Aussetzen kannst Du zunächst ignorieren. Die visuelle Gestaltung der Karten kann somit äußerst schlicht gehalten werden und muss nur aus der Kartenfarbe im Hintergrund und der Zahl bestehen. Andere Gestaltungen sind auch denkbar und erlaubt.

Schließlich wird eine Karte zufällig aus den möglichen Unokarten ausgewählt und damit der Ablagestapel dargestellt. Das Spiel beginnt. Der Spieler kann nun eine seiner Handkarten auswählen. Stimmt Farbe oder Zahl mit der sichtbaren Karte des Ablagestapels überein, wird die Karte aus der Hand entfernt und erscheint auf dem Ablagestapel. Dann ist der Computer dran und wählt eine Karte aus seiner Hand nach den gleichen Kriterien, woraufhin wieder der Spieler zum Zug kommt. Hat einer der Spieler keine passende Karte auf der Hand, muss er vom Nachziehstapel eine Karte ziehen, die auf die Kartenhand kommt und kann diese ausspielen, sofern sie passt. Hat er aber immer noch keine passende Karte parat, kann er passen, wodurch der andere Spieler wieder zum Zug kommt. Wem es gelingt, seine Hand leerzuspielen, hat gewonnen!


## Konzeption
1. Folge strikt der in den EIA2-Lektionen dargestellten Vorgehensweise: Anwendungsfalldiagramme -> UI-Scribbles -> Aktivitätsdiagramme
1. Achte darauf, im UI-Scribble gleich die erforderlichen HTML-Elemente und deren Attribute zu notieren. Notieren gegebenenfalls bereits Formateigenschaften, die später in zugehörigen Stylesheets definiert sein können.
1. Konzipieren Sie das Programm mit Hilfe vollständiger und aussagekräftiger Aktivitätsdiagramme.
  - Überlege welche Informationen in welcher Form im System gehalten werden. Welche Informationen werden im DOM beschrieben, welche müssen in zusätzlichen Strukturen hinterlegt sein.
  - Beginnen zunächst mit einem groben Ablauf der wenige, übergeordnete Aktivitäten enthält. Schlüssle dann diese Aktivitäten in je eigenen Diagrammen auf. (Divide et Impera - Methode)  
  - Beachte, dass ein Konzept sicher nicht im ersten Wurf gelingt, sondern es einige Iterationen brauchen wird, um zu einem tragfähigen Plan zu kommen. Jede Version kann dabei die Grundlage für die nächste, verbesserte Version darstellen.
  - ein erster Konzeptentwurf soll zum Praktikum vorliegen. Lasse diesen von den Betreuern prüfen und stelle qualifizierte Fragen dazu.

## Implementation
1. Beginnen Sie dann mit der Implementation. Halten Sie HTML, JS und CSS weitestgehend getrennt in eigenen Dateien. Beachten Sie den Ast "Coding Style" der EIA2-Mindmap. Eine strikte Einhaltung der dort angeführten Regeln ist erforderlich.

*Achten Sie darauf, dass Sie nur die vorliegende Aufgabe bearbeiten und nicht schon weiter denken.*

Verlinken Sie das aktualisierte Diagramm aus der letzten Aufgabe, das aktuelle Konzept sowie Ihre (ausführbare) html Datei im Steckbrief. Beim Klick auf den Link sollten die Betreuer direkt auf die oben genannten Dateien weitergeleitet werden, und nicht erst in Ihrem Repository nach der richtigen Datei suchen müssen.

Bezüglich der Umsetzung ist zu beachten, dass der HTML-Code im Wesentlichen nur einen Aufruf eines Scripts enthalten soll, welches dann die Seite aufbaut. Auch eine grundsätzliche Aufteilung von Spielbereichen für Handkarten, Ablage- und Nachziehstapel können in der HTML-Datei definiert sein.

### Recherchehinweise
Die folgenden TS/JS-Anweisungen könnten sich je nach Ihrer Vorgehensweise als nützlich erweisen.

- Math.random
- Math.floor
- Array.splice
- String.substr
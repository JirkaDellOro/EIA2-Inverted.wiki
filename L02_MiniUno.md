# Aufgabe
Konzipiere und implementiere eine rudimentäre Form des Kartenspiels "Uno" für einen Spieler (m/w/d) gegen einen sehr wenig intelligenten Computer. Darzustellende und funktionalen Bestandteile sind Ablage- und Nachziehstapel, sowie die Handkarten des Spielers offen, diejenigen des Computers verdeckt.

Nach Aufruf der Webseite kann der Spieler die Anzahl der Handkarten eingeben, die beide Spieler zu Spielbeginn erhalten sollen. Nach Bestätigung wird das Bild aufgebaut und der Nachziehstapel sowie die Handkarten dargestellt. Die Handkarten werden dabei zufällig aus den üblichen Unokarten ausausgewählt, zur Vereinfachung ist die Reduktion auf die Zahlenkarten möglich, die Karten zum Nachziehen und Aussetzen kannst Du zunächst ignorieren. Die visuelle Gestaltung der Karten kann somit äußerst schlicht gehalten werden und muss nur aus der Kartenfarbe im Hintergrund und der Zahl bestehen. Andere Gestaltungen sind auch denkbar und erlaubt.

Schließlich wird eine Karte zufällig aus den üblichen Unokarten ausgewählt und damit der Ablagestapel dargestellt. Das Spiel beginnt. Der Spieler kann nun eine seiner Handkarten auswählen. Stimmt Farbe oder Zahl mit der sichtbaren Karte des Ablagestapels überein, wird die Karte aus der Hand entfernt und erscheint auf dem Ablagestapel. Dann ist der Computer dran und wählt eine Karte aus seiner Hand nach den gleichen Kriterien, woraufhin wieder der Spieler zum Zug kommt. Hat einer der Spieler keine passende Karte auf der Hand, muss er vom Nachziehstapel eine Karte ziehen, die auf die Kartenhand kommt und kann diese ausspielen, sofern sie passt. Hat er aber immer noch keine passende Karte parat, kann er passen, wodurch der andere Spieler wieder zum Zug kommt. Wem es gelingt, seine Hand leerzuspielen, hat gewonnen!


## Konzeption
1. Folge strikt der in den EIA2-Lektionen dargestellten Vorgehensweise: Anwendungsfalldiagramme -> UI-Scribbles -> Aktivitätsdiagramme
1. Achte darauf, im UI-Scribble gleich die erforderlichen HTML-Elemente und deren Attribute zu notieren. Notieren gegebenenfalls bereits Formateigenschaften, die später in zugehörigen Stylesheets definiert sein können.
1. Konzipiere das Programm mit Hilfe vollständiger und aussagekräftiger Aktivitätsdiagramme.
    - Überlege welche Informationen in welcher Form im System gehalten werden. Welche Informationen werden im DOM beschrieben, welche müssen in zusätzlichen Strukturen hinterlegt sein.
    - Beginne zunächst mit einem groben Ablauf der wenige, übergeordnete Aktivitäten enthält. Schlüssle dann diese Aktivitäten in je eigenen Diagrammen auf. (Divide et Impera - Methode)  
    - Beachte, dass ein Konzept sicher nicht im ersten Wurf gelingt, sondern es einige Iterationen brauchen wird, um zu einem tragfähigen Plan zu kommen. Jede Version kann dabei die Grundlage für die nächste, verbesserte Version darstellen.
    - ein erster Konzeptentwurf soll zum Praktikum vorliegen. Lasse diesen von den Betreuern prüfen und stelle qualifizierte Fragen dazu.
    - Sammle deine Diagramme und Text zur Konzeption in einem einzigen PDF-Dokument, das nicht gedreht werden muss, um stets die korrekt Ausrichtung zu sehen, und stelle dieses Dokument per Link auf deinem Steckbrief zur Verfügung.

## Implementation
1. Überprüfe deine Konzeption mit Hilfe einer Implementation.
1. Überlege, welche Strukturen sinnvoll schon in der HTML-Datei angelegt sind, welche im CSS und welche voll dynamisch per TS/JS angelegt werden.
1. Halte HTML, JS und CSS weitestgehend getrennt in eigenen Dateien. Beachte den "Coding Style" von EIA2.

# Bonusaufgaben
- Sonderkarten wie Joker, Aussetzen und Nachziehen etc. sind mit im Spiel. Welche Interaktionselemente sind nun zusätzlich erforderlich und wie sollen sie dargestellt sein und funktionieren?
- Der Nachziehstapel soll tatsächlich aus der Menge der Uno-Karten nach den offiziellen Spielregeln bestehen und durch Nachziehen verbraucht werden. Welche Datenstrukturen sind nun erforderlich und wie werden sie implementiert?
- Der Computer soll für seinen Zug ein wenig Zeit brauchen, so dass er für den Spieler natürlicher erscheint. Dadurch soll auch erkennbar werden, wenn er eine Karte nachzieht. Während der Computer am Zug ist, soll der Spieler nicht interagieren können!

# Recherchehinweise
Die folgenden TS/JS-Anweisungen könnten sich je nach Vorgehensweise und Tiefe des Lösungsansatzes als nützlich erweisen.
- setTimeout
- Math.random
- Math.floor
- Array.splice
- String.substr
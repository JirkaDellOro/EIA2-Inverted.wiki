# Aufgabe
Über die folgenden Lektionen hinweg soll ein animiertes und interaktives Bild entstehen, welches eine belebte Szene darstellt, in der man Enten und andere Wasservögel am Teich beobachten und ihr Verhalten studieren kann. Dabei noch weitere unbelebte Objekte, im Vordergrund eine Wiese, auf der die Enten laufen und fressen, im Hintergrund etwas Landschaft mit Bäumen und vielleicht Häusern, in der Ferne ein paar Wolken etc. Zentral natürlich der Teich, auf dem die Enten schwimmen und auch so weit untertauchen, dass nur die Schwanzfedern noch herausragen. Später sollen die Bildelemente auch animiert werden, insbesondere natürlich die Vögel, und zum Schluss die Betrachteris mit dem Bild auch interagieren können. 

## Teil 1
Zunächst soll lediglich ein unbewegtes Bild von einem objektorientierten Programm gezeichnet werden. Im Hintergrund sollen sich der Himmel mit Wolken und Sonne, Berge, Bäume und/oder andere Objekte befinden, im Vordergrund der Landeplatz. Dazu ist eine Menge (mindestens 10) von Vögeln unterschiedlicher Art und Kolorierung in unterschiedlichen Situationen (vgl. oben) zu sehen. Als Letztes sollen noch ein paar Fluginsekten ganz in den Vordergrund gestreut werden. Identifiziere Motive, für die es sich anbietet Klassen anzulegen, insbesondere solche, die später animiert oder interaktiv werden sollen.

Die Größe des Bildes soll für dein Smartphone optimiert sein, sich per CSS aber auch an andere Bildschirme anpassen.

### Konzeption
Erstelle eine Konzeptzeichnung für das Gesamtbild, aus der sich schon viele Maße in Pixel entnehmen lassen. Erstelle weiterhin Detailzeichnungen für die Motive, 
Erstelle für jede Klasse ein kleines Blockdiagramm, in dem Du den Namen der Klasse, alle erforderlichen Attribute mit Datentypen und die Methoden mit Typ des Rückgabewertes und ggf. der Parameterliste einträgst. Allerdings werden die Parameterlisten jetzt zum größten Teil sehr klein, da die Objektmethoden direkt auf die Objekteigenschaften zugreifen können! Es sollen nur Parameter übergeben werden, wenn die entsprechende Information nicht sinnvoll eine Eigenschaft des Objektes darstellt. Achte darauf, dass eine Klasse auch nur eine Instanz und nicht ganze Gruppen beschreibt. 

# Produktion
Implementiere die Klassen in eigenen Dateien und entferne den nun überflüssigen Code aus dem Hauptprogramm. Implementiere die Methoden zum Zeichnen und Bewegen als Objektmethoden in den Klassen. Du kannst teilweise leicht deine bereits erstellten Methoden in die Klassen verschieben und modifizieren. Das Hauptprogramm soll nicht mehr die Details der einzelnen Objekte kennen müssen um sie zu verwalten, sondern nur noch deren Methoden aufrufen.

# Optimierung
Der Hintergrund mit stillstehenden Objekten soll nur einmal bei Programmstart gezeichnet und dann gespeichert werden (siehe Hinweise unten). Hiermit kannst Du bei jedem Animationsframe den Hintergrund restaurieren ohne dass jedesmal aufwendige Zeichenbefehle abgearbeitet werden müssen nur um wieder den gleichen Hintergrund zu erzeugen.

# Recherchehinweise
- getImageData
- putImageData

## Teil 2
Belebe deinen Ententeich durch Animation!  
Die Insekten sollen einfach zufällig über das Bild fliegen. Einige Vögel schwimmen auf dem Teich herum, manche tauchen ab und auf, andere laufen auf dem Boden herum und so weiter. Zu jeder Zeit sollen mindesten zehn Vögel zu sehen sein, es können aber ohne große Programmänderung auch mehr werden. 

Der Hintergrund mit stillstehenden Objekten soll nur einmal bei Programmstart gezeichnet und dann gespeichert werden (siehe Hinweise unten). Hiermit kannst Du bei jedem Animationsframe den Hintergrund restaurieren ohne das jedesmal aufwendige Zeichenbefehle abgearbeitet werden müssen nur um wieder den gleichen Hintergrund zu erzeugen.

### Konzeption
Erstelle für jede Klasse ein kleines Blockdiagramm, in dem Du den Namen der Klasse, alle erforderlichen Attribute mit Datentypen und die Methoden mit Typ des Rückgabewertes und ggf. der Parameterliste einträgst. Allerdings werden die Parameterlisten jetzt zum größten Teil sehr klein, da die Objektmethoden direkt auf die Objekteigenschaften zugreifen können! Es sollen nur Parameter übergeben werden, wenn die entsprechende Information nicht sinnvoll eine Eigenschaft des Objektes darstellt. Achte darauf, dass eine Klasse auch nur eine Instanz und nicht ganze Gruppen beschreibt. 

Erstelle vollständige Aktivitätsdiagramme für die Bewegungsmethoden der Objekte!

# Produktion
Implementiere die Klassen in eigenen Dateien und entferne den nun überflüssigen Code aus dem Hauptprogramm. Implementiere die Methoden zum Zeichnen und Bewegen als Objektmethoden in den Klassen. Du kannst teilweise leicht deine bereits erstellten Methoden in die Klassen verschieben und modifizieren. Das Hauptprogramm soll nicht mehr die Details der einzelnen Objekte kennen müssen um sie zu verwalten, sondern nur noch deren Methoden aufrufen.

# Optimierung
Der Hintergrund mit stillstehenden Objekten soll nur einmal bei Programmstart gezeichnet und dann gespeichert werden (siehe Hinweise unten). Hiermit kannst Du bei jedem Animationsframe den Hintergrund restaurieren ohne dass jedesmal aufwendige Zeichenbefehle abgearbeitet werden müssen nur um wieder den gleichen Hintergrund zu erzeugen.

# Recherchehinweise
- getImageData
- putImageData
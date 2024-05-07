# Aufgabe
Über die folgenden Lektionen hinweg soll ein animiertes und interaktives Bild entstehen, welches eine belebte Szene darstellt, in der man Enten und andere Wasservögel am Teich beobachten und ihr Verhalten studieren kann. Dabei noch weitere unbelebte Objekte, im Vordergrund eine Wiese, auf der die Enten laufen und fressen, im Hintergrund etwas Landschaft mit Bäumen und vielleicht Häusern, in der Ferne ein paar Wolken etc. Zentral natürlich der Teich, auf dem die Enten schwimmen und auch so weit untertauchen, dass nur die Schwanzfedern noch herausragen. Später sollen die Bildelemente auch animiert werden, insbesondere natürlich die Vögel, und zum Schluss die Betrachteris mit dem Bild auch interagieren können. 

Zunächst soll lediglich ein unbewegtes Bild von einem Algorithmus gezeichnet werden. Im Hintergrund sollen sich der Himmel mit Wolken und Sonne, Berge, Bäume und/oder andere Objekte befinden, im Vordergrund der Landeplatz. Dazu ist eine Menge (mindestens 10) von Luftfahrern unterschiedlicher Art und Kolorierung in unterschiedlichen Situationen zu sehen. Als Letztes sollen noch ein paar Fluginsekten ganz in den Vordergrund gestreut werden. Das Bild ist (noch) unbewegt...

Die Größe des Bildes soll für dein Smartphone optimiert sein, sich per CSS aber auch an andere Bildschirme anpassen.

Beachte unbedingt die allgemeinen Hinweise für diese Aufgabe: [L08_CanvasAllgemein](L08_CanvasAllgemein)


Belebe dein Luftfahrerbild durch Animation und refaktoriere es zu einem objektorientierten Programm!  

Modelliere die Luftfahrer, die Insekten und alle anderen bewegten Objekte entsprechend der objektorientierten Vorgehensweise. Die Insekten sollen einfach zufällig über das Bild fliegen. Einige Luftfahrer fliegen durch das Bild andere laufen auf dem Boden herum, wieder andere kraxeln die Berge hoch. Zu jeder Zeit sollen mindesten zehn Luftfahreris zu sehen sein, es können aber ohne Programmänderung auch mehr werden. 
Die Paraglider und Drachenflieger bewegen sich Richtung Landeplatz, die Ballons steigen auf und halten sich in der Luft und bewegen sich langsam hin und her.

Der Hintergrund mit stillstehenden Objekten soll nur einmal bei Programmstart gezeichnet und dann gespeichert werden (siehe Hinweise unten). Hiermit kannst Du bei jedem Animationsframe den Hintergrund restaurieren ohne das jedesmal aufwendige Zeichenbefehle abgearbeitet werden müssen nur um wieder den gleichen Hintergrund zu erzeugen.

Beachte dringend die Hinweise zu [L09_ClassesAllgemein](L09_ClassesAllgemein)

## Bonusaufgabe
Die Paraglider und Drachenflieger bewegen sich Richtung Landeplatz, die Ballons steigen auf und halten sich in der Luft und bewegen sich langsam hin und her.
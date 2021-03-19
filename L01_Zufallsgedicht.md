# Aufgabe
Schreibe ein kleines Programm, welches ein zufällig kreiertes Gedicht von wenigstens fünf Zeilen in der Browserkonsole ausgibt. Die einzelnen Sätze sind primitiv und werden nur aus Subjekt, Prädikat und Objekt gebildet. Beispiel: „Snape braut Zaubertränke“. Die Worte hierfür sollen zu Programmbeginn als literale Initialisierung in drei Arrays definiert sein. Im Gedicht sollen alle Worte verwendet werden, aber keines mehrfach. Bei jedem Programmlauf sollen die Worte zufällig kombiniert werden, so dass die Wahrscheinlichkeit für zwei aufeinanderfolgende identische Gedichte gering ist. Die Zeilen können sich reimen, müssen aber nicht.

# Vorgehensweise
Es geht bei dieser Aufgabe nur darum, Fingerfertigkeit beim Schreiben von Code zu erlangen, bekannte Strukturen zu wiederholen und den technischen Aufbau zu üben. Deswegen sind der Algorithmus und die einzelnen Schritte zum Lösen der Aufgabe vorgegeben. Bei späteren Aufgaben sollst Du natürlich vordringlich selbst die Lösung entwickeln. Arbeite daher die vorgegebenen Schritte nicht einfach ab, sondern überlege, was sie bewirken, damit Du die Erkenntnisse später übertragen kannst.

## Dateistruktur anlegen
1. Öffne dein EIA2-Ordner in VSCode und führe zuerst eine Pull-Aktion oder Sync-Aktion durch, um den letzten Stand deines Repositories auf deinen lokalen Rechner zu holen. Das solltest Du immer machen, wenn Du dich an die Arbeit machst, vielleicht hattest Du zwischenzeitlich eine Änderung mit Hilfe des Web-Interfaces von Github durchgeführt, die noch nicht bei dir lokal angekommen ist. Wenn Du später in einem Team arbeitest, werden andere das Remote-Repository verändert haben.
1. Lege in deinem EIA2-Repository einen Ordner für diese Aufgabe an und vergib einen sinnvollen Namen, z.B. A01_Zufallsgedicht
1. Erstelle eine HTML-Datei, ebenfalls mit sinnvollem Namen. Nutze Pascal-Case (siehe Booklet) und natürlich die Endung ".html"
1. Fülle sie mit Inhalt, indem Du einfach ein Ausrufezeichen tippst und Enter drückst. VSCode sollte das als Anweisung erkennen, dir ein Muster zu bauen
1. Ändere den Text im `<title>`, damit der Browsertab später einen sinnvollen Inhalt anzeigt.
1. 






Implementieren Sie eine Methode GetVerse(...) welche den nächsten Vers des Gedichts zusammen stellt. In der Main-Methode sollen die einzelnen Verse zunächst in einem neuen Array zwischengespeichert werden. Schließlich werden die Zeilen in der Konsole ausgegeben.

# Aufgabe
Die Digitalisierung schreitet stetig voran und erfasst alle Bereiche des Lebens, auch in den entlegensten Winkeln unserer Welt. Selbst in Hogwarts wird nun der Online-Unterricht eingeführt. Laborarbeit abzubilden erfordert dafür allerdings besondere digitale Lösungen. Professor Snape braucht einen Service, der es seinen Schülern ermöglicht virtuell Zaubertrankrezepte zu entwickeln. Mit Hilfe eines Online-Formulars sollen die Schüler Schritt für Schritt Rezepte erstellen können.

## Konzeption
Konzipiere also einen Online-Zaubertrank-Editor, mit dessen Hilfe ein Hogwartsschüler ein Rezept zusammen stellen kann. Er soll wenigstens die folgenden Eingabeelemente zur Verfügung stellen:

- Name des Tranks (Freitext)
- Beschreibung, Risiken und Nebenwirkungen (Freitext)
- Wirkung (vordefinierte Auswahl, z.B. Liebestrank, Stärketrank, …)
- Dauer der Wirkung (kein Freitext)
- Anweisungen
  - Hinzugeben von Ingredienzen: (z.B. Spinnenbeine, Mäusepupse, Echsenblut etc.) mit sinnvoller Mengenangabe
  - Erhitzen bzw. Abkühlen mit Temperaturangabe
  - Rühren mit Intensität
  - Endbedingung für die vorangegangene Anweisung (außer Hinzugeben) wie
    - Dauer
    - Konsistenz (z.B. zäh, schleimig, dünnflüssig)
    - Farbe

Eine beliebige Menge an Anweisungen kann kombiniert werden, sie ergeben zusammen mit den Informationen zum Trank das eigentliche Rezept. Neben dem Eingabebereich soll das in der Entstehung befindliche Rezept in einem Ausgabebereich wohlformatiert angezeigt werden. Im Ausgabebereich muss zudem auch der Gesamtpreis des Tranks angezeigt werden, in Galleonen, Sickel und Knut, der sich aus den Einzelpreisen und Mengen der Ingredienzen ergibt.

## Implementation
1. Überprüfe deine Konzeption mit Hilfe einer Implementation.
1. Überlege, welche Strukturen sinnvoll schon in der HTML-Datei angelegt sind, welche im CSS und welche voll dynamisch per TS/JS angelegt werden.
1. Halte HTML, JS und CSS weitestgehend getrennt in eigenen Dateien. Beachte den "Coding Style" von EIA2.

# Bonusaufgaben
- Das Rezept kann editiert werden. An beliebiger Stelle können Anweisungen gelöscht und neue hinzugefügt werden
- Jede Anweisung kann editiert, also z.B. Mengenangaben nachträglich verändert werden.

# Hinweise
- Lege Wert darauf, bei dieser Aufgabe den Umgang mit vielen unterschiedlichen Eingabeelementen zu üben.
- Orientiere dich an der in der Lektion anhand des Beispiels der Cocktail-Bar behandelten Vorgehensweise.
- Eine andere mit der Technik vertraute Person muss anhand deiner Konzeption das Programm kodieren können, ohne über viel mehr als die reine Umsetzung in Code nachzudenken.
- Tatsächlich ist es eine äußerst effektive Übung, wenn Du das Konzept einer anderen Person umsetzt und dabei mit ihr über die Klarheit und Sinnhaftigkeit des Entwurfs diskutierst. Versuche ebenso jemanden zu finden, der dein Konzept umsetzt und dir entsprechende Rückmeldung gibt.
# Willkommen beim EIA2-Aufgabenwiki!

Hier sind die Wochenaufgaben hinterlegt. Bitte im Verzeichnis rechts auswählen...

## Regeln
### §I
Die Bearbeitung der Aufgaben setzt intensive eigenständige Recherchen voraus. Die Arbeit mit den angegebenen Quellen ist zu üben und die darin enthaltenen Informationen sind tatsächlich intensiv zu studieren. Sie sind nicht nur wichtig für die Lösung der aktuellen Aufgabe. Experimentiere weiter damit, auch wenn die gestellte Aufgabe bereits gelöst ist. Stelle dir selbst weitere Aufgaben und Ziele!
### §II
Du darfst sämtliche Quellen nutzen, die dir zur Verfügung stehen, auch deine Kommilitonen und deren Arbeiten auf der Kursseite. Ein reger Wissensaustausch wird empfohlen, ebenso wie die Bildung von Lerngruppen. Achte aber sehr darauf, dass Du die Lösungen selbst entwickelst und nicht nur kopierst, sonst stellt sich kein Lerneffekt ein. Notiere bei allen Abgaben am Link im Steckbrief, mit wem Du zusammengearbeitet oder an wem Du dich orientiert hast. **Unsere Joker sollen an die richtige Adresse gehen, gib also bitte die Quelle an.**
### §III
Beachten die Informationskaskade! Bei dringenden technischen Problemen und inhaltlichen Fragen klingest Du uns einfach in Discord an. Ist keiner da oder Du brauchst nicht sofort eine Antwort, eröffnest Du einen Issue im Repository der Veranstaltung.  Dieses wird auch von den Betreuern und dem Professor überwacht und beantwortet. Wende dich bei persönlichen Problemen, beispielsweise bei einem nicht selbst zu verantwortendem Verzug bei der Abgabe, direkt an deine Betreuer. Falls die Probleme auf dieser Ebene nicht gelöst werden können, wenden dich an den Professor.
### §IV
Beginne die Arbeit an jeder Aufgabe (außer Nr. 0) mit einem Konzept. Dieses enthält immer eine oder mehrere Skizzen, eine Beschreibung der Lösung und eine Analyse, bei der bereits die wichtigsten Algorithmen aufgezeigt werden. Nutzen Sie hierzu intensiv Aktivitäts- und Klassendiagramme! Publizieren Sie dieses Konzept spätestens am Abend vor dem Praktikum auf der Kursseite und bringen Sie diese Vorarbeiten stets mit in die Praktikumsveranstaltung. Die Betreuer sind angehalten, die Unterstützung zu verweigern, wenn Sie keine Visualisierung Ihrer Herangehensweise vorlegen. Halten Sie sich immer Papier und Bleistift bereit, um auch während des Praktikums zu planen und zu skizzieren.
### §V
**Beachten Sie bei der Programmierung unbedingt die Stilvorgaben (s. [MindMap](https://jirkadelloro.github.io/FreeMindViewer/?map=EIA2.mm&path=https://jirkadelloro.github.io/EIA2)), der Code soll dadurch weitestgehend selbsterklärend sein. Nutzen Sie Kommentare sparsam, da diese bei Änderungen zusätzlich gepflegt werden müssen. Beachten Sie die Fehlermeldungen und Warnungen des Compilers und des Linters. Eliminieren Sie diese vollständig, indem sie ihren Code entsprechend korrigieren. _Bevor sie Code in das Repository übernehmen, lassen Sie immer eine automatische Formatierung durchführen!_**
### §VI
**Warten Sie bei Unklarheiten und Problemen nicht lange, bevor Sie einen Issue posten. Kommunizieren Sie stattdessen intensiv mit Ihren Betreuern, das wird positiv als Mitarbeit wahrgenommen. Achten Sie dabei aber darauf, dass ihr Remote-Repository auf dem aktuellen Stand ist. Wenn Sie ihr Problem selbst lösen konnten, bevor Hilfe kam, verfassen Sie eine kurze Notiz mit einer Lösungsbeschreibung zum Issue. Schließen Sie bitte die Issues, die Sie eröffnet haben, wenn das Problem gelöst wurde.**
### §VII
Platzieren Sie zu Beginn ihres Programmcodes, außer bei Aufgabe 0, immer folgende Kommentarzeilen, wobei Sie die Texte in Klammern durch ihre persönlichen bzw. aktuellen Daten ersetzen
```
/*
Aufgabe: <Nummer und Titel der Aufgabe>
Name: <Ihr Name>
Matrikel: <Ihre Matrikelnummer>
Datum: <Datum der letzten Bearbeitung>
	
Hiermit versichere ich, dass ich diesen Code selbst geschrieben habe. Er wurde nicht kopiert und auch nicht diktiert.
*/
```
### §VIII
**Stellen Sie spätestens zu den Abgabeterminen die geforderten Daten bereit. Während der Programmierung der Lösung werden noch weitere konzeptionelle Iterationen durchlaufen, wodurch verschiedene Versionen des Konzeptes entstehen. Die finale Version ist zusammen mit der fertig programmierten Lösung abzugeben:**  

Auf der Kursseite wird ein Feedbacksystem mit Ampeln gepflegt, welche fünf Stufen anzeigen können (Grün, Grün-Gelb, Gelb, Gelb-Rot, Rot). Ihre Ampel steht zu Beginn auf Grün und wird folgendermaßen geschaltet
1. Konzept fehlt zum Praktikumstermin	→ 1 Stufe
1. Lösung nicht rechtzeitig online 	→ 2 Stufen
1. Lösung ist unzureichend 		→ 1 Stufe
1. Lösung scheint ein Plagiat zu sein 	→ 1 Stufe  

Die Fälle 3 und 4 sind implizit mit der Aufforderung verbunden, ihre Arbeit im folgenden Praktikum vor dem Betreuer zu verteidigen. Sofern Sie dabei die erforderliche Kompetenz nachweisen können, wird die Ampel wieder eine Stufe zurück geschaltet. Seien Sie bestrebt, ihre Ampel immer auf grün zu halten! Springt sie auf Rot, ist die Qualifikation für die Abschlussarbeit verloren.
### Achtung
Im Praktikum ist ausschließlich die aktuelle Aufgabe Thema. Sofern Sie die Arbeit des vorangegangenen Praktikums verteidigen müssen, bereiten Sie sich im Vorfeld darauf vor, nicht während der Praktikumszeit! Nutzen Sie die Issues!  
### Isssues Posten
Damit wir Ihnen auch richtig gut und schnell helfen können, beachten Sie folgendes

- kopieren Sie ihren Code nicht in den Post (da geht die Formatierung etc. verloren)  
- sondern laden Sie ihn in ihr Remote-Repo (da haben wir die Farbkennzeichnungen und Zeilennummern)  
- und kopieren Sie den Link darauf in den Post (dann können wir sofort ins Repo)  
- sowie einen Link auf die Lösung in Pages (dann können wir uns sofort das Laufzeitverhalten anschauen)  
- lassen Sie den Code vor dem commit/push unbedingt automatisch formatieren (dann könne wir manche Fehler mit dem ersten Blick erkennen, und Sie selbst vielleicht auch)  
- kopieren Sie gerne Fehlerbeschreibungen in den Post und geben an, in welchen Zeilen die Fehler auftreten (dann müssen wir nicht darum rätseln)  
- wenn der Compiler nicht meckert, aber sich das Programm nicht wie erwartet verhält, schauen Sie mal in die Browserkonsole (F12)  
- falls Ihnen die Fehlermeldung dort nichts sagt, kopieren Sie sie mit in den Post.  

Bitte schließen Sie die Issues, wenn das Problem gelöst ist. Das können nur Sie selbst beurteilen.
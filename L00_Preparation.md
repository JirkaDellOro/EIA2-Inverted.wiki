# Aufgabe
- [x] Melde dich im Felixkurs an, der Zugangscode ist der Name der Programmiersprache, die wir verwenden. https://felix.hs-furtwangen.de/url/RepositoryEntry/18842195
- [x] Recherchiere: was ist
- git
- Github
- und wozu beides gut ist ...
- [x] Richtige deinen Arbeitsplatz ein
- Set Up Git and GitHub: If you haven't already, [install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your laptop and desktop.
- Create a free [GitHub account](https://github.com/join)
- Verify that Git is detected by VS Code. Go to "Source Control" (usually in the left sidebar) to confirm.
- On GitHub, create a new repository via your browser. Make sure it's empty or initialized with a README file.
- Copy the repository's URL (found under "Clone or download").
- In VS Code navigate to Source Control -> 3-Point-Menu -> Clone
- Paste the repository URL you copied earlier.
- Choose a local folder to clone into. This creates a local copy of the repository.
- Start coding and making changes. You can save changes to the local repository by clicking on the "Source Control" icon, staging files, and committing them.
- Once you've made a commit, click on the "Synchronize Changes" icon in the lower left or use the Command Palette (Ctrl + Shift + P / Cmd + Shift + P) and type Git: Push.
- This will upload the changes to your GitHub repository.
- [x] Beachte:
- Alle für diesen Kurs wichtigen git- und Github-Operationen kannst Du direkt aus VSCode heraus ausführen, manches mit nur einem Klick. Es ist nicht erforderlich, weitere Software wie Github-Desktop oder Git-Kraken zu nutzen, die häufig zusätzliche Verwirrung stiften. Die Git-Unterstützung bringt VSCode standardmäßig mit, Du findest sie mit dem SourceControl-Symbol links. Untersuche dort das Drei-Punkte-Menü. Wenn sich etwas nicht gleich erschließt, schau hier nach: https://code.visualstudio.com/docs/editor/versioncontrol
- Sei äußerst vorsichtig und bedacht beim Aufbau der Verzeichnisstruktur in deinem Repository. Unordnung und schlechte Namensgebung erhöhen massiv die kognitive Last im Umgang damit, das solltest Du dir dringend ersparen! Orientiere dich eng an der Struktur von [X00_Code](https://github.com/JirkaDellOro/EIA2-Inverted/tree/master/X00_Code).
- Achte darauf, dass Du beim Programmieren sinnvolle `namespaces` vergibst, damit keine Namenskonflikte zwischen den verschiedenen Aufgaben und Übungen entstehen.  
- Starte den Compiler immer im Watch-Mode, so dass jede Änderung gleich kompiliert wird. Sonst vergisst Du zu kompilieren und wunderst dich, dass dein Programm sein Verhalten nicht ändert.
- Poste Issues und nimm die Hilfe in Anspruch, die wir sehr gerne leisten! Stelle darin möglichst genaue Links auf die entsprechenden Dateien zur Verfügung, die zum Problemverständnis beitragen, sowohl auf die Konzeption-Scans, den Quellcode als gegebenenfalls auch auf die Applikation auf Pages. Beschreibe möglichst präzise das Problem und schicke ggf. Screenshots mit. **Faustregel: Wenn Du länger als 15 Minuten mit einem Problem kämpfst, poste einen Issue.** Du kannst ihn einfach schließen, wenn Du selbst eine Lösung findest. Poste diese dann aber vorher noch dazu...!
- Hilf deinen Kommilitonen und beteilige dich an der Lösungsfindung. Die Betreueris sind nicht immer am Rechner und so kannst Du selbst vielleicht schon einen Beitrag leisten. Softwareentwicklung findet heute in Gemeinschaften von Leuten statt, die sich gegenseitig unterstützen.
- [x] Schalte die `👁Watch` oben ein um dieses Repository zu beobachten.
- [x] Clone dieses Repository auf deinen Entwicklungsrechner. So kannst Du auch die Lektionen bearbeiten, wenn Du gerade keinen Internetzugang hast. Die Inhalte unterliegen stetigen Veränderungen, stelle also sicher, dass Du dir immer die aktuelle Version pullst, bevor Du mit der Arbeit beginnst.
- [x] Lege dir ein eigenes EIA2-Repository auf Github an und pflege dort die Ergebnisse deiner Vorbereitungen und Wochenaufgaben. Publiziere das Repository auf Pages.  
<!--
- [x] Lege in diesem Repository einen Ordner für deinen Steckbrief an und kopiere die Dateien für die Kursseitenregistrierung hinein. Individualisere diese und publiziere sie. 
- [x] Melde deinen Steckbrief auf der Kursseite an: https://webuser.hs-furtwangen.de/~del/EIA2   
-->
- [x] Achte darauf, dass Du TypeScript und den ES-Linter in VSCode installiert hast und dass Du die Dateien tsconfig.json von diesem Repository in deines kopiert hast.
- [x] Poste jetzt ein "Ich bin startklar" oder ähnliches in den Issue zu dieser Aufgabe: https://github.com/JirkaDellOro/EIA2-Inverted/issues/452. Ganz besonders würden wir uns dabei auch über ein paar Emojis freuen, eine Auswahl findest Du hier: [emoji-cheat-sheet](https://www.webfx.com/tools/emoji-cheat-sheet/)
- [x] Poste schließlich einen Link auf dein Repository in deinen persönlich Thread im Forum zum Praktikum deines Betreueris auf Felix.

## Hilfreiche Werkzeuge
- Wenn Du die Lektionen bei dir lokal anschaust, installiere zuvor einen Markdown-Viewer im Browser! Für Chrome wird [dieser empfohlen](https://chrome.google.com/webstore/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk). Damit kannst Du MarkDown-Dateien (.md) im Browser öffnen und sie werden wohlformatiert angezeigt und sogar mit einem Überschriftenverzeichnis versehen.
- Willst Du deine Diagramme nicht mit Papier und Bleistift erstellen, sondern mit einer Software, ist [draw.io](https://www.draw.io) zu empfehlen, mit dem die Diagramme dieser Lektionen erstellt wurden. Hierzu sollte noch das [Scratchpad-File](https://jirkadelloro.github.io/EIA2-Inverted/X01_Appendix/UML/Draw.io_UML.xml) importiert werden.
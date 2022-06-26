**Beachte dringend die [Hinweise zur Abschlussarbeit](https://github.com/JirkaDellOro/EIA2-Inverted/wiki/Hinweise-zur-Abschlussarbeit)!**  

# Döner-Trainer
Die Furtwanger Döner-Buden bereiten sich auf die Post-Corona-Zeit vor und möchten für den erwarteten Andrang ihre Prozesse optimieren. So haben sie sich zusammengeschlossen und sich an die Fakultät ihres Vertrauens in der direkten Nachbarschaft gewandt, um sich eine kleine Simulation bauen zu lassen, mit der sie ein paar Zusammenhänge erforschen können. Tabellenkalkulationen sind langweilig, sie möchten die Erfahrungen eher in visuell und ggf. akustisch ansprechender Form machen. Es wurde folgendes vereinbart:

Dargestellt werden soll die Theke, wo die Döner, Yufka und Lahmacun gebaut werden, mit den Behältnissen für die Zutaten, der hintere Teil der Küche, wo das Rohmaterial liegt, verarbeitet wird und damit die Behältnisse aufgefüllt werden, und der Raum vor der Theke, wo die Kundis ihre Bestellungen abgeben, bezahlen und das Produkt entgegen nehmen. Mitarbeiteris und Kundis werden schematisch dargestellt, legen Wege zurück, transportieren Container etc. Die Mengen oder Füllstände werden an den Containern und dem Rohmaterial angezeigt, so dass das Nutzeri stets einen Überblick hat. Der Zustand der Akteure in der Simulation ist auch erkennbar, ob bsp. ein Kundi wütend ist oder das Personal schläft oder total gestresst ist ...

Das Nutzeri betreibt die Dönerbude. Es schickt das Personal herum, damit nicht den ganzen Tag dieselbe Person an der gleichen Station ist, und sorgt für einzelne Handlungen auf hohem Detailgrad, damit beispielsweise Kraut auf dem Yufka landet, oder der Zwiebelcontainer gefüllt wird und schließlich mit dem ziemlich leeren Container in der Theke ausgetauscht wird. Weiterhin muss es dafür sorgen, dass rechtzeitig Rohmaterial nachbestellt wird, damit es nicht ausgeht. Manche Prozesse wie das Zwiebelschneiden oder die Anlieferung des Rohmaterials brauchen dabei Zeit und sind nicht sofort erledigt. An der Theke geht aber alles recht fix, da wird landet das Kraut ziemlich bald mit der Interaktion auf dem Yufka.

Die Kundis kommen vom Programm automatisch gesteuert in den Laden und teilen ihre Wünsche mit, wie "keine Zwiebeln" oder "extra scharf", wollen diese berücksichtigt sehen und nicht lange warten. Eine schnelle und passende Zubereitung erhöht deren Zufriedenheit, andernfalls werden sie sauer. Die Anzahl bislang verkaufter Gerichte und die Gesamtzufriedenheit der beiden Akteurgruppen wird fortlaufend auf dem Screen dargestellt.

Beim Start der Simulation kann eingestellt werden wie viele Leute in der Bude arbeiten, wie viele Kundis im Durchschnitt pro Zeit kommen, wie groß die Kapazitäten von Rohmateriallager und den Behältnissen sind, wie viel Leerlauf die Mitarbeiteris brauchen um nicht über- oder unterfordert zu sein.

Deine Aufgabe ist es nun, eine erste Probeversion des Döner-Trainers zu konzipieren und zu produzieren, die wenigstens das oben beschriebene sinnvoll nutzbar abbildet.

## Hinweise
- es genügt völlig, die Bude in der Aufsicht darzustellen.
- es genügt, die Akteure als Smileys darzustellen, an deren Ausdruck die Stimmung abgelesen werden kann.
- die Zutatendarstellungen können recht abstrakt sein, solange man sie gut unterscheiden kann.
- es sollen ein oder mehrere Arrays genutzt werden, um die Entitäten zu verwalten.
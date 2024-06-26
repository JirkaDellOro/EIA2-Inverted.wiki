**Beachte dringend die [Hinweise zur Abschlussarbeit](https://github.com/JirkaDellOro/EIA2-Inverted/wiki/Hinweise-zur-Abschlussarbeit)!**  

# Eisdealer-Game  

Die Sommer werden immer heißer, das treibt unschuldige Leute in die gierigen Arme der gierigen Eisdealer. Wir wollen wenigstens mit einem kleinen Spielchen von diesem Effekt profitieren. Konzipiere und produziere eine Anwendung, mit der Nutzeris sich in die Rolle des Betreiberis einer Eisdiele versetzen können. 

Zunächst kann das Nutzeri sein Angebot zusammenstellen und später auch immer wieder editieren. Die aus unterschiedlichen Anzahlen von Kugeln verschiedenen Eissorten, Saucen, Toppings wie Streuseln, Sahne usw. zusammengestellten Kreationen werden zusammen mit dem Preis in einer Datenbank auf einem Server gespeichert, so dass das Game mit den gleichen Eisbechern auf verschiedenen Endgeräten gespielt werden kann. Die Kreationen werden dabei auch grafisch per Canvas dargestellt.

In einer kleinen Simulation kommen dann Kundis sichtbar zur Eisdiele und setzen sich an die freien Plätze oder werden vom Nutzeri dorthin gebracht, wo sie dann Eisbecher mit unterschiedlichen Anzahlen von Eiskugeln verschiedener Sorten ggf. mit Saucen und Toppings bestellen. Dann ist es die Aufgabe des Nutzeris, diese Kunden mit den bestellten Eisbechern zu versorgen, diese also interaktiv zusammenzustellen und auszugeben. Die Kundis futtern schließlich langsam ihre Eisbecher, verlangen die Quittung, worauf das Nutzeri die Zahlung engegen nimmt, und verschwinden wieder. Ist die Diele zu voll, müssen Kundis draußen warten. 

Die Kundis werden so dargestellt, dass man ihre Stimmung gut erkennen kann. Diese sinkt, wenn sie lange warten müssen, ob innerhalb oder außerhalb der Diele, den falschen Eisbecher erhalten oder die Preise zu hoch sind. Sie steigt, wenn sie schnell bedient werden. Fortlaufend werden die aktuellen Einnahmen seit Beginn der Simulation dargestellt.

Die angebotenen Eissorten sind im Code in einer passenden Datenstruktur vorgehalten und werden dargestellt, so dass das Nutzeri damit interagieren kann.


## Hinweise und Tipps
- es genügt völlig, die Eisdeale in der Aufsicht darzustellen.
- es genügt, die Akteure als Smileys darzustellen, an deren Ausdruck die Stimmung abgelesen werden kann.
- es sollen ein oder mehrere Arrays genutzt werden, um die Entitäten zu verwalten.
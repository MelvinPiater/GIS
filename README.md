# Grundlagen der Geoinformationssysteme

## Monitoring der sozialen Stadtentwicklung (2023)

![Monitoring der sozialen Stadtentwicklung](MSS_2025.png)

Die Karte "Das soziale Gesicht der Stadt" stellt die Sozialstruktur Berlins 2023 innerhalb der Planungsräume dar. Jeder Planungsraum ist über die Statusklasse des Monitorings der sozialen Stadtentwicklung eingefärbt, die aus Indikatoren wie Einkommen, Arbeitslosigkeit, Transferleistungsbezug und Kinderarmut abgeleitet wird. Die Klassifikation reicht von sehr niedrig (rot) über niedrig (orange) und mittel (hellgrün) bis hin zu hoch (dunkelgrün). Für sieben Kieze liegen keine Daten vor (hellgrau). In dunkelgrau sind nicht besiedelte Gebiete dargestellt.  \
Deutlich wird eine soziale Dreiteilung der Stadt:  \
Während der Großteil der besiedelten Flächen mittlere Statuswerte aufweist, konzentrieren sich sehr niedrige Statusklassen in innerstädtischen Gebieten rund um das Zentrum und in mehreren Großsiedlungen am Stadtrand. Hohe Statusklassen finden sich bevorzugt in den grünen Randlagen und villenartigen Vierteln. Die Karte und ihre Klassifikationen beruhen auf dem Monitoring Soziale Stadtentwicklung Berlin 2023 der Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen.


## Bevölkerungsverteilungen in den Lebensweltlich orientierten Räumen Berlins (2019)

![Lebensweltlich orientierte Räume](LOR_2019.png)

Die Karte "Ein Sachverhalt, vier Realitäten" zeigt dieselbe Bevölkerungsdatenlage Berlins aus 2019 in vier verschiedenen Auswertungen und macht damit ein Kernproblem der Kartographie sichtbar. Die Wahl der Klassifizierungsmethode bestimmt, welches Bild der Stadt entsteht.  \ 
  \
Absolute Bevölkerung, klassifiziert nach Jenks (Natural Breaks)  \
Dargestellt ist die Einwohnerzahl je Planungsraum in fünf Klassen. Die Jenks-Methode sucht Klassengrenzen an natürlichen Bruchstellen in der Datenverteilung, sodass innerhalb einer Klasse möglichst ähnliche und zwischen den Klassen möglichst unterschiedliche Werte liegen. Das Ergebnis bildet die tatsächliche Streuung der Daten getreu ab. Sie betont die großen, aber weniger dicht besiedelten Planungsräume am Stadtrand, etwa in Marzahn-Hellersdorf oder Reinickendorf, die hier dunkel erscheinen, obwohl ihre Dichte niedrig ist.  \
  \
Bevölkerungsdichte, klassifiziert nach Jenks  \
Bezugsgröße ist hier die Einwohnerzahl je Quadratkilometer (ebenfalls in fünf Jenks-Klassen). Der Wechsel von der absoluten Zahl zur Dichte verändert das Bild grundlegend. Die dunklen Flächen wandern vom Stadtrand ins Zentrum, weil dicht besiedelte Kieze nun dominieren, während große Randbezirke heller dargestellt werden. Erst die Flächenbezogenheit macht die Karte räumlich aussagekräftig.  \

Bevölkerungsdichte, klassifiziert in Quantilen  \
Die Quantils-Methode teilt die Planungsräume so in Klassen ein, dass jede Klasse gleich viele Räume enthält (hier fünf Klassen mit sehr engen unteren Grenzen). Jede Farbe erscheint damit auf ungefähr gleich vielen Flächen, das Kartenbild wirkt kontrastreich und ausgewogen.  \
Der Preis: Nahe beieinanderliegende Werte können in unterschiedliche Klassen fallen und die Klassengrenzen werden unterschiedlich weit auseinanderliegend dargestellt.  \
  \
Bevölkerungsdichte, klassifiziert in gleichen Intervallen  \ 
Hier ist der Wertebereich in vier gleich breite Klassen geteilt. Das Verfahren ist leicht nachvollziehbar und die Klassengrenzen direkt vergleichbar, aber wenn viele Werte im unteren Bereich liegen und wenige Extreme die Skala aufspannen, landet der Großteil der Räume in der untersten Klasse.  \ 
Genau das ist hier zu erkennen. Fast die gesamte Karte erscheint hell, nur vereinzelte Kieze im Zentrum heben sich ab. Die Methode ist für solche Verteilungen wie hier meist wenig geeignet.  \
  \
Der Vergleich der vier Karten liefert die eigentliche Aussage. Derselbe Sachverhalt, dieselben Daten, vier sehr unterschiedliche Realitäten. Für die Bewertung einer Bevölkerungsverteilung ist die Dichte das adäquate Maß, während die Wahl der Klassifizierungsmethode davon abhängt, was kommuniziert werden soll. Jenks für eine datengetreue Abbildung, Quantile für einen Mustervergleich zwischen vielen Räumen, gleiche Intervalle für anschauliche Wertebereiche.  \


## Standortanalyse für die optimale ewige Nachtwanderung

![Standortanalyse](Standortanalyse_Ewige_Nacht.png)

Diese Karte ist das Ergebnis einer Standortanalyse, die von der Aufgabenstellung ausdrücklich ermutigt wurde, der Fantasie keine Grenzen zu setzen. Untersucht wurde, welchen Weg eine Person einschlägt, die in einer einzigen Nacht möglichst viele durchgehend geöffnete Kneipen Berlins besuchen will, ohne je länger als 2 km zu laufen, ohne zu verdursten und ohne auf die nächste Toilette verzichten zu müssen.  \
Die Stationen (rund um die Uhr Kneipen) wurden per Quick OSM Abfrage aus OpenStreetMap extrahiert. Das begehbare Straßennetz wurde ebenfalls mit Quick OSM und zusätzlichen Attributfiltern aus den OSM Daten herausgelöst (Autobahnen, Baumaßnahmen und unzugängliche Wege wurden entfernt). Auf diesem Netz wurde mit QNEAT3 die Entfernungsmatrix zwischen allen Stationen berechnet. Die eigentliche Optimierung übernimmt ein Python-Skript, das in der QGIS-Python-Konsole läuft. Es sucht aus der Matrix die Route mit der maximalen Anzahl an Stationen, bei der keine Teilstrecke die 2000m Grenze überschreitet.  \ 
Der Untersuchungsraum fiel nicht zufällig auf Kreuzberg und Neukölln. Hier liegt die dichteste Konzentration rund um die Uhr geöffneter Kneipen der Stadt, was die Analyse zugleich als Nebeneffekt dokumentiert.  \


## Erweiterte Standortanalyse unter Berücksichtigung der Hanglage

![Standortanalyse](Standortanalyse_mit_Hang.png) 

Die zweite Karte ist eine Weiterentwicklung der ersten Standortanalyse und zeigt, wie flexibel ein einmal aufgebauter Analyse-Workflow ist. Statt die gesamte Berechnung zu wiederholen, wurde nur ein neues Kriterium aufgesetzt. Aus dem digitalen Geländemodell Berlins (ATKIS DGM) wurde in QGIS die Hangneigung abgeleitet und ein Schwellenwert von 3% festgelegt. Bemerkenswert an diesem Wert ist, dass er allgemein betrachtet, niedrig ist. Straßen mit 3% Steigung gelten als eben und sind im Verkehrsraum allgegenwärtig. Für die Zielgruppe der Analyse, nächtlich wandernde und mitunter angeheiterte Personen, ist die Toleranzschwelle aber bewusst strenger gesetzt.  \
Methodisch interessant ist die Rolle des Kriteriums. Die Hanglage funktioniert nicht als Ausschluss- oder Bewertungsfaktor, der in die Routenberechnung eingeht, sondern als reiner Warnhinweis über der bestehenden Route. Die Stationen und ihre Abfolge bleiben unverändert, es muss kein Umweg gegangen werden. Die Karte zeigt stattdessen, wo entlang der Tour Vorsicht geboten ist, vor allem an Kanalböschungen, Bahndämmen und Kellerausgängen, die im flachen Berlin leicht übersehen werden. Diese Trennung von Optimierung und Warnausweisung ist eine bewusste Entscheidung. Eine Routenänderung hätte die gut funktionierende Kneipenkette auseinandergerissen, ohne dass die Gefahrenzonen tatsächlich gemieden werden können.
Für die Darstellung wurde ein Warnsymbol als SVG-Datei in die Kartenlegende integriert, transparent hinterlegt und mit schwarzer Linienführung dargestellt, sodass es die Hanglagenschraffur nicht verdeckt.  \





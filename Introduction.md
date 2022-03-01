SARS-CoV-2 wurde zum allerersten mal in Wuhan, Hubei (China), am 1. Dezember 2019 [1] diagnostiziert.  Im Laufe der nachfolgenden Wochen verbreitete sich die Infektionskrankheit auf der ganzen Welt und wurde schließlich am 12. März 2020 von der WHO zur weltweiten Pandemie erklärt. [2] 

Um den Verlauf einer solchen Pandemie bzw. Epidemie zu modellieren, kann das sog. SEIR-Modell [3, 4] verwendet werden.
Dabei steht 
* **S** (susceptible) für den Anteil der noch nicht Infizierten,
* **E** (exposed) für die Gruppe der Infizierten, aber noch nicht Infektiösen,
* **I** (infectious) für den Anteil der Infektiösen, also Ansteckenden, und
* **R** (recovered) für den Anteil der Erholten bzw. Genesenen

Es ist jedoch nur eine vereinfachte Variante, die Ausbreitung einer Epidemie zu beschreiben, da viele Faktoren der Realität nicht berücksichtigt werden (können). Beispielsweise wird der Verlust der Immunität bei Genesenen oder aber auch  Tote und mögliche Quarantäne nicht berücksichtigt. Daher später mehr beim SEIQRS-Modell.

# Motivation

Die Pandemiebekämpfung lässt sich durch intuitiv zu verstehende und robuste epidemiologische Modelle erleichtern. Eine realitätsnahe Modellierung der Pandemie kann als effektives Hilfsmittel zum besseren Verständnis, zur verlässlichen Vorhersage und zur Ausarbeitung von verschiedenen Szenarien dienen. Die inhärente komplexe Natur einer Pandemie erschwert diese Aufgabe deutlich und macht klar, dass einfache Modelle wie das [SIR-Modell](https://de.wikipedia.org/wiki/SIR-Modell) nicht ausreichend sind. 

Zwar wurden bereits in vorhergehenden Arbeiten [5, 6, 7] Varianten des SEIR-Modells, die eine robustere mathematische Modellierung der COVID-19 Pandemie ermöglichen, vorgestellt, allerdings weichen die Ergebnisse oft noch signifikant von der Relität der Pandemieentwicklung ab. 
Eine oder mehrere Gruppierungen nach Alter, Quarantäne, Impfstatus, Schwere der Erkrankung und die Möglichkeit der erneuten Infizierung werden häufig nicht betrachtet.

Eine Betrachtung der Lokalitäten der Ansteckungen und örtliche Verbreitung des Virus kann außerdem zu einer realitätsnäheren Modellierung führen. Dies ist insbesondere bei der Visualisierung des Ansteckungsverlaufs hilfreich, die im Rahmen der Aufklärungsarbeit zum Ansteckungspotential des Virus großes Potential verspricht.

Aufgrund der fehlenden Betrachtungen und damit einhergehenden Abweichung von der reellen Entwicklung der COVID-19 Pandemieentwicklung, sinkt der Nutzen, den die bestehenden Modelle aus [5, 6, 7] in der Pandemiebekämpfung haben.


# Contribution

Das in dieser Arbeit zur Berechnung und Veranschaulichung der Pandemieentwicklung verwendete Modell wird mit  MVSE^2I^3Q^3RD bezeichnet.

Die Grundlage dessen stellt zunächst das SEI^3Q^3RD-Modell [5] dar. Bei dieser Variante wird das herkömmliche SEIR-Modell um verschiedene Schweregrade der Infektion (I^3) und die bei schwerem Verlauf der Krankheit mögliche Gefahr des Versterbens (D) erweitert. Außerdem wird die Verwendung von Tracing-Apps und entsprechender Kontaktnachverfolgung mit einbezogen, wodurch die Quarantänisierung (Q^3), ebenfalls aufgeteilt in unterschiedliche Schweregrade, infizierter Personen und deren Kontakte möglich ist, um die Verbreitung weiter einzuschränken.

Zu den Eigenschaften des  MVSE^2I^3Q^3RD-Modells ist zuerst die Möglichkeit der Rückführung genesener Individuen (R) zur Gruppe der Anfälligen (S) zu nennen.  
Es hat sich nämlich gezeigt, dass Menschen nach der Genesung zwar einige Monate vor einer Reinfektion geschützt sein sollten, aber die Möglichkeit einer Ansteckung nach dieser Zeit nicht vollständig auszuschließen ist [8, 9]. Dies sollte auf keinen Fall vernachlässigt werden, da es sich auf die Zeit, die zum vollständigen Überstehen der Pandemie notwendig ist, auswirkt. 

Zum erfolgreichem Bekämpfen der Krankheit gehört auch, diese, so gut es geht, einzudämmmen bzw. die Verbreitung bestmöglich zu verhindern. Ein einfaches und schnell umsetzbares Werkzeug hierfür ist die Quarantänisierung Infizierter und deren Kontaktpersonen. Diese stellt allerdings keine dauerhafte Lösung dar, da es mit viel organisatorischem Aufwand und Kontrolle durch die Gesundheitsbehörden, starken Einschränkungen der quarantänisierten Personen, oder auch viel Selbstdisziplin selbstisolierter Personen verbunden ist.  
Eine langfristige Bekämpfung der Pandemie ist deshalb erst durch die Immunisierung der Menschen gegen das Virus, in der Regel in Form einer Impfung, und die dadurch verringerte Menge an anfälligen Personen möglich, weshalb dieser Aspekt einen wichtigen Teil des Modells darstellt.

Für eine noch realitätsnähere Simulation des Pandemieverhaltens wird das  MVSE^2I^3Q^3RD-Modell neben den bereits erwähnten Erweiterungen im Folgenden außerdem auf jeden Landkreis bzw. kreisfreie Stadt Deutschlands einzeln angewandt. Grund hierfür ist, dass sich z.B. die Ausbreitung des Virus in einer Großstadt mit vielen Menschen aufgrund der höheren Bevölkerungsdichte anders verhält als in einem Landkreis, welcher weniger Einwohner pro km² hat.

Ziel ist es durch die genannten Eigenschaften des  MVSE^2I^3Q^3RD-Modells und die Simulation einzelner kleiner Bereiche eine möglichst robuste und realitätsnahe Simulation des Pandemiegeschehens von Covid-19 in Deutschland darzustellen. 

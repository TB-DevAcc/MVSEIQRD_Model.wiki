# Theoretical Biology

In der Theoretischen Biologie werden für die epidemiologische Modellierung mathematische Modelle beschrieben. Nachfolgende Konzepte und Formeln wurden aus dem Lexikon von Bionity.com [1] entnommen.

Konzepte:

Die Basisreproduktionsrate R_0 ist die Anzahl der Sekundärfälle, die ein Infizierter in einer gegebenen Population erzeugt. Hierbei wird davon ausgegangen, dass in der Population keine Immunität existiert. 
S (aus dem Engl. Susceptibles) ist der Anteil der Bevölkerung, der nicht immun gegen die Krankheit ist. Dies ist eine Dezimalzahl zwischen 0 und 1. 
A kennzeichnet das durchschnittliche Alter, in dem eine Population von der Krankheit betroffen wird. 
L (aus dem Engl. Life expectancy) kennzeichnet die durchschnittliche Lebenserwartung in der Bevölkerung. 

Annahmen:

- Man geht von einer rechteckigen Alterspyramide aus, die in der Regel in entwickelten Ländern mit geringer Kindersterblichkeit und häufigem Erreichen der Lebenserwartung zu finden ist.

- Es wird eine homogene Mischung der Bevölkerung vorausgesetzt. Das heißt, dass die Individuen gleich verteilt sind, Kontakte zufällig knüpfen und sich inbesondere nicht überwiegend auf eine kleinere Gruppe beschränken. In diesem Modell ist es irrelevant ob jemand auf dem Land oder in einer Großstadt lebt.

Der endemische Status:

Eine Infektionskrankheit ist endemisch, wenn sie fortwährend ohne externe Einflüsse innerhalb einer Population existiert. Mathematisch heißt es wenn jede Person genau eine weitere ansteckt, also R_0 = 1 ist, wäre diese kleiner als 1 so würde die Krankheit aussterben, wäre sie größer als 1 so würde diese zur einer Epidemie werden.


Die Mathematik der Impfungen:

Wenn die Bevölkerung einen Immunisierten Anteil überschreitet, also oberhalb der Herdenimmunität ist, so kann eine Krankheit nicht im endemischen Zustand verbleiben und würde somit aussterben. So wurde Pocken ausgerottet und der letzte Pockenfall war 1977 in Somalia.

Die berechnung der Herdenimmunität:

Die Formel zur Herdenimmunität kann wie folgt beschrieben werden.

# Mathematical modelling of infectious disease

Die Vorhersage des epidemiologischen Verhaltens von Infektionskrankheiten wurde bereits 1760 von Daniel Bernoulli anhand von Pocken [11] untersucht. Weitere Untersuchungen im 20. Jahrhundert [12, 13, 14, 15, 16] brachten beträchtliche Fortschritte in der Effektivität der Modellierung.  

Das Basismodell moderner Modellierungen ist das SIR-Modell, das sich in seinen Bezeichnungen an Hethcote et al. [17] orientiert. Die Bevölkerung wird hier in verschiedene Teilgruppen unterteilt, die verschiedenen Stadien der Infektion unterliegen. Die gängige Notation enthält unter Anderem folgende Bezeichnungen, die wir auch im Folgenden für unser Modell verwenden wollen. 

<img src="https://drive.google.com/uc?export=view&id=1QMCJHlh2ZeLVNRW8QXstQiKf28Z5gn9b">

Folgendes ist im Hinblick auf die Notation anzumerken:  
Die verschiedenen Parameter und Klassen werden teilweise durch eine Annotation ergänzt, die auch in Tabelle 1 aufgeführt ist. 

Das *Subskript* gibt generell die (Alters-)Gruppenzugehörigkeit an.

Für die **Klassen** gibt die *Superskript* Annotation die genaue Teilklasse an, also z.B. asymptomatische Infizierte I^{\text{asym}} vs. symptomatische Infizierte I^{\text{sym}}.

Für die **Parameter** gibt die *Superskript* Annotation auch die Teilklasse an, auf die sich der Parameter bezieht. Im Fall von \mu und \tau gibt das Superskript ebenfalls diese Teilklasse an, allerdings wird hier damit ausgedrückt, welcher Übergang vorgenommen werden soll.
Zum Beispiel steht \mu^{\text{sym}}I^{\text{asym}} für den Anteil an Individuen einer Klasse (hier asymptomatisch Infizierte), die nun symptomatisch sind, wohingegen \mu^{\text{sev}}I^{\text{asym}} für den Anteil an Individuen einer Klasse (hier asymptomatisch Infizierte) steht, die nun schwer Erkrankt sind.



Epidemiologische Modelle lassen sich grundsätzlich in stochastische und deterministische Modelle unterteilen, wobei der Unterschied hier vor allem darin liegt, wie der Fortschritt der Epidemie berechnet wird. Deterministische gehen hier von einem proportionalen Zusammenhang zwischen den Gruppen aus, wobei stochastische Modelle Wahrscheinlichkeiten verwenden um den Verlauf zu modellieren. Wir verwenden ein deterministisches Modell mit Parametern, die entweder durch den Ablauf der Pandemie bereits abgeschätzt werden können, oder durch verschiedenen Verfahren algorithmisch optimiert werden um den realen Verlauf nachzubilden. 

Die Modelle beruhen in jedem Fall auf verschiedenen Annahmen, wie z.B. der Steady-State-Bedingung (Sterbe- und Geburtenrate gleichen sich außerhalb der Epidemie aus, d.h. die Bevölkerungsgröße N bleibt konstant). Eine dynamische Modellierung der Bevölkerung ist auch möglich, hier ist die Bevölkerungsgröße N dann als zeitabhängige zu gestalten mit N(t) = (b-d)N, wobei b den Geburten und d den Toden entspricht.

Aufgrund der Dynamik und inhärenten Nichtlinearität wird das System durch eine gewöhnliche Differentialgleichung beschrieben. Diese kann dann als Anfangswertproblem interpretiert und gelöst werden (z.B. durch das explizite Eulerverfahren).

In dieser Arbeit setzt sich das System, aufbauend auf der Arbeit von Grimm et al. [5], wie folgt zusammen.  


Vorausgesetzt werden gegebene Initialbedingungen und alle Teilklassen summieren sich zur Menge der Gesamtklasse auf.

<img src="https://drive.google.com/uc?export=view&id=1QAEfMSLcFSpkUlMhkyCPtTBMbs76WriH">

<img src="https://drive.google.com/uc?export=view&id=1Q8OT_qWyNRrnTBa7mKiWZhNvqyf734e_">

Mit der Sterberate \sigma abhängig von der Verfügbarkeit von Betten in den Intensivstationen.

# Related Work

Die bisher erwähnten Modelle SEI^3Q^3RD und MVSE^2I^3Q^3RD sind nur zwei Modelle, die durch Erweiterung des herkömmlichen SEIR-Modells versuchen, den Verlauf der Covid-19-Pandemie auf ihre Weise bestmöglich darzustellen und zu simulieren. Daneben gibt es noch viele weitere.

Das SEIIHURD-Modell aus [18] z.B. ist den anderen beiden grundsätzlich ähnlich, teilt die Infektiösen aber nur auf asymptomatisch bzw. symptomatisch auf und geht davon aus, dass bei einer schweren Infektion klinische Hilfe (H) und bei kritischen Situationen ein Intensivbett (U) notwendig ist. Die Möglichkeit einer Übertragung der Krankheit wird im Krankenhaus vernachlässigt. Der Aspekt der Kontaktnachverfolgung und die Quarantänisierung infizierter Personen bzw. deren Kontaktpersonen wird dagegen nicht verwendet.

Das Modell in [19] wiederum ergänzt ein einfaches SEIIR ohne die Betrachtung von potenziellen Toten um die Möglichkeit, dass sich die Verbreitung des Virus nicht nur auf Übertragung von Mensch zu Mensch beschränkt, sondern auch auf anderem Wege geschehen kann. Es betrachtet deshalb u.a. die Anzahl der Erreger (P), die zur entsprechenden Zeit vorhanden sind. Infektiöse Personen verbreiten die Erreger z.B. durch Husten in ihrer Umgebung, in der diese einige Zeit überleben, und jemand anderes steckt sich mit dem Virus dadurch an, dass er z.B. einen Türgriff anfässt. Diese Überlegungen sind v.a. in der frühen Phase der Pandemie interessant, in welcher die Menschen noch nicht ausreichend bzgl. der sog. AHA-Regeln sensibilisiert waren. 

Eine andere Variante, die Entwicklung der Corona-Pandemie zu beschreiben, lässt sich im Modell [20] finden. Zunächst ist es ein SEIR-Modell, welches um die beiden Komponenten Quarantäne (Q) und Tote (D) erweitert wird, wobei alle Infizierten unter Quarantäne gestellt werden. Die Besonderheit liegt hier in einer weiteren Personengruppe C. Die Zahl der anfälligen Menschen S, und damit die potentiellen Ansteckungsziele, wird nämlich dadurch verringert, dass diese in ein geschütztes Bevölkerungsgebiet umzieht und so keinen Kontakt mehr mit Infizierten hat. Der Aspekt einer krankenhäuslichen Versorgung oder Intensivbetten wird hier nicht betrachtet.
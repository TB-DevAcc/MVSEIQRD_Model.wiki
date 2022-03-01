Dieser Abschnitt behandelt die Implementierung des MVSE^2I^3Q^3RD-Modells und des Dashboards zur Interaktion.

# Model

Die Software orientiert sich am Model-View-Controller Architekturmuster. 

Die Simulation selbst findet im Simulator statt, der die Differenzialgleichungen modular in ein System einbaut und anschließend als Anfangswertproblem mit Hilfe der SciPy library löst. Herauszuheben ist hier der modulare Aufbau, der eine Ergänzung oder Reduktion des Modells auf ein anderes epidemiologisches Modell ermöglicht. Die Implementierung erfolgte zwar für das MVSE^2I^3Q^3RD-Modell, kann aber nun leicht z.B. auf das SEIR-Modell reduziert werden.

Der Controller enthält die aktuellen Daten der Parameter und liest zusammen mit dem DataHandler Daten von bestehenden Dateien ein. 

Die View enthält das Dashboard und ist in der Lage sowohl die realen als auch simluierten Daten und ihre Verläufe als Graph darzustellen. 

Das Hauptmodul der Software stellt das Model dar, das die Simulation laufen lässt, den Controller initialisiert und die Visualisierung ermöglicht bzw. updated.



<img src="https://drive.google.com/uc?export=view&id=1wME9c_YurT5HDUGvAHr2zg8wQbIYkqrH">

## Modularity and Extensibility

Die Simulation ist grundsätzlich abhängig von den Eingabedaten und kann sich selbständig, falls die nötige Erweiterung bereits vorhanden ist, an diese anpassen. Dies bedeutet, dass alle auf dem SI-Modell beruhenden Modelle simuliert und visualisiert werden können. Standardmäßig wird allerdings nur das MVSE^2I^3Q^3RD-Modell unterstützt. 

Um die Erweiterung zu vereinfachen, durchläuft die Simulation die folgenden Schritte:

1. Die Eingabedaten werden vom `model` in den `controller` eingelesen, 
```python
from app import Model
params = <Eingabeparameter durch den Nutzer spezifiziert>
model = Model(params=params)
controller.update_params(params)
```
der sie mit Hilfe der in default_domains.json hinterlegten Definitionsbereiche auf Korrektheit prüft.
```python
controller.check_params(params)
```
Hierbei ist klar, dass Modelle die Parameter oder Klassen enthalten die nicht in default_domains.json festgelegt sind zunächst dort eine Definition erfahren müssen. Ein Festlegen der Daten mit Hilfe von default_values.json und default_domains.json wird daher empfohlen. Es ist darauf zu achten, dass die Werte stets die richtige Form besitzen und essentielle Werte vorhanden sind. So müssen z.B. Klassen in eine Liste der Länge der Altersklassen K verpackt werden und eine Infektionsrate \beta muss vorhanden sein. Entstammen die Eingabedaten einem korrekten und kohärenten Modell, so sind diese Bedingungen automatisch gegeben. 

2. Bei Ausführung der Simulation durch das `model`
```python
model.run()
```
wird der Simulationstyp automatisch bestimmt und an den `simulator` weitergegeben. Der Simulationstyp wird bestimmt indem aus `params` alle Parameter die nicht `None` sind herausgenommen werden. Die erhaltene Parameterliste wird dann auf Vollständigkeit und Kohäsion geprüft (z.B. muss \nu vorhanden sein wenn V vorhanden ist).
```python
simulation_type = model.detect_simulation_type(params) # z.B. "S I", "S E I R" oder "M V S E2 I3 Q3 R D"
simulator.run(params=params, simulation_type=simulation_type) # Simulationsergebnisse in Form (numOfClasses, t, J, K)
```
Die Simulation selbst verwendet nun diesen Simulationstypen um das Differentialgleichungssystem aufzubauen. Zunächst erhalten wir durch Fallunterscheidungen zwischen Simulationstypen die konkreten epidemiologische Klassen. Hier kann leicht um weitere Simulationstypen erweitert werden.
```python
# Beispiel MVSE2I3Q3RD Modell
if simulation_type == "M V S E2 I3 Q3 R D":
        return [
            self.params["M"],
            self.params["V"],
            self.params["S"],
            self.params["E_tr"],
            self.params["E_nt"],
            self.params["I_asym"],
            self.params["I_sym"],
            self.params["I_sev"],
            self.params["Q_asym"],
            self.params["Q_sym"],
            self.params["Q_sev"],
            self.params["R"],
            self.params["D"],
        ]
```
Dann wird für alle epidemiologischen Klassen eine Differentialgleichung gebaut, die zum System hinzugefügt wird. Dies wird für jeden Zeitpunkt `t` in der Simulation durchgeführt. Siehe [_build_ode_system](https://github.com/TB-DevAcc/MVSEIQRD_Model/blob/37770d014ed650ba933ceebbcceae699990b8a33/app/simulator.py#L796-L884).
```python
# Beispiel S
if "S" in self.simulation_type:
        odeSystem.append(simulator._build_dSdt(t))
```
Die Differntialgleichungskonstruktoren, wie hier `_build_dSdt`, setzen dabei anhand des Simulationstypens die Gleichung zusammen.  Siehe [_build_dSdt](https://github.com/TB-DevAcc/MVSEIQRD_Model/blob/37770d014ed650ba933ceebbcceae699990b8a33/app/simulator.py#L103-L169).
```python
# Beispiel in _build_dSdt für V 
if "V" in simulation_type:
        dSdt.append(rho_vac[t] * V - nu[t] * S)
```
Die Berechnung des Anfangswertproblems selbst erfolgt mit `solve_ivp` und der bei Initialisierung ausgewählten Methode (standardmäßig RK45). Siehe [_simulate_ivp](https://github.com/TB-DevAcc/MVSEIQRD_Model/blob/37770d014ed650ba933ceebbcceae699990b8a33/app/simulator.py#L1026-L1068).
```python
result = solve_ivp(
        fun=simulator._build_ode_system,
        t_span=[t[0], t[-1]],
        t_eval=t,
        y0=simulator._prepare_y0(),
        method=method,
)
```

3. Die Visualisierung wird durch den `view` erzeugt. Dieser liest die übergebenen Parameter aus und sucht nach vorhandenen epidemiologischen Klassen, die dann in den Graphen übernommen werden.
```python
model.plot() # verwendet standardmäßig die intern berechneten Simulationsergebnisse und plottet sie
```

Zusammenfassend lässt sich also festhalten, dass eine Erweiterung der Software um die Möglichkeit der Simulation einer anderen mathematischen Modellierung einer Epidemiologie in drei einfachen Schritten vorgenommen werden kann.
- Einstellen der korrekten Parameter (Controller)
- Hinterlegen eines geeigneten Simulationstyps (Model/Simulator)
- Sicherstellen der Erhaltung der Regeln der Interdependenzen im ODE-System Aufbau. (Simulator) 

#### Verwendete Algorithmen zur Lösung - *Max (Tobi)*
Der in dieser Arbeit verwendete Algorithmus zur Lösung des Gleichungssystems ist standardmäßig ```solve_ivp``` aus dem Paket ```scipy.integrate``` mit der Methode 'RK45', welche ein explizites 4-stufiges Runge-Kutta-Verfahren nutzt.  
Daneben wurden noch Simulationen mit den Methoden 'RK23', ein 2-stufiges Runge-Kutta-Verfahren, und 'DOP843', ein 8-stufiges Verfahren, durchgeführt. Auffällig ist hier, dass das 'DOP843' Verfahren das Langsamste der drei Optionen ist. Desweiteren genügt dessen Ergebnis in einem bestimmten Bereich nicht der Lipschitzstetigkeit mit moderat gewählter Lipschitzkonstante, weist also immer wieder hebbare Unstetigkeitsstellen auf.

Neben dem genannten ```solve_ivp``` wurde auch noch eine Simulation mit der älteren Funktion ```odeint``` aus dem gleichen Paket genutzt. Hierbei ist jedoch nichts Weiteres aufgefallen.

# Simulation mit Visualisierung


```python
from app.model import Model

model = Model()
model.run_app()
```
Das Steuerungsprogramm der Waschimmo (die sogenannte Firmware) kann unter https://github.com/Nugman/Waschimmo/blob/master/Waschimmo/Waschimmo.ino heruntergeladen werden. Natürlich kann man auch das GIT-Repository clonen (git clone). Um das Programm der Waschimmo in den Arduino laden zu können, benötigt man die Ardunio-Software. Diese kann man unter https://www.arduino.cc/en/Main/Software herunterladen. 
Nach der Installation der Software und ggf. der USB-Treiber kann man das Programm öffnen.

### Libraries
Zum Kompilieren des Programms werden folgende externe Bibliotheken benötigt:

* Menusystem: https://github.com/jonblack/arduino-menusystem
* I2C LCD: https://arduino-info.wikispaces.com/LCD-Blue-I2C

Die Libraries müssen als ZIP-File heruntergeladen und über die Arduino-Software installiert werden (Menüpunkt "Sketch" -> "Bibliothek einbinden" -> ".ZIP Bilbiothek hinzufügen").

### Lokale Anpassungen
Je nach Aufbau der Hardware muss die Firmware noch den Gegenbenheiten angepasst werden:
In Zeile 55 muss die Variable `innerPos` so gesetzt werden, dass der Absaugarm am äußeren Rand des Plattenlabels steht. In meinem Fall muss das Servo dazu auf 96° stehen (0° ist die Ruheposition über dem Tonarmhalter).
Der korrekte Wert muss experimentell ermittelt werden. Ich habe mir dazu ein kleines Hilfsprogramm geschrieben, das den Servo an die jeweilige Position fährt. Den so ermittelten Wert übernimmt man in das Waschimmo-Programm.

### Programmieren des Arduino
Das Programm kann über die Arduino-Software ganz einfach per USB an den Arduino übertragen werden. Detaillierte Anleitungen dazu gibt es z.B. auf https://www.arduino.cc/en/main/howto.

## Bedienungsanleitung

### Menüstruktur
```
-> Start
-> Schlauch trocknen
-> Parken
-> Einstellungen
   -> Waschzeit
   -> Drehzahl 
   -> Plattengrösse
```

Mit den Tasten "+" und "-" bewegt man sich durch das Menü. "Start" wählt den Wert aus, "Zurück" kehrt zur darüberliegenden Menüebene zurück.

### Setup
Vor dem ersten Waschgang sollte die gewünschten Werte für Waschzeit, Drehzahl und Plattengröße eingestellt werden:

**Waschzeit:**
Die Länge der Waschzeit kann bis zu 8 Minuten eingestellt werden. In der Praxis haben sich Zeiten zwischen 3 und 5 Minuten als tauglich erwiesen. Bei längeren Zeiten beginnt die Waschflüssigkeit schon zu verdunsten, kürzere Waschzeiten weichen den Dreck manchmal nicht lange genug ein.
Die Waschzeit wird über die  +/- Tasten eingestellt. Ein Druck auf "Start" speichert den Wert.

**Drehzahl:**
Hier wird die Drehzahl des Plattentellers eingestellt. Hier kann man zwischen 33, 45 oder 78 U/min wählen. Der eingestellte Wert wird bei der dazu verwendet, beim Trocknen der Platte das Intervall zwischen den Saugarmbewegungen zu errechnen.
Die Drehzahl wird über die  +/- Tasten eingestellt. Ein Druck auf "Start" speichert den Wert.

**Plattengröße:**
Hier wird der Saugarm so eingestellt, daß er über dem äußeren Rand der Platte steht. Der Arm fährt zur letzten eingestellten Position und kann dann mit den +/- Tasten positioniert werden. Ein Druck auf "Start" speichert den Wert.

### Start
Startet den Waschvorgang. Das Waschprogramm läuft sequentiell ab:

1. Der Plattenteller läuft an. Man hat nun 10s Zeit um die Reinigungsflüssigkeit aufzutragen.
2. Die Bürste wird gesenkt und die Wäsche läuft für die eingestellte Dauer.
3. Die Bürste hebt sich und der Saugarm beginnt die Platte von innen nach außen zu trocknen.
4. Der Saugarm wird auf dem Lagerbock geparkt. Das Waschprogramm ist damit beendet.

### Schlauch trocknen
Die Pumpe läuft für 2 Minuten und trocknet so das Innere des Schlauches.

### Parken
Die Bürste wird gesenkt damit man die Haube aufsetzen kann, um das Gerät wegräumen zu können.

### Einstellungen
Siehe "Setup".

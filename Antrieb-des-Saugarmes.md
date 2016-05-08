Der Saugarm (Tonarm) wird von einem Modellbauservo angetrieben. Dazu habe ich das Servo mit Heißkleber an der Unterseite des Chassis festgeklebt (viel Kleber hilft viel!). 

![](https://github.com/Nugman/Waschimmo/blob/master/img/CIMG4507.JPG)

Damit das Ruderhorn nicht im Weg ist, habe ich es unterhalb der Achse abgeschnitten.  

![](https://github.com/Nugman/Waschimmo/blob/master/img/CIMG4510.JPG)

Am Tonarm befindet sich eine dreieckige Platte, mit der man den Arm schwenken kann. Da die Automatikhebel ausgebaut wurden, ist hier Platz für die Ansteuerung. Das Servo lenkt den Tonarm über eine Schubstange und zwei Gabelköpfe an. Um die Länge präzise einstellen zu können, habe ich dafür eine Gewindestange verwendet.

![](https://github.com/Nugman/Waschimmo/blob/master/img/CIMG4506.JPG)

Um den Arm zu schwenken, dreht das Servo bei mir von 0 bis 96 Grad. Je nach den mechanischen Gegebenheiten muss die Endposition des Servo in der Variable "innerPos" angepasst werden (Zeile 55). 0 Grad entspricht damit der Armposition über dem Lagerbock, 96 Grad wäre der äußere Rand des Plattenlabels. 

###Stückliste
- Modellbauservo
- 2x Gabelkopf M3
- Gewindestange M3
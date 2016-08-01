Herz der Steuerelektronik ist ein _Arduino Nano_. Es kann aber auch ein Arduino Uno oder ein vergleichbares Modell verwendet werden. Der Arduino verarbeitet die Tastendrücke und steuert das LCD sowie das [[Waschprogramm|Das Programm]]. Letzteres läuft sequentiell ab, ist also verhältnismäßig simpel.
Alle benötigten Bauteile (Treiberstufen usw.) sind auf der Relaisplatine bereits enthalten. Die Schaltung beschränkt sich daher auf die Verkabelung der Komponenten.

Ich empfehle, die Schaltung vorab provisorisch auf einem Breadboard zusammenzustecken, um sich mit dem Arduino und den Komponenten vertraut zu machen. So kann man recht einfach die Schaltung testen und die einzelnen Komponenten vorab mit Testprogrammen ausprobieren (Taster, LCD usw.).
Die Relaisplatine kann hierbei z.B. durch LEDs ersetzt werden (passende Vorwiderstände nicht vergessen). Die Servos kann man direkt anschließen, wenn man die Schaltung zusätzlich mit 5V versorgt. Die Versorgung per USB reicht hierfür in der Regel nicht aus.

![](https://github.com/Nugman/Waschimmo/blob/master/Waschimmo_Schaltplan.png)

Anfangs hatte ich große Probleme mit Störungen im LCD: Sobald der Motor oder die Pumpe anlief, waren nur noch Hieroglyphen auf dem Display. Dies konnte ich durch die Verwendung eines I2C-LCD sowie durch abgeschirmte Kabel beheben. Außerdem habe ich der Pumpe einen [Entstörkondensator](https://www.conrad.de/de/entstoer-kondensator-radial-bedrahtet-0047-f-rifa-1-st-456128.html) (RC-Glied) verpasst.
Hinweise für die Verkabelung des I2C-LCD findet man auf https://arduino-info.wikispaces.com/LCD-Blue-I2C und https://www.arduino.cc/en/Reference/Wire

![](https://github.com/Nugman/Waschimmo/blob/master/img/CIMG4500.JPG)

Die Taster sind auf einer Lochrasterplatine verlötet. Die Platine selbst ist mit Abstandsröllchen von hinten an das Aluprofil am Gehäuse geklebt. Die Eingänge für die Taster sind per Software als Pullup ausgelegt, die Taster schalten also gegen Masse. 

![](https://github.com/Nugman/Waschimmo/blob/master/img/CIMG4529.JPG)

Die Verteilung von 5V für Arduino, Relais und Servos geschieht mittels einer Streifenrasterplatine. Der Arduino sitzt auf einem Sockel in der Mitte. Auf den Streifen sind Lötnägel angelötet, die mit passenden Steckern zur Peripherie verkabelt sind. Natürlich kann man hier auch eine Lochrasterplatine nehmen.


###Stückliste
* [Netzteil 5V/2A (10W)](www.ebay.de/itm/231721323189)
* [Arduino Nano](http://www.ebay.de/itm/201494369393)
* [Arduino Relaisplatine (2fach)](www.ebay.de/itm/301683811040)
* [LCD mit I2C Interface](www.ebay.de/itm/172108953824)
* [Entstörkondensator](https://www.conrad.de/de/entstoer-kondensator-radial-bedrahtet-0047-f-rifa-1-st-456128.html)
* 4 Taster (1x Ein)
* 1 Lochrasterplatine
* 1 Streifenrasterplatine
* Abstandsröllchen aus Kunststoff
* Befestigungsschrauben
* geschirmtes Buskabel (4pol. + Schirm)
* Lötnagel 1mm 
* Lötstecker 1mm

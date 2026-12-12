# DCC-Dekoder mit ATmega328
![description](https://github.com/Sim-59/ATmega-DCC-Function-Decoder/blob/main/images/PCB_FnDec_01k.jpg)
## Hardware
Ausgehend von der [4-Port-Variante](https://simandit.de/simwiki/doku.php?id=modellbahn:umbauten:dcc-dekoder#multi-funktions-dekoder_4-port) des DCC-Dekoders mit ATtiny85 wurde eine neue [Leiterplatte](https://simandit.de/simwiki/doku.php?id=modellbahn:umbauten:dcc-dekoder#dcc-signal-dekoder_mit_atmega328) mit einem ATmega328 und sechs Ausgängen entwickelt. Die Versorgung erfolgt über das DCC-Gleissignal.\
Mit Transistoren für die Funktionsausgänge wird die gleichgerichtete Gleisspannung geschaltet. Die Funktionsausgänge können gedimmt werden. Für LEDs sind Bestückungsplätze für Vorwiderstände vorhanden.

Die Erzeugung des ACK-Signals erfolgt über einen zuschaltbaren Lastwiderstand auf der Leiterplatte. Zur Aktivierung ist ein Anschluss vorgesehen, der vorübergehend zum Lesens der CVs durch einen Schalter oder Jumper überbrückt werden kann. CV-Schreiben ist auch ohne diesen möglich.

Mit der Variante **FnDecoder_5P_ACK** wird **AUX2** nur für ACK verwendet. Dafür können die Kontakte dauerhaft überbrückt werden.

## DCC-Funktionsdekoder

### Zielstellung
Mit dem Dekoder können sechs (fünf) Ausgänge z.B. in einem Steuerwagen über die Funktionstasten geschaltet werden. Zwei dieser Ausgänge reagieren richtungsabhängig. Die Ausgänge sind dimmbar und können auf andere Funktionstasten gemappt werden. Die Richtungsabhängigkeit soll für 6 unabhängige Ausgänge akonfigurierbar sein.

### Software
Der Arduino-Sketch verwendet die [NmraDcc-Bibliothek](https://github.com/mrrwa/NmraDcc) von [MRRWA](http://mrrwa.org/), die über die Arduino-Bibliotheksverwaltung eingebunden werden kann. 

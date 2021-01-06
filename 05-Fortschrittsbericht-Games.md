## Review 1
High Priority
### 1. Spiel (Snake)
 * Alle der hoch priorisierte Anforderungen wurden erfüllt

#### 
 * Für die Umsetzung der Spiele in Phaser, wurden die von Haus aus vorhandenen Funktionen verwendet. Da es für die gängigsten Optionen, die man für ein Spiel zur Umsetzung braucht, viele Beispiele gibt, konnte man sich gut anhand dieser entlang arbeiten. Um dem Entwickler zu zeigen welche Funktionen, welche Wirkung haben, werden dafür einzelne visuelle Beispiele auf der Website vorgestellt um ein Gefühl für die jeweiligen Einsatzzwecke zu bekommen. 
Um so eine Szene zu öffnen wird erstmal eine config erstellt die Höhe und Breite des Spielfensters festlegt, je nach Einsatzbereich wird hier auch das Physics System definiert. 

Über "function preload()" lassen sich zum Beispiel die zur Nutzung geplanten Bilder ganz leicht laden in dem man den Pfad des Bildes angibt und zusätzlich den Namen definiert der nachfolgend im Gebrauch zum Einsatz kommt. Dieses Bild kann dann über add.image() und die jeweiligen Koordinaten in der Szene platziert werden.
Auf diese Weise erstellte "Objekte" können dann z.b. über das Stichwort "physics" zu beweglichen Dingen in der Szene verändert werden, so dass unter anderem eine festgelegte Gravität darauf wirkt.


### 2.Spiel (Tap Jumper)

### 3.Spiel (Moorhuhn)

### 4. Spiel (Shooter)
 * Ein Spiel welches den Einsatz eines der gegebenen Physics Systeme verwendet. Zuvor geplantes Baseball Spiel wurde durch andere Idee ersetzt aufgrund von fehlenden Plug-ins zur Umsetzung. Hoch Priorisierte Funktionen wurden zum Großteil umgesetzt, leiden jedoch noch unter paar "Bugs".

#### High Priority
 * 2.1 Objekt
   * Figur die durch den Spieler kontrolliert wird. Bewegung wird durch ein Befehl des Spielers erteilt.
 * 2.2 Physics
   * Implementierung des Physics Systems zur Berechnung der Flugbahn. Kollisionen mit Objekt vorhanden, aber aktuell nur mit einem target.
 * 2.3 Counter
   * Zeit und Ergebnis werden dargestellt.




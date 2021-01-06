## Review 1
High Priority
### Allgemein
 * Alle der hoch priorisierte Anforderungen wurden erfüllt

#### 
 * Für die Umsetzung der Spiele in Phaser, wurden die von Haus aus vorhandenen Funktionen verwendet. Da es für die gängigsten Optionen, die man für ein Spiel zur Umsetzung braucht, viele Beispiele gibt, konnte man sich gut anhand dieser entlang arbeiten. Um dem Entwickler zu zeigen welche Funktionen, welche Wirkung haben, werden dafür einzelne visuelle Beispiele auf der Website vorgestellt um ein Gefühl für die jeweiligen Einsatzzwecke zu bekommen. 
Um so eine Szene zu öffnen wird erstmal eine config erstellt die Höhe und Breite des Spielfensters festlegt, je nach Einsatzbereich wird hier auch das Physics System definiert. 
Über "function preload()" lassen sich zum Beispiel die zur Nutzung geplanten Bilder ganz leicht laden in dem man den Pfad des Bildes angibt und zusätzlich den Namen definiert der nachfolgend im Gebrauch zum Einsatz kommt. Dieses Bild kann dann über add.image() und die jeweiligen Koordinaten in der Szene platziert werden.
Auf diese Weise erstellte "Objekte" können dann z.b. über das Stichwort "physics" zu beweglichen Dingen in der Szene verändert werden, so dass unter anderem eine festgelegte Gravität darauf wirkt.

### 1.Spiel(Snake)
 * Snake war zum Glück ein sehr geläufiges Beispiel für solche Übungen. Durch Phaser lassen sich Funktionen wie die Bewegung der Schlange relativ einfach umsetzen. Besonderheiten dabei waren eher das Positionieren nachfolgender Körperteile die im Zusammenspiel mit dem verteilten Food zu einem wachsenden Körper beitrugen.
### 2.Spiel (Tap Jumper)

### 3.Spiel (Moorhuhn)

### 4. Spiel (Shooter)
 * Ersatz des zuvor geplanten Baseball Spiels. Damit trotzdem der Einsatz von einem Physics System zum Einsatz kommt.

#### High Priority
 * Im Vergleich zu anderen Beispielen wurde die Steuerung des "Spieler Charakters" diesmal durch Bewegung der Maus umgesetzt. So dass der Cursor beim Klick den Winkel in Relation zu einem Objekt in der Szene speichert, wodurch der Abschusswinkel bestimmt wird. Außerdem kam der Einsatz von Kollision vor um zu bestimmten wann der Schuss das Target trifft und dadurch die Zerstörung aktiviert.



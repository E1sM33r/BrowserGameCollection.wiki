# Must-have Features

## High Priority

### Snake 
 * Klassische Snake Funktionalität. Der Benutzer steuert die "Snake" über das Spielfeld um Objekte einzusammeln die den Benutzer immer mehr in der Bewegung einschränken wird, bis der Spieler Kontakt mit sich selbst (oder ggf. der Wand) aktiviert und das Spiel beendet wird.

#### High Priority
 * Player Character
   * Figur die durch den Spieler kontrolliert wird. Alle grundlegenden Funktionen zum Steuern der Figur sind vorhanden.
 * Food
   * Objekte die auf dem Feld liegen und eingesammelt werden können, und dafür sorgen dass die Schlange/der Spieler Charakter wächst. 
 * Highscore Counter
   * Zähler für den erzielten Score, der durch die Länge und damit der Anzahl der gesammelten Food Stücke.
#### Medium Priority
 * Grafiken
   * Grafiken die das Spiel hübscher gestalten sollen.
 * Zusätzliche Items
   * Weitere Objekte bzw. Food-Items, welche spezielle Effekte hervorrufen können und unterschiedlich viele Punkte geben. Beispiele: invertierte 
     Steuerung oder Tempo Boost. 

### Baseball
 * Ein Spiel bei dem die Funktionalität des Schlägers in Zusammenspiel mit einem der Physics Systeme arbeiten soll. Der zu Beginn fallende Ball muss mit einem guten Timing erwischt werden um in einer bestimmten Geschwindigkeit durch die Luft geschossen zu werden.

#### High Priority
 * Schläger
   * Figur die durch den Spieler kontrolliert wird. Schlag Bewegung wird durch ein Befehl des Spielers erteilt.
 * Physics
   * Implementierung des Physics Systems zur Berechnung der Flugbahn. Je nach Einschlagswinkel des Spielers auf den Ball muss der Ball eine unterschiedlich lange Strecke fliegen.
 * Highscore Counter
   * Das Ergebnis, dass durch die erzielte Strecke, also dem Flug des Balls gemessen wird.
#### Medium Priority
 * Grafiken
   * Grafiken die das Spiel hübscher gestalten sollen.
 * Ball/Schläger Variation
   * Option die Art des Balls oder des Schlägers zu verändern. Das z.B. statt eines Baseballs, ein Tennisball geschlagen werden kann, wodurch sich andere Ergebnisse erzielen lassen.

## Medium Priority

### Tab Jumper 
 * Ein Spiel bei dem eine Figur durch Interaktion des Benutzers (z.B. Klicken) gesteuert wird, bzw. dadurch ein Impuls zur Bewegung bekommt und damit durch eine Reihe von Hindernissen manövrieren muss, um eine möglichst hohe Punktzahl zu erreichen die am Ende durch die Zahl der überwundenen Hindernisse als Highscore festgehalten wird.

#### High Priority
 * Player Character
   * Figur die durch den Spieler kontrolliert wird. Alle grundlegenden Funktionen zum Steuern der Figur sind vorhanden.
 * Hindernisse
   * Objekte denen ausgewichen werden muss. Kollisionsabfrage mit der Spielerfigur, die bei Kontakt das Spiel beendet (Game Over).
 * Highscore Counter
   * Zähler für den erzielten Score, der durch die Anzahl der über windeten Hindernisse bestimmt wird.
#### Medium Priority
 * Grafiken
   * Grafiken die das Spiel hübscher gestalten sollen.
 * steigende Schwierigkeit
   * Dynamische Anpassung des Schwierigkeitsgrads in Abhängigkeit zum Fortschritt des Spielers. So dass die Hindernisse z.b. kleinere Lücken bekommen je höher der Score steigt. 

### Moorhuhn-like
 * Ziele bewegen sich über das Spielfenster und müssen durch eine vom Spieler geführte Waffe zerstört werden. Highscore wird ermittelt über die Anzahl der erfolgreich getroffenen Ziele während Ablauf der Zeit

#### High Priority
 * Bewegung - Ziele
   * Random generierte Bewegungen/Positionen der Ziele die ihre laufende Bewegung entweder über den Screen durchführen oder an einer stehenden Position auftauchen.
 * Schuss Mechanik
   * Der Spieler führt über die Maus ein Fadenkreuz dass per Klick ausgelöst werden kann um zu überprüfen ob das Ziel damit kollidiert und dadurch als Treffer verbucht wird.
 * Munitionssystem
   * Die Anzahl der Schüsse die der Spieler pro Magazin auslösen kann. Dafür muss eine Funktion zum Nachladen vorhanden sein die nach einem leeren Magazin aufgerufen wird und auch manuell für ein vorzeitiges Nachladen benutzbar wäre.
 * Zeitbegrenzung
   * Zeitlimit der den Spielablauf irgendwann unterbricht, da der Highscore nicht nach Erreichen eines Ziels oder scheitern einer Aufgabe bestimmt wird. 
     Bestimmte Ziele geben dem Spieler zusätzliche Zeit.
 * Highscore Counter
   * Highscore wird durch die Anzahl der getroffenen Ziele während des vorgegebenen Zeit Limits bestimmt.

#### Medium Priority
 * Grafiken
   * Grafiken die das Spiel hübscher gestalten sollen.
 * Variation Ziele
   * Ziele die Unterschiedliche Properties haben (Geschwindigkeit, Doppelte Punktzahl für Schwierigkeit)

## Nice-to-have Features

#### Medium Priority
 * Externe Spiele hinzufügen
   * Die Möglichkeit weitere Open Source Spiele von Phaser, zur Füllung der Spieleseite, hinzuzufügen.
 * Achievement Belohnungen
   * Für das Erfüllen von den Achievements kann der Benutzer z.B. customizable Gear freischalten, die bestimmte Elemente in den jeweiligen Spielen dann verändern kann.
## Review 1

###  High Priority
 
**1 Basic Account Verwaltung**

* Wir haben hierfür die von Laravel mitgelieferten Funktionen verwendet, aber davon abgesehen eines der beiden vorgefertigten Grundgerüste für Authentifizierung (Breeze/Jetstream) zu verwenden, da wir so mehr Kontrolle über die Views hatten und so auch nur die Funktionen benutzen, die wir für unsere Anwendung auch wirklich benötigen. Mithilfe der Laravel Dokumentation und einiger Tutorials gab es bei der Umsetzung keinerlei große Probleme.  
      
**2 Profile**

* Für diese Funktion haben wir zum ersten Mal eloquente Beziehung zwischen 2 Modellen (User und Profil) verwendet, da wir so über das User-Modell ohne viel Aufwand auch auf das Profil und dessen Daten zugreifen können. Ebenso wie bei der Authentifizierung gab es durch die Dokumentation und weitere Tutorials keinerlei große Schwierigkeiten.
      
**3 Game Seiten**

* Bei den Game Seiten haben wir uns dafür entschieden, diese als separate Modelle anzulegen. Game Objekte kann man momentan nur über einen Link erstellen/bearbeiten, da für unsere Webseite nicht vorgesehen ist, dass User eigene Spiele hochladen können, da wir zum aktuellen Stand nicht wissen, wie wir die hochgeladenen Datei überprüfen können und diese dann auch allgemein spielbar machen können, da man unter anderem  die Pfade für die Assets nach dem hochladen nochmal anpassen müsste. 
* Die Daten für die einzelnen Games (Titel, Entwickler, Beschreibung, Bild) werden in der Datenbank gespeichert. Weitere Attribute wie Bewertung, Tags etc. werden bei der Implementierung weiterer Features ggf. noch ergänzt.
* Um eigene Spiele hinzuzufügen kopieren wir momentan den Ordner jedes Spiels, in dem sich alle Assets und Szenen befinden, in einen eigenen Games Ordner in der Public Directory. Wichtig ist dabei, dass der Ordner so heißt wie der Titel in der Datenbank, da über den Titel auf den jeweiligen Ordner zugegriffen wird. Ein Problem war dabei, die Pfade in den Spieldateien richtig anzupassen und auch alle benötigten Szenen richtig zu importieren. Dazu haben wir uns eine Grundstruktur an Szenen überlegt, auf welcher jedes unsere Spiele aufgebaut ist. (3 Szenen: Titelszene, Spielszene, GamOverszene).
Neben kleineren Problemen wie den besagten Pfaden oder auch der richtigen Positionierung des Spielfensters, welche aber durch schnelle Recherchen behoben werden konnten, gab es auch hier keine großen Schwierigkeiten.  
      
**4 Highscores**

* Zuerst haben wir getestet, wie gut man auf die Scores in den Phaser Games zugreifen kann. Da Phaser auf JavaScript basiert war es kein all zu großes Problem alle benötigten Daten aus dem Spiel abzugreifen und in der Datenbank zu speichern. Auch hierfür haben wir wieder ein Modell mit eloquenten Beziehungen verwendet, da man so über ein Highscore Objekt sowohl auf den Spieler und dessen Daten (inkl. Profil etc.) und auch das jeweilige Spiel zugreifen kann. Ein Problem, welches auch nicht sofort durch eine kurze Internetrecherche behoben werden konnte, war es, alle Highscores eines Spiel automatisch nach Score zu sortieren und jedem Highscore einen entsprechenden Rang zuzuweisen, welchen man dann auch direkt über das jeweilige User Modell abrufen kann. Da es unseres aktuellen Wissens nach keine entsprechende Funktion in dem von Laravel mitgelieferten QueryBuilder gab mussten wir an dieser Stelle mit einen Standard SQL query arbeiten und die Daten entsprechend weiter verarbeiten, sodass wir wieder mit den eloquente Modellen arbeiten konnten, welche viel Zeit und Code sparen. Nach einigen Tests und viel rumprobieren haben wir aktuell eine Version, die funktionieren sollte. Im weiteren Verlauf werden wir diese aber eventuell noch verändern und optimieren.
* Der größte Punkt, weshalb wir für jeden User direkt den Rang in der Highscore Liste eines jeweiligen Spiels haben wollte, war die Idee, alle Highscores eines Spielers zusammen mit dem jeweiligen Rang auf dem Profil anzuzeigen, um so der Profilseite einen weiteren Sinn zu geben.
* Insgesamt gab es neben dem Problem mit den Rang aber ansonsten auch hier keine weiteren großen Schwierigkeiten.
      
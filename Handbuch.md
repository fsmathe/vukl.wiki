## Allgemeines
* Der VUKL sollte einen eigenen Ordner haben, in es mindestens die Unterordner „csv“, „db“, „scheme“ und „tex“ gibt. Die Dateien _VUKLin.py_ und _VUKLout.py_ sollten im Ordner VUKL liegen.
* Im Ordner „schemes“ gibt es verschiedene Schemata, nach denen ausgewertet wird. Durch ein Schema kann man beispielsweise angeben, in welcher Reihenfolge Fragen ausgewertet werden sollen oder ob man bei einer Frage filtern will (siehe _Neue Fragebögen im VUKL_)
* Im Folgenden gehen wir davon aus, dass „umfrageschema“ das Schema ist, in dem alle Fragen drin stehen und nicht nach verschiedenen Studiengängen o. Ä. aufgetrennt wird. Einzig nach den Übungsleitern ist bereits aufgetrennt.

## Ablauf zur Erstellung des Aushangs
Dann ist das Vorgehen wie folgt:

1. Dateien im csv-Format aus dem EvaSys exportieren und im Ordner …/VUKL/csv abspeichern. Zum Exportieren im EvaSys als Teilbereichsadministrator links _Datenexport_ anklicken. Oben müssen nun _Rohdaten_ und _csv_ ausgewählt sein. Dann wählt man wie üblich _Mathematik_, aktuelles Semester, _Vorlesung_, einen Fragebogentyp und alle Vorlesungen, zu denen man eine Umfrage mit diesem Fragebogen hat (per STRG-Taste kann man mehrere Umfragen markieren). Dann klickt man auf _Abrufen_ und speichert die Datei ordnungsgemäß. Intelligenterweise steht im Dateinamen sogar, um welchen Fragebogen es sich handelt. Um sich später die Arbeit etwas zu vereinfachen, kann man die Dateinamen, sobald die Dateien im Ordner …/VUKL/csv abgespeichert sind, verkürzen (dabei sollte klar bleiben, um welchen Fragebogentyp und welche Sprache es sich handelt!).
2. Sind die Daten unter …/VUKL/csv gespeichert, so kann man die Daten importieren. Dazu geht man in den Ordner …/VUKL und öffnet dort ein Terminal. Hier tippt man nun ``python3 VUKLin.py`` ein, woruafhin folgender Dialog erscheint:
  * _ ### VUKLin ### Eineleseroutine von VUKL_ -- als Titelzeile
  * _Folgende Dateien wurden im Ordner 'csv' gefunden:_ -- Darunter aufgelistet stehen alle Dateien in selbigem Ordner.
  * _Welche Datei soll eingelesen werden?_ -- Doppelklick auf die gewünschte Datei und mittlere Maustaste zum Einfügen. Alternativ kann man den Dateinamen auch abtippen (auf Groß-/Kleinschreibung achten, _Tab_-Vervollständigung geht nicht)
  * _Sind die Daten von einem deutschen (default) oder englischen Fragebogen (en)?_ -- Hier muss man logischerweise die richtige Sprache auswählen.
  * _Folgende Tabellen wurden in der Datenbank bereits gefunden:_ -- Dies wird gefolgt von einer Liste der existierenden Tabellen. Diese sollten analog zu den Fragebogennamen im EvaSys benannt sein.
  * _Welcher Tabelle sollen die Daten angefügt werden, bzw. wie soll die neue Tabelle genannt werden?_ -- Hier tippt man den Tabellennamen einfach ab oder nutzt wieder Doppelklick und die mittlere Maustaste.
  * Danach wird, Vorlesung für Vorlesung, nach dem deutschen (und englischen) Vorlesungstitel gefragt; diese tippt man einfach ein. Wenn der vorgesehene Titel bereits richtig ist, kann man auch einfach direkt _Enter_ drücken. 
  * Nun gibt es noch eine Frage nach dem _LV-Subdozent_. Hier drückt man einfach _Enter_ und ignoriert die Frage ansonsten.
  * Bei Übungen wird zusätzlich gefragt, wodurch die Werte in Frage 1 ersetzt werden sollen. Das heißt: Welche Nummer gehört zu welchem Übungsleiter? Das tippt man ebenfalls einfach im Terminal ein, sobald man danach gefragt wird. 
3. Hat man dies für alle Vorlesungen eines Fragebogentyps gemacht, so startet man den Prozess neu, um den nächsten Fragebogentyp einzulesen. Danach sind die Dateien in der Datenbank vorhanden.
4. Nun geht es an die Ausgabe: Dazu öffnet man, wieder im Ordner …/VUKL ein Terminal und tippt ein: ``python3 VUKLout.py``. Es erscheint folgender Dialog: 
  * Welche Auswahl von Veranstaltungen möchten Sie auswerten?<br />
	any: komplettes Semester<br />
	1: Alle Veranstaltungen eines Dozenten<br />
	2: Alle Veranstaltungen eines Übungsleiters<br />
	3: Einzelne Lehrveranstaltungen _Hier können auch nach und nach mehrere Veranstaltungen zusammen ausgewertet werden._<br />
  * Aus der nun folgenden Liste an Semestern/Dozenten/Übungsleitern/Vorlesungen (je nachdem, was man eben ausgewählt hat), wählt man die passende ID und tippt die richtige Nummer ein.
  * Hat man oben Option 3 gewählt, so kann man nun weitere Vorlesungen hinzufügen oder eben nicht.
  * Als nächstes muss das Auswertungsschema gewählt werden. Bis alle Tippfehler korrigiert und die VU vollständig korrekturgelesen wurde, sollte man hier immer _umfrageschema_ wählen.
5. Im Ordner …/VUKL/tex sollte nun eine Datei _vukl.tex_ existieren. Es gibt dann zwei verschiedene Unterordner (_auswertung_ und _aushang_); die darin enthaltenen tex-Dateien greifen jeweils auf _vukl.tex_ zu und erstellen entsprechende pdf-Dateien:
  * _aushang_: (momentan farbige) Auswertung, die ausgehängt werden kann; insbesondere sind passend Leerseiten eingefügt, sodass das Aushängen (auch wenn man doppelseitig druckt) einfach möglich ist.
  * _auswertung_: farbige Auswertung ohne Leerseiten zwischen Vorlesungen, die an die Dozenten verschickt werden kann. Diese ist auch zum Korrekturlesen am einfachsten zu handhaben :)
6. Hat man eine kompilierte pdf-Datei (bspw. im Terminal durch ``pdflatex aushang.tex``, analog in den anderen Ordnern), generiert, so kann man mit dem Korrekturlesen beginnen. Fallen einem dabei Fehler auf, so korrigiert man diese wie folgt:
  * Design/tex-Fehler: an Markus Kurtz wenden und ihn freundlich bitten, dass er einem helfen möge. Alternativ irgendjemanden fragen, der Ahnung von tex/latex hat; Markus hat allerdings schon seeehr viel mit den vukl-Dateien gearbeitet und kennt sich daher am besten aus.
  * Tippfehler in Kommentaren: Man öffne im Ordner …/VUKL/db ein Terminal, tippe ``./sqlitestudio-2.1.5.bin`` ein und die Datenbank öffnet sich. Dort klickt man auf den passenden Fragebogentyp und wählt im rechten Fenster oben _Daten_ aus. Dort existiert ein Suchfeld; darüber findet man am leichtesten den passenden Bogen. Ein Doppelklick in das Feld mit dem Kommentar ermöglicht das Ändern des Inhalts des Feldes. Nachdem man fertig korrigiert hat, drückt man _Enter_ und klickt in der Leiste oben auf den Haken im orange-roten Feld (namens _commit changes_, Achtung: klickt man diesen Haken nicht an, so werden die Änderungen nicht gespeichert!).
7. Nach dem Korrekturlesen und Fehlerverbessern muss man erneut _VUKLout.py_ ausführen, wodurch eine neue Datei _vukl.tex_ erstellt wird (oBdA überschreibt diese die alte _vukl.tex_).
8. Die Schritte 4 bis 7 wiederholt man, bis die Auswertung fehlerfrei ist.
9. Ist die Vorlesungsumfrage vollständig korrekturgelesen, so kompiliert man die aushang.tex-Datei und hat einen fertigen Aushang, den man drucken und aushängen kann. Es gibt übrigens auch eine schwarz-weiß-Version, dazu wählt man in der Datei _aushang.tex_ einfach die Option ``\documentclass[aushang,gray]{../vukl}`` aus.
10. Wenn man nach verschiedenen Dingen filtern will (bspw. eine Auftrennung nach Studiengängen), so legt man dafür am besten ein eigenes Schema an (dies funktioniert einfach analog zu den alten Schema-Dateien).  Dann lässt man _VUKLout.py_ für die verschiedenen Schemata durchlaufen und kompiliert entsprechend die Dateien.

## Neue Fragebögen im VUKL
Die neuen Fragebögen müssen natürlich auch im VUKL eingelesen werden. Dieser muss dazu in der Datenbank eine neue Tabelle für diesen Fragebogen anlegen (damit dort nicht irgendwann eine sehr große Anzahl an Fragebögen vorhanden ist, kann man sich dafür auch ein schöneres Konzept überlegen). Das Vorgehen dabei ist Folgendes:

1. unter …/VUKL/db die Datei _meta.csv_ öffnen (vorher eine Sicherheitskopie zu erstellen, ist sehr empfehlenswert). Als Kodierung sollte wie immer _Westeuropa (ISO-8859-1)_ verwendet werden (im Vorschaumodus erkennt man auch, ob alle Sonderzeichen ordentlich lesbar sind).
2. Die Tabelle sollte nun analog zu den existierenden Fragebögen aufgefüllt werden. Dabei haben die Spalten folgende Funktionen:
  * A: Jeder Fragebogen bekommt eine eigene ID (bspw. _MA-ID_), die meistens dem Kürzel im EvaSys entspricht (Konsistenz ist durchaus sinnvoll, Bindestriche darf man aber auch weglassen, um die IDs nicht allzu lang werden zu lassen). Die Fragen werden dann durchnummeriert, sodass die erste Spalte immer von der Form _MA-ID\_i_ für Frage _i_ ist.
  * B: Fragentext deutsch
  * C: Fragentext englisch
  * D: Datentyp (1). Bisher reichten die Typen ``Integer`` (für fast alles) und ``String`` (für Kommentare) aus. %Von anderen Datentypen habe ich keine Ahnung.
  * E: Datentyp (2). Hier gibt es weiter beschreibende Datentypen:
    * Single: Für Aufzählungen in der Auswertung (bspw. bei Studiengängen und Vertiefungen).
    * SemesterBA/SemesterMA: Einzig und allein für die Semesterfrage. Hintergrund ist, dass dies im EvaSys zwei Fragen sind, die für die Auswertung zusammen gemergt werden, was diese beiden Befehle irgendwie tun.
    * Skala: Für alle Skala-Fragen, die eine Wertung haben (bspw. _trifft voll zu_ als positiv). In der Auswertung haben diese Fragen eine bunte Skala in den Farben rot, gelb und grün.
    * SingleGraph: Für neutrale Skala-Fragen, die in der Auswertung als blauer Graph erscheinen (bspw. Arbeitsaufwand).
    * YesNoComment: Für Ja-Nein-Fragen (bspw. die Fragen nach terminlichen Überschneidungen).
    * Offen: Für Kommentare.
  * F: Poltext links (deutsch), also was auf der linken Seite der Skala zu lesen ist.
  * G: Poltext rechts (deutsch), also was auf der rechten Seite der Skala zu lesen ist.
  * H: Poltext links (englisch)
  * I: Poltext rechts (englisch)
  * J: Was ist das Positive, also das, was wir erreichen wollen? Bei den meisten Fragen (insbesondere _trifft zu_-Fragen) kann dies leer gelassen werden (aktuell ist hier nur bei SingleGraph- und einigen Skala-Fragen etwas einzutragen). Bei Fragen, deren Skala von _viel zu niedrig_ bis _viel zu hoch_ reicht, ist das Positive die Mitte, deshalb muss hier ein ``C`` eingetragen werden (für center). Nicht bewertete Fragen (bspw. nach dem Arbeitsaufwand) müssen hier ein ``N`` (für neutral) stehen haben.
  * K: Diese Spalte einfach ignorieren (ich habe keine Ahnung, was sie tut, lässt man sie leer, funktioniert es).
  * L: Range = Anzahl der Antwortmöglichkeiten
  * M und folgende Spalten: Single\_de\_i ist der i-te deutsche Antworttext der Frage; Single\_en\_i ist der i-te englische Antworttext der Frage.
3. Die _meta.csv_-Datei muss nun mit dem Programm Mousepad oder TeXstudio geöffnet werden und die letzte Leerzeile entfernt werden (die meisten anderen Programme können das tatsächlich nicht bzw. fügen immer wieder eine Leerzeile hinten an).
4. Nun öffnet man ein Terminal in …/VUKL/db und tippt ``./sqlitestudio-2.1.5.bin``, was die Datenbank öffnet (wieder ist es empfehlenswert, eine Sicherheitskopie zu haben). Hier muss man nun die Tabelle _meta_ anklicken und dann oben unter _Tabelle_ die Option _Erase table data_ auswählen. Dies löscht alle Daten in dieser Tabelle. Ebenfalls unter _Tabelle_ oben wählt man nun _Import data to a table_ aus. In dem sich öffnenden Feld klickt man auf _Konfigurieren_ und wählt als Inputfile _meta.csv_ aus. Nun möchte man alle Optionen angezeigt bekommen und kreuzt die Optionen _Treat first row as column names_, _Expect Microsoft format of csv_ und _Convert from encoding_ an. Bei letzterer wählt man _utf-8_ im Feld darunter. Des Weiteren wählt man als Spalten Trennzeichen _\t tab_. Nun klickt man auf _OK_ und wählt als Datenbank _vukl.db_ aus. Nachdem man als Tabelle _Existing_ angeklickt hat, wählt man die Option _meta_.

Nachdem dies passiert ist, exportiert man Daten aus dem EvaSys und tut so, als ob man sie normal einVUKLn möchte (wie unter _Ablauf_ beschrieben). Wenn nach der Tabelle für den neuen Fragebogen gefragt wird, gibt man einfach den Titel der neuen Tabelle ein. Da diese Tabelle noch überhaupt nicht in der Datenbank existiert und dementsprechend nicht in der Liste auftaucht, wird diese Tabelle nun angelegt. Um die Daten tatsächlich in der Datenbank zu haben, ist ein erneutes EinVUKLn notwendig.

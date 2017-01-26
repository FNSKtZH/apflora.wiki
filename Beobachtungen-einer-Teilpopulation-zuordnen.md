Bei den wichtigsten Artförderprogrammen werden gemeldete Beobachtungen beurteilt. Sie werden entweder verworfen ("nicht zuordnen") oder einer Teilpopulation zugeordnet.

Verworfen werden Beobachtungen in der Regel, wenn:
- sie nicht (genau genug) lokalisiert werden können oder
- die Artbestimmung (zu) unsicher ist

## Inhalt ##
* <a href="#sowirdsgemacht">1. So wird's gemacht</a>
* <a href="#vfb">2. Verfügbare Beobachtungen</a>
* <a href="#datenstruktur">3. Datenstruktur</a>
* <a href="#neuere-beobachtungen-aus-evab-bereitstellen">4. Neuere Beobachtungen aus EvAB bereitstellen</a>
* <a href="#neuere-beobachtungen-der-info-flora-bereitstellen">5. Neuere Beobachtungen der Info Flora bereitstellen</a>

<a name="sowirdsgemacht"></a>
### 1. So wird's gemacht:
Im Formular:

1. Artförderprogramm wählen
2. Im Strukturbaum eine nicht beurteilte Beobachtung wählen
3. Im Formular bei "Einer Teilpopulation zuordnen" die gewünschte wählen

oder in CH-Karten [siehe Anleitung](https://github.com/FNSKtZH/apflora/wiki/Beobachtungen-auf-CH-Karten-einer-Teilpopulation-zuordnen):

1. Im Strukturbaum rechte Maustaste auf die gewünschte Teilpopulation > "auf CH-Karten Beobachtungen zuordnen"
2. Beobachtung auf die Teilpopulation ziehen

oder im Strukturbaum:

1. Artförderprogramm wählen
2. Im Strukturbaum die gewünschte Beobachtung zu den Beobachtungen der gewünschten Teilpopulation ziehen (drag and drop). Nachtrag: Drag and drop wurde ausgeschaltet, weil im externen Modul ein Fehler steckte, der das Speichern verhindern konnte. Stattdessen kann man mit dem Menu ausschneiden und einfügen

oder auf Google-Karten:

1. Luftbild mit Teilpopulationen und nicht beurteilten Beobachtungen öffnen (im Strukturbaum mit der rechten Maustaste auf "nicht beurteilte Beobachtungen" klicken)
2. Beobachtungen mit der Maus auf Teilpopulationen ziehen

<a name="vfb"></a>
### 2. Verfügbare Beobachtungen

Im März 2016 wurden zuletzt alle Beobachtungen der [Info Spezies](http://www.infoflora.ch/de/allgemeines/info-species.html) und der Fachstelle Naturschutz für den Kanton Zürich integriert.

<a name="datenstruktur"></a>
### 3. Datenstruktur

**3.1 Original-Beobachtungen nach Herkunft separat gespeichert**

Beobachtungen von Info Spezies ("beob_infospezies") und EvAB ("beob_evab") werden getrennt gespeichert.
EvAB-Beobachtungen in der Struktur, in der sie von EvabGeoDB_Master.mdb an die nationalen Zentren exportiert werden (Abfrage "vExportZDSF"). Die Daten von Info Spezies in der Struktur, die von der FNS (Andreas Baumann) aufbereitet wurde. 

Zweck: 
* Die Beobachtungen können einfach mit aktuelleren ersetzt werden
* Es ist rasch ersichtlich, wenn an der Datenstruktur etwas geändert hat
* Bei Bedarf können zusätzlich auch Beobachtungen aus einer einzelnen EvAB-DB angefügt werden

**3.2 Beobachtungen werden "bereitgestellt"**

Dabei werden grundlegende Felder aus Info Spezies und EvAB in der Tabelle "beob_bereitgestellt" vereinigt. Benötigte Felder:
* NO_NOTE (indiziert) (nur in der alten Version von apflora benutzt)
* NO_NOTE_PROJET (= ID aus EvAB) (indiziert) (nur in der alten Version von apflora benutzt)
* BeobId (= ID aus EvAB oder Info Spezies, in Text umgewandelt, indiziert)
* QuelleId (1 für EvAB, 2 für Info Spezies)
* NO_ISFS (indiziert)
* Datum (indiziert)
* Autor

Zweck:
* Mit dieser Tabelle werden die Darstellungen der Beobachtungen im Strukturbaum aufgebaut (bei: Teilpopulationen, nicht beurteilte, nicht zuzuordnende)
* Da nur die Daten der für die Anzeige in einer Liste benötigten Felder enthalten sind, ist die Tabelle viel kleiner und die Arbeitsgeschwindigkeit entsprechend höher
* Die Felder Autor und Datum sind schon aus mehreren Originalfeldern zusammengesetzt, d.h. sie müssen nicht bei jeder Abfrage zusammengesetzt werden
* Einfaches Arbeiten, da die Beobachtungen von EvAB und von Info Spezies in einer Liste enthalten sind

Um die Darstellung im Formular aufzubauen (wo alle Infos angezeigt werden sollen), wird dann direkt auf die Originaldaten in "beob_infospezies" und "beob_evab" zugegriffen.

**3.3 Infos der ApFloraDb zu Beobachtungen werden in einer eigenen Tabelle gespeichert** und zwar in der Tabelle "beobzuordnung".

Zweck: 
* Werden die Originaltabellen "beob_infospezies" und "beob_evab" aktualisiert, können sie einfach ersetzt werden, da die Arbeit der ApFlora in der Tabelle "beobzuordnung" steckt

Struktur von "beobzuordnung":
* NO_NOTE (indiziert, ID aus Info Spezies oder ID aus EvAB)
* TPopId: dieser Teilpopulation wurde die Beobachtung zugeordnet (indiziert)
* BeobNichtZuordnen: Ja oder nein. Wird ja gesetzt, wenn eine Beobachtung keiner Teilpopulation zugeordnet werden kann. Sollte im Bemerkungsfeld begründet werden. In der Regel ist die Artbestimmung zweifelhaft. Oder die Beobachtung ist nicht (genau genug) lokalisierbar
* BeobBemerkungen: Bemerkungen zur Zuordnung
* MutWer, MutWann: Dokumentiert die letzte Änderung

**3.4 Nicht bearbeitete Originaldaten liegen in separater Datenbank**

Beobachtungen von Info Spezies ("beob_infospezies") und EvAB ("beob_evab") sowie die bereitgestellten Daten ("beob_bereitgestellt") liegen in der Datenbank "apflora_beob". Alle Daten von AP Flora selbst liegen in der Datenbank "apflora".

Zweck: 
* Klare Trennung der Daten nach Zuständigkeit
* Kleinere, einfachere und schnellere Datensicherung bzw. -wiederherstellung, da die Beobachtungen nicht mit gesichert werden müssen (da es sich um hunderttausende Datensätze handelt, würde das die Sicherungsdateien massiv aufblähen)

<a name="neuere-beobachtungen-aus-evab-bereitstellen"></a>
### 4. Neuere Beobachtungen aus EvAB bereitstellen

Beobachtungen aus [EvAB-GeoDB's](http://www.aln.zh.ch/internet/baudirektion/aln/de/naturschutz/naturschutzdaten/tools/evab.html#a-content) können mit [dieser Access-Anwendung](https://github.com/FNSKtZH/apflora/raw/master/Access/beob_aus_evab.accdb) in der ApFloraDb bereitgestellt werden.

<a name="neuere-beobachtungen-der-info-flora-bereitstellen"></a>
### 5. Neuere Beobachtungen der Info Flora bereitstellen

geht so:

1. aus der neuen "beob_infospezies" noch in Access alle von der FNS stammenden (und daher im EvAB-Master enthaltenen) Beobachtungen löschen:<br>
    ```DELETE FROM beob_infospezies WHERE ZH_GUID is not null```
    
1. Neue und alte Beobachtungen vergleichen: Gibt es alte, die in den neuen nicht mehr vorkommen? Wenn ja: Wieso? Es kann z.B. sein, dass Beobachtungen im Umfeld des Kt. Zürich bei einer Lieferung nicht mit geliefert wurden! Müssen diese alten behalten werden? Wurden solche Beobachtungen schon Teilpopulationen zugewiesen oder verworfen? Falls ja: Diese Beobachtungen in separate Tabelle auslagern und nach dem Import wieder anfügen

1. "beob_evab" vorbereiten: Mithilfe der in EvAB enthaltenen View "vExportZDSF" wird die Tabelle erstellt, die importiert wird. Wichtig: Dabei im GUID (NO_NOTE_PROJET) die von Access gesetzten geschweiften Klammern entfernen, z.B. in der Tabellenerstellungsabfrage mit: ```NO_NOTE_PROJET: Teil([NO_NOTE_PROJET];2;36)```

1. Es empfiehlt sich auch, die Beobachtungen aus dem Projekt der AP Flora NICHT zu importieren (bisher sind die offenbar noch nicht enthalten?)

1. Dann werden auf dem Webserver in MySql die neuen in die zuvor geleerte Tabellen "beob_infospezies" und "beob_evab" geladen. Am einfachsten wird das Programm [MS Access To MySQL](http://www.bullzip.com/products/a2m/info.php) benutzt. Bei den Feldern "NO_NOTE" bzw. "NO_NOTE_PROJET" Indizes erstellen. Sollte sich eines der oben aufgelisteten Felder (plus die Koordinatenfelder) verändert haben, muss die Anwendung im Code angepasst werden. Haben sich andere Felder verändert bzw. sind welche dazugekommen oder nicht mehr vorhanden, so macht das nichts (dazu wird das Formular dynamisch aus den vorhandenen Feldern aufgebaut)

1. Danach werden für alle Arten, denen Beobachtungen zugeordnet wurden, die entsprechenden Daten in "beob_bereitgestellt" bereitgestellt (sql [hier](https://github.com/barbalex/apflora/blob/master/sql/Beobachtungen_aktualisieren.sql))
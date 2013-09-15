Das ist noch nicht (ganz) so implementiert und dient momentan der Planung, langfristig der Dokumentation.

***
In ApFloraDb sollen bei den wichtigsten Förderarten vorhandene Beobachtungen ausgewertet werden. Sie werden verifiziert und entweder verworfen oder einer Teilpopulation zugeordnet. Die Beobachtungsdaten stammen von Info Spezies und von der FNS (EvAB).

**Original-Beobachtungen separat gespeichert**

Beobachtungen von Info Spezies ("tblBeobInfoSpezies") und EvAB ("tblBeobEvab") werden getrennt gespeichert.
EvAB-Beobachtungen in der Struktur, in der sie von EvabGeoDB_Master.mdb an die nationalen Zentren exportiert werden (Abfrage "vExportZDSF"). Die Daten von Info Spezies in der Struktur, die von der FNS (Andreas Baumann) aufbereitet wurde. 

Zweck: 
* Beobachtungen können einfach mit aktuelleren ersetzt werden
* Es ist rasch ersichtlich, wenn an der Datenstruktur etwas geändert hat
* Bei Bedarf können zusätzlich auch Beobachtungen aus einer einzelnen EvAB-DB angefügt werden

**Beobachtungen einer Art können "bereitgestellt" werden**

Dabei werden grundlegende Felder aus Info Spezies und EvAB in einer anderen Tabelle ("tblBeobBereitgestellt") vereinigt. Benötigte Felder:
* NO_NOTE (indiziert)
* NO_NOTE_PROJET (= ID aus EvAB) (indiziert)
* NO_ISFS (indiziert)
* Datum (indiziert)
* Autor

Zweck:
* Mit dieser Tabelle werden die Darstellungen der Beobachtungen im Strukturbaum aufgebaut (bei: Teilpopulationen, nicht zugeordnete, verworfene bzw. nicht zuordbare)
* Da nur die Daten der bearbeiteten Arten enthalten sind, und darin nur die für die Anzeige in einer Liste benötigten Felder, ist die Tabelle um Grössenordnungen kleiner (ca. Faktor 100!) und die Arbeitsgeschwindigkeit entsprechend höher
* Einfaches Arbeiten, da die Beobachtungen von EvAB und von Info Spezies in einer Liste enthalten sind

Um die Darstellung im Formular aufzubauen (wo alle Infos angezeigt werden sollen), wird dann direkt auf die Originaldaten in "tblBeobInfoSpezies" und "tblBeobEvab" zugegriffen.

**Infos der ApFloraDb zu Beobachtungen werden in einer eigenen Tabelle gespeichert**

Und zwar in derselben Datenbank, wie die übrigen Daten der ApFlora ("alexande_apflora"), in der Tabelle "tblBeobZuordnung". Die Original-Beobachtungen und deren vereinigten Exporte hingegen liegen in einer separaten Datenbank ("alexande_beob").

Zweck: 
* Klare Trennung der Daten nach Zuständigkeit
* Kleinere, einfache und schnelle Datensicherungen
* Werden die Originaltabellen "tblBeobInfoSpezies" und "tblBeobEvab" aktualisiert, können sie einfach ersetzt werden, da die Arbeit der ApFlora in der Tabelle "tblBeobZuordnung" steckt

Struktur von tblBeobZuordnung:
* NO_NOTE (indiziert)
* NO_NOTE_PROJET (= ID aus EvAB) (indiziert)
* TPopId: dieser Teilpopulation wurde die Beobachtung zugeordnet (indiziert)
* NichtZuordnen: Ja oder nein. Wird ja gesetzt, wenn eine Beobachtung keiner Teilpopulation zugeordnet werden kann. Sollte im Bemerkungsfeld begründet werden. In der Regel ist die Artbestimmung zweifelhaft. Oder die Beobachtung ist nicht (genau genug) lokalisierbar
* Bemerkungen: Bemerkungen zur Zuordnung
* MutWer, MutWann: Dokumentiert die letzte Änderung

**Neuere Beobachtungen bereitstellen** geht so:

1. aus der neuen "tblBeobInfoSpezies" noch in Access alle von der FNS stammenden (und daher im EvAB-Master enthaltenen) Beobachtungen löschen: "DELETE FROM `tblBeobInfoSpezies` WHERE `ZH_GUID` is not null"
1. Neue und alte Beobachtungen vergleichen: Gibt es alte, die in den neuen nicht mehr vorkommen? Wenn ja: Wieso? Es kann z.B. sein, dass Beobachtungen im Umfeld des Kt. Zürich bei einer Lieferung nicht mit geliefert wurden! Müssen diese alten behalten werden? Wurden solche Beobachtungen schon Teilpopulationen zugewiesen oder verworfen? Falls ja: Diese Beobachtungen in separate Tabelle auslagern und nach dem Import wieder anfügen
1. "tblBeobEvab" vorbereiten: Mithilfe der in EvAB enthaltene View "vExportZDSF" wird die Tabelle erstellt, die importiert wird. Wichtig: Dabei im GUID (NO_NOTE_PROJET) die von Access gesetzten geschweiften Klammern entfernen, z.B. in der Tabellenerstellungsabfrage mit: "NO_NOTE_PROJET: Teil([NO_NOTE_PROJET];2;36)".
1. Dann werden auf dem Webserver in MySql die neuen in die zuvor geleerte Tabellen "tblBeobInfoSpezies" und "tblBeobEvab" geladen. Am einfachsten wird das Programm [MS Access To MySQL](http://www.bullzip.com/products/a2m/info.php) von Access in die MySql-Datenbank genutzt. Bei den Feldern "NO_NOTE" bzw. "NO_NOTE_PROJET" Indizes erstellen. Sollte sich eines der oben aufgelisteten Felder (plus die Koordinatenfelder) verändert haben, muss die Anwendung im Code angepasst werden. Haben sich andere Felder verändert bzw. sind welche dazugekommen oder nicht mehr vorhanden, so macht das nichts (dazu wird das Formular dynamisch aus den vorhandenen Feldern aufgebaut)
1. Danach werden für alle Arten, denen Beobachtungen zugeordnet wurden, die entsprechenden Daten in "tblBeobBereitgestellt" importiert bzw. bereitgestellt
Das ist noch nicht (ganz) so implementiert und dient momentan der Planung, langfristig der Dokumentation.

***


**Original-Beobachtungen sind in eigener Tabelle**

Info Spezies ("tblBeobInfoSpezies") und EvAB ("tblBeobEvab") getrennt.
EvAB-Beobachtungen sind in der Struktur enthalten, in dem sie von der EvabGeoDB_Master.mdb an die nationalen Zentren exportiert werden (vExportZDSF). Die Daten von Info Spezies sind in der Struktur, die von der FNS (Andreas Baumann) aufbereitet wurde. Am Einfachsten werden die Daten mit dem Programm [MS Access To MySQL](http://www.bullzip.com/products/a2m/info.php) direkt von Access aus in die MySql-Datenbank übertragen.

Zweck: 
* Beobachtungen können einfach mit aktuelleren ersetzt werden
* Dabei ist klar ersichtlich, wenn an der Struktur etwas geändert hat

**Beobachtungen einer Art können aus der Anwendung heraus pro Art "importiert" werden**

Dabei werden grundlegende Felder aus Info Spezies und EvAB in einer anderen Tabelle ("tblBeobImportiert") vereinigt. Benötigte Felder:
* NO_NOTE
* IdEvab
* NO_ISFS
* Jahr
* Datum
* Autor

Hoffentlich müssen nicht alle Felder kopiert werden - entscheidend ist, wie effizient ein einzelner Datensatz aus den riesengrossen Tabellen "tblBeobInfoSpezies" und "tblBeobEvab" geholt werden kann.

Zweck: 
* Da nur die Daten der bearbeiteten Arten enthalten sind, ist die Tabelle viel kleiner (ca. Faktor 25!) und die Arbeitsgeschwindigkeit beim Anzeigen und Zuweisen höher
* Einfaches Arbeiten mit Beobachtungen, da sie alle in einer Liste enthalten sind und nicht während der Arbeit mittels Union-Abfragen vereinigt werden müssen

**Infos der ApFloraDb zu Beobachtungen werden in einer eigenen Tabelle gespeichert**

Und zwar in derselben Datenbank, wie die übrigen Daten der ApFlora, in der Tabelle "tblBeob". Die Original-Beobachtungen und deren vereinigte Exporte hingegen liegen in einer separaten Datenbank.

Zweck: 
* Klare Trennung der Daten nach Zuständigkeit
* Kleinere, einfache und schnelle Datensicherungen

Struktur von tblBeob:
* BeobId: NO_NOTE oder IdEvab
* Herkunft: "Info Flora" oder "EvAB"
* TPopId: dieser Teilpopulation wurde die Beobachtung zugeordnet
* Verif: verifiziert (ja oder nein). Ja heisst: Beobachtung wurde nicht verworfen
* VerifBem: Bemerkungen zur Verifikation
* Artwert (rein informativ)
* MutWer, MutWann: Dokumentiert die letzte Änderung

**Neuere Beobachtungen bereitstellen** geht so:

1. Zuerst sind neue und alte zu vergleichen: Gibt es alte, die in den neuen nicht mehr vorkommen? Wenn ja: Wieso? Es kann z.B. sein, dass Beobachtungen im Umfeld des Kt. Zürich bei einer Lieferung nicht mit geliefert wurden! Müssen diese alten behalten werden? Wurden solche Beobachtungen schon Teilpopulationen zugewiesen oder verworfen? Falls ja: Diese Beobachtungen in separate Tabelle auslagern und nach dem Import wieder anfügen.
1. Dann werden die neuen in die zuvor geleerte Tabelle geladen.
1. Danach werden für alle Arten, die in ApFloraDb enthalten sind, die Infos in "tblBeobImportiert" importiert.
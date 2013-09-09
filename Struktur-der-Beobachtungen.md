Das ist noch nicht (ganz) so implementiert und dient momentan der Planung, langfristig der Dokumentation.

***


Original-Beobachtungen sind in eigener Tabelle.
Info Spezies und EvAB getrennt.
EvAB-Beobachtungen sind ungefähr in der Struktur enthalten, in dem sie an die nationalen Zentren geliefert werden.

Zweck: 
* Beobachtungen können einfach mit aktuelleren ersetzt werden
* Dabei ist klar ersichtlich, wenn an der Struktur etwas geändert hat

Beobachtungen einer Art können aus der Anwendung heraus "importiert" werden.
Dabei werden grundlegende Felder aus Info Spezies und EvAB in einer anderen Tabelle vereinigt.

Zweck: 
* Da nur die Daten der bearbeiteten Arten enthalten sind, ist die Tabelle viel kleiner (ca. Faktor 25!) und die Arbeitsgeschwindigkeit höher
* Einfaches Arbeiten mit Beobachtungen, da sie alle in einer Liste enthalten sind und nicht während dem Arbeiten mittels Union-Abfragen vereinigt werden müssen

Infos der ApFloraDb zu Beobachtungen werden in einer eigenen Tabelle gespeichert ("tblBeob"). Und zwar in derselben Datenbank, wie die übrigen Daten der ApFlora. Die Original-Beobachtungen und deren vereinigte Exporte hingegen liegen in einer separaten Datenbank.

Zweck: 
* Klare Trennung der Daten nach Zuständigkeit
* Kleinere, einfache und schnelle Datensicherungen

Struktur von tblBeob:
* BeobId: NO_NOTE oder IdEvab
* Herkunft: "Info Flora" oder "EvAB"
* Verif: verifiziert (ja oder nein). Ja heisst: Beobachtung wurde nicht verworfen
* VerifBem: Bemerkungen zur Verifikation
* Artwert (rein informativ)
* MutWer, MutWann: Dokumentiert die letzte Änderung

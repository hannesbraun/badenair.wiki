Mastertestplan
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Mastertestplan** | Julia Merettig |
| **Erstellt am**                 | 14.01.2020                        |
| **Zuletzt geändert**            | 23.01.2020                         |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Mastertestplan.md                     |
### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 14.01.2020 | Julia Merettig | Ersterstellung                                             |
| 0.2     | 23.01.2020 | Julia Merettig | Erste Inhalte                                             |


### Einleitung
Das Dokument analysiert auf Basis der Risikoanalyse Art und Umfang des benötigten Testens. Aufgrund der im Dokument Risikoanalyse festgelegten technischen Produktrisikofaktoren werden verschiedene Testvorgehensweisen erarbeitet und aufgeführt. Dieses Vorgehen soll die Risiken minimieren und einen Leitfaden für die spätere Testphase bieten.

### Produktrisiken
Das Kapitel beschäftigt sich mit den in ermittelten Produktrisiken der Risikoanalyse. Auf jeden Punkt wird einzeln eingegangen. Begonnen wird mit einer kurzen Übersicht über die ermittelten Risiken, woraus Schlüsse für den Testvorgang gezogen werden.
#### Tec-01
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-01 |
| **Beschreibung** | Unberechtigter Zugang zum System |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Passwortvorgaben und Sicherheitsstandards einhalten |
##### Testvorgehen
Erstellung eines entsprechenden Unittests, sowie wiederholtes manuelles Testen.

#### Tec-02
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-02 |
| **Beschreibung** | Flugzeuge können falsch eingetragen werden (werden bei Anschaffung nicht hinzugefügt/ Bei Abschaffung nicht entfernt) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Wiederholtes manuelles Testen.
Testumfang: 

#### Tec-03
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-03 |
| **Beschreibung** | Flugstunden werden falsch eingetragen |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Wiederholtes manuelles Testen.

#### Tec-04
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-04 |
| **Beschreibung** | Pilot trägt seine Daten falsch ein (Start/Landung) |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Wiederholtes manuelles Testen.

#### Tec-05
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-05 |
| **Beschreibung** | Zustand des Flugzeuges wird falsch eingetragen (Wartung) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Wiederholtes manuelles Testen.

#### Tec-06
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-06 |
| **Beschreibung** | Unmöglicher Lösungsvorschlag bei Krisenfall |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss die Möglichkeit haben den Vorschalg abzulehnen |
##### Testvorgehen
Wiederholtes manuelles Testen.

#### Tec-07
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-07 |
| **Beschreibung** | Planung der Flugstrecken geht schief (Überbenutzung eines Flugzeuges) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss manuell planen |
##### Testvorgehen
Wiederholtes manuelles Testen.

#### Tec-08
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-08 |
| **Beschreibung** | Algorithmus weist dem Flugzeug einen nicht erreichbaren Flugplatz zu |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss manuell planen |
##### Testvorgehen
Entsprechende Unit Tests.

#### Tec-09
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-09 |
| **Beschreibung** | Maßnahmen des Flugleiters werden nicht in den Flugplan übernommen |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss die Piloten direkt informieren (über Telefon) |
##### Testvorgehen
Manuelles Testen

#### Tec-10
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-10 |
| **Beschreibung** | Personal ist nicht richtig im System eingetragen (Neueinstellung/Entlassung) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Manuelles Testen.

#### Tec-11
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-11 |
| **Beschreibung** | Urlaubswünsche werden vom System zur Urlaubsplanung nicht registriert |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Die Urlaubwünsche müssen der Personalabteilung per E-Mail mitgeteilt werden |
##### Testvorgehen
Manuelles Testen un Integrationstests von Urlaubsplanung bis Urlaubsbewilligung.


### Übersicht
|Nummer   	|Manuelles Testen|Unit Test|Integrationstest|Stresstest|
|---		|:-:	|:-:	|:-:	|:-:	|
|Tec-01   	|X   	|X   	|   	|   	|
|Tec-02   	|X   	|   	|   	|   	|
|Tec-03   	|X   	|   	|   	|   	|
|Tec-04   	|X   	|   	|   	|   	|
|Tec-05   	|X   	|   	|   	|   	|
|Tec-06   	|X   	|   	|   	|   	|
|Tec-07   	|X   	|   	|   	|   	|
|Tec-08   	|   	|X   	|   	|   	|
|Tec-09   	|X   	|   	|   	|   	|
|Tec-10   	|X   	|   	|   	|   	|
|Tec-11   	|X   	|   	|X   	|   	|
|Tec-12   	|   	|   	|   	|   	|
|Tec-13   	|   	|   	|   	|   	|
|Tec-14   	|   	|   	|   	|   	|
|Tec-15   	|   	|   	|   	|   	|
|Tec-16   	|   	|   	|   	|   	|
|Tec-17   	|   	|   	|   	|   	|
|Tec-18   	|   	|   	|   	|   	|
|Tec-19   	|   	|   	|   	|   	|
|Tec-20   	|   	|   	|   	|   	|


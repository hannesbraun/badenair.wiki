Mastertestplan
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Mastertestplan** | Julia Merettig |
| **Erstellt am**                 | 14.01.2020                        |
| **Zuletzt geändert**            | 10.03.2020                         |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Mastertestplan.md                     |
### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 14.01.2020 | Julia Merettig | Ersterstellung                                             |
| 0.2     | 23.01.2020 | Julia Merettig | Erste Inhalte                                             |
| 0.3     | 26.01.2020 | Julia Merettig | Inhalte hinzugefügt                                             |
| 0.4     | 28.01.2020 | Julia Merettig | Inhalte hinzugefügt                                             |
| 0.5     | 30.01.2020 | Julia Merettig | Inhalte hinzugefügt                                             |
| 0.6     | 12.02.2020 | Julia Merettig | Inhalte erweitert                                             |
| 0.7     | 16.02.2020 | Julia Merettig | Inhalte erweitert                                             |
| 0.8     | 21.02.2020 | Julia Merettig | Inhalte erweitert, Umbenennung "manuelles Testen" in "Systemtests"                                             |
| 1.0     | 10.03.2020 | Julia Merettig | Inhalte hinzugefügt, insbesondere Integrationstests betreffend |


### Einleitung
Das Dokument analysiert auf Basis der Risikoanalyse Art und Umfang des benötigten Testens. Aufgrund der im Dokument Risikoanalyse festgelegten technischen Produktrisikofaktoren werden verschiedene Testvorgehensweisen erarbeitet und aufgeführt. Dieses Vorgehen soll die Risiken minimieren und einen Leitfaden für die spätere Testphase bieten.

### Produktrisiken
Das Kapitel beschäftigt sich mit den in ermittelten Produktrisiken der Risikoanalyse. Auf jeden Punkt wird einzeln eingegangen. Begonnen wird mit einer kurzen Übersicht über die ermittelten Risiken, woraus Schlüsse für den Testvorgang gezogen werden.
Es wird ein Wert zwischen 0 (kein Testumfang) bis 6 (hoher Testumfang) für den Testumfang ermittelt, der als Leitfaden gelten soll.
#### Tec-01
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-01 |
| **Beschreibung** | Unberechtigter Zugang zum System |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Passwortvorgaben und Sicherheitsstandards einhalten |
##### Testvorgehen
Unberechtigter Zugriff auf das System bietet eine Sicherheitsgefahr für die Daten der Kunden und mitarbeiter, sowie für den Ablauf des Flugbetriebs. Daher werden mindestens zwei unterschiedliche Testverfahren angewandt:
Erstellung eines entsprechenden Unittests, sowie wiederholtes durchführen von Systemtests.

Testumfang: 4

#### Tec-02
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-02 |
| **Beschreibung** | Flugzeuge können falsch eingetragen werden (werden bei Anschaffung nicht hinzugefügt/ Bei Abschaffung nicht entfernt) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Menschliches Versagen, dass nicht durch intelligenz des Systems behoben werden kann. Es können ausschließlich die Mittel zur Behebung dieses Versagens getestet werden:
Wiederholtes durchführen von Systemtests.

Testumfang: 2

#### Tec-03
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-03 |
| **Beschreibung** | Flugstunden werden falsch eingetragen |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Menschliches Versagen, dass nicht durch intelligenz des Systems behoben werden kann. Es können ausschließlich die Mittel zur Behebung dieses Versagens getestet werden:
Wiederholtes durchführen von Systemtests.

Testumfang: 2

#### Tec-04
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-04 |
| **Beschreibung** | Pilot trägt seine Daten falsch ein (Start/Landung) |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Menschliches Versagen, dass nicht durch intelligenz des Systems behoben werden kann. Es können ausschließlich die Mittel zur Behebung dieses Versagens getestet werden:
Wiederholtes durchführen von Systemtests.

Testumfang: 2

#### Tec-05
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-05 |
| **Beschreibung** | Zustand des Flugzeuges wird falsch eingetragen (Wartung) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Menschliches Versagen, dass nicht durch intelligenz des Systems behoben werden kann. Es können ausschließlich die Mittel zur Behebung dieses Versagens getestet werden:
Wiederholtes durchführen von Systemtests.

Testumfang: 2

#### Tec-06
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-06 |
| **Beschreibung** | Unmöglicher Lösungsvorschlag bei Krisenfall |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Flugleiter muss die Möglichkeit haben den Vorschalg abzulehnen |
##### Testvorgehen
Da das System nie alle Faktoren einbeziehen kann, muss der Benutzer die Möglichkeit haben, falsche Vorgehen abzulehnen. Diese Funktion kann getestet werden:
Wiederholtes durchführen von Systemtests.

Testumfang: 2

#### Tec-07
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-07 |
| **Beschreibung** | Planung der Flugstrecken geht schief (Überbenutzung eines Flugzeuges) |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss manuell planen |
##### Testvorgehen
Die Überbenutzung eines Flugzeuges kann zu Risiken führen, die verhindert werden müssen. Das Testen muss wiederholt durch Systemtests vorgenommen werden.

Testumfang: 3

#### Tec-08
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-08 |
| **Beschreibung** | Algorithmus weist dem Flugzeug einen nicht erreichbaren Flugplatz zu |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss manuell planen |
##### Testvorgehen
Durch korrekte Implementierung des Algorithmus' kann dieses Risiko vermieden werden. Daher wird anhand von entsprechenden Unit Tests der Algorithmus getestet.

Testumfang: 2

#### Tec-09
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-09 |
| **Beschreibung** | Maßnahmen des Flugleiters werden nicht in den Flugplan übernommen |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Flugleiter muss die Piloten direkt informieren (über Telefon) |
##### Testvorgehen
Fehler in der Kommunikation können weitreichende Folgen haben. Daher gilt es, dieses Risiko durch Systemtests zu minimieren.

Testumfang: 3

#### Tec-10
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-10 |
| **Beschreibung** | Personal ist nicht richtig im System eingetragen (Neueinstellung/Entlassung) |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Möglichkeit einbauen diese Informationen zu bearbeiten |
##### Testvorgehen
Kein sicherheitskritisches Risiko sollte mit Systemtests minimiert werden.

Testumfang: 1

#### Tec-11
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-11 |
| **Beschreibung** | Urlaubswünsche werden vom System zur Urlaubsplanung nicht registriert |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Die Urlaubwünsche müssen der Personalabteilung per E-Mail mitgeteilt werden |
##### Testvorgehen
Kein sicherheitskritisches Risiko. Zudem, da Mitarbeiter auf Bewilligung des Urlaubs warten müssen, wird solch ein Fehler entdeckt werden. Es handelt sich ausschließlich um ein Problem für reibungslosen Ablauf.
Das Risiko soll über System- und Integrationstests von Urlaubsplanung bis Urlaubsbewilligung minimiert werden.

Testumfang: 3

#### Tec-12
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-12 |
| **Beschreibung** | System zur Urlaubsplanung erlaubt unmögliche Urlaubswünsche |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Schichtplan wird von Personalabteilung geprüft und wird bei Bedarf abgeändert |
##### Testvorgehen
Da unmögliche Urlaubswünsche von der zu bewilligenden Instanz ohnehin abgelehnt werden, entsteht hier kein sicherheitskritisches Risiko. Testverfahren:
Systemtests.

Testumfang: 1

#### Tec-13
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-13 |
| **Beschreibung** | Schichten werden vom System unter/überbesetzt |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Schichtplan wird von Personalabteilung geprüft und wird bei Bedarf abgeändert |
##### Testvorgehen
Das Risiko kann zu Schwierigkeiten vor Ort führen.
Integrationstests der gesamten Schichtplanerstellung und Systemtests.

Testumfang: 3

#### Tec-14
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-14 |
| **Beschreibung** | Benachrichtigungen einer Flugänderung kommen bei den Fluggästen nicht an |
| **Risiko** | 4 |
| **Behandlung und Kontrolle** | Fluggäste müssen über andere Wege (z.B. Lautsprecherdurchsagen) informiert werden |
##### Testvorgehen
Das Erreichen des Fluges ist elementar für die Fluggäste, daher sicherheitskritisches Risiko.
Getestet wird über:
Integrationstests und Stresstest bei Simulation einer Krisensituation von mehreren Flugänderungen.

Testumfang: 4

#### Tec-15
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-15 |
| **Beschreibung** | Kunde hat Zugriff auf das System des Personals durch falsche Zuordnung in der Datenbank |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Account des Nutzers wird gelöscht und Schaden durch den Admin behoben |
##### Testvorgehen
Sicherheitskritisch für Daten des Personals, muss unbedingt verhindert werden.
Stresstest bei viel Belastung.

Testumfang: 4

#### Tec-16
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-16 |
| **Beschreibung** | Arbeitszeiten werden falsch eingetragen |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Die Personalabteilung muss die Möglichkeit haben dies zu korrigieren |
##### Testvorgehen
Menschliches Versagen/Unehrlichkeit, kann durch Testen nicht behoben oder eingeschränkt werden.

Testumfang: 0

#### Tec-17
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-17 |
| **Beschreibung** | Piloten geben den Start/Landezeitpunkt des Flugzeuges nicht, bzw. falsch an |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | 10 Minuten nach geplantem Start/Landezeitpunkt wird bei Nichtangabe der Informationen bei dem Piloten direkt nachgefragt |
##### Testvorgehen
Menschliches Versagen, kann durch Testen nicht behoben oder eingeschränkt werden.

Testumfang: 0

#### Tec-18
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-18 |
| **Beschreibung** | Visuelles Bild des Flugleiters repräsentiert die falsche Situation |
| **Risiko** | 6 |
| **Behandlung und Kontrolle** | Flugleiter hat die Möglichkeit die Start/Landezeitpunkte der Piloten einzusehen |
##### Testvorgehen
Kann zu ernsthaften und sicherheitskritischen Situationen führen. Risiko muss minimiert werden.
Systemtests.

Testumfang: 3

#### Tec-19
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-19 |
| **Beschreibung** | Kunde kann sich nicht registrieren |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Kunde muss über Telefongespäch Buchung vornehmen |
##### Testvorgehen
Kann Kundenverlust bedeuten, sollte daher verhindert werden.
Stresstest bei Hochbetrieb.

Testumfang: 3

#### Tec-20
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-20 |
| **Beschreibung** | Registrierung des Kunden geht verloren |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Kunde muss sich neu Registrieren |
##### Testvorgehen
Nicht sicherheitskritisch, aber mühsamer Fehler. Risiko minimieren durch:
Integrationstests, Stresstest bei Hochbetrieb.

Testumfang: 3

#### Tec-21
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-21 |
| **Beschreibung** | Die Flugsuche zeigt nicht alle verfügbaren Flüge an |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Admin wird benachrichtigt, falls Flüge ungewöhnlich leer (2 Tage vor Abflug und 20% der Plätze sind gebucht) sind |
##### Testvorgehen
Fehler kann zu finanziellen Einbusen führen. Aber nicht sicherheitskritisch.
Systemtests.

Testumfang: 3

#### Tec-22
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-22 |
| **Beschreibung** | Gepäckstücke werden falsch zugeordnet |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Bodenpersonal muss den Kuden helfen ihr Gepäck wiederzufinden |
##### Testvorgehen
Führt zu Unzufreidenheit des Kunden, sollte vermieden werden, aber nicht sicherheitskritisch.
Systemtests, Integrationstests.

Testumfang: 3

#### Tec-23
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-23 |
| **Beschreibung** | Kunde kann sich registrieren, obwohl dieser unter 18 Jahren alt ist |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Account wird bei Ausweiskontrolle am Flughafen gesperrt |
##### Testvorgehen
Handelt es sich um Falschangaben des Benutzers, kann die Software nicht gegenwirken und die Schuld liegt mein Kunden. Ist es allerdings ein Systemfehler, sollte dieser Fehler weitestgehend ausräumbar sein und durch entsprechende Tests ganz verhindert werden:
Systemtests, Unit Tests, Integrationstest für gesamte Registrierung.

Testumfang: 2

#### Tec-24
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-24 |
| **Beschreibung** | Änderungen der persönlichen Daten eines Kunden werden nicht übernommen |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Kunde muss bei Flughafen anfragen, ob diese die Daten direkt ändern können |
##### Testvorgehen
Nicht-sicherheitskritisch, Risiko sollte allerdings minimiert werden:
Wiederholtes Durchführen von Systemtests, Integrationstests.

Testumfang: 1

#### Tec-25
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-25 |
| **Beschreibung** | Buchungen des Kunden sind nicht einsehbar |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Kunde kann beim Flughafenpersonal nachfragen |
##### Testvorgehen
Nicht-sicherheitskritisch, Risiko sollte allerdings minimiert werden:
Systemtests.

Testumfang: 1

#### Tec-26
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-26 |
| **Beschreibung** | Check-In ist nicht über das Kundenportal möglich |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Account wird bei Ausweiskontrolle am Flughafen gesperrt |
##### Testvorgehen
Nicht sicherheitskritisch, da Check-In auch am Flughafen vorgenommen werden kann, aber ärgerlich für Kunden. Vermeidung durch:
Systemtests.

Testumfang: 2

#### Tec-27
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-27 |
| **Beschreibung** | Suchkriterien werden bei der Suche nicht beachtet |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Kunde muss alle Flüge selbständig durchsuchen |
##### Testvorgehen
Bedeutet Mehraufwand für Kunden, aber nicht-sicherheitskritisch:
Systemtests.

Testumfang: 2

#### Tec-28
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-28 |
| **Beschreibung** | Buchung kann nicht getätigt werden |
| **Risiko** | 2 |
| **Behandlung und Kontrolle** | Buchung muss direkt über den Flughafen getätigt werden |
##### Testvorgehen
Verhindert Ausführen des elementaren Zwecks der Kunden-Anwendung. Fehler sollte unbedingt vermieden werden:
Systemtests, Stresstest.

Testumfang: 4

#### Tec-29
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-29 |
| **Beschreibung** | Flugbuchungen sind auch noch nach 45 Minuten vor Flugbeginn möglich |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Buchungen werden automatisch vom System storniert |
##### Testvorgehen
Nicht sicherheitskritisch.
Systemtests.

Testumfang: 1

#### Tec-30
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-30 |
| **Beschreibung** | Sitzplatzpräferenz wird nicht übernommen |
| **Risiko** | 1 |
| **Behandlung und Kontrolle** | Kunde wird auf anderen Platz gesetzt |
##### Testvorgehen
Nicht sicherheitskritisch, keine elementare Funktion. Sollte trotzdem für Komfort der Kunden verhindert werden:
Systemtests, Integrationstests.

Testumfang: 2

#### Tec-31
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-31 |
| **Beschreibung** | Rechnung wird nicht versendet |
| **Risiko** | 4 |
| **Behandlung und Kontrolle** | Kann auf Nachfrage des Kunden erneuert versendet werden |
##### Testvorgehen
Das Erhalten der Rechnung ist elementar für den Vollzug des Geschäfts. Allerdings ist wiederholte Sendung kein Problem:
Systemtests, Integrationstests.

Testumfang: 3

#### Tec-32
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-32 |
| **Beschreibung** | Check in wird nicht ins System aufgenommen |
| **Risiko** | 4 |
| **Behandlung und Kontrolle** | Check in muss am Flughafen durchgeführt werden |
##### Testvorgehen
Risiko für Kunden zur pünktlichen Erreichung des Flugs. Sollte vermieden werden:
Systemtests, Integrationstests.

Testumfang: 3

#### Tec-33
##### Risiko
| | |
| --- | --- |
| **Nummer** | Tec-33 |
| **Beschreibung** | Tagesplan wird nicht erstellt |
| **Risiko** | 3 |
| **Behandlung und Kontrolle** | Erstellung des Tagesplans muss manuell angestoßen werden |
##### Testvorgehen
Kann zu Verzögerung im gesamten Flugbetrieb führen, sollte vermieden werden:
Systemtests.

Testumfang: 3

### Übersicht
|Nummer   	|Systemtests|Unit Test|Integrationstest|Stresstest|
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
|Tec-12   	|X   	|   	|   	|   	|
|Tec-13   	|X   	|   	|X   	|   	|
|Tec-14   	|   	|   	|X   	|X   	|
|Tec-15   	|   	|   	|   	|X   	|
|Tec-16   	|   	|   	|   	|   	|
|Tec-17   	|   	|   	|   	|   	|
|Tec-18   	|X   	|   	|   	|   	|
|Tec-19   	|   	|   	|   	|X   	|
|Tec-20   	|   	|   	|X   	|X   	|
|Tec-21   	|X   	|   	|   	|   	|
|Tec-22   	|X   	|   	|X   	|   	|
|Tec-23   	|X   	|X   	|X   	|   	|
|Tec-24   	|X   	|   	|X   	|   	|
|Tec-25   	|X   	|   	|   	|   	|
|Tec-26   	|X   	|   	|   	|   	|
|Tec-27   	|X   	|   	|   	|   	|
|Tec-28   	|X   	|   	|   	|X  	|
|Tec-29   	|X   	|   	|   	|   	|
|Tec-30   	|X   	|   	|X   	|   	|
|Tec-31   	|X   	|   	|   	|   	|
|Tec-32   	|X   	|   	|X   	|   	|
|Tec-33   	|X   	|   	|   	|   	|


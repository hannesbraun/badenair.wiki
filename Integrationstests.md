Integrationstests
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Mastertestplan** | Julia Merettig |
| **Erstellt am**                 | 13.05.2020                        |
| **Zuletzt geändert**            | 13.05.2020                         |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Integrationstests.md                     |
### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 13.05.2020 | Julia Merettig | Ersterstellung                                             |


### Einleitung
Das Dokument spezifiziert die auszuführenden Integrationstests. Die Vorgänge sollen hier als Ganzes betrachtet werden und ein reibungsloses Miteinander der Teilkomponenten eines Prozesses ermöglicht werden.   

### Spezifikation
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


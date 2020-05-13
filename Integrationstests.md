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
Dieses Kapitel beschäftigt sich mit der Spezifikation der einzelnen durchzuführenden Integrationstests. Ziel ist es, sicherzustellen, dass in einer Komponente angestoßenes Verhalten korrekt im Backend ankommt und dort auf die beabsichtigte Weise verarbeitet wird.
Im Mastertestplan wurde bereits definiert, an welchen Stellen Integrationstests durchzuführen sind. Diese Tests werden hier genauer ausgeführt und spezifieziert.

#### IT-01
| | |
| --- | --- |
| **Nummer** | IT-01 |
| **Beschreibung** | Urlaubsantrag bis -bewilligung |
| **Nummerierung in Mastertestplan** | Tec-11 |
| **Initiator** | Angestellter beantragt Urlaub |
##### Testvorgehen
1. Urlaub wird im Frontend beantragt
2. Urlaub wird genehmigt/abgelehnt (Entscheidung korrekt?)
3. Falls genehmigt -> steht Urlaub in DB? Und wird bei Neuladen der View noch angezeigt?
4. Falls abgelehnt -> steht Urlaub nicht in DB?


#### IT-02
| | |
| --- | --- |
| **Nummer** | IT-02 |
| **Beschreibung** | Schichtplanerstellung |
| **Nummerierung in Mastertestplan** | Tec-13 |
| **Initiator** | Schichtplan wird automatisch generiert |
##### Testvorgehen
1. Schichtplan wird erzeugt
2. Entspricht Schichtplan in der DB den Vorgaben?
3. Wird der Schichtplan der DB entsprechend im FE angezeigt?


#### IT-03
| | |
| --- | --- |
| **Nummer** | IT-03 |
| **Beschreibung** | Benachrichtigung der Passagiere über Flugänderungen |
| **Nummerierung in Mastertestplan** | Tec-20 |
| **Initiator** | Problem in Flugablauf tritt auf |
##### Testvorgehen

#### IT-04
| | |
| --- | --- |
| **Nummer** | IT-04 |
| **Beschreibung** | Gepäckverfolgung |
| **Nummerierung in Mastertestplan** | Tec-22 |
| **Initiator** | Gepäck wird aufgegeben |
##### Testvorgehen


#### IT-05
| | |
| --- | --- |
| **Nummer** | IT-05 |
| **Beschreibung** | Plausibilität der Daten |
| **Nummerierung in Mastertestplan** | Tec-23 |
| **Initiator** | Kunde gibt unplausible Daten ein (z.B. Alter unter 18) |
##### Testvorgehen


#### IT-06
| | |
| --- | --- |
| **Nummer** | IT-06 |
| **Beschreibung** | Änderung der personenbezogenen Daten |
| **Nummerierung in Mastertestplan** | Tec-24 |
| **Initiator** | Kunde ändert seine personenbezogenen Daten |
##### Testvorgehen


#### IT-08
| | |
| --- | --- |
| **Nummer** | IT-08 |
| **Beschreibung** | Sitzplatzwahl |
| **Nummerierung in Mastertestplan** | Tec-30 |
| **Initiator** | Benutzer wählt präferierten Sitzplatz |
##### Testvorgehen


#### IT-09
| | |
| --- | --- |
| **Nummer** | IT-09 |
| **Beschreibung** | Checkin |
| **Nummerierung in Mastertestplan** | Tec-32 |
| **Initiator** | Benutzer checked sich ein |
##### Testvorgehen

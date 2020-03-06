# Systemtests
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer |
| **Verantwortlicher Systemtests** | Denis Block, Janes Heuberger |
| **Erstellt am**                 | 18.02.2020 |
| **Zuletzt geändert**            | 06.03.2020 |
| **Bearbeitungszustand**         | In Bearbeitung |
| **Dokumentbezeichnung**         | Systemtests.md |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 18.02.2020 | Denis Block, Janes Heuberger      | Ersterstellung                                             |
| 0.2     | 06.03.2020 | Denis Block, Janes Heuberger      | Ergänzungen                                                |

### Systemtests

| Nummer    | Wer            | Systemtest                          | Anforderung |
|-----------|----------------|-------------------------------------|-------------|
|           |                | *Verwaltung der Flugzeuge und Motoren* |
| ST1.1     | Flugleiter     | Als eingeloggter Flugleiter werden unter dem Reiter "Flugplan" alle Flugzeuge und deren Status angezeigt. | FA1.1, FA1.2, FA1.5, FA6.3.8.1, FA6.3.8.2, FA9 |
| ST1.3.1     | System         | Es gibt keine Flüge von Dash-Flugzeugen, die weiter als 1000 Meilen vom Flughafen entfernt sind. | FA1.3 |
| ST1.3.2   | System         | Es gibt keine Flüge von Jet-Flugzeugen, die weiter als 2500 Meilen vom Flughafen entfernt sind. | FA1.3 |
| ST1.6     | Personal    | Unter dem Reiter "Wartungsergebnisse" werden Wartungen angezeigt und durchgeführt. | FA1.6 |
|           |                | *Verwaltung der Flüge* |
| ST2.1     | System         | Nach Systemstart ist der vom Flugleiter eingegebene Flugplan unter dem Reiter "Flugplan" sichtbar. | FA2.1 |
| ST2.2     | System         | Die Einteilungen der Flugzeugrouten durch den Algorithmus sind fehlerfrei. | FA2.2 |
| ST2.3     | System         | Es existieren alternative Lösungen für den Flugleiter unter dem Reiter "Flugplan", im Falle eines Notfalls. | FA2.3 |
| ST2.4     | System         | Ergriffene Maßnahmen vom Flugleiter werden sofort auf den Flugplan angewendet. | FA2.4 |
| ST2.5     | System         | In der Datenbank existiert der Flugplan und Schichtplan bis zu mindestens einem Jahr in der Zukunft. | FA2.5 |
| ST2.6     | Kunden         | Ausgefallende Flüge werden in der Flugsuche nicht angezeigt. | FA2.6 |
|           |                | *Verwaltung des Personals* |
| ST3.1     | System         | In der Datenbank existieren Daten von allen Mitarbeitern. | FA3.1 |
|           |                | *Arbeitszeiten* |
| ST3.2.1   | Personal    | Unter dem Reiter "Urlaubsplanung" ist eine Urlaubsanfrage nur bis zum 10. des Monats vor Urlaubsbeginn möglich. | FA3.2.1 |
| ST3.2.2   | Personal    | Unter dem Reiter "Schichtplan" sind die Schichtpläne verfügbar. | FA3.2.2, FA6.3.1, FA6.3.4, FA6.3.5 |
| ST3.2.3   | Personal    | Unter dem Reiter "Schichtplan" steht ab 10. jedes Monats der Schichtplan des Folgemonats zur Verfügung. | FA3.2.3 |
|           |                | *Flugpreisgestaltung* |
| ST4.1     | System         | Der Flugpreis entspricht exakt dem originalen Flugpreis multipliziert mit einem Faktor, der sich aus den Formeln aus FA4.1.2 und FA4.1.4 ergibt. | FA4.1, FA4.1.2, FA4.1.4 |
| ST4.2     | Kunden         | Es werden Promotion-Programme für eigene Flüge angezeigt. | FA4.2 |
|           |                | *Benachrichtigung der Fluggäste* |
| ST5.1     | Kunden         | Die Fluggäste eines Fluges erhalten automatisch eine Benachrichtigung per E-Mail, wenn sich ihr Flug ändert. | FA5.1, FA5.2 |
|           |                | *Benutzeroberfläche* |
| ST6.1.1   | Webseite       | Loggt sich ein Kunde ein, wird er auf die Kunden-Seite weitergeleitet. | FA6.1 |
| ST6.1.2   | Webseite       | Loggt sich Personal ein, wird es auf die Angestellten-Seite weitergeleitet. | FA6.1 |
| ST6.2     | Webseite       | Die Kunden- bzw. Angestellten-Seite entspricht den jeweiligen Storyboards. | FA6.2 |
|           |                | *Personal* |
| ST6.3.1   | Personal    | Unter dem Reiter "Urlaubsplanung" ist eine Urlaubsanfrage möglich. | FA6.3.1, FA6.3.2.1, FA6.3.2.2 |
|           |                | *Urlaub* |
| ST6.3.2.1.1 | Personal  | Unter dem Reiter "Urlaubsplanung" stehen die verbleibenden Urlaubstage des Mitarbeiters. | FA6.3.2.1 |
| ST6.3.2.1.2 | Personal  | Unter dem Reiter "Urlaubsplanung" stehen die bereits eingetragenen Urlaubstage. | FA6.3.2.1 |
| ST6.3.2.3 | Personal    | Unter dem Reiter "Urlaubsplanung" sieht der Angestellte nicht genehmigte Urlaubsanfragen. | FA6.3.2.3 |
|           |                | *Arbeitszeiten* |
| ST6.3.3   | Personal       | Unter dem Reiter "Zeiterfassung" kann der Angestellte zur Erfassung seiner Arbeitszeit Einsatzanfang und -ende eingeben. | FA6.3.3 |
| ST6.3.6   | Pilot          | Unter dem Reiter "Zeiterfassung" kann der Pilot Start- und Landezeit eingeben. | FA6.3.6 |
|           |                | *Sonstige Oberflächen* |
| ST6.3.7   | Pilot          | Die Piloten könne die geschätzte Verzögerung ihres Fluges in (HH:MM) eintragen. Dieser Wert wird im System erfasst und auf den Flugplan angewendet. | FA6.3.7 |
|           |                | *Kunden* |
| ST6.4.1.1 | Kunden         | Kunden können sich unter "Login" > "Noch nicht Registriert?" registrieren. | FA6.4.1 |
| ST6.4.1.2 | Kunden         | Auf der Startseite ist eine Flugsuche möglich. | FA6.4.1, FA6.4.4.1 |
| ST6.4.1.3 | Kunden         | Unter "Mein Konto" > "Gebuchte Flüge" ist der Check-In gebuchter Flüge möglich. | FA6.4.1, FA6.4.3.4 |
| ST6.4.1.4 | Kunden         | Unter "Mein Konto" > "Gebuchte Flüge" ist der Status des Gepäcks eines Fluges sichtbar. | FA6.4.1, FA6.4.3.5, FA6.4.7 |
|           |                | *Registrierung* |
| ST6.4.2.1 | Kunden         | Im Registrierungs-Formular müssen alle Felder ausgefüllt sein, damit der "Registrieren" Button funktioniert. | FA6.4.2.1 |
| ST6.4.2.2 | Kunden         | Im Registrierungs-Formular muss das eingegebene Datum im Geburtsdatum-Feld 18 Jahre vor dem heutigen Datum liegen. | FA6.4.2.2 |
|           |                | *Kundenportal* |
| ST6.4.3.1.1 | Kunden       | Unter "Mein Konto" > "Account Einstellungen" sind die persönlichen Daten des Kunden einsehbar. | FA6.4.3.1 |
| ST6.4.3.1.2 | Kunden       | Unter "Mein Konto" > "Account Einstellungen" sind die persönlichen Daten des Kunden änderbar. | FA6.4.3.1, FA6.4.3.2 |
| ST6.4.3.3 | Kunden         | Unter "Mein Konto" > "Gebuchte Flüge" ist eine Übersicht von gebuchten Flügen sichtbar. | FA6.4.3.3 |
|           |                | *Flugsuche* |
| ST6.4.4.2.1 | Kunden       | Es werden je nach Auswahl, nur Hinflüge oder Hin- und Rückflüge angezeigt. | ST6.4.4.2 |
| ST6.4.4.2.2 | Kunden       | Es werden nur Flüge im gewählten Zeitraum angezeigt. | ST6.4.4.2 |
| ST6.4.4.3 | Kunden         | Wenn in den Suchergebnissen auf "Buchen" geklickt wird, wird der gewählte Flug für die Buchung markiert. | FA6.4.4.3, FA6.4.5.1 |
|           |                | *Buchungen* |
| ST6.4.5.2.1 | System       | Buchungsversuche von Flügen, die in weniger als 45 Minuten starten, werden abgelehnt. | FA6.4.5.2 |
| ST6.4.5.2.2 | Kunden       | Flüge, die in weniger als 45 Minuten starten, werden in der Flugsuche nicht angezeigt. | FA6.4.5.2 |
| ST6.4.5.3 | Kunden         | Bei der Buchung kann der Kunde über Radio-Buttons seine Sitz-Präferenz angeben. | FA6.4.5.3, FA10.2 |
| ST6.4.5.4 | Kunden         | Die Buchung ist für einen eingeloggten Kunden innerhalb von 3 Schritten möglich. | FA6.4.5.4 |
| ST6.4.5.5 | Kunden         | Der Kunde erhält nach Buchung eines Fluges automatisch eine Rechnung per E-Mail. | FA6.4.5.5 |
|           |                | *Check-In* |
| ST6.4.6.1 | Kunden         | Der Check-In ist für einen eingeloggten Kunden innerhalb von 3 Schritten möglich. | FA6.4.6.1 |
| ST6.4.6.2.1 | System       | Check-In Versuche von Flügen, die in weniger als 30 Minuten starten, werden abgelehnt. | FA6.4.6.2 |
| ST6.4.6.2.2 | Kunden       | Unter "Mein Konto" > "Gebuchte Flüge" ist der Check-In von Flügen, die in weniger als 30 Minuten starten, nicht möglich (Button deaktiviert). | FA6.4.6.2 |
|           |                | *System* |
| ST7.1     | System         | Jeden Morgen um 4:00 Uhr steht ein aktualisierter Flugplan zur Verfügung. | FA7 |
| ST7.2     | System         | Jeden Morgen um 4:00 Uhr steht eine volle Tagesstatistik des Vortags (Auslastung, Verfügbarkeit, Rentabilität) zur Verfügung. | FA7 |
|           |                | *Simulation* |
| ST8.1     | System         | Nach Start der Simulation existieren Flug-, Passagier-, und Personaldaten. | FA8.1 |
| ST8.2     | System         | Das simulierte Verhalten jeder Anwendergruppe entspricht exakt dem beschriebenen Verhalten der Storyboards. | FA8.2 |
| ST8.3     | System         | Im Ausnahmezustand wird der Flugplan angepasst und alternative Lösungen für den Flugleiter angezeigt. | FA8.3 |
|           |                | *Eckdaten Flugzeuge* |
| ST9.1     | System         | Die Datenbank enthält 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets. | FA9.1 |
| ST9.1.1.1 | System         | Eine Dash-8-400er ist ab einer Anzahl von 68 Passagieren ausgebucht (Keine Buchungen mehr möglich). | FA9.1.1 |
| ST9.1.1.2 | System         | Eine Dash-8-200er ist ab einer Anzahl von 38 Passagieren ausgebucht (Keine Buchungen mehr möglich). | FA9.1.1 |
| ST9.1.2   | System         | Ein B737-400er Jet ist ab einer Anzahl von 188 Passagieren ausgebucht (Keine Buchungen mehr möglich). | FA9.1.2 |
| ST10.1    | System         | Es existiert nur die Economy-Klasse für alle Flüge. | FA10.1 |
| ST10.2.1  | System         | Bei der Buchung eines Fluges des Flugzeugtyps B737 stehen die Optionen Fenster, Mitte oder Gang als Sitzpräferenz zur Verfügung. | FA10.2 |
| ST10.2.2  | System         | Bei der Buchung eines Fluges des Flugzeugtyps Dash-8 stehen die Optionen Fenster oder Gang als Sitzpräferenz zur Verfügung. | FA10.2 |
|           |                | *Eckdaten Personal* |
| ST11.1    | System         | Die Datenbank enthält folgendes Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal. | FA11.1 |
|           |                | *Arbeitszeiten* |
| ST11.2.1.1  | Personal       | Kein Mitarbeiter arbeitet mehr als 40h pro Woche (+ 20% Überstunden). | FA11.2.1 |
| ST11.2.1.2  | Personal       | Kein Pilot fliegt mehr als 20h pro Woche. | FA11.2.1 |
| ST11.2.2  | Personal       | Kein Mitarbeiter macht mehr als 20% Überstunden. | FA11.2.2 |
| ST11.2.3  | Personal       | Jeder Angestellte kann maximal 36 Tage Urlaub im Jahr anfragen. | FA11.2.3 |
| ST11.2.4  | Personal       | Jeder Mitarbeiter hat 10% seiner jeweiligen Arbeitszeit Bereitschaftsdienst. | FA11.2.4 |
| ST11.2.5  | Personal       | Es ist zu jedem Zeitpunkt mindestens ein Techniker verfügbar (falls nicht gerade alle im Einsatz sind). | FA11.2.5 |
|           |                | *Benutzeranwendung* |
| ST12.1.1  | Benutzeranwendung | Response-Time beträgt weniger als 1 Sekunde. | FA12.1 |
| ST12.1.2  | Benutzeranwendung | Während Hintergrundarbeiten erscheint eine Ladeanimation. | FA12.1 |
| ST12.2    | Flugleiter     | Der Flugleiter erhält alle 2 Minuten einen aktualisierten Betriebssituationsscreen. | FA12.2 |
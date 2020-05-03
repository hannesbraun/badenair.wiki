# Grobdesign

| **Projektbezeichnung** | BadenAir |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher** | Niklas Studer |
| **Verantwortlicher Grobdesign** | Alle |
| **Erstellt am** | 26.03.2020 |
| **Zuletzt geändert** | 19.04.2020 |
| **Bearbeitungszustand** | In Bearbeitung |
| **Dokumentbezeichnung** | Grobdesign.md |

### Historie der Dokumentversionen

| Version | Datum | Autor | Änderungsgrund/Bemerkungen |
|---|---|---|---|
| 0.1 | 26.03.2020 | Niklas Studer | Initiale Erstellung |
| 0.2 | 01.04.2020 | Hannes Braun | API-Entwurf hinzugefügt |
| 0.3 | 01.04.2020 | Hannes Braun | Komponentendiagramm für Architektur hinzugefügt |
| 0.3.1 | 09.04.2020 | Hannes Braun | Korrektur des Komponentendiagramms |
| 0.3.2 | 19.04.2020 | Hannes Braun | API-Korrektur (GET /boardingpass) |
| 0.4 | 03.05.2020 | Niklas Studer | API airport und seat hinzugefügt |

## Architektur
![Architektur als Komponentendiagramm](component_diagram.png "Architektur als Komponentendiagramm")

## Datenbank

![Datenbank](Database.jpg "Datenbank")

## API

Hinweis: Die Namensgebung ist noch nicht endgültig. Die hier angegebenen Namen können sich im Laufe der Entwicklung ändern.

### Kunden
| URL | Parameter | Beschreibung |
|---|---|---|
| GET /public/airport || Liste der Verfügbaren Flughäfen |
| GET /seat | FlightId | Liste der verfügbaren Sitzplätze in dem Flug |
| GET /flight/search | Start, Destination, Date, Passengers | Flugsuche |
| GET /account | (Id?) | Account Informationen |
| POST /flight/booking | JSON: { FlightId, ArrayTraveler: [{firstName, lastName, luggage: [{weight}]}]} | Daten zur Buchung |
| GET /account/flights | | Alle eigenen Flüge |
| PATCH /flight/checkin | TravelerId, SeatNumber | Check-In |
| GET /flight | FlightId | Informationen zu einem Flug inkl. Sitzplatzbelegung |
| POST /account | accountInfos{} | Registrieren |
| PATCH /account | accountInfos{} | Account-Daten aktualisieren |
| GET /boardingpass | TravelerId | Bordkarte als PDF |

### Mitarbeiter
| URL | Parameter | Beschreibung |
|---|---|---|
| PATCH /luggage | LuggageId, State | Aktualisieren des Status eines Gepäckstücks |
| GET /flightplan | | Flugplan |
| POST /flightplan | FlightId, Action | Aktion im Falle eines Zwischenfalles (Flugplan) |
| PATCH /flight/tracking | FlightId, Action | Eintragung Start/Landung für Piloten |
| POST /workinghours | Action | Stempeluhr auslösen |
| GET /workinghours | | Startzeit der aktuellen Arbeitszeit |
| GET /plan/shift | | Schichtplan für Person |
| GET /plan/standby | | Bereitschaftsdienstplan für alle |
| GET /plan/vacation | | Urlaubsplanung |
| POST /plan/vacation | startDate, endDate | Urlaubsantrag |
| GET /maintenance | | Flugzeugstatus |
| PATCH /maintenance | PlaneId | Wartungsergebnis eintragen |

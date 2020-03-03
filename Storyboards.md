# Storyboards

| Projektbezeichnung| BadenAir |
| --- | --- |
| **Projektverantwortlicher** | Niklas Studer |
| **Verantwortlicher Storyboards** | Alle |
| **Erstellt am** | 06.12.2019 |
| **Zuletzt geändert** | 16.02.2020 |
| **Bearbeitungszustand** | In Bearbeitung |
| **Dokumentbezeichnung** | Storyboards.md |

## Historie der Dokumentversionen
| Version | Datum | Autor | Änderungsgrund/Bemerkungen |
| --- | --- | --- | --- |
| 0.1 | 06.12.2019 | Hannes Braun | Initiale Erstellung |
| 0.2 | 14.12.2019 | Hannes Braun | Sitemap für Kundenansicht (erstellt von Julia Merettig) hinzugefügt |
| 0.3 | 15.12.2019 | Hannes Braun | Storyboards von Friedrich Schmidt hinzugefügt |
| 0.4 | 16.12.2019 | Hannes Braun | Flugsuche aktualisiert |
| 0.5 | 17.12.2019 | Julia Merettig | Kommentierte Storyboards hinzugefügt |
| 0.6 | 19.12.2019 | Julia Merettig | Kommentierte Storyboards hinzugefügt |
| 0.7 | 20.12.2019 | Hannes Braun | Login hinzugefügt |
| 0.8 | 01.02.2020 | alle | Überarbeitung der Storyboards bzw. User Stories |
| 0.8.1 | 06.02.2020 | Hannes Braun | Hinweis bzgl. Fehlermeldungen hinzugefügt |
| 0.9 | 16.02.2020 | Niklas Studer | Kommentierte Flugauswahl hinzugefügt |
| 1.0 | 03.03.2020 | Julia Merettig | Letzte kommentierte Storyboards hinzugefügt |

**Wichtiger Hinweis für alle Benutzeroberflächen:** grundsätzlich wird versucht unsinnige Eingaben der Benutzer möglichst zu verhindern. Dies kann zum Beispiel durch rotes Markieren der Felder mit falschem Inhalt oder Anzeige einer Fehlermeldung passieren. Ein Beispiel wäre die Eingabe einer E-Mail-Adresse, welche kein @-Zeichen beinhaltet.
Hierzu zählen neben unsinnigen Benutzereingaben auch Fehlermeldungen des Systems, die nicht schon direkt aus der GUI hearus ersichtlich sind. Hierfür wäre ein Beispiel die falsche Eingabe des Passworts beim Login.
Im Folgenden wurde aus Gründen der Redundanz darauf verzichtet diese Information in jedes Storyboard zu übernehmen.

## Sitemap (Kundenansicht)
**Autor:** Julia Merettig
![Sitemap: Kunden](customer_sitemap.png "Sitemap")

## Benutzerkonto

### Registrierung
**Autor:** Friedrich Schmidt, Julia Merettig

![Storyboard: Registrierung](storyboards/registration.png "Registrierung")

### Login
**Autor:** Hannes Braun
![Storyboard: Login](storyboards/login.png "Login")

### Accounteinstellungen
**Autor:** Friedrich Schmidt, Julia Merettig

![Storyboard: Accounteinstellungen](storyboards/account_settings.png "Accouneinstellungen")

### Passwort ändern
**Autor:** Friedrich Schmidt, Julia Merettig

![Storyboard: Passwort ändern](storyboards/password.png "Passwort ändern")

## Buchung

### Flugsuche
**Autor:** Hannes Braun, Julia Merettig
![Storyboard: Flugsuche](storyboards/booking_search.png "Flugsuche")

### Auswahl der Flüge
**Autor:** Niklas Studer
![Storyboard: Flugauswahl](storyboards/Flugauswahl.png "Flugauswahl")
In der Flugauswahl wird dem Kunden die gefunden Flüge nach der Suche angezeigt. Die einzelnen Flüge werden in einer Liste angezeigt. Ein Flug enthält die wichtigsten Daten für den Kunden, darunter die Flugzeit, der Start und Ziel Flughafen, das Abreisedatum/Uhrzeit, der Preis und die Personenanzahl. Beim Betätigen des Buchen Buttons wird dieser Flug ausgewählt und auf die Passagierübersicht weitergeleitet. Hat der Kunde in der Suche Hin- und Rückflug ausgewählt, werden zuerst die Rückflüge angezeigt. Erst nach der Auswahl des Rückfluges wird weiter geleitet. Durch den Zurück und Weiter Button lässt sich zwischen Hin- und Rückflug Ansicht wechseln, sowie zurück zur Flugübersicht oder weiter zur Passagierübersicht navigieren.

### Passagierdaten eingeben
**Autor:** Hannes Braun, Julia Merettig
![Storyboard: Eingabe der Passagierdaten](storyboards/booking_passengers.png "Passagierdaten")

## Übersicht über gebuchte Flüge
**Autor:** Hannes Braun
![Storyboard: Übersicht über gebuchte Flüge für angemeldete Nutzer](storyboards/booked_flights.png "Gebuchte Flüge")

## Check-In

### Auswahl der einzucheckenden Passagiere
**Autor:** Hannes Braun
![Storyboard: Auswahl der Passagiere beim Check-In](storyboards/checkin_passengers.png "Einzucheckende Passagiere")

### Check-In erfolgreich/Bordkarten ausdrucken
**Autor:** Hannes Braun
![Storyboard: Check-In erflogreich, Bordkarten ausdrucken](storyboards/checkin_success.png "Check-In erflogreich")

## Gepäckstatus aktualisieren
**Autor:** Hannes Braun
![Storyboard: Aktualisieren der Daten für ein Gepäckstück für die Gepächverfolgung](storyboards/luggage_tracing_updater.png "Gepäckstatus aktualisieren")

## Flugübersicht (Flugleiter)
**Autor:** Jonas Kienzle, Jan Stürzel
![Storyboard: Flugübersicht für den Flugleiter](storyboards/flight_control_main.png "Flugübersicht")
Die Flugübersicht soll dem Flugleiter einen Überblick über die aktuelle Situation der Flugzeuge und deren Flüge geben. Es wird angezeigt ob zurzeit eine Störung vorliegt oder alles in Ordnung ist (Spalte Störung). Im Fall einer Störung wird der Flugleiter durch ein Icon darauf aufmerksam gemacht. Auf dieses Icon kann der Flugleiter klicken um mögliche Lösungen auszuwählen. Die nächsten zwei Spalten sind die Bezeichnung des Flugzeuges und dessen Status. Mögliche Statuswerte können z.B. sein: Im Flug, Wartend, In Reperatur. In der letzten Spalte werden die Flüge angezeigt. Für jeden Flug wird durch einen blauen Balken angezeigt wie weit dieser schon fortgeschritten ist. Weiterhin kann der Flugleiter auf einen Flug klicken um mehr Informationen über diesen zu erhalten.

## Eintragung Start/Landung für Piloten
**Autor:** Janes Heuberger, Julia Merettig
![Storyboard: Eingabe der Start- und Landezeit eines Fluges für Piloten](storyboards/start_landing.png "Start- und Landezeit eintragen")

## Anwesenheitsplanung

### Stempeluhr
**Autor:** Denis Block, Julia Merettig
![Storyboard: Stempeluhr](storyboards/time_clock.png "Stempeluhr")

### Schichtplan
**Autor:** Janes Heuberger
![Storyboard: Schichtplan](storyboards/shift_plan.png "Schichtplan")

### Bereitschaftsdienstplan
**Autor:** Denis Block, Julia Merettig
![Storyboard: Bereitschaftsdienstplan](storyboards/on_call_duty.png "Bereitschaftsdienstplan")

### Urlaubsplanung
**Autor:** Denis Block, Julia Merettig
![Storyboard: Urlaubsplanung](storyboards/holiday_plan.png "Urlaubsplanung")

## Wartungsergebnisse eintragen (Techniker)
**Autor:** Janes Heuberger, Julia Merettig
![Storyboard: Wartungsergebnisse der Flugzeugwartung eintragen](storyboards/maintenance_result.png "Wartungsergebnisse")

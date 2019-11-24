# Pflichtenheft
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Pflichtenheft** | Niklas Studer, Hannes Braun |
| **Erstellt am**                 |                        |
| **Zuletzt geändert**            |                        |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Pflichtenheft.md                     |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                      |
|---------|------------|-----------------------------------|-------------------------------------------------|
|      |  |  |                               |


#	Zielbestimmung

#### Legende

|Bezeichnung|Beschreibung|
|-----------|------------|
|„Musskriterium“|Eine Anforderung welche umgesetzt werden muss.|
|„Sollkriterium“|Eine Anforderung welche umgesetzt werden sollte, aber kein muss ist.|
|„Kannkriterium“|Eine Anforderung welche wünschenswert ist.|
|„Abgrenzungskriterium“|Explizite Angabe nicht umgesetzter Anforderungen|

##	Musskriterien

###	Funktionale Anforderungen

|Nummer|Beschreibung|
|------|------------|
| FA1 | ? |
| FA2.1 | Der Flugplan wird beim Systemstart manuell eingelesen. |
| FA2.2 | Die Planung der Flugstrecken wird von einem Algorithmus übernommen. Dieser plant auch die benötigten Flugzeuge ein. |
| FA2.3 | In einem Notfall macht der Algorithmus einen Vorschlag für eine alternative Nutzung der Ressourcen. |
| FA2.4 | ? |
| FA3.1 | ? |
| FA3.2 | ? |
| FA4.1 | Bei der Buchung kann der Kunde auswählen, ob man am Fenster, am Mittelgang oder zwischen Fenster und Mittelgang sitzen möchte. Daraufhin wird dem Kunden automatisch ein passender Sitzplatz nach Möglichkeit zugewiesen. |
| FA4.2.1 | Beim Check-In kann für jeden Flug ausgewählt werden, welcher Passagier eingecheckt wird. (Hin- und Rückflug wird einzeln aufgelistet.) |
| FA4.2.2 | Jeder Passagier erhält nach dem Check-In pro Flug eine Bordkarte. |
| FA4.3 | ? |
| FA4.4 | ? |
| FA4.5 | Nach der Buchung wird dem Kunden automatisch eine Rechnung per Mail zugestellt. |
| FA5.1 | Eine einfache Funktion berechnet aus den Parametern Nachfrage und Zeit den aktuellen Preis der Flugtickets. |
| FA5.2 | ? |
| FA6.1 | Fluggäste werden bei einer Änderung an ihrem Flug automatisch per Mail informiert. |
| FA7.1 | Kunde und Personal loggen sich auf der gleichen Website ein, die Logins sind allerdings getrennt durch verschiedene Subdomains. |
| FA7.2 | Kunde und Personal haben getrennte Oberflächen. Dies wird durch verschiedene Subdomains realisiert. |
| FA7.3.1 | ? |
| FA7.4.2.2 | Kunden unter 18 Jahren können sich nicht im Kundenportal registrieren. Die Überprüfung erfolgt durch das Geburtsdatum. |
| FA8 | ? |
| FA9 | ? |

###	Nichtfunktionale Anforderungen

|Nummer|Beschreibung|
|------|------------|
|  |  |


#	Produkteinsatz
##	Anwendungsbereiche
Die Anwendung wird für eine kleine Fluggesellschaft am Flughafen Karlsruhe/Baden-Baden eingesetzt.

##	Zielgruppen
Die Kunden der Fluggesellschaft sollen die Anwendung nutzen können für die Buchung.
Das Personal soll die Anwendung nutzen können für den internen Datenaustausch.

##	Betriebsbedingungen
### Eckdaten Flugzeuge
- Die Fluggesellschaft verfügt über 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets
- Die 5 Dash-8-400er haben ein Fassungsvermögen von maximal 68 Passagieren. Die 3 Dash-8-200er fassen maximal 38 Passagiere
- Die zwei Boing737-400er Jets fassen ein Maximum von 188 Passagieren
- Alle drei Arten von Flugzeugen verfügen nur über eine Klasse (Economy)
- Die Sitzplätze im Inneren der Boing737 sind in zwei Dreierreihen an den Seiten gegliedert. Die Dashs hingegen bestehen nur aus Zweierreihen an den Seiten.
### Eckdaten Personal
- Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal
- Arbeitszeiten
- Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit
- Bis zu 20% der Arbeitszeit Überstunden
- 6 Wochen Urlaub -\> 36 Tage
- 10% der Arbeitszeit ist Bereitschaftsdienst
- Techniker arbeiten in 3 Schichten 24h 7 Tage die Woche

#	Qualitätsanforderungen

| | Wichtigkeit |
|-|---|
|Robustheit| Sehr wichtig |	
|Zuverlässigkeit| Sehr wichtig |
|Korrektheit| Sehr wichtig |
|Benutzerfreundlichkeit| Wichtig |
|Effizienz (Performance der Anwendung) | Weniger wichtig |
|Portierbarkeit| Unwichtig |
|Kompatibilität| Wichtig |

#	Technische Produktumgebung
##	Software

- Ubuntu Server
- Web Browser (Chrome, Firefox, Safari, Edge)
- Java 11
- Angular 8
- Spring
- MySQL (oder SQLite?)
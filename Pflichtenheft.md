# Pflichtenheft
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer |
| **Verantwortlicher Pflichtenheft** | Niklas Studer, Hannes Braun, Friedrich Schmidt, Janes Heuberger |
| **Erstellt am**                 | 24.11.2019 |
| **Zuletzt geändert**            | 22.02.2020 |
| **Bearbeitungszustand**         | In Bearbeitung |
| **Dokumentbezeichnung**         | Pflichtenheft.md |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                      |
|---------|------------|-----------------------------------|-------------------------------------------------|
| 0.1 | 24.11.2019 | Niklas Studer, Hannes Braun | Erster Entwurf |
| 0.2 | 07.01.2020 | Niklas Studer | Ergänzung FA4.* - FA8.* |
| 0.3 | 18.01.2020 | Friedrich Schmidt | Ergänzung FA9.* - FA12.* |
| 0.4 | 18.01.2020 | Janes Heuberger | Ergänzung FA1.*, FA2.4 - FA3.* |
| 0.5 | 31.01.2020 | Jonas Kienzle | Genauere Formulierungen (FA2.2; FA2.3.*; FA2.4.*; FA4.1.5) |
| 0.6 | 01.02.2020 | Hannes Braun | Erster Entwurf des Datenmodells hinzugefügt |
| 0.6.1 | 22.02.2020 | Hannes Braun | Datenmodell an verschiedenen Stellen ergänzt |


#	Zielbestimmung

##	Funktionale Anforderungen

|Nummer|Beschreibung|
|------|------------|
| FA1.1 | In der Anwendung kann eingesehen werden welche Flugzeuge vorhanden sind. |
| FA1.2 | In der Anwendung kann der Zustand jedes Flugzeuges abgerufen werden. |
| FA1.3 | Die Dash-Flugzeuge fliegen Ziele im Umkreis von 1000 Meilen an, Jets Ziele bis zu 2500 Meilen. |
| FA1.4 | Flugrouten verbinden den Flughafen in Baden-Baden mit anderen Flughäfen in einem Umkreis von 2500 Meilen. |
| FA1.5 | Flugzeuge können anhand der Flugpläne in der Datenbank verfolgt werden. |
| FA1.6 | Für Flugzeuge die defekt sind oder bei denen eine Wartung nötig ist, wird die nötige Maßnahme angeordnet. |
| FA2.1 | Der Flugplan wird beim Systemstart manuell eingelesen. |
| FA2.2 | Die Planung der Flugstrecken wird von einem Algorithmus übernommen. Dieser plant ausschließlich, welches Flugzeug welche Route fliegt und wie das Personal eingeteilt wird. Die existierenden Flugrouten werden nach FA2.1 von einem Mitarbeiter des Flughafens festgelegt. |
| FA2.3 | In einem Notfall macht der Algorithmus einen Vorschlag für eine alternative Nutzung der Ressourcen. |
| FA2.3.1 | Ein Notfall ist, wenn ein Flughafen nicht erreichbar ist. |
| FA2.3.2 | Ein Notfall ist, wenn eine Flugstrecke nicht beflogen werden kann. |
| FA2.3.3 | Ein Notfall ist, wenn ein Flugzeug durch technischen Defekt ausfällt und daher nicht fliegen kann. |
| FA2.3.4 | Ein Notfall ist, wenn ein Flugzeug nicht Starten kann, weil nicht genügend Personal verfügbar ist. |
| FA2.3.5 | Der Algorithmus kann nur auf diese Ereignisse reagieren. Sollte es zu schwerwiegenderen Ausnahmesituationen kommen, ist nicht einen Algorithmus über das weitere Vorgehen entscheiden zu lassen. |
| FA2.4 | Dem Flugleiter wird in Notfall-Situationen eine Lösung vorgeschlagen, die den reibungslosen Flugverkehr so wenig wie möglich beeinflusst. |
| FA2.4.1 | Dem Flugleiter kann vorgeschlagen werden, den betroffenen Flug ausfallen zu lassen. |
| FA2.4.2 | Dem Flugleiter kann vorgeschlagen werden, die Verspätung des betroffenen Fluges zu akzeptieren und nichts weiter zu tun. |
| FA2.4.3 | Dem Flugleiter kann vorgeschlagen werden, den betroffenen Flug durch ein Reserveflugzeug ausführen zu lassen. Im Falle einer Verspätung kann vorgeschlagen werden, den folgenden Flug durch ein Ersatzflugzeug durchzuführen. |
| FA2.4.4 | Dem Flugleiter kann vorgeschlagen werden, Personal, welches sich im Bereitschaftsdienst befindet einzusetzen. |
| FA2.4.5 | Der Algorithmus kann nur die hier genannten Lösungsvorschläge an der Flugleiter weitergeben. |
| FA2.5 | Der Algorithmus plant die Verteilung der Flugzeuge und die Verteilung des Personal über einen Zeitraum bis zu mindestens einem Jahr in der Zukunft. |
| FA2.6 | Wenn sicher ist, dass ein Flug ausfällt werden neue Buchungen des betroffenen Fluges nicht möglich sein, da sie durch das System blockiert werden. |
| FA3.1 | Die Daten von allen Mitarbeitern werden im System gehalten und verwaltet. |
| FA3.2.1 | Um Urlaub zu beantragen muss ein Mitarbeiter sich spätestens zum 10. des Monats vor Urlaubsbeginn dafür im System eintragen. |
| FA3.2.3 | Der automatisch generierte Schichtplan steht den Mitarbeitern am 10. des Vormonats vor Schichtbeginn zur Verfügung. |
| FA4.1 | Die Flugpreise werden dynamisch durch eine Formel berechnet, in Abhängigkeit zur Nachfrage des Fluges und der verbleibenden Zeit bis zum Flugstart |
| FA4.1.1 | Bei niedriger Flugbesetzung ist der Preis geringer als bei einer hohen Flugbesetzung |
| FA4.1.2 | Der Buchungspreis in Abhängigkeit zur Nachfrage wird durch folgende Formel berechnet:<br>(1 + 0.5 * (1 - exp(-3 * Anzahl Buchungen / Mögliche Buchungen)))|
| FA4.1.3 | Liegt der Abflug Termin in ferner Zukumft ist der Preis niedriger. Der Preis steigt an bis zum Abflugtermin |
| FA4.1.4 | Der Buchungspreis in Abhängigkeit zurzeit wird durch folgende Formel berechnet:<br>(1 + 0.5 * (1 - exp(-3 * t / T)))<br>T stellt den Zeitraum von einer Woche da und t der Zeitraum von einer Woche vor dem Flug bis zur aktuellen Zeit. Sollte t vor T liegen ist der Faktor 1 |
| FA4.1.5 | Die in FA4.1.2 und FA4.1.4 beschriebenen Formeln ergeben einen Faktor, der mit dem originalen Flugpreis multipliziert wird. |
| FA4.2 | Es werden Promotions-Programme auf der eigenen Website angezeigt für eigene Flüge |
| FA5.1 | Bei Flugänderungen werden dei Fluggäse per E-Mail benachrichtigt |
| FA5.2 | Die Benachrichtigung erfolgt automatisch durch das System sollte sich der gebuchte Flug verzögern |
| FA6.1 | Kunde und Personal loggen sich auf der gleichen Website ein, die Logins sind allerdings getrennt durch verschiedene Subdomains. |
| FA6.2 | Personal und Kunden haben eine getrennte Weboberfäche. Das Personal hat auf die jeweiligen Benutzergruppen angepasste Oberflächen. Der weitere Aufbau der Website wird in den Storyboards beschrieben |
| FA6.3.1 | Das Personal kann den Urlaub verwalten, die Arbeitspläne und Schichtpläne einsehen |
| FA6.3.2.1 | Das Personal kann in der Weboberfläche Urlaub anfordern und einsehn wie viel Urlaub dem Mitarbeiter noch zur Verfügung steht, sowie die schon eingetragenen Urlaubstage |
| FA6.3.2.2 | Der Benutzer kann das Start- und Enddatum seines Urlaubs eintragen, um Urlaub anzufordern |
| FA6.3.2.3 | Sollte der Urlaubswusch an einem bestimmten Tag nicht möglich sein, benachrichtigt das System den Benutzer und es wird kein Eintrag erstellt |
| FA6.3. | Zur Zeiterfassung wird von dem Mitarbeiter die Start und Endzeit der Schicht eingetragen |
| FA6.3.4 | Das Personal kann über die Weboberfläche die Schichtplän für die aktuelle Woche einsehen |
| FA6.3.5 | Die Board-Crew kann die eigenen Flüge einsehen |
| FA6.3.6 | Die Piloten können die Startzeit und die Landezeit eintragen |
| FA6.3.7 | Die Piloten könne die geschätzte Verzögerung ihres Fluges in (HH:MM) eintragen |
| FA6.3.8.1 | Der Flugleiter verfügt über den aktuellen Flugplan und kann bei Problemen in Echtzeit reagieren | 
| FA6.3.8.2 | Der Flugplan enthält alle vorhandenen Flugzeuge und den aktuell Status dieser, sowie die Start- und Landezeiten der Flüge an diesem Tag |
| FA6.4.1 | Kunden können sich registrieren, Flüge suchen, buchen, den Check-In tätigen und sehen, ob das Gepäck unterwegs ist oder an welchem Flughafen es sich befindet |
| FA6.4.2.1 | Ein Kunde kann sich über das Registrierungsformular Einen Account anlegen. Das Formular muss den Namen, Geburtsdatum, Anschrift, Zahlungsinformationen und Anmeldedaten enthalten |
| FA6.4.2.2 | Kunden unter 18 Jahren können sich nicht im Kundenportal registrieren. Die Überprüfung erfolgt durch das Geburtsdatum. |
| FA6.4.2.3 | Um ein Benutzerkonto anlegen zu können muss eine gültige Zahlungsmöglichkeit hinterlegt werden. |
| FA6.4.3.1 | Ein eingeloggter Kunde kann seine persönlichen Daten einsehen und ändern |
| FA6.4.3.2 | Ein eingeloggter Kunde kann seine getätigten Überweisungen im Kundeportal einsehen |
| FA6.4.3.4 | Der Check-In ist direkt über das Kundenportal möglich | 
| FA6.4.3.5 | Der Kunde kann sein Gepäck über das Kundenportal verfolgen |
| FA6.4.4.1 | Auf der Startseite kann ein Kunde nach Flügen suchen | 
| FA6.4.4.2 | Der Kunde kann bei der Flugsuche zwischen Hin- und Rückflug und nur Hinflug  auswählen, sowie das Hinreise- und Abreise Datum angeben |  
| FA6.4.4.3 | Der Kunde kann aus den angezeigten ergebnis den Hin und Rückflug auswählen. Dannach wir er zu Buchung weitergeleitet |
| FA6.4.5.1 | Die Kunden können die angebotenen Flüge buchen |
| FA6.4.5.2 | Eine Flugbuchung ist bis 45 Minuten vor dem Abflug möglich |
| FA6.4.5.3 | Bei der Buchung kann der Kunde auswählen, ob man am Fenster, am Mittelgang oder zwischen Fenster und Mittelgang sitzen möchte. Daraufhin wird dem Kunden automatisch ein passender Sitzplatz nach Möglichkeit zugewiesen. |
| FA6.4.5.4 | Die Buchung soll für einen eingeloggten Benutzer innerhalb von 3 Schritten möglich sein |
| FA6.4.5.5 | Nach der Buchung wird dem Kunden automatisch eine Rechnung per Mail zugestellt. |
| FA6.4.6.1 | Der Check-In soll in 3 Schritten möglich sein |
| FA6.4.6.2 | Der Check-In ist bis zu 30 Minuten vor dem Abflug möglich |
| FA6.4.6.3 | Beim Check-In kann für jeden Flug ausgewählt werden, welcher Passagier eingecheckt wird. (Hin- und Rückflug wird einzeln aufgelistet) |
| FA6.4.6.4 | Jeder Passagier erhält nach dem Check-In pro Flug eine Bordkarte |
| FA6.4.7 | Der Kunde kann nach Antritt des Fluges sein Gepäck online über das Kundenportal verfolgen. Es werden der aktuelle Standort des Gepäcks angezeigt |
| FA7.1 | Jeden Morgen um 4:00 Uhr wird eine Tagesstatistik des Vortags erstellt und ein Plan für den aktuellen Tag |
| FA7.2 | Die Tagesstatistik enthält die Auslastung, Verfügbarkeit und Rentabilität des Betriebes |
| FA7.3 | Der Tagesplan enthält die Ansicht des Flugleiters, also alle Flugzeuge und die Abflug und Landezeiten der Flugzeuge |
| FA8 | Die Simulation soll den Einsatz der Anwendung testen, um auf Funktionalität und Krisenresistenz zu prüfen. Dies erfolgt, indem zufällig Flughäfen oder Routen gesperrt werden. Außerdem kann der Ausfall von Personal oder Flugzeugen simuliert werden. |
| FA8.1 | Die Simulation erzeugt Flug-, Passagier- und Personaldaten|
| FA8.2 | Anhand dieser Daten wird das Verhalten der jeweiligen Anwendergruppen simuliert. So kann der Flughafenbetrieb nachgestellt werden |
| FA8.3 | Durch die Simulation soll das Verhalten der Software im Ausnahmezustand getestet werden. Dazu werden die in Punkt FA8 genannten Möglichkeiten benutzt, um Streiks oder Stürme nachzustellen |
| FA9 | Die Fluggesellschaft verfügt über 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets. Alle angegebenen Fugzeuge unter FA9 werden in der visuellen Darstellung des Flugleiters getrackt |
| FA10.1 | Alle drei Arten von Flugzeugen verfügen nur über eine Klasse (Economy) |
| FA10.2 | Die Sitzplätze im Inneren der Boing737 sind in zwei Dreierreihen an den Seiten gegliedert. Die Dashs hingegen bestehen nur aus Zweierreihen an den Seiten. Für jeden Flugzeugtyp wird dem Kunden angeboten, Präferenzen bei den Sitzplätzen (siehe FA6.4.5.3) anzugeben |
| FA11.1 | Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal |
| FA11.2.1 | Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit |
| FA11.2.2 | Bis zu 20% der Arbeitszeit Überstunden |
| FA11.2.3 | Das gesamte Personal hat 36 Tage Urlaub im Jahr zur Verfüging |
| FA11.2.4 | 10% der Arbeitszeit ist Bereitschaftsdienst |
| FA11.2.5 | Die Techniker arbeiten in 3 Schichten 24h, 7 Tage die Woche |
| FA12.1 | Kurze Response-Time mit Ladeanimation, damit der Benutzer sieht, dass das System im Hintergrund arbeitet. |
| FA12.2 | Update des Betriebssituationsscreens für den Flugleiter alle 2 Minuten |

# Produkteinsatz
## Anwendungsbereiche
Die Anwendung wird für eine kleine Fluggesellschaft am Flughafen Karlsruhe/Baden-Baden eingesetzt.

## Zielgruppen
Die Kunden der Fluggesellschaft sollen die Anwendung nutzen können für die Buchung.
Das Personal soll die Anwendung nutzen können für den internen Datenaustausch.

## Betriebsbedingungen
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

# Qualitätsanforderungen

| | Wichtigkeit |
|-|---|
|Robustheit| Sehr wichtig |	
|Zuverlässigkeit| Sehr wichtig |
|Korrektheit| Sehr wichtig |
|Benutzerfreundlichkeit| Wichtig |
|Effizienz (Performance der Anwendung) | Weniger wichtig |
|Portierbarkeit| Unwichtig |
|Kompatibilität| Wichtig |

# Datenmodell

## Personen

Ein Kunde benutzt die Software hauptsächlich um Flüge zu buchen und Check-Ins durchzuführen.
Dabei gibt er bei Flügen die Mitreisenden (teilweise auch Passagiere genannt) an. Ein Mitreisender ist dabei unabhängig von einem Kunden(-konto).
Ein Kunde kann ein Mitreisender sein, ein Mitreisender kann auch eine nicht registrierte Person sein.
Zusatzlich dazu gibt es auch Mitarbeiter der Fluggesellschaft. Diese sind ebenfalls unabhängig von Kunden. Möchte ein Mitarbeiter (privat) zum Beispiel einen Flug buchen, so muss er sich ebenfalls als Kunde registrieren.

### Kunde

Folgende Daten werden für einen Kunden gespeichert:
* **Vorname**
* **Nachname**
* **Geburtsdatum** (*wird verwendet für die Altersbeschränkung*)
* **Anschrift**: Straße, Postleitzahl, Ort
* **Zahlungsinfmationen** zum Bezahlen der Flugbuchungen
  * **Karteninhaber**
  * **Kartennummer**
  * **Prüfziffer**
  * **Gültig bis**
* **E-Mail** (*für Login*)
* **Passwort** (*für Login*)
* **Gebuchte Flüge**

### Mitreisender/Passagier

Ein Mitreisender gilt pro Flug. Fliegt er bei mehreren Flügen mit, so existieren im Datenmodell mehrere Mitreisende.
Die folgenden Daten werden über einen Mitreisenden erhoben:
* **Vorname**
* **Nachname**
* **Gepäckstücke**: wieviele Gepäckstücke und das jeweils maximal zulässige Gewicht
* **Eingecheckt**: Ja/Nein
  * Wenn ja: **Bordkarte** als PDF

### Mitarbeiter

Folgende Daten werden zu einen Mitarbeiter gespeichert:
* **Vorname**
* **Nachname**
* **E-Mail** (*für Login*)
* **Passwort** (*für Login*)
* **geplante Schichten**
* **Arbeitszeit** *anwesend*
* **Bereitschaft**
* **Urlaub**
* **Abteilung/Beruf/Typ**

## Flug

Über einen Flug gibt es folgende Daten:
* **Flugnummer**
* **Startflughafen**
* **Zielflughafen**
* **Passagiere**
* **Datum & Zeit: Start**: geplant und tatsächlich
* **Datum & Zeit: Landung**: geplant und tatsächlich
* **Gepäckstücke** an Bord
* **Zugeteiltes Personal** (Crew, Piloten)
* **Flugzeug**

## Buchung

Eine Buchung ist quasi ein Flug, ergänzt mit einigen zusätzlichen Informationen:
* **Flug**
* **Mitreisende**
* **Preis**

Für jeden Mitreisenden wird ebenfalls der gewählte reservierte Sitzplatz gespeichert.


## Gepäckstück

Ein Gepäckstück existiert für einen Flug und ist genau einem Mitreisenden zuzuordnen. Über ein Gepäckstück gibt es folgenden Informationen:
* **Zugehöriger Flug**
* **Zugehöriger Mitreisender**
* **Gepäckstücknummer** zur eindeutigen Identifikation (*wird generiert bei der Buchung*)
* **Status**: Beim Mitreisenden, Auf dem Gepäckband, In der Gepäckhalle, Auf dem Gepäckwagen zum Flugzeug, Im Flugzeug, Auf dem Ausgabeband

## Flugzeug

Zu einem Flugzeug gibt es folgende Daten:
* **Status**: Im Flug, Wartend, In Reparatur
* **Geplante Flüge**
* **Flugzeugtyp**

Aus dem Flugzeugtyp folgen statisch folgende Daten:
* **Reichweite**
* **Anzahl und Anordung der Sitzplätze**

## Flugplan

Der Flugplan ist eine Liste aus Flügen. Der Flugplan wiederholt sich jede Woche. Das bedeutet, dass wenn zum Beispiel ein Flug am Donnerstag in der einen Woche um 8 Uhr fliegt, dann fliegt auch in der nächsten Woche am Donnerstag ein Flug zum gleichen Ziel, zur gleichen Zeit.


# Technische Produktumgebung
## Software

- Ubuntu Server
- Web Browser (Chrome, Firefox, Safari, Edge)
- Java 11
- Angular 9
- Spring
- MySQL

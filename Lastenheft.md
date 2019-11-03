**Lastenheft**
--------------
| | |
| --- | --- |
| **Projektbezeichnung** | BadenAir |
| **Projektverantwortlicher** | Niklas Studer |
| **Verantwortlicher Lastenheft** | Julia Merettig, Friedrich Schmidt |
| **Erstellt am** | 24.10.2019 |
| **Zuletzt geändert** | 24.10.2019 |
| **Bearbeitungszustand** | In Bearbeitung |
| **Dokumentbezeichnung** | Lastenheft.md |

### Historie der Dokumentversionen
| Version | Datum | Autor | Änderungsgrund/Bemerkungen |
| --- | --- | --- | --- |
| 0.1 | 25.10.2019 | Julia Merettig, Friedrich Schmidt | Ersterstellung |
### 1. Einführung

Der Flugbetrieb eines einzelnen Flughafens mittlerer Größe unterliegt heutzutage
bereits solch einer Komplexität, dass er analog nicht mehr zu managen ist.
Fehler in der Planung, Unklarheiten in der Absprache oder Fehler in preislichen
Angaben, können zu hohen Gefahren und horrenden Kosten führen. Um einen
Flughafen zu managen muss heute auf digitale Anwendungen zugegriffen werden, die
genauer, schneller und effizienter als menschliche Planungen ablaufen können, um
einen reibungslosen Betrieb am Flughafen zu ermöglichen, die Wartezeiten und
Fehler zu minimieren und alle Beteiligten mit allen notwendigen Informationen zu
versorgen. Um den Aufwand möglichst gering zu halten und die Anwendung zu einem
hilfreichen Tool im Arbeitsalltag des Personals, wie auch der Fluggäste zu
machen, muss es intuitiv, simpel und einfach zu bedienen sein. Um Papierkrieg
völlig abzulösen, wird ein neues benutzerfreundliches System benötigt, das den
Überblick rund um den Flughafen behält.

### 2. Produktübersicht

Es soll ein System entwickelt werden, dass die Verwaltung von Flugzeugen, Flügen
und Crews umfasst, sowie die Planung von Charterflügen übernimmt. Kundenseitig
soll eine vollautomatische Reservierung, sowie Fahrpreisgestaltung anhand der
Nachfrage und automatische Benachrichtigung der Fluggäste bei Änderungen

Der Lieferumfang umfasst eine Webanwendung für Personal und Kunden, wobei beide
Gruppen ihre eigene angepasste Oberfläche haben.

### 3. Produktdetails

#### 3.1 Funktionale Anforderungen

Informationen zum Produkt:

Es werden … -\> Oberflächen

| Nummer      | Anforderungsbeschreibung                                                                                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|             | *Verwaltung der Flugzeuge und Motoren*                                                                                                                                                             |
| FA1.1       | Verwaltung der Flugzeuge -\> Welche Flugzeuge sind vorhanden?                                                                                                                                      |
| FA1.2       | Tracking der Flugzeuge -\> Wo befindet sich das Flugzeug gerade                                                                                                                                    |
| FA1.3       | Flugzeug/Motoren Wartung bei Pannen -\> Zustand des Flugzeugs und Reparatur                                                                                                                        |
|             | *Verwaltung der Flüge*                                                                                                                                                                             |
| FA2.1       | Planung der Flugstrecken -\> Von wo nach wo?                                                                                                                                                       |
| FA2.1.1     | Die Flüge sollen bis zu 12 Monate im Voraus geplant werden: Tagesdatum + 12 Monate                                                                                                                 |
| FA2.2       | Austausch von Flugzeugen, im Pannenfall                                                                                                                                                            |
| FA2.3       | Kombinationsmöglichkeiten der Flüge zur Erreichung eines Ziels                                                                                                                                     |
| FA2.4       | Um Engpässe zu vermeiden, muss der Flugleiter nach Empfehlungen des Systems in Echtzeit Maßnahmenergreifen können. (neue Reservierungen blockieren, Flugzeuge austauschen, Flugdaten ändern, etc.) |
|             | *Charterflüge*                                                                                                                                                                                     |
| FA3.1       | Planung von Charterflügen anhand der Verfügbarkeit von Flugzeugen und Crews                                                                                                                        |
| FA3.2       | Spontane Charterflüge sind möglich                                                                                                                                                                 |
|             | *Verwaltung der Flugzeuge und Motoren*                                                                                                                                                             |
| FA4.1       | Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal                                                                                                                                                                                      |				
|             | Arbeitszeiten                                                                                                                                                                                      |
| FA4.2.1     | Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit                                                                                                                                                 |
| FA4.2.2     | Bis zu 20% der Arbeitszeit Überstunden                                                                                                                                                             |
| FA4.2.3     | 6 Wochen Urlaub -\> 36 Tage                                                                                                                                                                        |
| FA4.2.4     | Urlaubswünsche bis zum 14. des Monats                                                                                                                                                              |
| FA4.2.5     | 10% der Arbeitszeit ist Bereitschaftsdienst                                                                                                                                                        |
| FA4.2.6     | Techniker arbeiten in 3 Schichten 24h 7 Tage die Woche                                                                                                                                             |
| FA4.2.7     | Am 10. des Vormonats soll der Einsatzplan des Folgemonats für die Crew verfügbar sein                                                                                                              |
|             | *Kundenanwendung*                                                                                                                                                                                  |
| FA5.1       | Vollautomatische Reservierung, ausschließlich per Internet                                                                                                                                         |
| FA5.2       | Check-In Regelung vor Antritt des Flugs                                                                                                                                                            |
| FA5.3       | Online Gepäckverfolgung                                                                                                                                                                            |
| FA5.4       | Fakturierung                                                                                                                                                                                       |
|             | *Flugpreisgestaltung*                                                                                                                                                                              |
| FA6.1       | Nachfrage regelt den Preis                                                                                                                                                                         |
| FA6.1.1     | Leeres Flugzeug bei Buchung -\> niedriger Preis                                                                                                                                                    |
| FA6.1.2     | Hohe Flugbesetzung bei Buchung -\> hoher Preis                                                                                                                                                     |
| FA6.2       | Promotion-Programme sind möglich                                                                                                                                                                   |
|             | *Benachrichtigung der Fluggäste*                                                                                                                                                                   |
| FA7.1       | Fluggäste werden bei Flugänderungen benachrichtigt                                                                                                                                                 |
| FA7.2       | Die Benachrichtigung erfolgt automatisch                                                                                                                                                           |
|             | *Benutzeroberfläche*                                                                                                                                                                               |
| FA8.1       | Kunde und Personal loggen sich auf derselben Website ein                                                                                                                                           |
| FA8.2       | Personal kann dort Urlaub verwalten, Arbeitszeiten und Schichtpläne einsehen                                                                                                                                                                                      |
| FA8.2.1     | Bord-Crew kann ebenfalls die eigenen Flüge dort einsehen                                                                                                                                           |
| FA8.2.2     | Die Crews geben Einsatzanfang und -ende per Benutzeroberfläche ein                                                                                                                                 |
| FA8.2.3     | Piloten geben Start und Landung ihres aktuellen Flugs ein                                                                                                                                          |
| FA8.2.4     | Flugleiter soll ein visuelles Bild der Betriebssituation haben können; Update alle 2 Minuten                                                                                                       |
|             | *Registrierung*                                                                                                                                                                                    |
| FA9.1       | Kunden können sich registrieren                                                                                                                                                                    |
| *Buchungen* |                                                                                                                                                                                                    |
| FA10.1      | Kunden können Flüge buchen                                                                                                                                                                         |
| FA10.2      | Flugbuchungen können bis zu 45 Minuten vor Abflug getätigt werden                                                                                                                                  |
| FA10.3      | Eingecheckt kann bis zu 30 Minuten vor Abflug werden                                                                                                                                               |
|             | *System*                                                                                                                                                                                                   |
| FA11.1      | Jeden Morgen um 04:00 Uhr ist eine volle Tagesstatistik des Vortags(Auslastung, Verfügbarkeit, Rentabilität) und der volle Plan (Wer? Was? Wohin?) des Tages zu erstellen.                         |


#### 3.2 Nichtfunktionale Anforderungen

| Nummer | Anforderungsbeschreibung                                                                             |
|--------|------------------------------------------------------------------------------------------------------|
| NA1    | Einfache Oberfläche: Registrierte Kunden sollen mit nur drei Schritten einen Flug reservieren können |
| NA2    | Glossar                                                                                              |

#### 3.3 Nice to Have:

Simulation die Flug-, Passagier, und Personaldaten erzeugt, und dementsprechend
das Verhalten der jeweiligen Anwendergruppen simuliert.

### 4. Lieferumfang

Geliefert wird:

-   ein Weboberfläche, auf die Personal und Passagiere Zugriff haben

-   Eine zentrale Steuerung, die die Programmlogik enthält

-   Datenbanken, die Flug-, Personal und Passagierdaten, erfasst und
    bereitstellt

### 5. Abnahmekriterien und Qualitätsanforderungen

-   benutzerfreundliche GUI (90% der Tester für gut befinden)

-   Response-Time unter 5s

### 6. Glossar

| Begriff              | Erläuterung                                                          |
|----------------------|----------------------------------------------------------------------|
| Charterflüge         | Im Bedarfsfall eingesetzter Flug                                     |
| Dash-Flugzeug        | Turbo-Flugzeug                                                       |
| Jet-Flugzeug         | Jet                                                                  |
| Piloten              | Dash- und Jet-Piloten                                                |
| Kabinenpersonal      | Personal für die Belange der Kunden an Board der Maschine            |
| (Bord-)Crew          | Piloten und Kabinenpersonal                                          |
| Techniker            | Angestellte zuständig für Reparaturen                                |
| Bodenpersonal        | Angestellte im Flughafen- und Rollfeldbetrieb vor Ort in Baden-Baden |
| Flughafen-Personal   | Techniker und Bodenpersonal                                          |
| Crew                 | Bord-Crew und Flughafen-Personal                                     |
| Fakturierung         | Rechnungsstellung                                                    |
| Verfolgung des Flugs | Tracking                                                             |
| Kunde                | Flugpassagier bzw. künftiger oder ehemaliger Flugpassagier           |
| Passagier            | Zahlende Kunden im Flugzeug, Fluggast                                |
| Promotion            | Werbung oder Hinweis auf einen Flug zur Förderung der Nachfrage      |
| Personal             | Gesamtes Personal der Fluggesellschaft                               |

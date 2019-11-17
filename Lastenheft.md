Lastenheft
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Lastenheft** | Julia Merettig, Friedrich Schmidt |
| **Erstellt am**                 | 24.10.2019                        |
| **Zuletzt geändert**            | 10.11.2019                        |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Lastenheft.md                     |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                      |
|---------|------------|-----------------------------------|-------------------------------------------------|
| 0.1     | 25.10.2019 | Julia Merettig, Friedrich Schmidt | Ersterstellung                                  |
| 0.2     | 03.11.2019 | Julia Merettig, Friedrich Schmidt | Erweiterungen und Anpassungen                   |
| 0.3     | 10.11.2019 | Julia Merettig                    | Übernahme Erkenntnisse Teammeeting              |
| 0.4     | 10.11.2019 | Friedrich Schmidt                 | Erweiterung der Nichtfunktionalen Anforderungen |
| 1.0     | 17.11.2019 | Julia Merettig, Friedrich Schmidt | Erste Version                                   |

### 1. Einführung

Der Flugbetrieb einer Fluggesellschaft mittlerer Größe unterliegt heutzutage
bereits solch einer Komplexität, dass er analog nicht mehr zu managen ist.
Fehler in der Planung, Unklarheiten in der Absprache oder Fehler in preislichen
Angaben, können zu hohen Gefahren und horrenden Kosten führen. Um ein
Flugunternehmen zu managen muss heute auf digitale Anwendungen zugegriffen
werden, die genauer, schneller und effizienter als menschliche Planungen
ablaufen können, um einen reibungslosen Betrieb am Flughafen zu ermöglichen, die
Wartezeiten und Fehler zu minimieren und alle Beteiligten mit allen notwendigen
Informationen zu versorgen. Um den Aufwand möglichst gering zu halten und die
Anwendung zu einem hilfreichen Tool im Arbeitsalltag des Personals, wie auch der
Fluggäste zu machen, muss es intuitiv, simpel und einfach zu bedienen sein. Um
Papierkrieg völlig abzulösen, wird ein neues benutzerfreundliches System
benötigt, das den Überblick rund um das Flugmanagement behält.

### 2. Produktübersicht

Es soll ein System entwickelt werden, dass für eine spezifische Fluggesellschaft
die Verwaltung von Flugzeugen, Flügen und Crews umfasst, sowie die Planung von
Charterflügen übernimmt. Kundenseitig soll eine vollautomatische Reservierung,
sowie Fahrpreisgestaltung anhand der Nachfrage und automatische Benachrichtigung
der Fluggäste bei Änderungen

Der Lieferumfang umfasst eine Webanwendung für Personal und Kunden, wobei beide
Gruppen ihre eigene angepasste Oberfläche haben.

### 3. Produktdetails

#### 3.1 Funktionale Anforderungen

Informationen zum Produkt:

Das Produkt besteht aus mehreren Webanwendungen, die auf die Bedürfnisse der
jeweiligen Personengruppe zugeschnitten sind. Es wird eine zentrale Seite
entwickelt, von der die Navigation zu den einzelnen Teilbereichen führt.

| Nummer    | Anforderungsbeschreibung                                                                                                                                                                            |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|           | *Verwaltung der Flugzeuge und Motoren*                                                                                                                                                              |
| FA1.1     | Verwaltung der Flugzeuge -\> Welche Flugzeuge sind vorhanden?                                                                                                                                       |
| FA1.2     | Verwaltung der Flugzeuge -\> Wie viele Flugstunden hat welches Flugzeug bereits jemals zurückgelegt?                                                                                                |
| FA1.3     | Die Dash-Flugzeuge verbinden Baden-Baden mit Flughäfen im Umkreis von 1000 Meilen (Dash-8) und 2500 Meilen (Jets)                                                                                   |
| FA1.1.3   | Die Jets verbinden Baden-Baden mit Flughäfen im Umkreis von 2500 Meilen                                                                                                                             |
| FA1.2     | Tracking der Flugzeuge -\> Wo befindet sich das Flugzeug gerade?                                                                                                                                    |
| FA1.3     | Flugzeug/Motoren Wartung bei Pannen -\> Zustand des Flugzeugs und Reparatur                                                                                                                         |
|           | *Verwaltung der Flüge*                                                                                                                                                                              |
| FA2.1     | Flugplan wird von extern eingespeist                                                                                                                                                                |
| FA2.2     | Planung der Flugstrecken -\> Startflughafen und Zielflughafen mit welchem Flugzeug?                                                                                                                 |
| FA2.2.1   | Anhand eines Algorithmus' wird basierend auf der Reichweite und Verfügbarkeit eines Flugzeuges ermittelt, welcher Flughafen von welchem Flugzeug angeflogen wird.                                   |
| FA2.2.2   | Die Flüge sollen bis zu 12 Monate im Voraus geplant werden: Tagesdatum + 12 Monate                                                                                                                  |
| FA2.3     | Notfallkonzept in Krisensituationen (Pannenfall, Unwetter etc.)                                                                                                                                     |
| FA2.4     | Um Engpässe zu vermeiden, muss der Flugleiter nach Empfehlungen des Systems in Echtzeit Maßnahmen ergreifen können. (neue Reservierungen blockieren, Flugzeuge austauschen, Flugdaten ändern, etc.) |
|           | *Verwaltung des Personals*                                                                                                                                                                          |
| FA3.1     | Personal ist im System eingespeichert. System kennt alle Mitarbeiter und verwaltet diese.                                                                                                           |
|           | *Arbeitszeiten*                                                                                                                                                                                     |
| FA3.2.4   | Urlaubswünsche können bis zum 14. des Monats eingereicht werden                                                                                                                                     |
| FA3.2.5   | Schichtplan wird automatisch generiert und ist für Mitarbeiter einsehbar                                                                                                                            |
| FA3.2.6   | Am 10. des Vormonats soll der Einsatzplan des Folgemonats für die Crew verfügbar sein                                                                                                               |
|           | *Buchung und Check-In*                                                                                                                                                                              |
| FA4.1     | Vollautomatische Sitzplatz-Reservierung                                                                                                                                          |
| FA4.2    | Check-In Regelung vor Antritt des Flugs                                                                                                                                                             |
| FA4.3     | Eingecheckt kann bis zu 30 Minuten vor Abflug werden                                                                                                                                                |
| FA4.4     | Online Gepäckverfolgung                                                                                                                                                                             |
| FA4.5     | Fakturierung                                                                                                                                                                                        |
|           | *Flugpreisgestaltung*                                                                                                                                                                               |
| FA5.1     | Flugpreis wird zweidimensional gestaltet: Nachfrage und Zeit regeln den Preis                                                                                                                       |
| FA5.1.1   | Leeres Flugzeug bei Buchung -\> niedriger Preis                                                                                                                                                     |
| FA5.1.2   | Hohe Flugbesetzung bei Buchung -\> hoher Preis                                                                                                                                                      |
| FA5.1.3   | Abflugtermin in naher Zukunft und Flugzeug zum Großteil leer -\> niedriger Preis                                                                                                                    |
| FA5.1.4   | Abflugtermin in naher Zukunft und Flugzeug fast voll belegt -\> hoher Preis                                                                                                                         |
| FA5.2     | Promotion-Programme sind möglich                                                                                                                                                                    |
|           | *Benachrichtigung der Fluggäste*                                                                                                                                                                    |
| FA6.1     | Fluggäste werden bei Flugänderungen benachrichtigt                                                                                                                                                  |
| FA6.2     | Die Benachrichtigung erfolgt automatisch                                                                                                                                                            |
|           | *Benutzeroberfläche*                                                                                                                                                                                |
| FA7.1     | Kunde und Personal loggen sich auf derselben Website ein                                                                                                                                            |
| FA7.2     | Kunde und Personal haben getrennte, auf ihre Bedürfnisse zugeschnittene Benutzeroberflächen.                                                                                                        |
|           | *Personal*                                                                                                                                                                                          |
| FA7.3.1   | Personal kann Urlaub verwalten, Arbeitszeiten und Schichtpläne einsehen                                                                                                                             |
|           | *Urlaub*                                                                                                                                                                                            |
| FA7.3.2.1 | Über eine dafür eingerichtete Oberfläche kann das Personal ihren Urlaub planen und einsehen                                                                                                         |
| FA7.3.2.2 | Hierfür muss der Benutzer Anfang und Ende des Urlaubs eingeben.                                                                                                                                     |
| FA7.3.2.3 | Sollte der Urlaub zu der eingegebenen Zeit nicht möglich sein, so wird der Benutzer darüber informiert                                                                                              |
|           | *Arbeitszeiten*                                                                                                                                                                                     |
| FA7.3.3   | Das Personal gibt zur Erfassung ihrer Arbeitszeiten Einsatzanfang und -ende über die Benutzeroberfläche ein                                                                                         |
|           | *Schichtpläne*                                                                                                                                                                                      |
| FA7.3.4   | Über eine dafür eingerichtete Oberfläche kann das Personal die Schichtpläne für die aktuelle Woche einsehen.                                                                                        |
|           | *Sonstige Oberflächen*                                                                                                                                                                              |
| FA7.3.5   | Bord-Crew kann dazu auch die eigenen Flüge einsehen                                                                                                                                                 |
| FA7.3.6   | Piloten geben Start und Landung ihres aktuellen Flugs ein                                                                                                                                           |
| FA7.3.7   | Flugleiter soll ein visuelles Bild der Betriebssituation haben können                                                                                                                               |
|           | *Kunden*                                                                                                                                                                                            |
| FA7.4.1   | Kunden können sich registrieren, Flüge suchen, buchen, den Check-In tätigen und das Gepäck verfolgen                                                                                                |
|           | *Registrierung*                                                                                                                                                                                     |
| FA7.4.2.1 | Kunden der Fluggesellschaft können sich über ein Registrierungsformular ein Benutzerkonto erstellen                                                                                                 |
| FA7.4.2.2 | Unter 18-jährige können sich NICHT registrieren                                                                                                                                                     |
| FA7.4.2.3 | Für das erfolgreiche Anlegen eines Benutzerkontos muss eine gültige Zahlungsmöglichkeit hinterlegt werden.                                                                                          |
|           | *Kundenportal*                                                                                                                                                                                      |
| FA7.4.3.1 | Ein eingeloggter Kunde hat Zugang zu seinem persönlichen Kundenportal                                                                                                                               |
| FA7.4.3.2 | Hier kann der Kunde seine persönlichen Daten, sowie seine Zahlungsart Verwalten.                                                                                                                    |
| FA7.4.3.3 | Hat der Kunde eine Buchung getätigt, so kann er diese im Kundenportal einsehen.                                                                                                                     |
| FA7.4.3.4 | Check-In ist über das Kundenportal möglich                                                                                                                                                          |
| FA7.4.3.5 | Online-Gepäckverfolgung ist über das Kundenportal erreichbar                                                                                                                                        |
|           | *Flugsuche*                                                                                                                                                                                         |
| FA7.4.4.1 | Über die Hauptseite kann ein Kunde der Fluggesellschaft nach einem Flug suchen                                                                                                                      |
| FA7.4.4.2 | Der Kunde kann vordefinierte Suchkriterien (Hin- und Rückflug, nur Hinflug, Von -\> Nach, Datum Hinreise, Datum Rückreise) angeben, damit die gewünschten Suchergebnisse angezeigt werden.          |
| FA7.4.4.3 | Aus den angezeigten Ergebnissen kann der Kunde einen Flug auswählen (Klick auf Ergebnis) und gelangt zur Buchung                                                                                    |
|           | *Buchungen*                                                                                                                                                                                         |
| FA7.4.5.1 | Kunden können angebotene Flüge buchen                                                                                                                                                               |
| FA7.4.5.2 | Flugbuchungen können bis zu 45 Minuten vor Abflug getätigt werden                                                                                                                                   |
| FA7.4.5.3 | Die Buchung eines Flugs soll nach drei (Button-) Klicks für einen eingeloggten Nutzer abgeschlossen sein                                                                                            |
|           | *Check-In*                                                                                                                                                                                          |
| FA7.4.6.1 | Der Check-In für einen gebuchten Flug soll nach drei (Button-) Klicks abgeschlossen sein                                                                                                            |
| FA7.4.6.2 | Beim Check-In sind Präferenzen bei Sitzplätzen anwählbar (Fenster F, Mitte M, Gang G)                                                                                                               |
|           | *Online Gepäckverfolgung*                                                                                                                                                                           |
| FA7.4.7   | Der Kunde kann nach Antritt des Fluges sein Gepäck online über das Kundenportal verfolgen.                                                                                                          |
|           | *System*                                                                                                                                                                                            |
| FA8       | Jeden Morgen um 04:00 Uhr ist eine volle Tagesstatistik des Vortags (Auslastung, Verfügbarkeit, Rentabilität) und der volle Plan (Wer? Was? Wohin?) des Tages zu erstellen.                         |
|           | *Simulation*                                                                                                                                                                                        |
| FA9       | Die Simulation soll den Einsatz der Anwendung testen, um auf Funktionalität und Krisenresistenz zu prüfen.                                                                                          |
| FA9.1     | Es werden Flug-, Passagier-, und Personaldaten erzeugt.                                                                                                                                             |
| FA9.2     | Anhand dieser Daten wird das Verhalten der jeweiligen Anwendergruppen simuliert.                                                                                                                    |
| FA9.3     | Verhalten in Krisensituationen, wie Stürmen oder Streik wird durch die Simulation ausgelöst.                                                                                                        |

#### 3.2 Nichtfunktionale Anforderungen

| Nummer  | Anforderungsbeschreibung                                                                                                                                   |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NA1     | Glossar                                                                                                                                                    |
|         | *Eckdaten Flugzeuge*                                                                                                                                       |
| NA2.1   | Die Fluggesellschaft verfügt über 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets                                          |
| NA2.1.1 | Die 5 Dash-8-400er haben ein Fassungsvermögen von maximal 68 Passagieren. Die 3 Dash-8-200er fassen maximal 38 Passagiere                                  |
| NA2.1.2 | Die zwei Boing737-400er Jets fassen ein Maximum von 188 Passagieren                                                                                        |
| NA2.2   | Alle drei Arten von Flugzeugen verfügen nur über eine Klasse (Economy)                                                                                     |
| NA2.3   | Die Sitzplätze im Inneren der Boing737 sind in zwei Dreierreihen an den Seiten gegliedert. Die Dashs hingegen bestehen nur aus Zweierreihen an den Seiten. |
|         | *Eckdaten Personal*                                                                                                                                        |
| NA2.1   | Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal                                                             |
|         | Arbeitszeiten                                                                                                                                              |
| NA3.2.1 | Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit                                                                                                         |
| NA3.2.2 | Bis zu 20% der Arbeitszeit Überstunden                                                                                                                     |
| NA3.2.3 | 6 Wochen Urlaub -\> 36 Tage                                                                                                                                |
| NA3.2.5 | 10% der Arbeitszeit ist Bereitschaftsdienst                                                                                                                |
| NA3.2.6 | Techniker arbeiten in 3 Schichten 24h 7 Tage die Woche                                                                                                     |
|         | *Benutzeranwendung*                                                                                                                                        |
| NA4.1   | Einheitliches Erscheinungsbild und damit ähnliche Usability aller Benutzeroberflächen                                                                      |
| NA4.2   | Kurze Response-Time mit Ladeanimation, damit der Benutzer sieht, dass das System im Hintergrund arbeitet.                                                  |
| NA4.3   | Update des Betriebssituationsscreens für den Flugleiter alle 2 Minuten                                                                                     |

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
| Dash-Flugzeug        | Turbo-Flugzeug                                                       |
| Jet-Flugzeug         | Jet                                                                  |
| Piloten              | Dash- und Jet-Piloten                                                |
| Kabinenpersonal      | Personal für die Belange der Kunden an Bord der Maschine             |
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
| Benutzer             | Anwender der Benutzeroberfläche                                      |

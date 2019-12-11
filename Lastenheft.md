Lastenheft
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Lastenheft** | Julia Merettig, Friedrich Schmidt |
| **Erstellt am**                 | 24.10.2019                        |
| **Zuletzt geändert**            | 26.11.2019                        |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Lastenheft.md                     |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 25.10.2019 | Julia Merettig, Friedrich Schmidt | Ersterstellung                                             |
| 0.2     | 03.11.2019 | Julia Merettig, Friedrich Schmidt | Erweiterungen und Anpassungen                              |
| 0.3     | 10.11.2019 | Julia Merettig                    | Übernahme Erkenntnisse Teammeeting                         |
| 0.4     | 10.11.2019 | Friedrich Schmidt                 | Erweiterung der Nichtfunktionalen Anforderungen            |
| 1.0     | 17.11.2019 | Julia Merettig, Friedrich Schmidt | Erste Version                                              |
| 1.1     | 26.11.2019 | Friedrich Schmidt                 | NA4.1, NA4.2, FA6.3.7, FA6.4.5.3 und FA6.4.5.5 hinzugefügt |
| 1.2     | 26.11.2019 | Julia Merettig                 | Korrekturen nach Discordgespräch |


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
| FA1.4   | Die Jets verbinden Baden-Baden mit Flughäfen im Umkreis von 2500 Meilen                                                                                                                             |
| FA1.5     | Tracking der Flugzeuge anhand der Flugplandaten in der Datenbank -\> An welchem Flughafen steht das Flugzeug bzw. von wo nach wo ist es unterwegs?                                                                                                                                    |
| FA1.6     | Flugzeug/Motoren Wartung bei Pannen -\> Zustand des Flugzeugs und Reparatur                                                                                                                         |
|           | *Verwaltung der Flüge*                                                                                                                                                                              |
| FA2.1     | Flugplan wird von einem Mitarbeiter des Flughafen vor Inbetriebnahme der Software angegeben. Die Software versucht dann sich an diesen Plan zu halten und Verspätungen oder Ausfälle auszugleichen.                                                                                                                                                                |
| FA2.2     | Planung der Flugstrecken -\> Startflughafen und Zielflughafen mit welchem Flugzeug?                                                                                                                 |
| FA2.2.1   | Anhand eines Algorithmus' wird basierend auf der Reichweite und Verfügbarkeit eines Flugzeuges ermittelt, welcher Flughafen von welchem Flugzeug angeflogen wird, sofern der Flugplan nicht mehr eingehalten werden kann.                                   |
| FA2.2.2   | Die Flüge sollen bis zu 12 Monate im Voraus geplant werden: Tagesdatum + 12 Monate                                                                                                                  |
| FA2.3     | Sollte eine Ausnahmesituation bestehen (Flughafen ist nicht erreichbar; eine Route kann durch beispielsweise einen Sturm nicht geflogen werden; Flugzeug ist kaputt; Personal fehlt) werden von dem Algorithmus Alternativen angeboten. Diese Alternativen sind: den Flug ausfallen lassen; eine Verspätung akzeptieren; Flug mit einem Reserveflugzeug durchführen; Personal im Bereitschaftsdienst einsetzen.                                                                                                                                     |
| FA2.4     | Um Engpässe zu vermeiden, muss der Flugleiter nach Empfehlungen des Systems in Echtzeit Maßnahmen ergreifen können. Die möglichen Aktionen, um solche Engpässe zu vermeiden sind unter FA2.3 aufgeführt. |
|
| FA2.5     | Sollte ein Flug ausfallen sperrt das System automatisch neue Buchungen.
|
|           | *Verwaltung des Personals*                                                                                                                                                                          |
| FA3.1     | Personal ist im System eingespeichert. System kennt alle Mitarbeiter und verwaltet diese.                                                                                                           |
|           | *Arbeitszeiten*                                                                                                                                                                                     |
| FA3.2.1   | Urlaubswünsche können nur für frühestens den Folgemonat eingereicht werden und müssen bis zum 10. des Vormonats eingereicht werden, damit das System ausreichend Zeit für die Planung hat.                                                                                                                                     |
| FA3.2.2   | Schichtplan wird automatisch generiert und ist für Mitarbeiter einsehbar                                                                                                                            |
| FA3.2.3   | Am 10. des Vormonats soll der Einsatzplan des Folgemonats für die Crew verfügbar sein                                                                                                               |
|           | *Flugpreisgestaltung*                                                                                                                                                                               |
| FA4.1     | Flugpreis wird zweidimensional gestaltet: Nachfrage und Zeit regeln den Preis                                                                                                                       |
| FA4.1.1   | Leeres Flugzeug bei Buchung -\> niedriger Preis.                                                                                                                                                      |
| FA4.1.2   | Hohe Flugbesetzung bei Buchung -\> hoher Preis                                                                                                                                                      |
| FA4.1.3   | Der Buchungspreis wird also um folgenden Faktor erweitert: (1 + 0.5 * (1 - exp(-3 * Anzahl Buchungen / Mögliche Buchungen))).
|
| FA4.1.4   | Abflugtermin in ferner Zukunft -\> niedriger Preis                                                                                                                    |
| FA4.1.5   | Abflugtermin in naher Zukunft  -\> hoher Preis                                                                                                                         |
| FA4.1.6   | Der Buchungspreis wird also um folgenden Faktor erweitert: (1 + 0.5 * (1 - exp(-3 * t / T))). Hierbei ist T ein Zeitraum von einer Woche und t der Zeitraum von einer Woche vor dem Flug bis zur aktuellen Zeit. Wenn t vor T liegt soll der Faktor 1 sein.
|
| FA4.2     | Promotion-Programme sind möglich                                                                                                                                                                    |
|           | *Benachrichtigung der Fluggäste*                                                                                                                                                                    |
| FA5.1     | Fluggäste werden bei Flugänderungen per E-Mail benachrichtigt                                                                                                                                                  |
| FA5.2     | Die Benachrichtigung erfolgt automatisch                                                                                                                                                            |
|           | *Benutzeroberfläche*                                                                                                                                                                                |
| FA6.1     | Kunde und Personal loggen sich auf derselben Website ein. Je nach Benutzergruppe wird man dann bei erfolgreichem Login auf die passende Website weitergeleitet.                                                                                                                                            |
| FA6.2     | Kunde und Personal haben getrennte, auf ihre Bedürfnisse zugeschnittene Benutzeroberflächen. Der Aufbau dieser Benutzeroberflächen wird bei den Storyboards beschrieben.                                                                                                       |
|           | *Personal*                                                                                                                                                                                          |
| FA6.3.1   | Personal kann Urlaub verwalten, Arbeitszeiten und Schichtpläne einsehen                                                                                                                             |
|           | *Urlaub*                                                                                                                                                                                            |
| FA6.3.2.1 | Über eine dafür eingerichtete Oberfläche kann das Personal ihren Urlaub beantragen und einsehen                                                                                                         |
| FA6.3.2.2 | Hierfür muss der Benutzer Anfang und Ende des Urlaubs eingeben.                                                                                                                                     |
| FA6.3.2.3 | Sollte der Urlaub zu der eingegebenen Zeit nicht möglich sein, so wird der Benutzer darüber informiert und der Urlaub wird nicht in das System eingetragen.                                                                                              |
|           | *Arbeitszeiten*                                                                                                                                                                                     |
| FA6.3.3   | Das Personal gibt zur Erfassung ihrer Arbeitszeiten Einsatzanfang und -ende über die Benutzeroberfläche ein                                                                                         |
|           | *Schichtpläne*                                                                                                                                                                                      |
| FA6.3.4   | Über eine dafür eingerichtete Oberfläche kann das Personal die Schichtpläne für die aktuelle Woche einsehen.                                                                                        |
|           | *Sonstige Oberflächen*                                                                                                                                                                              |
| FA6.3.5   | Bord-Crew kann dazu auch die eigenen Flüge einsehen                                                                                                                                                 |
| FA6.3.6   | Piloten geben Start und Landung ihres aktuellen Flugs ein                                                                                                                                           |
| FA6.3.7   | Piloten können eine voraussichtliche Verspätung (in HH:MM) ihres Flugs angeben                                                                                                                                           |
| FA6.3.8   | Flugleiter soll ein visuelles Bild der Betriebssituation haben. Der Aufbau dieses Bildes wird in dem dazugehörigen Storyboard beschrieben.                                                                                                                               |
|           | *Kunden*                                                                                                                                                                                            |
| FA6.4.1   | Kunden können sich registrieren, Flüge suchen, buchen, den Check-In tätigen und sehen, ob das Gepäck unterwegs ist oder an welchem Flughafen es sich befindet.                                                                                                |
|           | *Registrierung*                                                                                                                                                                                     |
| FA6.4.2.1 | Kunden der Fluggesellschaft können sich über ein Registrierungsformular ein Benutzerkonto erstellen                                                                                                 |
| FA6.4.2.2 | Unter 18-jährige können sich NICHT registrieren                                                                                                                                                     |
| FA6.4.2.3 | Für das erfolgreiche Anlegen eines Benutzerkontos muss eine gültige Zahlungsmöglichkeit hinterlegt werden.                                                                                          |
|           | *Kundenportal*                                                                                                                                                                                      |
| FA6.4.3.1 | Ein eingeloggter Kunde hat Zugang zu seinem persönlichen Kundenportal                                                                                                                               |
| FA6.4.3.2 | Hier kann der Kunde seine persönlichen Daten, sowie seine Zahlungsart Verwalten.                                                                                                                    |
| FA6.4.3.3 | Hat der Kunde eine Buchung getätigt, so kann er diese im Kundenportal einsehen.                                                                                                                     |
| FA6.4.3.4 | Check-In ist über das Kundenportal möglich                                                                                                                                                          |
| FA6.4.3.5 | Online-Gepäckverfolgung ist über das Kundenportal erreichbar                                                                                                                                        |
|           | *Flugsuche*                                                                                                                                                                                         |
| FA6.4.4.1 | Über die Hauptseite kann ein Kunde der Fluggesellschaft nach einem Flug suchen                                                                                                                      |
| FA6.4.4.2 | Der Kunde kann vordefinierte Suchkriterien (Hin- und Rückflug, nur Hinflug; Von -\> Nach; Datum Hinreise; Datum Rückreise) angeben, damit die gewünschten Suchergebnisse angezeigt werden.                                                                                                                                                                                         |
| FA6.4.4.3 | Aus den angezeigten Ergebnissen kann der Kunde einen Flug auswählen (Klick auf Ergebnis) und gelangt zur Buchung                                                                                                                                                                                         |
|           | *Buchungen*                                                                                                                                                                                         |
| FA6.4.5.1 | Kunden können angebotene Flüge buchen                                                                                                                                                               |
| FA6.4.5.2 | Flugbuchungen können bis zu 45 Minuten vor Abflug getätigt werden                                                                                                                                   |
| FA6.4.5.3 | Bei der Buchung sind Präferenzen bei Sitzplätzen anwählbar (Fenster F, Mitte M, Gang G). Diese Präferenzen können bei zu hoher Buchungszahl nicht für alle Fluggäste erfüllt werden.                                                                                             |
| FA6.4.5.4 | Die Buchung eines Flugs soll nach drei (Button-) Klicks für einen eingeloggten Nutzer abgeschlossen sein                                                                                            |
| FA6.4.5.5 | Nach der Buchung erhält der Kunde eine Rechnung (Fakturierung) per E-Mail zugeschickt                                                                                             |
|           | *Check-In*                                                                                                                                                                                          |
| FA6.4.6.1 | Der Check-In für einen gebuchten Flug soll nach drei (Button-) Klicks abgeschlossen sein                                                                                                            |
| FA6.4.6.2     | Eingecheckt kann bis zu 30 Minuten vor Abflug werden                                                                                                                                                |
| FA6.4.6.3    | Check-In Regelung vor Antritt des Flugs                                                                                                                                                             |
|           | *Online Gepäckverfolgung*                                                                                                                                                                           |
| FA6.4.7   | Der Kunde kann nach Antritt des Fluges sein Gepäck online über das Kundenportal verfolgen. Es wird angezeigt, ob das Gepäck noch unterwegs ist, oder an welchem es sich befindet.                                                                                                          |
|           | *System*                                                                                                                                                                                            |
| FA7       | Jeden Morgen um 04:00 Uhr ist eine volle Tagesstatistik des Vortags (Auslastung, Verfügbarkeit, Rentabilität) und der volle Plan (Ansicht des Flugleiters) des Tages zu erstellen.                         |
|           | *Simulation*                                                                                                                                                                                        |
| FA8       | Die Simulation soll den Einsatz der Anwendung testen, um auf Funktionalität und Krisenresistenz zu prüfen. Dies erfolg, indem zufällig Flughäfen oder Routen gesperrt werden. Außerdem kann der Ausfall von Personal oder Flugzeugen simuliert werden.                                                                                         |
| FA8.1     | Es werden Flug-, Passagier-, und Personaldaten erzeugt.                                                                                                                                             |
| FA8.2     | Anhand dieser Daten wird das Verhalten der jeweiligen Anwendergruppen simuliert.                                                                                                                    |
| FA8.3     | Durch die Simulation soll das Verhalten der Software im Ausnahmezustand getestet werden. Dazu werden die in Punkt FA8 genannten Möglichkeiten benutzt, um Streiks oder Stürme nachzustellen.                                                                                                        |
|         | *Eckdaten Flugzeuge*                                                                                                                                       |
| FA9.1   | Die Fluggesellschaft verfügt über 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets                                          |
| FA9.1.1 | Die 5 Dash-8-400er haben ein Fassungsvermögen von maximal 68 Passagieren. Die 3 Dash-8-200er fassen maximal 38 Passagiere                                  |
| FA9.1.2 | Die zwei Boing737-400er Jets fassen ein Maximum von 188 Passagieren                                                                                        |
| FA10.2   | Alle drei Arten von Flugzeugen verfügen nur über eine Klasse (Economy)                                                                                     |
| FA10.3   | Die Sitzplätze im Inneren der Boing737 sind in zwei Dreierreihen an den Seiten gegliedert. Die Dashs hingegen bestehen nur aus Zweierreihen an den Seiten. |
|         | *Eckdaten Personal*                                                                                                                                        |
| FA11.1   | Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal                                                             |
|         | Arbeitszeiten                                                                                                                                              |
| FA11.2.1 | Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit                                                                                                         |
| FA11.2.2 | Bis zu 20% der Arbeitszeit Überstunden                                                                                                                     |
| FA11.2.3 | 6 Wochen Urlaub -\> 36 Tage                                                                                                                                |
| FA11.2.4 | 10% der Arbeitszeit ist Bereitschaftsdienst                                                                                                                |
| FA11.2.5 | Techniker arbeiten in 3 Schichten 24h 7 Tage die Woche                                                                                                     |
|           | *Benutzeranwendung*                                                                                                                                                                              |
| FA12.1   | Kurze Response-Time mit Ladeanimation, damit der Benutzer sieht, dass das System im Hintergrund arbeitet.                                                  |
| FA12.2   | Update des Betriebssituationsscreens für den Flugleiter alle 2 Minuten                                                                                                                                                                                         |

#### 3.2 Nichtfunktionale Anforderungen

| Nummer  | Anforderungsbeschreibung                                                                                                                                   |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NA1     | Glossar                                                                                                                                                    |
|         | *Benutzeranwendung*                                                                                                                                        |
| NA2   | Einheitliches Erscheinungsbild und damit ähnliche Usability aller Benutzeroberflächen                                                                                                                                                         |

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

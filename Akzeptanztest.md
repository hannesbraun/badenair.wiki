# Akzeptanztest
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer |
| **Verantwortlicher Pflichtenheft** | Denis Block, Janes Heuberger |
| **Erstellt am**                 | 09.12.2019 |
| **Zuletzt geändert**            | 09.12.2019 |
| **Bearbeitungszustand**         | In Bearbeitung |
| **Dokumentbezeichnung**         | Akzeptanztest.md |

### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 09.12.2019 | Denis Block, Janes Heuberger      | Ersterstellung                                             |

### Akzeptanztests

| Nummer    | Akzeptanztest                       | Anforderung |
|-----------|-------------------------------------|-------------|
| AT1.1     | Es werden alle Flugzeuge angezeigt. | FA1.1       |
| AT1.2     | Es wird für jedes Flugzeug angezeigt wie viele Flugstunden es auf dem Konto hat. | FA1.2 |
| AT1.3     | Es gibt kein Dash-Flugzeug, das mehr als 1000 Meilen pro Flug zurücklegt. | FA1.3 |
| AT1.4     | Es gibt keinen Jet, der mehr als 2500 Meilen pro Flug zurücklegt. | FA1.4 |
| AT1.5     | Für jedes Flugzeug wird der korrekte aktuelle Standort angezeigt. | FA1.5 |
| AT1.6.1   | Der Zustand aller Flugzeuge kann eingesehen werden. | FA1.6 |
| AT1.6.2   | Bei Bedarf kann eine Reparatur angeordnet werden. | FA1.6 |
| AT2.1.1   | Der eingegebene Flugplan wird auf Korrektheit überprüft. | FA2.1 |
| AT2.1.2   | Der eingegebene Flugplan wird korrekt angezeigt. | FA2.1 |
| AT2.2     | Für jeden Start- und Zielflughafen wird ein passendes Flugzeug ermittelt. | FA2.2 |
| AT2.2.1   | Das vom Algorithmus ermittelte Flugzeug ist das optimalste Flugzeug für den Flug | FA2.2.1 |
| AT2.2.2   | Der Flugplan für die nächsten 12 Monate ist einsehbar. | FA2.2.2 |
| AT2.3     | Im Falle einer Kriesensituaton wird der Flugplan angepasst. | FA2.3 |
| AT2.4     | Bei Engpässen werden Maßnahmen des Flugleiters in Echtzeit im Flugplan umgesetzt. | FA2.4 |
| AT3.1     | Es liegen zu jedem Mitarbeiter alle relevanten informationen im System vor. | FA3.1 |
| AT3.2.1   | Urlaubsanfragen nach dem 10. des jeweiligen Monats sind nicht möglich. | FA3.2.1 |
| AT3.2.2.1 | Der Schichtplan wird korrekt generiert (Berücksichtigung von Urlaubstagen und Krankheitsfällen). | FA3.2.2 |
| AT3.2.2.2 | Mitarbeiter können den Schichtplan jederzeit einsehen. | FA3.2.2, FA6.3.1, FA6.3.4 |
| AT3.2.3   | Der Einsatzplan für alle Crewmitglieder ist am 10. des Vormonats in dem er gilt verfügbar. | FA3.2.3 |
| AT4.1     | Der Flugpreis wird entsprechend der Kriterien in FA4.1.x berechnet. | FA4.1 |
| AT4.2     | Promotion-Programme sind möglich. | FA4.2 |
| AT5.1     | Bei Flugänderungen werden die Fluggäste des geänderten Fluges benachrichtigt. | FA5.1 |
| AT5.2     | Für die Benachrichtigung aus FA5.1 ist keine Aktion von einem Mitarbeiter nötig (Vollautomatisch). | FA5.2 |
| AT6.1     | Kunden und Mitarbeiter melden sich über die selbe Web-Oberfläche an. | FA6.1 |
| AT6.2     | Nach der Anmeldung (FA6.1) wird man automatisch auf die richtige Oberfläche weitergeleitet. | FA6.2 |
| AT6.3.1.1 | Das Personal kann seine verfügbaren Urlaubstage einsehen. | FA6.3.1 |
| AT6.3.1.2 | Das Personal kann Urlaubsanfragen erstellen. | FA6.3.1 |
| AT6.3.2.1 | Die Oberfläche zur Verwaltung des Urlaubes ist für das Personal zugänglich und zeigt alle Informationen zum Urlaub an. | FA6.3.2.1
| AT6.3.2.2 | Es kann eingegeben werden in welchem Zeitraum der Urlaub stattfinden soll. | FA6.3.2.2 |
| AT6.3.2.3 | Der Mitarbeiter wird benachrichtigt, wenn der Urlaub in diesem Zeitraum nicht möglich ist. | FA6.3.2.3 |
| AT6.3.5   | Die jeweiligen Flüge der Bord-Crew werden für die Bord-Crew angezeigt. | FA6.3.5 |
| AT6.3.6   | Start und Landung des aktuellen Fluges wird bei Eingabe vom Piloten korrekt im System erfasst. | FA6.3.6 |
| AT6.3.7   | Verspätungen werden bei Eingabe vom Piloten korrekt im System erfasst. | FA6.3.7 |
| AT6.3.8.1 | Ein visuelles Bild der aktuellen Betriebssituation wird generiert. | FA6.3.8
| AT6.3.8.2 | Der Flugleiter kann dieses Bild einsehen. | FA6.3.8
| AT6.4.1   | Ein registrierter Kunde kann Flüge suchen, buchen, bezahlen und sein Gepäck verfolgen. | FA6.4.1 |
| AT6.4.2.1 | Die Registrierung ist auf einer eigenen Oberfläche realisiert. | FA6.4.2.1 |
| AT6.4.2.2 | Für unter 18-Jährige ist es nicht möglich, sich zu registrieren. | FA6.4.2.2 |
| AT6.4.2.3 | Registrierung nur möglich, wenn eine Zahlungsmöglichkeit hinterlegt wird. | FA6.4.2.3 |
| AT6.4.3.1 | Ein eingeloggter Kunde kann seine persönlichen Daten (Zahlungsinformationen, Name, Adresse, ...) einsehen und ändern. | FA6.4.3.1, FA6.4.3.2 |
| AT6.4.3.3 | Alle bisherigen Buchungen können im Kundenportal eingesehen werden. | FA6.4.3.3 |
| AT6.4.3.4 | Check-In ist über das Kundenportal möglich. | FA6.4.3.4 |
| AT6.4.3.5 | Das Gepäck kann verfolgt werden. | FA6.4.3.5 |
| AT6.4.4.1 | Die Suchergebnisse beinhalten nur verfügbare Flüge (freie Plätze). | FA6.4.4.1 |
| AT6.4.4.2 | Die Suchergebnisse werden nach den eingegebenen Suchkriterien gefiltert. | FA6.4.4.2 |
| AT6.4.4.3 | Bei einem Klick auf ein Suchergebnis gelangt man zur Buchung. | FA6.4.4.3 |
| AT6.4.5.1 | Es gibt die Möglichkeit angebotene Flüge zu buchen. | FA6.4.5.1 |
| AT6.4.5.2 | Es ist bis 45 Minuten vor dem Flug möglich den Flug zu buchen. | FA6.4.5.2 |
| AT6.4.5.3 | Es ist möglich einen bevorzugten Platz bei der Buchung auszuwählen. | FA6.4.5.3 |
| AT6.4.5.4 | Für eingeloggte User benötigt es maximal 3 Schritte, um einen Flug zu buchen. | FA6.4.5.4 |
| AT6.4.5.5 | Nach der Buchung erhält der Kunde eine E-Mail mit der Rechnung/Bestätigung. | FA6.4.5.5 |
| AT6.4.6.1 | Der Check-In erfolgt in nicht mehr als 3 Schritten. | FA6.4.6.1 |
| AT6.4.6.2 | Check-Ins nach 30 Minuten vor Abflug sind nicht möglich. | FA6.4.6.2 |
| AT6.4.6.3 | ? | FA6.4.6.3 |
| AT6.4.7   | Für jeden Flug werden für den Kunden seine Gepäckstücke und deren aktueller Status angezeigt. | FA6.4.7 |
| AT7       | Jeden Morgen um 04:00 Uhr ist eine volle Tagesstatistik des Vortags (Auslastung, Verfügbarkeit, Rentabilität) und der volle Plan (Wer? Was? Wohin?) verfügbar. | FA7 |
| AT8       | Die Simulation simuliert einen realitätsgetreuen Ablauf der Anwendung. | FA8 |
| AT8.1     | Von der Simulation generierte Flug-, Passagier-, und Personaldaten sind fehlerfrei. | FA8.1 |
| AT8.2     | Das Verhalten der jeweiligen Anwendergruppen wird realitätsgetreu simuliert. | FA8.2 |
| AT8.3     | Die Simulation erzeugt Krisensituationen, um die Reaktion der Anwendung zu testen. | FA8.3 |
| AT9.1     | Die Fluggesellschaft verfügt über 8 Propeller-Flugzeuge des Typs Dash-8 (5x -400 und 3x -200) und 2 B737-400 Jets. | FA9.1 |
| AT9.1.1   | Die 5 Dash-8-400er haben ein Fassungsvermögen von maximal 68 Passagieren. Die 3 Dash-8-200er fassen maximal 38 Passagiere. | FA9.1.1 |
| AT9.1.2   | Die zwei Boing737-400er Jets fassen ein Maximum von 188 Passagieren. | FA9.1.2 |
| AT10.2    | In allen Flugzeugen gibt es ausschließlich die Economy Klasse. | FA10.2 |
| AT10.3    | Die Sitzplätze im Inneren der Boing737 sind in zwei Dreierreihen an den Seiten gegliedert. Die Dashs hingegen bestehen nur aus Zweierreihen an den Seiten. | FA10.3 |
| AT11.1    | Personal: 40 Dash-Piloten, 10-Jet-Piloten, 200 Kabinenpersonal, 30 Techniker, 20 Bodenpersonal. | FA11.1 |
| AT11.2.1  | Regelarbeitszeit ist 40h/Woche; davon 20h Flugzeit. | FA11.2.1 |
| AT11.2.2  | Bis zu 20% der Arbeitszeit können Überstunden sein. | FA11.2.2 |
| AT11.2.3  | 6 Wochen Urlaub -> 36 Tage. | FA11.2.3 |
| AT11.2.4  | 10% der Arbeitszeit ist Bereitschaftsdienst. | FA11.2.4 |
| AT11.2.5  | Techniker arbeiten in 3 Schichten 24h 7 Tage die Woche. | FA11.2.5 |
| AT12.1    | Bei Hintergrundarbeiten des Systems wird eine Ladeanimation angezeigt. | FA12.1 |
| AT12.2    | Der Betriebssituationsscreen wird alle 2 Minuten neu generiert. | FA12.2 |

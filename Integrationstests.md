Integrationstests
----------

| **Projektbezeichnung**          | BadenAir                          |
|---------------------------------|-----------------------------------|
| **Projektverantwortlicher**     | Niklas Studer                     |
| **Verantwortlicher Mastertestplan** | Julia Merettig |
| **Erstellt am**                 | 13.05.2020                        |
| **Zuletzt geändert**            | 14.05.2020                         |
| **Bearbeitungszustand**         | In Bearbeitung                    |
| **Dokumentbezeichnung**         | Integrationstests.md                     |
### Historie der Dokumentversionen

| Version | Datum      | Autor                             | Änderungsgrund/Bemerkungen                                 |
|---------|------------|-----------------------------------|------------------------------------------------------------|
| 0.1     | 13.05.2020 | Julia Merettig | Ersterstellung                                             |
| 0.2     | 14.05.2020 | Julia Merettig | Inhalte ergänzt                                             |


### Einleitung
Das Dokument spezifiziert die auszuführenden Integrationstests. Die Vorgänge sollen hier als Ganzes betrachtet werden und ein reibungsloses Miteinander der Teilkomponenten eines Prozesses ermöglicht werden.   

### Spezifikation
Dieses Kapitel beschäftigt sich mit der Spezifikation der einzelnen durchzuführenden Integrationstests. Ziel ist es, sicherzustellen, dass in einer Komponente angestoßenes Verhalten korrekt im Backend ankommt und dort auf die beabsichtigte Weise verarbeitet wird.
Im Dokument Systemtests wurden bereits die gewünschten Ergebnisse beschrieben. Der Testablauf zum Verifizieren dieser Ergebnisse wird in diesem Dokument genauer ausgeführt.


#### IT-01
| | |
| --- | --- |
| **Nummer** | IT-01 |
| **Beschreibung** | Wartung |
| **Spezifikation in anderem Dokument** | Systemtests - ST1.6 |

##### Testvorgehen
1. Im Reiter "Wartungsergebnisse" bei Angestellten Wartung anstoßen über Button klick. 
2. Wird Wartungsergebnis korrekt in die DB geschrieben? 
3. Wird Status auf der Seite neu gesetzt? 
4. Bei erneutem Laden der Seite ist Status immernoch aktualisiert und korrekt gesetzt?


#### IT-02
| | |
| --- | --- |
| **Nummer** | IT-02 |
| **Beschreibung** | Maßnahmen des Flugleiters |
| **Spezifikation in anderem Dokument** | Systemtests - ST2.3, ST2.4, ST2.6, ST5.1, Mastertestplan - Tec-20 |

##### Testvorgehen
1. Für ein existierendes Problem wird eine Maßnahme ausgewählt. 
2. Die Folgen der Maßnahme werden in der DB hinterlegt?
3. Der Flugplan wird den Maßnahmen entsprechend sofort aktualisiert und ist in der neuen Fassung einsichtlich?
4. Fällt ein Flug aus, wird dieser auch nicht mehr in der Flugsuche des Kunden angezeigt? (ST2.6)
6. Die Kunden, deren Flug betroffen ist, erhalten eine E-Mail? (ST5.1)

#### IT-03
| | |
| --- | --- |
| **Nummer** | IT-03 |
| **Beschreibung** | Urlaubsantrag bis -bewilligung |
| **Spezifikation in anderem Dokument** | Mastertestplan Tec-11, Systemtests - ST6.3.1 |

##### Testvorgehen
1. Urlaub wird im Frontend beantragt
2. Urlaub wird genehmigt/abgelehnt (Entscheidung korrekt?)
3. Falls genehmigt -> steht Urlaub in DB? Und wird bei Neuladen der View noch angezeigt?
4. Falls abgelehnt -> steht Urlaub nicht in DB?


#### IT-04
| | |
| --- | --- |
| **Nummer** | IT-04 |
| **Beschreibung** | Zeiterfassung Personal |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.3.3 |

##### Testvorgehen
1. Angestellter beginnt Zeiterfassung seiner Arbeit und beendet sie
2. Korrekte Zeiten stehen in DB?
3. Auf Frontend wird korrekte Zeitspanne angezeigt?


#### IT-05
| | |
| --- | --- |
| **Nummer** | IT-05 |
| **Beschreibung** | Start-, Landezeit Pilot |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.3.6 |

##### Testvorgehen
1. Pilot gibt Start- bzw. Landezeitpunkt ein
2. Tatsächlicher Start- bzw. Landezeitpunkt wird in DB geschrieben?
3. Abweichungen zum eigentlichen Start- bzw. Landezeitpunkt wirken sich auf Flugplan des Flugleiters aus?


#### IT-06
| | |
| --- | --- |
| **Nummer** | IT-06 |
| **Beschreibung** | Geschätzte Verzögerung Pilot |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.3.7 |

##### Testvorgehen
1. Pilot gibt geschätzte Verzögerung ein
2. Geschätzte Verzögerung wird in DB geschrieben?
3. Abweichungen zum eigentlichen Start- bzw. Landezeitpunkt wirken sich auf Flugplan des Flugleiters aus?


#### IT-07
| | |
| --- | --- |
| **Nummer** | IT-07 |
| **Beschreibung** | Registrierung Kunden |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.4.1.1, Mastertestplan - Tec-23 

##### Testvorgehen
1. Kunde geht auf Registrierung
2. Gibt Daten an und speichert
3. Werden Daten in DB geschrieben?
4. Kann sich der Kunde fortan mit seinen Daten anmelden?
5. Werden die Daten nach wie vor angezeigt?


#### IT-08
| | |
| --- | --- |
| **Nummer** | IT-08 |
| **Beschreibung** | Änderung Daten Kunde |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.4.3.1.2, Mastertestplan - Tec-24 |

##### Testvorgehen
1. Kunde gibt Daten an und speichert
2. Werden Daten in DB geschrieben?
3. Kann sich der Kunde auch mit neuen Zugangsdaten anmelden?
4. Werden die aktualisierten Daten angezeigt?


#### IT-09
| | |
| --- | --- |
| **Nummer** | IT-09 |
| **Beschreibung** | Buchung |
| **Spezifikation in anderem Dokument** | Systemtests - ST6.4.5.5, Mastertestplan - Tec-24 |

##### Testvorgehen
1. Kunde bucht Flug
2. Werden Daten korrekt in DB geschrieben?
3. Erhält Kunde Rechnung per E-Mail?
4. Ist Check-In möglich?


#### IT-10
| | |
| --- | --- |
| **Nummer** | IT-10 |
| **Beschreibung** | Sitzplatzwahl |
| **Spezifikation in anderem Dokument** | Mastertestplan - Tec-30 |

##### Testvorgehen
1. Kunde kann preferierten Sitzplatz auswählen?
2. Freie Plätze sind entsprechend den Daten in der DB grün, besetzte rot?
3. Kunde wählt Sitzplatz und bucht
4. Werden Daten korrekt in DB geschrieben?
5. Ist Sitzplatz ab jetzt geblocked?


#### IT-11
| | |
| --- | --- |
| **Nummer** | IT-11 |
| **Beschreibung** | Check-In |
| **Spezifikation in anderem Dokument** | Mastertestplan - Tec-32 |

##### Testvorgehen
1. Kunde kann sich für gebuchten Flug einchecken, wenn über 30 Minuten zu Startzeitpunkt?
2. Kunde checked ein
3. Steht in der DB?
4. PDF kann herunter geladen werden?


#### IT-12
| | |
| --- | --- |
| **Nummer** | IT-12 |
| **Beschreibung** | Schichtplan |
| **Spezifikation in anderem Dokument** | Mastertestplan - Tec-13 |

##### Testvorgehen
1. Schichtplan wird erzeugt?
2. Entspricht Schichtplan in der DB den Vorgaben?
3. Wird der Schichtplan der DB entsprechend im FE angezeigt?


#### IT-13
| | |
| --- | --- |
| **Nummer** | IT-13 |
| **Beschreibung** | Gepäckverfolgung |
| **Spezifikation in anderem Dokument** | Mastertestplan - Tec-22 |

##### Testvorgehen
1. Der Aufenthaltsort des Gepäcks steht korrekt in der DB?
2. Der Aufenthaltsort kann abgerufen werden?


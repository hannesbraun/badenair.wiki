# Storyboards

| Projektbezeichnung| BadenAir |
| --- | --- |
| **Projektverantwortlicher** | Niklas Studer |
| **Verantwortlicher Datenmodell** | Hannes Braun |
| **Erstellt am** | 01.02.2019 |
| **Zuletzt geändert** | 01.02.2020 |
| **Bearbeitungszustand** | In Bearbeitung |
| **Dokumentbezeichnung** | Datenmodell.md |

## Historie der Dokumentversionen
| Version | Datum | Autor | Änderungsgrund/Bemerkungen |
| --- | --- | --- | --- |
| 0.1 | 01.02.2020 | Hannes Braun | Initiale Version |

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
* **Arbeitszeit** *anwesend*
* **Bereitschaft**
* **Urlaub**
* **Abteilung/Beruf/Typ**

## Flug

Über einen Flug gibt es folgende Daten:
* **Startflughafen**
* **Zielflughafen**
* **Passagiere**
* **Datum & Zeit: Start**: geplant und tatsächlich
* **Datum & Zeit: Landung**: geplant und tatsächlich
* **Gepäckstücke** an Bord

## Buchung

Eine Buchung ist quasi ein Flug, ergänzt mit einigen zusätzlichen Informationen:
* **Flug**
* **Mitreisende**
* **Preis**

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

## Schichtplan

**To Do**
*Oder bereits in geplanter Arbeitszeit bei Mitarbeiter enthalten?*
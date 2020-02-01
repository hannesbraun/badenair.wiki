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

### Mitarbeiter

Folgende Daten werden zu einen Mitarbeiter gespeichert:
* **Vorname**
* **Nachname**
* **E-Mail** (*für Login*)
* **Passwort** (*für Login*)
* **Arbeitszeit**

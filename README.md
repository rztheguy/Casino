# Projekt Casino

Wir entwickeln eine Java-Anwendung zur Verwaltung eines fiktiven Casinos. Mitarbeitende melden sich an und verwalten Spieltische, Spielautomaten und den Kassenbestand. Für alle Buchungen verwenden wir fiktive Beträge als Beispieldaten.

## To-do

### Mitarbeitende und Login

- [ ] Mitarbeitende mit eigenen Benutzerkonten anmelden.
- [ ] Anzeigen, wer einem Tisch zugewiesen ist.
- [ ] Bei einer Kassenbuchung speichern, wer sie erfasst hat.

### Spiele und Tischverwaltung

- [ ] Spieltische mit Tischnummer und Spielart anzeigen und bearbeiten.
- [ ] Mitarbeitende einem Tisch zuweisen.
- [ ] Den Status eines Tisches ändern. Mögliche Status sind **geöffnet**, **geschlossen** und **in Wartung**.
- [ ] Einnahmen und Auszahlungen pro Tisch anzeigen. Die Differenz ergibt das Tischsaldo für den gewählten Zeitraum.

### Slotspiele und Automaten

- [ ] Automaten mit Automatennummer, Spielart und Status anzeigen.
- [ ] Automaten als geöffnet, geschlossen oder in Wartung markieren.
- [ ] Einnahmen und Auszahlungen pro Automat anzeigen. Die Differenz ergibt das Automatensaldo für den gewählten Zeitraum.

### Geldspeicher und Kasse

- [ ] Einen Anfangsbestand hinterlegen und Kassenbuchungen mit Betrag, Art und Datum erfassen.
- [ ] Buchungen bei Bedarf genau einem Tisch oder Automaten zuordnen. Allgemeine Kassenbuchungen können ohne diese Zuordnung erfasst werden.
- [ ] Den Kassenbestand aus Anfangsbestand, Einnahmen und Auszahlungen berechnen.
- [ ] Eine Buchungsliste mit Zeitraumfilter anzeigen.

## Java-GUI und SQL-Anbindung

Geplant sind ein Loginfenster und eine Hauptansicht mit den Bereichen **Spieltische**, **Automaten** und **Geldspeicher**. Die Anwendung führt ihre SQL-Abfragen über die Abiturklasse `DatabaseConnector` aus und liest die Ergebnisse mit `QueryResult` aus.

## Geplante Datenbanktabellen

| Tabelle | Inhalt |
|---|---|
| `Mitarbeiter` | Name und Anmeldedaten |
| `Spielart` | Bezeichnung der Spielart |
| `Spieltisch` | Tischnummer, Spielart, Status und optional zugewiesener Mitarbeiter |
| `Automat` | Automatennummer, Spielart und Status |
| `Kasse` | Bezeichnung und Anfangsbestand |
| `Kassenbuchung` | Kasse, Datum, Betrag, Buchungsart, erfassender Mitarbeiter und optionale Zuordnung zum Tisch oder Automaten |

Für die **3. Normalform** wird die Bezeichnung einer Spielart einmal in `Spielart` gespeichert. Tische und Automaten verweisen per Fremdschlüssel auf diese Tabelle. Kassenbestand und Salden werden aus den Buchungen berechnet. Jede Buchung fließt einmal in den Kassenbestand ein.

## Mögliche Erweiterungen

- [ ] Balkendiagramm für die Salden pro Tisch oder Automat.
- [ ] Wartungsverlauf mit Datum und Beschreibung.
- [ ] Schichtplanung mit Zuordnungen pro Tisch und Schicht.

## Abgabe

- [ ] ER-Diagramm mit Entitäten, Beziehungen und Kardinalitäten
- [ ] Datenbankschema mit Primär- und Fremdschlüsseln
- [ ] SQL-Datenbank in 3. Normalform mit Beispieldaten
- [ ] Implementationsdiagramm als UML-Klassendiagramm
- [ ] Java-GUI mit `DatabaseConnector` und `QueryResult`
- [ ] Dokumentation des Java-Codes
- [ ] Präsentation mit kurzer Live-Demo

**Live-Demo:** Anmelden, einen Tisch öffnen, einen Mitarbeiter zuweisen und eine fiktive Einnahme erfassen. Anschließend das aktualisierte Tischsaldo und den Kassenbestand zeigen.

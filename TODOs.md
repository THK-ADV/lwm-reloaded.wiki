# Labwork Chain
- Normaler Modus wie gehabt
- Punkte Modus
  - Ziel: Notenhefte und Evaluation
  - AssignmentPlan wird modelliert
  - Gruppen (Anzahl, Größe und (Teilnehmer oder Gerüst)) und Termine (Daten, Mitarbeiter und Gruppe) werden importiert (Dateiformat / Protokoll definieren). Daraus werden alle Daten im PT abgeleitet
  - Notenhefte werden im PT erstellt und veröffentlicht
- Predefined Modus
  - Ziel: Notenhefte und Evaluation
  - Keine Anmeldungen oder sonstige Chain Daten (nur Labwork)
  - Notenhefte werden dynamisch erzeugt. Scheduler pubished Events und PT komsumiert. Anmeldungen werden ebenfalls erstellt.

# Praktikum Verlauf
- Teilnahme am Praktikum kann entzogen werden
  - Gruppenzugehörigkeit wird entfernt. Anmeldungen und Notenhefte bleiben bestehen
  - Student sieht in seinem Dashboard keine Termine für das Praktikum mehr, sondern "Praktikum nicht bestanden" o.ä.
  - Durchgefallende Studenten bleiben in der Terminansicht sichtbar, werden aber besonders hervorgehoben (wie verschobene Studenten)
  - Idee: Toggle für "Alle Studenten anzeigen" (default) und "Nur Valide Studenten anzeigen"
  - Gruppen können zusammengelegt werden. Notenhefte passen sich an
  - Im Notenhefte ein Button für "Teilnahme entziehen"
  - Kann auch wieder rückgängig gemacht werden. Student sieht seine Termine wieder und taucht in der Liste valider Studenten (s.o.) auf
  - Model: (reason: String)

# Abnahmearten
- Anwesenheit wird immer gesetzt und ist binär
- Für das Zertifikat stehen 3 Modi zur Verfügung
  - Simple: bestanden, nicht bestanden, nicht gesetzt
  - Detail: gut bestanden, schlecht bestanden, durchgefallen, nicht gesetzt
  - Quantified: Punkte-Skala von min bis max
- Alle Modi müssen formal zu einem Bool evaluiert werden können
- Termin- und Leistungsgebundene Assignmentments
  - Termin: wie aktuell
  - Leistung: ohne start, end, room. nur C | B
  - Index bleibt fortlaufend
- Eval besieht sich auf alles
- Jeder AssignmentEntry hat als Type die Struktur: (A & C) | B

# Random
- Idee: In der Gruppenansicht zwei Toggle
- 1: Partner einblenden
- 2: Aktuellen Fortschritt (Anwesenheit, Testat) mit Farben anzeigen
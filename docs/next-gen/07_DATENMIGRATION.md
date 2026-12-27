# 07 · Datenmigrationskonzept

**Stand:** 27. Dezember 2026, Phase 1. **Nur ein Plan. Es wurde nichts migriert und nichts verändert.**
Die technischen Einzelheiten zu jedem Schlüssel stehen in
[DATA_MIGRATION.md](../DATA_MIGRATION.md) vom 7.11.2026. Sie gelten weiter. Dieses Dokument bringt sie
auf den Stand deines neuen Auftrags.

## 1. Kurzfassung

- Es geht um **201 Zeilen in 10 Tabellen**. Das ist wenig genug, um jeden einzelnen Eintrag
  gemeinsam durchzusehen.
- Der heikle Teil sind nicht die Mengen, sondern alte Eigenheiten: Monate ab 0, Häkchen nach
  Position, keine festen Kennungen.
- Die neue App bekommt einen **eigenen, getrennten Bereich im bestehenden Supabase-Projekt**. Die
  alten Tabellen bleiben unberührt, die alte Website läuft weiter.
- Übernommen wird **je Bereich**, erst nach Backup, Probelauf und deiner Freigabe.

## 2. Zuordnung

Deine Tabelle aus dem Auftrag, geprüft am echten Schema. Ergänzt wurde `backlog_tasks`, die in deiner
Liste fehlte.

| Alt | Zeilen | Neu | Regel | Hinweis |
|---|---|---|---|---|
| `goals`, Kalender | 70 | **Termine**, ganztägig | Datum aus dem Schlüssel, Monat plus 1 | Alle 70 ohne Uhrzeit. Als Kalendereintrag angelegt, also bleibt es ein Termin |
| `goals`, Tagesziele | 22 | **Aufgaben**, geplant für den Tag | erledigt bleibt erledigt | 12 liegen gebliebene kommen als Aufgaben ohne Tag, nicht auf heute |
| `goals` ohne Besitzer | 4 der 22 | zuerst nur **Archiv** | sichtbar machen, dann entscheidest du | Zeilen ohne Konto, vermutlich aus der Anfangszeit **[Annahme]** |
| `kanban_tasks` | 8 | **Aufgaben**, geplant für den Wochentag | Text steckt als kleiner Datensatz im Feld | erledigt und Priorität bleiben erhalten |
| `backlog_tasks` | 1 | **Aufgabe** ohne Tag | unverändert | fehlte in deiner Tabelle |
| `lists`, Matrix | 1 mit 4 Einträgen | **Aufgaben** mit Status | to do, up next, waiting, ideas werden Status | alle vier sind erledigt |
| `lists`, eigene | 8 mit 63 Einträgen | **Aufgabenlisten**, Vorschlag | Reihenfolge und Häkchen bleiben | endgültig mit [09, Abschnitt 17](09_PRODUKTSPEZIFIKATION.md), Frage P7 |
| `habits` | 10 | **Gewohnheiten** | Kennung wird übernommen | – |
| `settings`, Häkchen | 4 Häkchen | **Gewohnheitsprotokoll** | Position wird zur richtigen Gewohnheit aufgelöst | du bestätigst die vier Zuordnungen |
| `notes`, Rückblick | 1 | **Wochenrückblick** | Woche bleibt | – |
| `notes`, Tag | 1 | **Notiz** mit Datum | wird **kein** Tagebucheintrag | dein Grundsatz: nicht vermischen |
| `settings`, Rest | 5 | Einstellungen, Kalenderfarben, Schrittziel, Archiv | Werte zugeordnet | Health Hub fast leer, geht ins Archiv |
| `step_entries` | 72, täglich mehr | bleibt vorerst **dort, wo es ist** | die neue App liest mit | keine Kopie, also keine doppelte Zählung |
| `step_upload_tokens` | 1 | bleibt | – | dein Kurzbefehl läuft ohne Änderung weiter |
| `pomodoro_stats` | 0 | – | leer | Fokus-Zähler liegen nur auf den Geräten |

Dazu kommt, was nur auf deinen Geräten liegt: Fokus-Zähler, Teile des Health Hub und mögliche nie
hochgeladene Änderungen. Darum ist das Backup **jedes Geräts** nötig.

## 3. Kennungen

- **Feste neue Kennung**, berechnet aus Herkunft, altem Schlüssel, Position und Inhalt. Ein zweiter
  Lauf erzeugt dieselbe Kennung und damit keine Dublette.
- **Nachschlageliste** alt zu neu wird gespeichert. So lässt sich jeder Eintrag zurückverfolgen.
- Die alten Kennungen von Zielen und Wochenaufgaben taugen nicht als Grundlage. Das Dashboard vergibt
  sie bei jedem Speichern neu.

## 4. Ablauf je Bereich

| Schritt | Was passiert | Wer |
|---|---|---|
| 1 Sichern | Export auf jedem Gerät, dazu die komplette Cloud. Datei wird erneut gelesen und gezählt | du, mit Anleitung |
| 2 Probelauf | Umwandlung in eine leere **Prüfdatenbank** nur für diesen Zweck. Nicht in die echte und nicht in die Testdatenbank mit erfundenen Daten. Danach wird sie gelöscht | Claude Code |
| 3 Bericht | je Bereich: gefunden, übernommen, Archiv, Zweifelsfälle. Alt und neu nebeneinander | Claude Code |
| 4 Freigabe | du prüfst und sagst ja oder nein | **du** |
| 5 Schreiben | nur in den neuen Bereich, in einem Vorgang: ganz oder gar nicht | Claude Code |
| 6 Vergleichen | Anzahl vorher und nachher, Stichproben, Sichtprüfung am Handy und im Web | beide |
| 7 Umschalten | ab jetzt gilt für diesen Bereich die neue App | **du** |

**Der Probelauf darf beliebig oft laufen, das echte Schreiben genau einmal je Bereich**, direkt beim
Umschalten. Sonst würden Änderungen in der alten App zu Dubletten führen.

## 5. Zählkontrolle

Die Rechnung muss für jeden Bereich aufgehen:

> gefunden = übernommen + Archiv + bewusst ausgelassen

Stand heute wären das: 70 Termine · 18 Aufgaben aus Zielen plus 4 im Archiv · 8 Wochenaufgaben ·
1 ohne Tag · 4 Matrix · 63 Listeneinträge in 8 Listen · 10 Gewohnheiten mit 4 Häkchen · 2 Notizen.
Schritte bleiben, wo sie sind.

## 6. Rückweg

1. Alte Tabellen und alte Website bleiben unverändert und sofort nutzbar.
2. Jeder Lauf trägt eine Nummer. Ein Lauf lässt sich vollständig zurücknehmen.
3. Der neue Bereich kann als Ganzes entfernt werden, ohne die alten Daten zu berühren.
4. Schlägt etwas schwer fehl, hilft das Backup. Die Wiederherstellung wird vorher **einmal geübt**.

**Grenze.** Was du nach dem Umschalten nur in der neuen App einträgst, steht nicht in der alten. Dafür
gibt es den Export der neuen App.

## 7. Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| **kein automatisches Backup** im Gratis-Tarif | eigenes Backup vor jedem Schritt, geprüft durch erneutes Lesen |
| Monate ab 0 verschieben Einträge | Regel mit Tests, dazu Stichprobe alt neben neu |
| Häkchen landen bei der falschen Gewohnheit | nur vier Stück, du bestätigst jedes |
| ein Gerät hat neuere Daten | jedes Gerät sichern, Unterschiede anzeigen, nie still überschreiben |
| Testdaten geraten in echte Daten | Entwicklung nur in einer getrennten Datenbank mit erfundenen Daten |
| neue Tabellen stören die alte App | getrennter Bereich, nur Hinzufügen, keine Änderung an Bestehendem |
| zweites, leeres Konto | bleibt unangetastet, du entscheidest |

## 8. Abnahme

- Die Rechnung aus Abschnitt 5 geht für jeden Bereich auf.
- Ein zweiter Probelauf ergibt keine Dublette.
- Mindestens 10 Einträge je Bereich mit Datum, Status und Text geprüft, kleinere Bereiche ganz.
- Alte Tabellen vorher und nachher gleich.
- Rücknahme eines Laufs einmal erfolgreich geübt.

## 9. Was du jetzt schon tun kannst

Es gibt derzeit **kein** automatisches Backup deiner Daten. Unabhängig vom neuen Projekt lohnt sich
eine Sicherung: im Dashboard auf jedem Gerät **⋯ → Sync & Backup → Export backup** öffnen und die
Datei an einem privaten Ort ablegen. Sie enthält persönliche Daten und gehört **nicht** in dieses
öffentliche Repository. Die Datei enthält, was auf diesem Gerät liegt, nicht die ganze Cloud. Deshalb
folgt vor der Migration die vollständige Sicherung.

## 10. Entscheidungen dazu

| Nr. | Frage | Mein Vorschlag |
|---|---|---|
| D8 | 70 Kalendereinträge: Termine oder Aufgaben? | Termine, einzelne kannst du umstellen |
| D9 | Ziel jeder eigenen Liste | je Liste eine Aufgabenliste, einzelne kannst du auslassen |
| D10 | Maße, Rekorde, Health Hub | Archiv |
| D11 | Fokus-Historie von den Geräten | Archiv, kein Import |

Keine davon eilt. Sie werden vor Phase 8 gebraucht.

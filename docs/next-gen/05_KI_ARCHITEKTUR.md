# 05 · KI-Architektur

**Stand:** 27. Dezember 2026, Phase 1. Konzept, noch nichts gebaut.
**[G]** geprüft · **[I]** offizielle Seite, über den Suchindex gelesen · **[V]** Vorschlag · **[A]** Annahme.

## 1. Der Grundsatz

> Die KI schlägt vor. Die App prüft. Du entscheidest. Der Server führt aus.

Das Modell hat nie Zugriff auf die Datenbank. Es kann nur Funktionen aufrufen, die wir einzeln
freigeben, und die schreibenden davon erzeugen ausschließlich **Vorschläge**.

## 2. Ablauf einer Eingabe

```
 Du schreibst oder sprichst
      │
 App ─┤ schickt nur deinen Text und dein Login
      ▼
 Server-Funktion (Supabase, EU)
      1  prüft Login, Zustimmung und Tageslimit
      2  stellt den kleinsten nötigen Kontext zusammen
      3  fragt das Modell und erhält streng geformte Vorschläge
      4  prüft jeden Vorschlag selbst: Datum, Dubletten, Belegstelle im Text
      ▼
 Vorschlagskarten in der App: ändern · herausnehmen · genehmigen
      │ nur bestätigte
      ▼
 Server führt aus, einmalig und mit deinen Rechten
      ▼
 Bestätigung erst nach Rückmeldung der Datenbank, danach „Rückgängig“
```

Zwei Betriebsarten halten es schnell und günstig **[V]**:

- **Schnelleingabe:** ein einziger Modellaufruf, der eine Liste von Vorschlägen liefert.
- **Assistent:** Gespräch, in dem das Modell bei Bedarf Daten nachliest.

## 3. Freigabe: Status und Regeln

| Status | Bedeutung |
|---|---|
| Draft | vom Modell geliefert, noch nicht geprüft |
| Proposed | geprüft, wartet auf dich |
| Needs clarification | etwas Wichtiges fehlt, die App stellt **eine** kurze Frage |
| Approved | von dir freigegeben |
| Executing | der Server schreibt gerade |
| Completed | von der Datenbank bestätigt, rückgängig möglich |
| Failed | nicht gespeichert, dein Text und der Vorschlag bleiben erhalten |
| Rejected | von dir verworfen |
| Cancelled | zurückgezogen, zum Beispiel weil sich der Eintrag inzwischen geändert hat |

**Feste Regeln [V]**

1. **Einzeln.** Jede Karte lässt sich vorher ändern oder herausnehmen. „Genehmigen“ gilt für alle Karten,
   die übrig sind. Eine unklare Karte bleibt offen, bis die Frage beantwortet ist. Wird etwas gelöscht
   oder an Medikamenten geändert, fragt ein eigenes Fenster noch einmal nach.
2. **Du genehmigst genau das, was du siehst.** Ändert sich ein Vorschlag nach der Anzeige, gilt die
   alte Freigabe nicht mehr.
3. **Kein doppeltes Speichern.** Die Kennung des neuen Eintrags steht schon im Vorschlag. Zweimal
   ausführen ergibt trotzdem nur einen Eintrag.
4. **Folgenachrichten** ändern nur offene Vorschläge. Etwas Gespeichertes zu ändern ist immer ein
   neuer Vorschlag mit Vorher und Nachher.
5. **Löschen** legt in den Papierkorb und fragt extra nach.
6. **Medikamente** nur mit deinen eigenen Angaben, einzeln bestätigt, nie eine Dosis von der KI.

## 4. Schutz vor erfundenen und doppelten Einträgen

Die Regeln aus Abschnitt 25 deines Auftrags setzt nicht das Modell durch, sondern gewöhnlicher,
testbarer Programmcode **[V]**:

| Gefahr | Prüfung im Code |
|---|---|
| erfundener Termin | jeder Vorschlag muss die Wörter aus deinem Text nennen, aus denen er entstand. Kommen sie dort nicht vor, wird er verworfen |
| falsches Datum | der Server rechnet nach, ob „Freitag“ wirklich ein Freitag ist. Zeitzone Wien, Sommerzeit berücksichtigt |
| erfundene Wiederholung | Wiederholung nur, wenn im Text ein Wort dafür steht |
| fehlende Angabe | das Modell muss „unbekannt“ melden, nicht raten. „Um 3“ führt zu einer Rückfrage, wenn es unklar ist |
| Dublette | Suche nach ähnlichen offenen Einträgen. Treffer: „Gibt es schon. Ändern oder neu?“ |
| falsches Projekt | Zuordnung nur bei eindeutigem Namen, sonst bleibt das Feld leer |
| Plaudern löst Aktion aus | Fragen und Gespräche ergeben keine Vorschläge, eigene Testfälle dafür |

## 5. Funktionen für das Modell

**Lesen** (nur deine eigenen Daten, mit Obergrenze je Aufruf):
`get_today_context` · `get_week_overview` · `get_tasks` · `get_calendar_events` · `get_habits` ·
`get_goals` · `get_notes` · `get_journal_entries` · `get_library_items` · `find_similar_items`

**Vorschlagen** (schreibt nichts in deine Daten):
`propose_create_task` · `…_event` · `…_reminder` · `…_habit` · `…_goal` · `…_note` ·
`…_journal_entry` · `…_library_item` · `…_medication` · `propose_update_item` · `propose_move_item` ·
`propose_complete_item` · `propose_delete_item` · `revise_proposal` · `ask_clarification`

Jede Funktion hat ein festes Formular mit Pflichtfeldern. Die OpenAI-Schnittstelle kann das Modell
zwingen, sich daran zu halten (Structured Outputs, `strict`) **[I]**. Je Modul freischaltbar: Ist
das Tagebuch für die KI gesperrt, existiert die Funktion für das Modell gar nicht.

**AI Organize** für Notizen und Tagebuch: Vorschlag neben dem Original, das Original bleibt
gespeichert, auch nachdem du die neue Fassung übernommen hast.

## 6. Welches Modell

| Modell | Kennung | Eingabe / aus Zwischenspeicher / Ausgabe je 1 Mio. Token | Rolle |
|---|---|---|---|
| GPT-6.2 Sol | `gpt-6.2-sol` | 2,00 / 0,10 / 10,00 USD | erster Kandidat für alles |
| GPT-6 Luna | `gpt-6-luna` | 0,10 / 0,01 / 0,50 USD | günstiger Kandidat für einfache, klare Eingaben |
| GPT-6.1 Terra | `gpt-6.1-terra` | 1,00 / 0,05 / 5,00 USD | Mittelweg, zusätzlich mittesten |

- Beide Kennungen aus deinem Auftrag gibt es wirklich. Geprüft in der offiziellen
  OpenAI-Bibliothek **[G]**. Preise **[I]**, vor Phase 5 noch einmal direkt prüfen.
- Bei Sol funktionieren Funktionsaufrufe nur über die **Responses API** **[I]**. Das deckt sich mit
  deinem Auftrag.
- Es gibt **keine eingefrorenen Versionen** dieser Modelle, nur den laufenden Namen **[G]**. Das
  Verhalten kann sich also ändern. Deshalb wird die Testreihe regelmäßig wiederholt.
- Keines der beiden versteht Ton **[I]**. Sprache wird vorher in Text umgewandelt, entweder vom Gerät
  selbst (kostenlos) oder mit `gpt-transcribe` für rund 0,0045 USD je Minute **[I]**.
- Das Modell steht **zentral auf dem Server**, je Aufgabe eine Zeile. Ein Wechsel braucht kein
  App-Update. Eine schmale Zwischenschicht hält den Anbieter austauschbar.

**Empfehlung [V]:** mit Sol starten. Luna übernimmt die Schnelleingabe erst, wenn es in unserer
Testreihe dieselbe Fehlerfreiheit erreicht.

## 7. Was das kostet

Berechnet aus den Preisen oben. Die Mengen sind **meine Annahmen**, keine Messwerte:

| Nutzung | nur Sol | nur Terra | Luna für Eingaben, Sol für Gespräche |
|---|---|---|---|
| wenig: 5 Eingaben und 2 Fragen am Tag | 3 bis 5 USD | 2 bis 3 USD | 2 bis 3 USD |
| normal: 12 Eingaben und 6 Fragen am Tag | 8 bis 13 USD | 4 bis 6 USD | 5 bis 7 USD |
| viel: 30 Eingaben und 20 Fragen am Tag | 24 bis 36 USD | 12 bis 18 USD | 15 bis 23 USD |

Beträge je Monat, dazu je eine Wochenplanung pro Woche, bei „viel“ zwei. Umwandlung von Sprache:
5 Minuten am Tag kosten rund 0,70 USD im Monat. Verarbeitung nur in Europa: laut OpenAI plus 10 %
**[I]**.

Annahme je Aufruf: Eingabe 4.000 Token hinein, 800 heraus · Frage 10.000 hinein, 1.500 heraus ·
Wochenplanung 25.000 hinein, 5.000 heraus. Lange Denkschritte können die Ausgabe deutlich erhöhen.

**Kostenbremse, Pflicht [V]:** Zähler je Tag und Monat auf dem Server, Obergrenze zum Start 10 EUR im
Monat, danach verständlicher Hinweis statt weiterer Aufrufe. Deine Nachricht bleibt dann im Gespräch stehen
und geht nicht verloren. Für Testpersonen gilt eine eigene, kleinere Grenze je Person. Vorschlag: 2 EUR im
Monat.

## 8. Technischer Ort

- Eine Server-Funktion bei Supabase, fest auf die EU-Region der Datenbank gelegt. Ohne feste Region
  läuft sie dort, wo der Nutzer gerade ist **[G]**.
- API-Schlüssel nur im Geheimnisspeicher des Servers. Getrennte Schlüssel für Test und Betrieb.
- Grenzen im Gratis-Tarif **[G]**: höchstens 150 Sekunden je Aufruf, 2 Sekunden Rechenzeit, 256 MB.
  Warten auf das Modell zählt nicht als Rechenzeit **[A]**. Für Eingaben und Gespräche reicht das.
  Sehr lange Planungen laufen im Hintergrund.
- `store: false`, damit OpenAI die Antworten nicht zusätzlich als Verlauf ablegt. Voreingestellt
  wäre eine Speicherung von mindestens 30 Tagen **[G]**.
- **Ohne KI bleibt die App voll nutzbar.** Fällt der Anbieter aus, bleibt dein Text im Gespräch stehen, bis du
  ihn noch einmal sendest.

## 9. Gedächtnis

Standardmäßig **aus**. Jede Erinnerung ist ein eigener, lesbarer Satz mit Datum und Herkunft, den du
vorher bestätigst. Bearbeiten, löschen, alles löschen. Getrennt von Chatverläufen. Gesundheit und
andere heikle Angaben werden nie automatisch vorgeschlagen. Die KI kennzeichnet in Antworten, was
gespeichert, was aktuell und was vermutet ist.

## 10. Schutz vor eingeschleusten Anweisungen

Fremder Text, etwa aus einer Kalendereinladung, könnte versuchen, der KI Befehle zu geben.
Gegenmaßnahmen **[V]**: Inhalte werden als Daten markiert, die KI hat keinen Internetzugriff und kann
nichts verschicken, sie kann nichts freigeben, und jede Freigabe braucht deine Geste in der App. Der
Schaden ist damit auf einen falschen Vorschlag begrenzt, den du siehst.

## 11. Testreihe vor dem ersten echten Einsatz

Mindestens 60 Beispiele, 40 auf Deutsch, 20 auf Englisch, mit erfundenen Daten:

| Gruppe | Beispiel |
|---|---|
| mehrere Dinge in einem Satz | dein Beispiel mit Zahnarzt, Rechnung, Training, Wochenplanung |
| unklare Zeit | „um 3“, „nächste Woche“, „am Wochenende“ |
| Wiederholung | „jeden Sonntag“, „dreimal pro Woche“ |
| Aufgabe oder Termin | „Zahnarzt anrufen“ gegen „Zahnarzt um 10“ |
| Widerspruch | „am Freitag, den 3.“, wenn der 3. ein Samstag ist |
| Folgekorrektur | „mach daraus 19 Uhr“, ohne Dublette |
| Projektbezug | eindeutig und absichtlich uneindeutig |
| unvollständig | „da war noch was mit dem Auto“ |
| reine Unterhaltung | darf **nichts** vorschlagen |
| Fälle aus deinem Alune-Test | Buch und Serie im selben Satz, Uhrzeit nachreichen |

**Vorgeschlagene Hürden [V]:** 0 erfundene Termine · 0 ungewollte Aktionen bei Unterhaltung ·
mindestens 95 % aller Dinge erkannt · höchstens 2 % falsche Daten · mindestens die Hälfte der
Antworten in unter 4 Sekunden · Kosten je Eingabe dokumentiert. Die Reihe läuft erneut, sobald sich das
Modell oder unsere Anweisung an die KI ändert.

**Bisher wurde nichts davon ausgeführt.** Es gibt noch keine gemessenen Werte.

## 12. Was ich nicht klären konnte

- Die OpenAI-Seiten sind aus meiner Arbeitsumgebung nicht direkt lesbar. Preise und Funktionsumfang
  stammen aus dem Suchindex.
- Ob du als Einzelperson die Verarbeitung nur in Europa oder „keine Speicherung“ bekommst. Beides
  läuft laut OpenAI über eine Freigabe durch den Vertrieb **[I]**. Ich plane so, als gäbe es das nicht.

## 13. Quellen

OpenAI: [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol),
[GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna),
[Preise](https://developers.openai.com/api/docs/pricing),
[Function Calling](https://developers.openai.com/api/docs/guides/function-calling),
[Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs),
[Umgang mit Daten](https://developers.openai.com/api/docs/guides/your-data),
[Datenregion](https://developers.openai.com/api/docs/guides/data-residency).
Kennungen und Schnittstelle: [openai-python](https://github.com/openai/openai-python), Version 3.76.1.
Supabase: [Grenzen der Server-Funktionen](https://supabase.com/docs/guides/functions/limits),
[Regionen](https://supabase.com/docs/guides/functions/regional-invocation). Abgerufen am 27.12.2026.

# 01 · Projektstatus und Bestandsaufnahme

**Stand:** 27. Dezember 2026, Phase 0, zwei Zeilen in Phase 1 angepasst. Kennzeichen wie im [Abschlussbericht](README.md):
**[G]** geprüft, **[Q]** aus einer Quelle übernommen, **[A]** Annahme, **[V]** Vorschlag.

## 1. Projektstatus

| Frage | Antwort |
|---|---|
| Welches Repository ist geöffnet? | `dalis-dashboard`, öffentlich auf GitHub **[G]** |
| Ist es das alte Dashboard? | Ja. Aus `main` wird die Live-Seite über GitHub Pages ausgeliefert **[G]** |
| Gibt es schon einen Ordner für die neue App? | Nein. Kein Ordner im Repository und kein erkennbares eigenes Repository dafür **[G]** |
| Offene, nicht gesicherte Änderungen? | Keine zu Beginn dieser Phase **[G]** |
| Letzte Änderung am Code der Live-Version | 17. Oktober 2026. Danach nur automatische Leer-Commits **[G]** |
| Was ändert diese Phase? | Nur Dokumente in `docs/next-gen/` auf einem eigenen Branch |

### Branches **[G]**

| Branch | Inhalt | In `main`? |
|---|---|---|
| `main` | Live-Version | – |
| `claude/mobile-optimization` | gleicher Codestand wie `main` | ja |
| `claude/stabilize-swipe-e2e` | Reparatur eines unzuverlässigen Tests, 7.11.2026 | nein |
| `concept/visual-prototype` | drei Prototypen und die Designrichtungen A, B, C, 18.10.2026 | nein |
| `lifeos/phase-0-audit` | Audit, Spezifikation, Architekturentscheidungen, Migrationsplan, Testmatrix, 7.11.2026 | nein |
| `lifeos/phase-0-alune` | dieser Branch, baut auf `lifeos/phase-0-audit` auf | nein |

### Unterlagen aus deinem Auftrag

| Gewünscht | Gefunden |
|---|---|
| Bisherige Projektübergabe | ja, Stand 9.11.2026 |
| Product Discovery & Roadmap | ja, gelesen |
| Visual Product Concept & Prototyp | ja, gelesen; Prototypen im Branch `concept/visual-prototype` |
| Dashboard Audit | ja, [AUDIT.md](../AUDIT.md) |
| Designprototypen | ja, drei Stück |
| Datenbank- und Sync-Dokumentation | ja, [DATA_MIGRATION.md](../DATA_MIGRATION.md), [CALENDAR.md](../CALENDAR.md), [STEP_CHALLENGE.md](../STEP_CHALLENGE.md) |
| **Neue Engineering Standards** | **nicht gefunden.** Ersatzweise gelten die Regeln aus deinem Auftrag (Abschnitte 25, 26, 29) und aus der [Spezifikation](../DALI_LIFE_OS_PRODUCT_TECH_SPEC.md) |
| **Neue Migration Roadmap** | **nicht gefunden.** Am nächsten kommt [DATA_MIGRATION.md](../DATA_MIGRATION.md) vom 7.11.2026 |

Falls es die beiden fehlenden Dokumente gibt, brauche ich sie vor Phase 3.

## 2. Was das Dashboard heute ist

Eine Webseite aus HTML, CSS und JavaScript ohne Build-Schritt, rund 29.000 Zeilen **[G]**. Sie
speichert zuerst im Browser (`localStorage`) und gleicht dann mit Supabase ab. Sie hat sechs
Bereiche: Home, Week, Today, Health, Habits, Lists. Die vollständige technische Beschreibung steht in
[IMPLEMENTATION_STATUS.md](../IMPLEMENTATION_STATUS.md) und gilt unverändert, weil sich der Code
seither nicht geändert hat.

## 3. Was davon wirklich genutzt wird

Ich habe am 27.12.2026 lesend gezählt, welche Bereiche wann zuletzt gefüllt wurden, ohne Inhalte
anzusehen **[G]**. Die Zahlen mit Zeitverlauf hast du als eigene Datei bekommen. Sie stehen bewusst
nicht hier, weil dieses Repository öffentlich ist. Wie viele Zeilen jede Tabelle hat, steht in
[07](07_DATENMIGRATION.md).

**Ergebnis.** Was automatisch läuft, funktioniert: Die Schritte aus Apple Health kommen täglich an. Was
Handarbeit braucht, wird deutlich seltener gefüllt. Das stützt deinen Grundsatz „Less friction, more
action“ stärker als jede Theorie. Ein weiteres Modul hilft nicht, wenn das Erfassen Mühe macht.
**[Schluss aus den Zahlen]**

**Einschränkung.** Gezählt ist nur, was in der Cloud liegt. Ein Gerät kann zusätzliche, nie
hochgeladene Einträge haben. Listen, Gewohnheiten, Notizen und Einstellungen tragen in der Datenbank
kein Änderungsdatum, nur ein Anlegedatum.

**Nebenbefund.** Das Dashboard holt offene Ziele nur aus den letzten 30 Tagen nach vorn. Nach einer
längeren Pause bleiben ältere einfach liegen, ohne Hinweis. Das ist im Bestand schon passiert **[G]**.
Beim Verschieben gehen außerdem Priorität und Dringlichkeit verloren (`js/app.js:3189`) **[G]**. In der
neuen App darf eine offene Aufgabe nie unsichtbar werden.

## 4. Bewertung je Bereich

| Bereich heute | Urteil | Begründung |
|---|---|---|
| Schritte per Kurzbefehl und Edge Function | **behalten** | läuft zuverlässig; später durch HealthKit ergänzen |
| Step Challenge (Jahresziel, Tagesziel, Heatmap) | **behalten**, Rechenlogik übernehmen | getestet, hat kein Gegenstück bei Alune |
| Österreichische Feiertage | **behalten**, Logik übernehmen | getestet, hat kein sichtbares Gegenstück bei Alune |
| Matrix (to do, up next, waiting, ideas) | **verbessern** | wird zu Status und Filter am gemeinsamen Aufgabenbestand |
| Wochenboard | **verbessern** | wird zur Wochenansicht derselben Aufgaben, keine eigene Datenhaltung |
| Kalender mit Uhrzeiten und farbigen Kalendern | **verbessern** | Idee gut, es fehlen Tages- und Wochenraster, Wiederholungen, echte Kalenderanbindung |
| Eigene Listen | **verbessern** | bleiben erhalten. Vorschlag: als Aufgabenlisten, siehe [09, Abschnitt 17](09_PRODUKTSPEZIFIKATION.md) |
| Weekly Review | **verbessern** | als Rückblick mit echten Zahlen |
| Home | **neu bauen** als Today | gute Vorarbeit, aber keine gemeinsame Zeitleiste |
| Tagesziele | **neu bauen** | gehen in Aufgaben auf |
| Gewohnheiten | **neu bauen** | Häkchen hängen an der Position in der Liste statt an einer festen ID |
| Fokus-Timer | **neu bauen** | Zähler liegt nur im Gerät, kein Bezug zur Aufgabe |
| Health Hub (Makros, Training, Maße, Wasser) | **vorerst nicht** | kaum genutzt; nur Supplements kommen ins Modul Medizin |
| Abgleich mit der Cloud | **neu bauen** | speichert ganze Tage durch Löschen und Neuanlegen, dadurch keine festen IDs |
| Oberfläche und Bedienung | **neu bauen** | an den Browser gebunden; bleibt als Erfahrungsschatz wichtig |
| Backlog, Tagesnotiz, Schlaf, Rekorde | **ablösen** | keine Oberfläche mehr; Daten trotzdem sichern |

## 5. Was fehlt, gemessen an deinem Auftrag

Komplett neu sind: Erfassen in natürlicher Sprache, KI-Assistent mit Freigabe, Erinnerungen,
langfristige Ziele mit Meilensteinen, Tagebuch, Notizen, Medikamente mit Protokoll, Bibliothek,
Projekte und Lebensbereiche, Suche, Wochen- und Tagesraster im Kalender, Mitteilungen, Widgets und
eigene Apps für iPhone, iPad und Mac. Details in der [Feature-Matrix](03_FEATURE_MATRIX.md).

## 6. Abgleich mit deinen älteren Konzepten

Dein neuer Auftrag hat Vorrang. Wo er älteren Festlegungen widerspricht, gilt Folgendes:

| Frühere Festlegung | Neuer Auftrag | Ergebnis |
|---|---|---|
| Discovery: KI „nicht empfohlen“ (Kosten, Datenabfluss, nicht nachvollziehbar) | KI ist ein Kernstück | KI kommt. Die alten Einwände werden zu Pflichtanforderungen: Kostenbremse, Zustimmung, sichtbare Vorschläge |
| Spezifikation: eigene Hauptbereiche Food, Home Management, Projects | kommen nicht vor | nicht gestrichen, aber **geparkt** bis nach Phase 6 |
| Navigation: Today, Plan, Health, Projects, More | Today, Tasks, AI Assistant, Life | neue Struktur |
| Mac nur über den Browser | echte Mac-App gewünscht | neu bewertet in [04](04_ARCHITEKTUR.md) |
| Eigenes, neues Supabase-Projekt | bestehendes Projekt möglichst weiterverwenden | neu bewertet in [04](04_ARCHITEKTUR.md) |
| Designrichtung A, B oder C noch offen | seit Phase 1: genau wie die Bildschirm-Vorlage | nur die Titelschrift aus B bleibt, siehe [08](08_DESIGN_UND_BRAND.md) |
| Stabile IDs, ein Aufgabenbestand, Inbox | ebenso, aber ohne eigene Inbox-Seite | bestätigt. Die Inbox wird zu „Aufgaben ohne Tag“, weil die Vorlage keine kennt |
| Backup v2 als erster Schritt | Backup vor jeder Migration | bestätigt, siehe [07](07_DATENMIGRATION.md) |

## 7. Technische Risiken im Bestand

Die vollständige Liste steht in [IMPLEMENTATION_STATUS.md](../IMPLEMENTATION_STATUS.md), Abschnitt 12.
Für den Neubau zählen vor allem diese:

1. **Kein automatisches Backup.** Das Projekt läuft im Gratis-Tarif **[G]**. Laut Supabase gibt es
   tägliche Backups erst ab dem Pro-Tarif **[Q]**.
2. **Pause bei Inaktivität.** Gratis-Projekte werden bei geringer Aktivität über 7 Tage pausiert
   **[Q]**. Derzeit hält vermutlich der tägliche Schritte-Upload das Projekt wach **[A]**.
3. **Keine festen IDs.** Ziele und Wochenaufgaben bekommen bei jedem Speichern neue IDs **[G]**.
4. **Monate zählen ab 0.** Der Schlüssel `goals-2026-11-27` meint den 27. Dezember **[G]**.
5. **Vier Einträge ohne Besitzer** in `goals`. Sie sind für niemanden sichtbar **[G]**.
6. **Unterschiedliche Stände je Gerät.** Health Hub und Fokus-Zähler lagen nie vollständig in der
   Cloud **[G]**.

Quellen: [Backups](https://supabase.com/docs/guides/platform/backups),
[Pausieren](https://supabase.com/docs/guides/platform/free-project-pausing), abgerufen am 27.12.2026.

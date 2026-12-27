# 02 · Alune-Referenzanalyse

**Stand:** 27. Dezember 2026, Phase 0.

Alune ist Vorbild für Aufbau, Funktionen und Abläufe. Texte, Maskottchen, Icons, Logo und Quellcode
werden **nicht** übernommen. Deine eigenen Testeinträge aus den Screenshots sind hier umschrieben.

## 1. Quellen und wie sicher sie sind

| Zeichen | Quelle | Sicherheit |
|---|---|---|
| **[S]** | Deine zwei PDFs: 43 Seiten der Web-App auf dem Mac, davon 4 doppelt | hoch, direkt gesehen |
| **[I]** | Offizielle Seiten von Alune und App Store, gelesen über den Suchindex | mittel, nicht direkt geöffnet |
| **[A]** | Annahme oder Schluss | nur als Annahme verwenden |

**Lücke.** Die Alune-Website, die Web-App und der App Store sind aus meiner Arbeitsumgebung nicht
direkt erreichbar. Den **Reddit-Beitrag konnte ich auf keinem Weg lesen**. Ich verwende dafür nur
deine Zusammenfassung aus dem Auftrag. Widersprechen sich Quellen, gelten die Screenshots.

## 2. Aufbau

```
Heute          ein Tag, alle Arten von Einträgen zusammen
Aufgaben       Aufgabenliste (kein Screenshot vorhanden)
Alune          der KI-Assistent
Leben          Übersicht mit Kacheln
  Ziele · Gewohnheiten · Tagebuch · Notizen · Kalender
  Erinnerungen (nur Kachel) · Medizin · Bibliothek · Pomodoro
+ Neu          überall erreichbar, sechs Eintragsarten
```

Vier Hauptpunkte statt zehn, die Module dahinter unter einem Dach. Das ist der wichtigste
Strukturgedanke und lässt sich auf jede Bildschirmgröße übertragen. **[S]**

## 3. Module im Einzelnen

| Modul | Gesehen **[S]** | Offen oder schwach |
|---|---|---|
| **Heute** | Datum, Begrüßung, Tagesleiste mit heute in der Mitte, vier Filter (Gewohnheiten, Termine, Aufgaben, Medizin), zwei Spalten „mit Uhrzeit“ und „jederzeit“, Erledigt einklappbar, Eingabeleiste mit Mikrofon | die Filter sind unbeschriftet; der Unterschied der Spalten erklärt sich nicht von selbst |
| **Aufgaben** | nur indirekt: Titel, Tag, Uhrzeit, Wiederholung, Ausrufezeichen | Seite nicht abgebildet; Aufgabe und Erinnerung werden vermischt |
| **Kalender** | Monatsraster ab Montag, farbige Einträge je Tag, daneben der gewählte Tag, dieselben vier Filter | keine Tages- oder Wochenansicht sichtbar |
| **Gewohnheiten** | Heute, Jahreskarte, Alle; Ja/Nein oder Menge; bestimmte Tage, Wochen- oder Monatsziel; Kategorie, Erinnerung, verknüpftes Ziel; Serie, beste Serie, Prozent; Verlauf | keine Pause, kein Enddatum sichtbar |
| **Ziele** | Kategorie, Prozent, Balken, abhakbare Meilensteine, Filter | kein „nächster Schritt“ |
| **Tagebuch** | Titel, Text, Diktat, Rückgängig, Suche, Export als PDF, Markdown, Text, CSV | Stimmung nur im Text erwähnt |
| **Notizen** | Karten mit Titel, Datum, Vorschau; Suche; Export | keine Verknüpfungen sichtbar |
| **Medizin** | Medikament oder Supplement, aktive Wochentage, Dosen, Verlauf, Haken in Heute und Kalender | erscheint auch an Tagen vor dem Anlegen |
| **Bibliothek** | Bücher, Filme, Serien, Spiele; Notizen, optionaler Zeitplan, 1 bis 5 Sterne | kein Fortschritt, kein Cover, kein Autor |
| **Pomodoro** | Kachel mit Schloss | laut Alune kostenpflichtig **[I]**, nicht gesehen |
| **Einstieg** | Rundgang in fünf Schritten mit Beispielen zum Antippen; Katalog aller Funktionen | – |

## 4. Die wichtigsten Abläufe

1. **KI einschalten.** Vor der ersten Nutzung erscheint eine Zustimmung in Klartext: was gesendet
   wird, an wen, mit „Jetzt nicht“ als gleichwertiger Wahl. **[S]**
2. **Erfassen in einem Satz.** Text oder Sprache, danach Karten je erkanntem Eintrag, dann
   „Genehmigen“ oder „Abbrechen“. Solange etwas offen ist, lässt es sich im selben Feld
   korrigieren. **[S]**
3. **Tag lesen.** Alle Arten in einer Ansicht, ein Haken genügt, Filter blenden Arten aus. **[S]**
4. **Gewohnheit führen.** Anlegen, abhaken, Serie und Jahreskarte ändern sich sofort. **[S]**
5. **Eintrag exportieren.** Tagebuch und Notizen lassen sich in vier Formaten mitnehmen. **[S]**

## 5. Was dein eigener KI-Test gezeigt hat

Das ist der wertvollste Teil der Screenshots. Du hast Alune fünf Dinge in einem Satz genannt.

| Beobachtung **[S]** | Folge für unsere App |
|---|---|
| Aus fünf Dingen wurden **drei Vorschläge**. Buch und Serie lehnte die KI ab, weil diese Bereiche getrennt verwaltet werden | Die KI arbeitet mit **allen** freigegebenen Modulen, auch Bibliothek, Notizen, Zielen und Tagebuch |
| Es gab **nur eine Freigabe für alles** zusammen | Jeder Vorschlag wird **einzeln** angenommen, geändert oder abgelehnt |
| „um 19:00“ zu einer vorhandenen Aufgabe erzeugte einen **zweiten Eintrag**. Danach stand sie doppelt in Heute | Vor jedem Anlegen wird geprüft, ob es den Eintrag schon gibt. Änderungen zeigen **vorher und nachher** |
| Du hast gefragt, warum die Aufgabe nicht im Zeitplan steht | Die Oberfläche muss „mit Uhrzeit“ und „jederzeit“ selbst erklären |
| Auf die Frage nach dem Modell gab es **keine Auskunft** | Anbieter und Modell stehen offen in den Einstellungen |
| Deine Nachricht erschien zweimal, Ursache unbekannt | Senden ist gegen Doppeltippen gesichert |

Diese Fälle gehören als feste Prüffälle in unsere Testreihe, siehe
[05 KI-Architektur](05_KI_ARCHITEKTUR.md).

## 6. Gestaltung: übernehmen, nicht kopieren

| Gutes Prinzip | Unsere eigene Umsetzung |
|---|---|
| ruhige, dunkle Oberfläche mit wenigen Flächenstufen | eigene Schwarz- und Anthrazitwerte |
| **eine** warme Akzentfarbe | andere Farbe, damit keine Verwechslung entsteht |
| Farbe je Modul | feste Zuordnung überall gleich. Bei Alune wechselt sie: Medizin ist einmal blau, einmal violett |
| große, ruhige Schrift | eigenes Schriftkonzept, siehe [08](08_DESIGN_UND_BRAND.md) |
| freundliche leere Ansichten mit genau einer nächsten Aktion | eigene Texte, keine Figur |
| gleiche Bausteine in jedem Modul: Liste, Detail, Formular | eigenes Komponenten-Set |

**Nicht übernehmen:** Maskottchen, Illustrationen, Icons, Texte, Farbton des Akzents, den Aufbau
Pixel für Pixel.

**Schwächen, die wir vermeiden:** Handy-Wortwahl am Desktop („Tippe“), abgeschnittene deutsche
Beschriftung in der Seitenleiste, uneinheitliche Datumsformate, kaum Tastaturbedienung.

## 7. Plattformen, Preis und Grenzen laut Alune **[I]**

- iPhone, iPad, Android, Mac und Web. Die **Mac-App öffnet die Web-App in einem eigenen Fenster**.
- Mobile Apps arbeiten offline, die Web-App braucht eine Verbindung.
- Apple-Kalender lesen und schreiben. Abgleich mit Apple-Erinnerungen nur in der Bezahlversion.
- 9,99 USD im Monat oder 49,99 USD im Jahr. Gratis etwa eine Gewohnheit, ein Ziel, zehn
  Schnelleingaben.
- Seit September 2026 eigene Ansichten für das iPhone Duo. Getippter Text soll das Auf- und
  Zuklappen überstehen.
- Widgets und Live Activity zeigen die nächsten zwei Einträge.
- Alune sagt, seine KI-Anbieter speichern keine Anfragen. Das ist eine **Angabe des Herstellers**.

**Versionsverlauf, soweit auffindbar:** laufend verbessert wurden Datum und Uhrzeit, Folgeanfragen in
der KI (28.9.), pünktliche Erinnerungen (14.11.) und Widgets. Das zeigt, wo solche Apps in der Praxis
Mühe haben. Der Verlauf ist unvollständig.

**Widersprüche:** Laut Website gibt es im Web keine Spracheingabe, die Screenshots zeigen ein
Mikrofon. Laut Website genehmigt man einzeln, der Screenshot zeigt eine gemeinsame Freigabe.

## 8. Was ich nicht gesehen habe

Aufgabenseite, Pomodoro, Einstellungen, Tastaturkürzel, Suche über alles, Bearbeiten-Formulare,
Wiederholungen, helles Design, echte Ansichten auf iPhone, iPad und iPhone Duo. Wenn dir davon etwas
besonders wichtig ist, reichen einzelne Screenshots.

## 9. Quellen

- Screenshots: `Bildschirmfoto 2026-12-27 um 15.39.46` (16 Seiten) und `… 15.54.54` (27 Seiten). Sie
  enthalten persönliche Einträge und liegen deshalb **nicht** in diesem öffentlichen Repository.
- Über den Suchindex, 27.12.2026: [App Store US](https://apps.apple.com/us/app/alune-ai-daily-adhd-planner/id6761420047),
  [Alune](https://aluneapp.com/), [Brain Dump](https://aluneapp.com/brain-dump-app),
  [Preise](https://aluneapp.com/fr/pricing), [Vergleich mit Routinery](https://aluneapp.com/ja/alune-vs-routinery),
  [Nutzungsbedingungen](https://aluneapp.com/terms)

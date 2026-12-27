# 10 · Fahrplan und offene Entscheidungen

**Stand:** 27. Dezember 2026, Phase 0. Ein Vorschlag. Jede Phase startet erst mit deiner Freigabe.

## 1. So arbeiten wir

1. **Eine Phase nach der anderen.** Jede endet mit einem kurzen Bericht und deinem Ja oder Nein.
2. **Kleine Stücke, die du ausprobieren kannst.** Keine monatelange Baustelle ohne sichtbares Ergebnis.
3. **Aufgeteilt nach Stärken.** Claude Code baut und testet automatisch. Du probierst auf deinen
   echten Geräten und entscheidest.
4. **Ein Ja gilt für genau eine Sache.** Freigabe für Phase 4 heißt nicht Freigabe für deine echte
   Datenbank.

Zeitangaben fehlen hier mit Absicht. Ich habe keine Messwerte, auf die ich sie stützen könnte. Das
Tempo hängt an deinen Freigaben und am Versuch in Phase 3.

## 2. Überblick

| Phase | Danach hast du | Vorher brauche ich | Kosten |
|---|---|---|---|
| **0** Research | diese Dokumente | – | 0 |
| **1** Produkt | verbindliche Beschreibung und einfache Skizzen | Freigabe, Antworten auf E1 bis E3 | 0 |
| **2** Marke und Design | mehrere Richtungen und acht Hauptansichten auf allen Geräten | Freigabe. Am Ende wählst du | 0 |
| **3** Technik | Bauplan und ein erprobter Abgleich auf deinen Geräten | Freigabe, dazu ein eigenes Ja für den Versuch | 0 |
| **4** Fundament | eine leere, aber echte App auf iPhone und im Web, mit Anmeldung und Abgleich | Freigabe, neues Repository | 0 |
| **5** Kern | die benutzbare App: Heute, Aufgaben, Kalender, Erinnerungen, Assistent | Freigabe je Abschnitt, OpenAI-Konto | KI-Tests, wenige USD. Vor der Probewoche Apple, 99 USD im Jahr |
| **6** Leben | alle Module | Freigabe je Modul | KI-Nutzung |
| **7** Apple | Widgets, Siri, Kalender, Health, Mac-Hülle | Freigabe je Funktion | nichts Neues |
| **8** Umzug | deine echten Daten in der neuen App, die alte als Rückfall | Freigabe je Bereich | Supabase Pro 25 USD im Monat |

Woher die Beträge kommen, steht in [04, Abschnitt 8](04_ARCHITEKTUR.md).

## 3. Die Phasen

### Phase 1: Produktspezifikation

Aus dem [Produktentwurf](09_PRD_ENTWURF.md) wird die verbindliche Fassung. Wir klären jedes Formular,
Wiederholungen, die Regeln für den nächsten Schritt und zeichnen einfache Skizzen.
**Abgenommen,** wenn du für jede Funktion sagen kannst: Ja, so will ich das.

### Phase 2: Marke und Design

Richtungen für Name, Icon, Logo, Farbe, Schrift, dunkel und hell. Ausgearbeitet werden Heute, Assistent,
Aufgaben, Gewohnheiten, Ziele, Kalender, Tagebuch und Bibliothek, jeweils für iPhone, iPad, Desktop und
Duo in beiden Zuständen. Mit erfundenen Daten, zum Durchklicken, wo es hilft.
**Abgenommen,** wenn du eine Richtung gewählt hast. Vorher wird nichts als Designsystem festgelegt.

### Phase 3: Technische Spezifikation

Versionen, Web- und Mac-Weg, Datenbanken, Anmeldung, Datenmodell, KI-Funktion, Tests, Hosting.

**Dazu ein kleiner Versuch zum Abgleich.** Er ist der einzige Code vor Phase 4: ein Wegwerf-Projekt
außerhalb dieses Repositorys, mit erfundenen Daten in einer eigenen Testdatenbank. Dafür frage ich
dich extra.

| Ausgang | Folge |
|---|---|
| RxDB besteht alle Pflichtfälle auf iPhone und im Web | wir bauen damit |
| RxDB fällt durch | gleicher Versuch mit PowerSync |
| beide fallen durch | Erfassen und Abhaken ohne Netz, alles andere nur mit Netz. Ich lege dir das offen vor |

Pflichtfälle: offline anlegen, ändern, löschen und danach abgleichen · zwei Geräte ändern dasselbe ·
doppelt senden · App hart beenden · offline neu starten · fremdes Konto sieht nichts · Sommerzeit.
**Abgenommen,** wenn das Ergebnis mit Protokoll vorliegt, auch wenn es schlecht ausfällt.

### Phase 4: Fundament

Neues Repository, App-Grundgerüst, Farben und Abstände zentral, Navigation, Anmeldung, lokale
Speicherung, Abgleich, verständliche Fehler, automatische Tests.
**Abgenommen,** wenn ein offline am iPhone angelegter Testeintrag im Web erscheint, genau einmal.

### Phase 5: Kern, in acht Abschnitten

| Abschnitt | Danach kannst du | Geprüft durch |
|---|---|---|
| 5.1 Erfassen | Aufgaben anlegen, abhaken, löschen, zurückholen, auch ohne Netz | Abläufe offline und auf zwei Geräten |
| 5.2 Heute | Zeitachse, Jederzeit, Liegen geblieben, nächster Schritt | 10 Beispieltage, Bilder aller Größen |
| 5.3 Planen | geplant und fällig, Wiederholung, Projekt, Woche | Tests für Datum und Wiederholung |
| 5.4 Kalender | Tag, Woche, Monat, farbige Kalender, Feiertage | Zeitumstellung, Ziehen mit Maus und Finger |
| 5.5 Erinnerungen | pünktliche Mitteilungen am iPhone | 20 Testerinnerungen auf deinem Gerät |
| 5.6 Schnelleingabe | ein Satz, mehrere Karten, einzeln freigeben | Testreihe mit 60 Beispielen |
| 5.7 Assistent | fragen, nachbessern, Woche planen | Folgekorrekturen, Kostenbremse, Ausfall |
| 5.8 Probewoche | eine Woche echter Alltag, neben dem alten Dashboard | deine Liste, was gestört hat |

Jeder Abschnitt geht einmal ganz durch: Oberfläche, Regeln, Datenbank, Abgleich, Tests. Für die
Probewoche wird der neue Bereich in deinem echten Supabase-Projekt angelegt. Vorher gibt es ein Backup
und eine eigene Freigabe.

### Phase 6: Leben

Vorgeschlagene Reihenfolge, du kannst tauschen: Gewohnheiten · Ziele mit deinen Schritten · Medizin und
Supplements · Notizen und Tagebuch · Fokus · Projektseiten und Listen · Bibliothek · Wochenrückblick.
**Abgenommen** wird jedes Modul für sich, mit den Bedingungen aus dem
[Produktentwurf](09_PRD_ENTWURF.md).

### Phase 7: Apple

Reihenfolge nach Nutzen im Alltag: Widget für Heute · Erfassen mit Siri und Teilen-Menü · Apple Kalender
lesen, dann schreiben · Schritte direkt aus Health · Live-Anzeige für den Fokus · Mac-Hülle mit
Tastenkürzel aus jeder App. Jede Funktion ist einzeln verzichtbar. Einfache Mitteilungen kommen schon in
5.5, sonst wären Erinnerungen wertlos.

### Phase 8: Umzug und Veröffentlichung

1. Backup aller Geräte und der Cloud. Wiederherstellung einmal geübt.
2. Probelauf je Bereich in einer leeren Prüfdatenbank, Bericht alt neben neu. Danach wird sie gelöscht.
3. Deine Freigabe, dann schreiben und nachzählen. Einzelheiten in [07](07_DATENMIGRATION.md).
4. Beide Apps laufen nebeneinander. Die alte Seite bleibt unverändert.
5. Erst wenn du sagst, dass es passt, wird die alte schreibgeschützt. Gelöscht wird nichts.

## 4. Wie geprüft wird

| Ebene | Was | Wo |
|---|---|---|
| **Regeln** | Datum, Wiederholung, Gewohnheiten, Zielfortschritt, Prüfung der KI-Vorschläge, Konflikte | automatisch bei jeder Änderung |
| **Zusammenspiel** | Datenbank, Anmeldung, Zugriffsregeln, Umzug, KI-Funktionen, Freigabe, Abgleich | automatisch, nur gegen die Testdatenbank |
| **Abläufe** | alle 16 Abläufe aus Abschnitt 26 deines Auftrags | automatisch im Browser, am iPhone mit Checkliste |
| **Geräte** | Web, Mac, iPhone, iPad, Duo zu und auf | Fenstergrößen automatisch, echte Geräte durch dich |
| **Duo** | zu, offen hochkant, offen quer. Mit Tastatur, offenem Eingabeblatt, langen Titeln, großer Schrift. Falten beim Schreiben und im Chat | simuliert bei jeder Änderung, echt vor jeder Abnahme, wenn du eins hast |
| **Aussehen** | dunkel, hell, große Schrift, lange Titel, viele Einträge | Bilder, die wir gemeinsam ansehen |
| **KI** | 60 Beispiele, dazu Kosten und Wartezeit | vor dem Start und bei jedem Modellwechsel |

**Ehrliche Grenze.** In meiner Umgebung gibt es keinen Mac und kein iPhone. Safari, echtes Falten,
Mitteilungen und das Gefühl in der Hand kann nur ein echtes Gerät zeigen. Du bekommst dafür kurze
Checklisten. Ein roter Test wird nicht abgeschaltet, sondern geklärt.

## 5. GitHub, Vercel, Supabase

| Dienst | Regel |
|---|---|
| **Dieses Repository** | bleibt, wie es ist. Die Live-Seite auf GitHub Pages wird nicht angefasst |
| **Neues Repository** | ab Phase 4, privat. Jede Änderung auf eigenem Branch, als Pull Request mit Bildern und Testergebnis. In den Hauptzweig nur nach deinem Ja |
| **Vercel** | ab Phase 4 für Vorschauen, nur mit Testdaten. Öffentliche Version erst nach Freigabe. Ersetzt Supabase nicht |
| **Supabase** | zwei Orte: Test und echt. Änderungen am Aufbau liegen als Dateien im Repository, laufen zuerst im Test, dann nach Backup und Freigabe im echten Projekt |
| **Schlüssel** | nur in den Geheimnisspeichern der Dienste. Automatische Suche nach Schlüsseln vor jedem Commit |

## 6. Offene Entscheidungen

### Zum Start von Phase 1

| Nr. | Frage | Mein Vorschlag | Warum es zählt |
|---|---|---|---|
| **E1** | Nur für dich, oder später auch für andere? | nur für dich | betrifft Name, Datenschutz und App Store |
| **E2** | Welche Geräte hast du? iPhone, iPhone Duo, iPad, Mac. Ist auf dem Mac Platz für Xcode, Apples Bauprogramm? | – | entscheidet, wie die App aufs iPhone kommt und wer das Falten testet. Früher D4 |
| **E3** | Gibt es die Dokumente „Neue Engineering Standards“ und „Neue Migration Roadmap“? | wenn ja, bitte schicken | ich habe sie nicht gefunden. Nötig bis Phase 3 |

### Später

| Nr. | Frage | Mein Vorschlag | Wann |
|---|---|---|---|
| **E4** | Welche Module zuerst nach dem Kern? | Gewohnheiten, Ziele, Medizin | in Phase 1 |
| **E5** | Name, Icon, Designrichtung | Lotse, die Linie, Schwarz mit Minze. Früher D5 | in Phase 2 |
| **E6** | Eigenes Testprojekt bei Supabase anlegen? | ja, kostenlos | vor dem Versuch in Phase 3 |
| **E7** | Neues Repository, privat? | ja | vor Phase 4 |
| **D1** | Wo läuft die Web-App? | Vercel, kostenlos für private Nutzung | vor Phase 4 |
| **D7** | Wie meldest du dich an? | Link oder sechsstelliger Code per E-Mail | vor Phase 4 |
| **E8** | KI: eigenes OpenAI-Konto und Obergrenze | 10 EUR im Monat | vor 5.6 |
| **E9** | Apple Developer Program, 99 USD im Jahr | ja, sobald die App dauerhaft aufs iPhone soll. Ohne läuft sie je Installation 7 Tage | vor 5.8 |
| **E10** | KI-Zugriff auf Tagebuch und Gesundheit | aus | in Phase 6 |
| **E11** | Supabase Pro mit täglicher Sicherung | ja, 25 USD im Monat | vor Phase 8 |
| **D8** bis **D11** | alte Kalendereinträge, Listen, Maße, Fokus-Verlauf | siehe [07, Abschnitt 10](07_DATENMIGRATION.md) | vor Phase 8 |

### Durch deinen Auftrag schon beantwortet

| Nr. | Frage | Antwort |
|---|---|---|
| D2 | PowerSync gehostet oder selbst betrieben? | entfällt, außer RxDB fällt im Versuch durch |
| D3 | Eigenes oder bestehendes Supabase-Projekt? | bestehendes, mit getrenntem Bereich |
| D6 | Eigenes Feld „geplant für Tag“? | ja, getrennt von fällig |

### Im alten Dashboard, unabhängig vom Neubau

| Frage | Mein Vorschlag |
|---|---|
| Sicherung deiner Daten | jetzt auf jedem Gerät exportieren, Anleitung in [07, Abschnitt 9](07_DATENMIGRATION.md) |
| Reparierter Test auf `claude/stabilize-swipe-e2e` | bei Gelegenheit übernehmen, ändert nichts an der App |
| Dokumente vom November auf `lifeos/phase-0-audit` | können dort bleiben |

## 7. Änderungen an den Entscheidungen vom November

Grundlage ist [ARCHITECTURE_DECISIONS.md](../ARCHITECTURE_DECISIONS.md). Endgültig wird alles erst in
Phase 3.

| Nr. | November | Jetzt vorgeschlagen | Grund |
|---|---|---|---|
| ADR-003 | Abgleich mit PowerSync | RxDB zuerst, PowerSync als Ersatz | kein weiterer Dienst mit Kopie deiner Daten |
| ADR-004 | eigenes, neues Supabase-Projekt | bestehendes Projekt, neuer Bereich, Test getrennt | dein Auftrag |
| ADR-008 | Hosting offen | Vercel ab Phase 4 | dein Auftrag |
| ADR-010 | Kosten von PowerSync offen | nur wichtig, falls PowerSync nötig wird | folgt aus ADR-003 |
| ADR-014 | Richtung A, B oder C | Schwarz wie A, Minze und Titelschrift aus B | dein Auftrag, Wahl in Phase 2 |

Alle anderen gelten weiter, allen voran: parallel bauen, feste Kennungen, Backup vor jeder Migration.

## 8. Die größten Risiken

| Risiko | Was wir dagegen tun |
|---|---|
| **Zu viel auf einmal.** Elf Module und fünf Plattformen | der Kern zuerst, danach Modul für Modul. Nach 5.8 ist die App auch ohne den Rest brauchbar |
| **Der Abgleich** verliert oder verdoppelt Einträge | Versuch vor dem Bau, Papierkorb, sichtbarer Ausgangskorb |
| **Falsche KI-Vorschläge** zerstören Vertrauen | einzelne Freigabe, Prüfung im Code, Testreihe |
| **Datenverlust,** heute ohne automatische Sicherung | Export jetzt, Backup vor jedem Schritt |
| **iPhone-Bau** hängt an Mac oder Dienst | E2 früh klären |
| **Laufende Kosten,** etwa 36 bis 46 USD im Monat | jede Stufe einzeln, Obergrenze bei der KI |
| **Neue Technik im Umbruch** | nur stabile Versionen, Wechsel als eigener Schritt |

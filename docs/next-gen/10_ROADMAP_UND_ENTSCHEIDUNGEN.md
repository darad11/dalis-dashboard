# 10 · Fahrplan und offene Entscheidungen

**Stand:** 27. Dezember 2026, Phase 1. Ein Vorschlag. Jede Phase startet erst mit deiner Freigabe.
**[I]** heißt: offizielle Seite, über den Suchindex gelesen. **[G]** heißt: selbst geprüft.

## 1. So arbeiten wir

1. **Eine Phase nach der anderen.** Jede endet mit einem kurzen Bericht und deinem Ja oder Nein.
2. **Kleine Stücke, die du ausprobieren kannst.** Keine lange Baustelle ohne sichtbares Ergebnis.
3. **Aufgeteilt nach Stärken.** Claude Code baut und testet automatisch. Du probierst auf deinen
   echten Geräten und entscheidest.
4. **Ein Ja gilt für genau eine Sache.** Freigabe für Phase 4 heißt nicht Freigabe für deine echte
   Datenbank.
5. **Erst gleich, dann anders.** Bis Phase 5 fertig ist, bauen wir die Vorlage. Änderungswünsche sammeln
   wir und setzen sie danach einzeln um. Etwas, das dich beim Bauen stört, sagst du trotzdem sofort.

Zeitangaben fehlen hier mit Absicht. Ich habe keine Messwerte, auf die ich sie stützen könnte. Das
Tempo hängt an deinen Freigaben und am Versuch in Phase 3.

## 2. Überblick

| Phase | Danach hast du | Vorher brauche ich | Kosten |
|---|---|---|---|
| **0** Research | Bestand, Vergleich, Technikvorschlag | – | 0, **fertig** |
| **1** Produkt | die [Produktspezifikation](09_PRODUKTSPEZIFIKATION.md) und die private Bildschirm-Vorlage | – | 0, **fertig, wartet auf deine Freigabe** |
| **2** Vorschau | eine klickbare Vorschau mit erfundenen Daten, für Mac, iPhone und iPhone Duo, danach iPad | Freigabe, privates Repository. Fürs iPad noch Aufnahmen | 0 |
| **3** Technik | Bauplan und ein erprobter Abgleich auf deinen Geräten | Freigabe, dazu ein eigenes Ja für den Versuch | 0 |
| **4** Fundament | eine leere, aber echte App auf iPhone und im Web, mit Anmeldung und Abgleich | Freigabe | 0 |
| **5** Kern | die benutzbare App: Heute, Aufgaben, Kalender, Erinnerungen, Assistent. Danach testen Freunde | Freigabe je Abschnitt, OpenAI-Konto | KI-Tests, wenige USD. Vor der Probewoche Apple, 99 USD im Jahr |
| **6** Leben | alle Module | Freigabe je Modul | KI-Nutzung |
| **7** Apple | Widgets, Siri, Kalender, Health, Mac-Hülle | Freigabe je Funktion | nichts Neues |
| **8** Umzug | deine echten Daten in der neuen App, die alte als Rückfall | Freigabe je Bereich | Supabase Pro 25 USD im Monat |

Woher die Beträge kommen, steht in [04, Abschnitt 8](04_ARCHITEKTUR.md).

## 3. Die Phasen

### Phase 1: Produktspezifikation

Die verbindliche Beschreibung aller Funktionen, dazu die ausgemessene Bildschirm-Vorlage.
**Abgenommen,** wenn du für jede Funktion sagen kannst: Ja, so will ich das.

### Phase 2: Klickbare Vorschau

Diese Phase wird kürzer als geplant. Richtungen für Farbe, Schrift und Icon entfallen, weil die Vorlage sie
vorgibt.

1. Privates Repository anlegen. Vorlage, Aufnahmen und Messwerte ziehen dorthin um.
2. Alle bekannten Bildschirme klickbar nachbauen, für Mac, iPhone und iPhone Duo, mit erfundenen Daten. Die
   Vorlage dafür ist ausgemessen.
3. Weitere Aufnahmen ausmessen, sobald sie da sind, und die Ansichten ergänzen. Das iPad kommt so dazu.
4. Die Zusätze aus [09, Abschnitt 5](09_PRODUKTSPEZIFIKATION.md) als Bild zeigen, bevor sie gebaut werden.

Die Vorschau ist noch nicht die App: Sie speichert nichts und kennt keine KI. Farben, Maße, Symbole und Texte
werden aber unverändert übernommen.
**Abgenommen,** wenn du sie auf Mac, iPhone, iPhone Duo und iPad durchgeklickt hast und sagst, dass es passt.

### Phase 3: Technische Spezifikation

Versionen, Web- und Mac-Weg, Datenbanken, Anmeldung, Datenmodell, KI-Funktion, Tests, Hosting.

**Dazu ein kleiner Versuch zum Abgleich:** ein Wegwerf-Projekt außerhalb dieses Repositorys, mit erfundenen
Daten in einer eigenen Testdatenbank. Dafür frage ich dich extra.

| Ausgang | Folge |
|---|---|
| RxDB besteht alle Pflichtfälle auf iPhone und im Web | wir bauen damit |
| RxDB fällt durch | gleicher Versuch mit PowerSync |
| beide fallen durch | Erfassen und Abhaken ohne Netz, alles andere nur mit Netz. Ich lege dir das offen vor |

Pflichtfälle: offline anlegen, ändern, löschen und danach abgleichen · zwei Geräte ändern dasselbe ·
doppelt senden · App hart beenden · offline neu starten · fremdes Konto sieht nichts · Sommerzeit.
**Abgenommen,** wenn das Ergebnis mit Protokoll vorliegt, auch wenn es schlecht ausfällt.

### Phase 4: Fundament

App-Grundgerüst, Farben und Abstände zentral, Navigation, Anmeldung, lokale Speicherung, Abgleich,
verständliche Fehler, automatische Tests.
**Abgenommen,** wenn ein offline am iPhone angelegter Testeintrag im Web erscheint, genau einmal.

### Phase 5: Kern, in neun Abschnitten

| Abschnitt | Danach kannst du | Geprüft durch |
|---|---|---|
| 5.1 Erfassen | Aufgaben anlegen, abhaken, löschen, zurückholen, auch ohne Netz | Abläufe offline und auf zwei Geräten |
| 5.2 Heute | Zeitplan, Jederzeit, Tagesleiste, Filter, Überfälliges | 10 Beispieltage, Bildvergleich mit der Vorlage |
| 5.3 Planen | geplant und fällig, Wiederholung, Projekt | Tests für Datum und Wiederholung |
| 5.4 Kalender | Monat, Woche, Tag, farbige Kalender, Feiertage | Zeitumstellung, Ziehen mit Maus und Finger |
| 5.5 Erinnerungen | pünktliche Mitteilungen am iPhone | 20 Testerinnerungen auf deinem Gerät |
| 5.6 Schnelleingabe | ein Satz, mehrere Karten, genehmigen | Testreihe mit 60 Beispielen |
| 5.7 Assistent | fragen, nachbessern, Woche planen | Folgekorrekturen, Kostenbremse, Ausfall |
| 5.8 Probewoche | eine Woche echter Alltag, neben dem alten Dashboard | deine Liste, was gestört hat |
| 5.9 Freunde testen | andere probieren die App auf Einladung | alle Punkte aus [06, Abschnitt 7](06_SICHERHEIT_DATENSCHUTZ.md) |

Jeder Abschnitt geht einmal ganz durch: Oberfläche, Regeln, Datenbank, Abgleich, Tests. Für die
Probewoche wird der neue Bereich in deinem echten Supabase-Projekt angelegt. Vorher gibt es ein Backup
und eine eigene Freigabe.

### Phase 6: Leben

Vorgeschlagene Reihenfolge, du kannst tauschen: Gewohnheiten · Ziele mit deinen Schritten · Medizin und
Supplements · Notizen und Tagebuch · Pomodoro · Projekte und Listen · Bibliothek · Wochenrückblick.
**Abgenommen** wird jedes Modul für sich, mit den Bedingungen aus der
[Produktspezifikation](09_PRODUKTSPEZIFIKATION.md).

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
| **Gleich wie die Vorlage** | jeder bekannte Bildschirm, Stelle für Stelle | automatischer Bildvergleich, Grenzen in [09, Abschnitt 15](09_PRODUKTSPEZIFIKATION.md) |
| **Geräte** | Web, Mac, iPhone, iPad, Duo zu und auf | Fenstergrößen automatisch, echte Geräte durch dich |
| **Duo** | zu, offen hochkant, offen quer. Mit Tastatur, offenem Eingabeblatt, langen Titeln, großer Schrift. Falten beim Schreiben und im Chat | simuliert bei jeder Änderung. Echtes Falten auf dem iPhone Duo durch dich, dazu Apples Simulator auf deinem Mac |
| **Aussehen** | dunkel, hell, große Schrift, lange Titel, viele Einträge | Bilder, die wir gemeinsam ansehen |
| **KI** | 60 Beispiele, dazu Kosten und Wartezeit | vor dem Start und bei jedem Modellwechsel |

**Ehrliche Grenze.** In meiner Umgebung gibt es keinen Mac und kein iPhone. Safari, echtes Falten,
Mitteilungen und das Gefühl in der Hand kann nur ein echtes Gerät zeigen. Du bekommst dafür kurze
Checklisten. Ein roter Test wird nicht abgeschaltet, sondern geklärt.

## 5. GitHub, Vercel, Supabase

| Dienst | Regel |
|---|---|
| **Dieses Repository** | bleibt, wie es ist, und ist öffentlich. Die Live-Seite auf GitHub Pages wird nicht angefasst |
| **Neues Repository** | **schon ab Phase 2,** privat. Dort liegen Vorlage, Aufnahmen und später der Code. Jede Änderung auf eigenem Branch, als Pull Request mit Bildern und Testergebnis. In den Hauptzweig nur nach deinem Ja |
| **Vercel** | ab Phase 4 für Vorschauen, nur mit Testdaten. Öffentliche Version erst nach Freigabe. Ersetzt Supabase nicht |
| **Supabase** | zwei Orte: Test und echt. Änderungen am Aufbau liegen als Dateien im Repository, laufen zuerst im Test, dann nach Backup und Freigabe im echten Projekt |
| **Schlüssel** | nur in den Geheimnisspeichern der Dienste. Automatische Suche nach Schlüsseln vor jedem Commit |

## 6. Freunde testen und Veröffentlichung

| Weg | Was Freunde tun | Was du brauchst | Prüft Apple vorher? | Grenze |
|---|---|---|---|---|
| **Web-App** | Link öffnen, am iPhone auf den Home-Bildschirm legen | nichts | nein | keine Widgets, Mitteilungen eingeschränkt |
| **Direkte Installation** am iPhone, „Ad hoc“ | Gerät einmal registrieren, Entwicklermodus einschalten | Apple Developer Program, 99 USD im Jahr | nein **[I]** | 100 Geräte je Geräteart und Jahr. Jedes neue Gerät braucht eine neue Fassung der App **[I]** |
| **TestFlight, intern** | App TestFlight laden, Einladung annehmen | ebenso | nein **[I]** | Jede Person bekommt eine Rolle in deinem Entwicklerkonto. Beim Einzelkonto bis zu 50 **[I]** |
| **TestFlight, extern** | App TestFlight laden, Link öffnen | ebenso | **ja,** die erste Fassung nach den Regeln des App Store **[I]** | bis 10.000 Personen, jede Fassung läuft 90 Tage **[I]** |

**Mein Vorschlag:** Freunde beginnen mit der Web-App, sobald der Kern steht. Das kostet nichts und braucht
weder ein Apple-Konto noch eine Prüfung. Wer am iPhone richtig testen soll, bekommt später die direkte
Installation.

**Was nicht geht, solange die App der Vorlage gleicht:** Apple verlangt im App Store eigenständige Apps und
lehnt Nachahmungen ab, bei denen nur wenig geändert wurde **[I]**. Externe TestFlight-Tests laufen durch
dieselbe Prüfung. Für dich und einen kleinen Kreis ist das kein Hindernis. Vor einer Veröffentlichung
brauchen Aussehen und Texte aber eine eigene Fassung. Das ist eine Einschätzung, keine Rechtsberatung.

Quellen, abgerufen am 27.12.2026: Apple zu
[TestFlight](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/),
[internen Testern](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/),
[registrierten Geräten](https://developer.apple.com/help/account/devices/devices-overview/) und
[Eigenständigkeit, Regel 4.1](https://developer.apple.com/help/app-review/guideline-reference/4-1-prevent-copycat-rejection)
· Expo zur [direkten Verteilung](https://docs.expo.dev/build/internal-distribution/).

## 7. Aufnahmen, die noch fehlen

Was nicht aufgenommen ist, wird nicht erfunden. **Deine Videos vom iPhone und vom iPhone Duo haben die größte
Lücke geschlossen.** Phase 2 kann damit beginnen, den Rest kannst du nachreichen.

| Schon da | Umfang |
|---|---|
| **Mac,** dunkel | Hauptseiten, Kalender und Module. Es fehlen drei Seiten, siehe unten |
| **iPhone,** hell | Heute, Aufgaben, Assistent, Leben, alle Module, Kalender, Erinnerungen, „+ Neu“, zwei Formulare |
| **iPhone Duo zugeklappt,** dunkel | der ganze erste Start, die Hauptseiten, die Tastatur, ein einfaches Gespräch |
| **iPhone Duo aufgeklappt,** quer, dunkel | alle Seiten und die übrigen Formulare |

### Was noch fehlt, das Wichtigste zuerst

| Nr. | Gerät | Was | Warum |
|---|---|---|---|
| 1 | **iPhone** | ein Gespräch mit Vorschlägen: dein Satz, die Karten, „Genehmigen“ | das Herz der App |
| 2 | **iPad,** quer und hoch | Heute, Aufgaben, Gespräch, Leben, Kalender, ein Formular | bisher keine einzige Ansicht |
| 3 | **iPhone** | Einstellungen mit jeder Unterseite, dazu „Entdecken“ | nie geöffnet. Klärt wohl auch, wann Überfälliges auf „Heute“ steht |
| 4 | **iPhone** | gefüllte Listen und je eine Detailseite: Gewohnheit, Ziel, Notiz, Medikament, Buch | bisher fast nur leer gesehen |
| 5 | **Mac** | Aufgaben, Erinnerungen, Pomodoro. Ist etwas gesperrt, lässt du es weg | am Handy bekannt, am Mac nicht |
| 6 | **Mac** | dieselben Hauptseiten in hell, dazu ein schmales Fenster | zeigt, wie der Mac zusammenrückt |
| 7 | **Duo zugeklappt** | „+ Neu“, ein Formular, eine Unterseite | vermutlich ableitbar, aber nicht gesehen |
| 8 | **Duo aufgeklappt** | hochkant gehalten | nicht ableitbar |

**Dazu zwei kurze Videos:** einen Eintrag abhaken · auf „Heute“ einen Satz eingeben und genehmigen.

**Später genügt:** Menü „⋯“ im Kalender, Tippen auf einen Tag, die Knöpfe im Editor, Auswahlmenüs für Uhrzeit,
Dosierung und Dauer, Verlauf einer Gewohnheit, Liste der Gespräche, Diktat, Rundgang am Handy, Anmeldung per
E-Mail, Tastaturkurzbefehle, Widgets, das iPhone quer und das Duo beim Falten.

### So gelingen sie

1. **Bildschirmvideos sind gut,** deine letzten waren sehr brauchbar. Langsam tippen und auf jeder Seite etwa
   zwei Sekunden warten.
2. **Bilder als PDF schicken.** Einzeln geschickte Bilder kamen verkleinert an, im PDF blieben sie in voller
   Größe **[G]**.
3. **Vorher einstellen:** normale Schriftgröße und einen Fokus, damit keine privaten Mitteilungen im Bild sind.
4. **Nur Testeinträge** zeigen, nichts Privates.
5. **Nichts kaufen.** Was hinter einem Schloss liegt, lässt du weg.

## 8. Entscheidungen

### Durch deine Antworten geklärt

| Nr. | Frage | Antwort |
|---|---|---|
| **E1** | Nur für dich, oder auch für andere? | zuerst für dich, danach testen Freunde und Bekannte |
| **E2** | Welche Geräte? | iPhone, iPad, Mac mit Xcode. Dazu ein iPhone Duo, von dort stammen zwei deiner Aufnahmen |
| **E3** | Dokumente „Neue Engineering Standards“ und „Neue Migration Roadmap“ | kennst du nicht. Es gelten die Regeln aus deinem Auftrag, der Punkt ist geschlossen |
| **E5** | Name, Icon, Designrichtung | genau wie die Vorlage. Vorerst Name, Logo und App-Symbol von Dali's Dashboard, Titelschrift aus meinem Entwurf |

### Als Nächstes

| Nr. | Frage | Mein Vorschlag | Warum es zählt |
|---|---|---|---|
| **E7** | Neues Repository, privat? | **ja, jetzt schon** | Vorlage, Aufnahmen und Vorschau gehören nicht in dieses öffentliche Repository |

### Später

| Nr. | Frage | Mein Vorschlag | Wann |
|---|---|---|---|
| **E4** | Welche Module zuerst nach dem Kern? | Gewohnheiten, Ziele, Medizin | vor Phase 6 |
| **E6** | Eigenes Testprojekt bei Supabase anlegen? | ja, kostenlos | vor dem Versuch in Phase 3 |
| **D1** | Wo läuft die Web-App? | Vercel, kostenlos für private Nutzung | vor Phase 4 |
| **D7** | Wie meldest du dich an? Das Vorbild bietet Apple, Google, E-Mail und „Jetzt nicht“ | zuerst Code oder Link per E-Mail. Apple und Google später, denn die Anmeldung mit Apple braucht das Apple Developer Program **[I]** | vor Phase 4, Apple und Google vor 5.9 |
| **E8** | KI: eigenes OpenAI-Konto und Obergrenze | 10 EUR im Monat für dich, 2 EUR je Testperson | vor 5.6 |
| **E9** | Apple Developer Program, 99 USD im Jahr | ja, sobald die App dauerhaft aufs iPhone soll. Ohne läuft sie je Installation 7 Tage | vor 5.8 |
| **E12** | Wo liegen die Daten der Testpersonen? | im zweiten Supabase-Projekt, nicht neben deinen. Automatische Tests bekommen dann eine eigene Wegwerf-Datenbank | in Phase 3 |
| **E13** | Wie viele Freunde, und auf welchem Weg? | drei bis fünf, zuerst mit der Web-App | vor 5.9 |
| **E10** | KI-Zugriff auf Tagebuch und Gesundheit | aus | in Phase 6 |
| **E11** | Supabase Pro mit täglicher Sicherung | ja, 25 USD im Monat | vor Phase 8 |
| **D8** bis **D11** | alte Kalendereinträge, Listen, Maße, Fokus-Verlauf | siehe [07, Abschnitt 10](07_DATENMIGRATION.md) | vor Phase 8 |

**Zu D7, zwei Regeln:** Bietet eine App im App Store Google an, braucht sie zusätzlich eine gleichwertige
Anmeldung, die wenig Daten sammelt. Die von Apple erfüllt das **[I]**. Im Web verlangt die Apple-Anmeldung
alle sechs Monate einen neuen Schlüssel **[I]**. Quellen, abgerufen am 27.12.2026: Apple zu den
[Mitgliedschaften](https://developer.apple.com/support/compare-memberships/) und zur
[Regel 4.8](https://developer.apple.com/app-store/review/guidelines/), Supabase zur
[Anmeldung mit Apple](https://supabase.com/docs/guides/auth/social-login/auth-apple).

Reine Produktfragen, **P1** bis **P9** ohne das geklärte P3, stehen in
[09, Abschnitt 17](09_PRODUKTSPEZIFIKATION.md).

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

## 9. Änderungen an den Entscheidungen vom November

Grundlage ist [ARCHITECTURE_DECISIONS.md](../ARCHITECTURE_DECISIONS.md). Endgültig wird alles erst in
Phase 3.

| Nr. | November | Jetzt vorgeschlagen | Grund |
|---|---|---|---|
| ADR-003 | Abgleich mit PowerSync | RxDB zuerst, PowerSync als Ersatz | kein weiterer Dienst mit Kopie deiner Daten |
| ADR-004 | eigenes, neues Supabase-Projekt | bestehendes Projekt, neuer Bereich, Test getrennt | dein Auftrag |
| ADR-008 | Hosting offen | Vercel ab Phase 4 | dein Auftrag |
| ADR-010 | Kosten von PowerSync offen | nur wichtig, falls PowerSync nötig wird | folgt aus ADR-003 |
| ADR-014 | Richtung A, B oder C | keine davon: die Bildschirm-Vorlage, nur die Titelschrift aus B | deine Antwort vom 27. Dezember |

Alle anderen gelten weiter, allen voran: parallel bauen, feste Kennungen, Backup vor jeder Migration.

## 10. Die größten Risiken

| Risiko | Was wir dagegen tun |
|---|---|
| **Zu viel auf einmal.** Elf Module und fünf Plattformen | der Kern zuerst, danach Modul für Modul. Nach 5.8 ist die App auch ohne den Rest brauchbar |
| **Fehlende Ansichten,** vor allem das iPad und Gespräche am Handy | Liste in Abschnitt 7. Was fehlt, bleibt offen und wird nicht erfunden |
| **Zu nah am Vorbild für eine Veröffentlichung** | privates Repository, kleiner Testkreis, vor dem App Store eine eigene Fassung |
| **Der Abgleich** verliert oder verdoppelt Einträge | Versuch vor dem Bau, Papierkorb, sichtbarer Stand |
| **Falsche KI-Vorschläge** zerstören Vertrauen | Genehmigung vor dem Speichern, Prüfung im Code, Testreihe |
| **Daten anderer Menschen** beim Testen | eigene Konten, getrennte Datenbank, Medizin und Tagebuch zu Beginn aus |
| **Datenverlust,** heute ohne automatische Sicherung | Export jetzt, Backup vor jedem Schritt |
| **Laufende Kosten,** etwa 36 bis 46 USD im Monat | jede Stufe einzeln, Obergrenze bei der KI |
| **Neue Technik im Umbruch** | nur stabile Versionen, Wechsel als eigener Schritt |

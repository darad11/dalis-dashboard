# 04 · Architekturvorschlag und Plattformstrategie

**Stand:** 27. Dezember 2026, Phase 1. Vorschlag, noch nichts gebaut.
**[G]** geprüft an der Originalquelle · **[I]** offizielle Seite, über den Suchindex gelesen ·
**[V]** Vorschlag · **[A]** Annahme.

## 1. Kurzfassung

1. **Eine gemeinsame App** für iPhone, iPad, iPhone Duo und Web, gebaut mit Expo und React Native.
2. **Der Mac bekommt zuerst die Web-App** in einer echten Desktop-Oberfläche, im Dock installiert.
   Später kommt eine kleine Mac-Hülle dazu, die Erfassen per Tastenkürzel aus jeder App erlaubt.
3. **Das bestehende Supabase-Projekt wird weiterverwendet.** Die neue App bekommt darin einen eigenen,
   getrennten Bereich. Die alten Tabellen bleiben unberührt.
4. **Jedes Gerät hat eine vollständige Kopie deiner Daten.** Die App reagiert sofort und läuft ohne
   Internet.
5. **Der Abgleich wird vor dem Bau auf deinen echten Geräten erprobt.** Erster Kandidat ist RxDB,
   zweiter PowerSync. Das ändert meine Empfehlung vom November, Begründung in Abschnitt 5.
6. **Das Layout richtet sich nach der Fenstergröße,** nie nach dem Gerätenamen. So funktionieren
   zugeklappt, aufgeklappt und zwei Fenster nebeneinander nach derselben Regel.

## 2. Womit gebaut wird

| Weg | Stärken | Schwächen | Urteil |
|---|---|---|---|
| **Expo und React Native, dazu Web** | eine Codebasis für iPhone, iPad und Web · Widgets, Siri, Kalender, Mitteilungen als fertige Bausteine **[G]** · deine geprüften Regeln (Kalender, Feiertage, Schritte) lassen sich übertragen | Web braucht eigene Sorgfalt, sonst wirkt es wie ein großes Handy · mehrmals im Jahr ein Versionswechsel | **empfohlen** |
| **SwiftUI für Apple, getrennte Web-App** | bestes Apple-Gefühl, auch am Mac | alles doppelt: zwei Oberflächen, zwei Sprachen, doppelte Tests | nur für einzelne Teile wie Siri |
| **Nur Web-App** | am günstigsten, sofort überall | kein Siri, keine Widgets, kein Apple Health · Erinnerungen nur über einen Server · Browser darf Daten löschen | gut für Web und Mac, zu wenig fürs iPhone |
| **Web-App in einer iPhone-Hülle** | eine Web-Codebasis | fühlt sich nach Web an, native Teile trotzdem extra **[A]** | Reserve |
| **Flutter** | auch Mac aus einer Codebasis | andere Sprache, nichts vom Bestand übertragbar, Web für textreiche Apps schwächer **[A]** | nein |

**Geprüfte Versionen am 27.12.2026 [G]:** Expo SDK 58 (58.1.5) mit React Native 0.88 und React 19.3,
ab iOS 16.4. SDK 59 ist in der Testphase und wird für Januar erwartet **[I]**. Zum Start von Phase 4
nehmen wir die dann stabile Version.

## 3. Plattformen

Wie die App auf jedem Gerät aussieht, bestimmt seit Phase 1 die Bildschirm-Vorlage. Mac, iPhone und iPhone Duo
sind aufgenommen. Beim iPad ist die Spalte „Oberfläche“ noch mein Vorschlag.

| Plattform | Umsetzung | Oberfläche |
|---|---|---|
| **iPhone** | eigene App | eine Spalte, Leiste unten mit „+“ in der Mitte |
| **iPhone Duo zugeklappt** | dieselbe App | eine Spalte, die Leiste steht senkrecht am rechten Rand |
| **iPhone Duo aufgeklappt** | dieselbe App | Seitenleiste wie am Mac, Inhalt in zwei Spalten, die Knöpfe der Seite am rechten Rand |
| **iPad** | dieselbe App | Seitenleiste, Spalten, Tastatur, Trackpad, Größenänderung |
| **Web** | gleiche Codebasis, im Browser oder als Web-App installiert | eigene Desktop-Oberfläche ab etwa 1100 Punkten Breite, sonst wie iPad oder iPhone |
| **Mac** | Web-App im Dock, später Mac-Hülle | Desktop-Oberfläche mit Tastenkürzeln und Kontextmenüs |

### 3.1 Mac im Detail

| Weg | Was du bekommst | Was fehlt | Urteil |
|---|---|---|---|
| **Web-App im Dock** (Safari, ab macOS 14) | eigenes Fenster und Symbol, Mitteilungen, Zähler am Symbol, Start bei der Anmeldung **[G]** | Erfassen aus anderen Apps, Symbol in der Menüleiste | **Stufe 1**, kein Zusatzaufwand |
| **Tauri-Hülle** um dieselbe Web-App | dazu globales Tastenkürzel, Menüleiste, Mac-Menüs, automatische Updates **[G]** | Apple Kalender nur mit Zusatzarbeit | **Stufe 2**, wenn der Kern stabil ist |
| **iPad-App auf dem Mac** (Apple-Chip) | ohne Zusatzaufwand **[I]** | Bedienung bleibt iPad | als Bonus ausprobieren |
| **React Native für macOS** | echte Mac-Oberfläche | steht bei Version 0.83, Expo 58 braucht 0.88 **[G]**. Expo sagt selbst, dass SDK 58 macOS noch nicht unterstützt **[I]** | derzeit nicht möglich |
| **Mac Catalyst** | Mac-Fassung der iPad-App | in den Expo-Unterlagen nicht beschrieben **[G]** | nein |
| **Eigene SwiftUI-App** | bestes Mac-Gefühl | zweite Oberfläche | frühestens viel später |
| **Electron** | wie Tauri | deutlich größer, kein Vorteil für uns | nein |

Zum Vergleich: Auch die Mac-App von Alune ist nach deren eigener Aussage ein Fenster um die Web-App,
siehe [02](02_ALUNE_REFERENZ.md). Mit Stufe 2 wärst du darüber.

Eine echte Desktop-Erfahrung heißt für uns: Seitenleiste, mehrere Spalten, Suche und Befehle mit ⌘K,
Rechtsklick-Menüs, Ziehen und Ablegen im Kalender, mehrere Fenster. Das alles geht schon in Stufe 1.

### 3.2 iPhone Duo im Detail

Von Apple bestätigt **[G]**: außen 1398 × 2034 Pixel bei 460 ppi, innen 1878 × 2670 bei 430 ppi,
zugeklappt 84,1 × 117,8 mm, aufgeklappt 164,6 × 117,8 mm. Innen laufen zwei Apps oder zwei Fenster
derselben App nebeneinander.

Punktgrößen nennt Apple nicht. Sie ergeben sich aus deinen Bildschirmvideos, bei dreifacher Auflösung:

| Zustand | Breite × Höhe in Punkten | Oberfläche |
|---|---|---|
| zugeklappt | 466 × 678 **[G]** | eine Spalte, Leiste rechts |
| aufgeklappt quer | 951 × 669 **[G]** | Seitenleiste, zwei Spalten |
| aufgeklappt hochkant | 669 × 951, gedreht **[A]** | **offen,** keine Aufnahme |
| aufgeklappt, halbes Fenster | rund 470 × 669 **[A]** | wie zugeklappt **[V]** |

Innen hat das Video 2854 × 2008 Pixel, das Display nur 2670 × 1878. Offenbar zeichnet iOS größer und verkleinert
dann **[A]**. Meine frühere Rechnung aus den Display-Pixeln ergab deshalb zu kleine Werte.

**Was beim Falten nicht passieren darf, und wie wir es verhindern [V]:**

| Gefahr | Lösung |
|---|---|
| Eingabe weg | jeder Entwurf wird beim Tippen auf dem Gerät gesichert, nicht erst beim Speichern |
| Formular zurückgesetzt | der Inhalt liegt außerhalb des Layouts, nur die Anordnung wechselt |
| Position verloren | gemerkt wird der oberste sichtbare Eintrag, nicht die Pixelposition |
| falsche Ansicht | die Auswahl bleibt, aus „Detailseite“ wird „Detailspalte“ und umgekehrt |
| Fenster passt nicht | Eingabefenster wird breit zur Seitenfläche, schmal wieder zum unteren Blatt |

**Ehrliche Grenze:** Die App reagiert auf die neue Fenstergröße. Sie erkennt nicht das Scharnier. In
meiner Umgebung kann ich nur Fenstergrößen simulieren. Echtes Falten prüfen wir auf dem iPhone Duo, von dem
deine Aufnahmen stammen. Zusätzlich hilft Apples Simulator auf deinem Mac, dafür braucht es Xcode 27.1 **[I]**.

### 3.3 Was auf welcher Plattform geht

| Funktion | iPhone, iPad, Duo | Mac Stufe 1 und Web | Bemerkung |
|---|---|---|---|
| Erinnerungen ohne Internet | ja **[G]** | nein, nur vom Server geschickt | im iPhone-Browser nur, wenn die Seite auf dem Home-Bildschirm liegt **[I]** |
| Widgets, Live-Aktivitäten | ja, offizieller Baustein **[G]** | nein | |
| Siri und Kurzbefehle | ja, Baustein noch im Alpha-Stadium **[G]** | nein | |
| Apple Kalender und Erinnerungen | ja **[G]** | nein | über Supabase sichtbar, was das iPhone abgleicht |
| Apple Health | ja, Baustein eines Dritten **[G]** | nein | bis dahin läuft dein Kurzbefehl für Schritte weiter |
| Teilen aus anderen Apps | ja, Baustein eines Dritten **[G]** | nein | |
| Offline lesen und schreiben | ja | ja | im Browser weniger sicher, siehe Abschnitt 5 |

Nichts davon ist heute gebaut. Geplant ist es für Phase 7.

### 3.4 Symbole und Glas

| | iPhone, iPad, iPhone Duo | Web und Mac |
|---|---|---|
| **Symbole** | Apples eigene, SF Symbols, mit dem Baustein `expo-symbols` **[G]** | freie Sammlungen und eigene Zeichen, siehe [08, Abschnitt 5](08_DESIGN_UND_BRAND.md) |
| **Glasflächen** | iOS zeichnet sie selbst, mit dem Baustein `expo-glass-effect`, ab iOS 26 **[G]** | nachgezeichnet mit festen Werten. Ebenso auf Geräten vor iOS 26 |

- **Warum zwei Sammlungen?** Apple gibt seine Symbole nur für Apps auf dem Apple-System frei, für das sie
  gemacht sind. In App-Symbolen und Logos sind sie verboten **[G]**. `expo-symbols` nimmt im Web Zeichen von
  Google. Die sehen anders aus, darum bleiben wir dort bei der freien Sammlung.
- **Vor dem Glas prüft die App, ob das Gerät es kann.** Expo warnt, dass einzelne Testfassungen von iOS 26 sonst
  abstürzen können **[G]**.

## 4. Aufbau

```
 iPhone · iPad · Duo            Web · Mac
        └──────── eine Codebasis ────────┘
 ┌──────────────────────────────────────────────┐
 │ Oberfläche   je Fensterbreite angeordnet      │
 │ Design       Farben, Abstände, Schrift zentral│
 │ Regeln       Datum, Wiederholung, Prüfung     │  ← ohne Oberfläche, voll getestet
 │ Daten        lokale Kopie + Ausgangskorb      │
 │ Plattform    Mitteilung, Siri, Health …       │  ← je Gerät eigener Adapter
 └───────────────────────┬──────────────────────┘
                         ▼
 Supabase, Paris (bestehendes Projekt)
   Anmeldung · neuer Bereich „lifeos“ · geprüfte Datenbankfunktionen
   KI-Funktion ──► OpenAI (nur nach Zustimmung)
   alte Tabellen: unverändert, altes Dashboard läuft weiter
```

- **Ein eigenes Repository** für die neue App. Ein Projekt, keine Aufteilung in viele Dienste.
- **Ein Backend.** Supabase bleibt der einzige Ort für Daten und Geschäftsregeln auf dem Server.
- **Fachregeln ohne Oberfläche.** So laufen dieselben Tests für alle Plattformen.

## 5. Lokal zuerst, dann abgleichen

**So soll es funktionieren [V]:**

1. Jede Änderung landet sofort auf dem Gerät und zusätzlich in einem **Ausgangskorb**.
2. Sobald Internet da ist, geht der Ausgangskorb an eine Datenbankfunktion. Sie prüft Login und
   Regeln und schreibt ganz oder gar nicht. Zweimal senden bewirkt dasselbe wie einmal.
3. Der Server gibt jeder Änderung eine fortlaufende Nummer. Geräte holen „alles nach Nummer X“.
4. Haben zwei Geräte **verschiedene Felder** geändert, bleiben beide Änderungen. Beim **gleichen Feld**
   gilt die zuletzt angekommene, die andere steht sichtbar im Konfliktprotokoll.
5. Gelöschtes wird nur markiert und liegt 30 Tage im Papierkorb. So kommt es nicht von einem alten
   Gerät zurück.

**Speicher je Plattform:** Am iPhone und iPad eine richtige Datenbankdatei (SQLite). Im Browser die
eingebaute Browser-Datenbank. Safari darf Daten einer Seite nach 7 Tagen ohne Nutzung löschen
**[I]**. Deshalb gilt im Browser: Der Server ist maßgeblich, und die App zeigt deutlich, was noch
nicht hochgeladen ist.

**Womit wir abgleichen:**

| Weg | Stärken | Schwächen | Urteil |
|---|---|---|---|
| **RxDB** mit eigenen Datenbankfunktionen | kein weiterer Dienst, keine Kopie deiner Daten bei Dritten · Ausgangskorb, Wiederholung und Konflikterkennung eingebaut · Speicher für iPhone und Browser kostenlos **[G]** | der fertige Supabase-Baustein hört nur im Bereich `public` live zu **[G]**, wir brauchen also eigene Verbindungsfunktionen · die Mengengrenze im kostenlosen iPhone-Speicher fiel erst am 23.12.2026 weg **[G]** | **Kandidat 1** |
| **PowerSync** | am ausgereiftesten, volle Datenbank auf dem Gerät | zusätzlicher Dienst mit einer Kopie deiner Daten in Irland · braucht einen Zugang, der die Zugriffsregeln umgeht · gemeinsames Web mit React Native noch „Beta“ · kostenlose Instanz wird nach 7 Tagen ohne Nutzung entfernt, die nächste Stufe kostet 49 USD im Monat **[G]** | **Kandidat 2** |
| **Legend-State** | einfach | Supabase-Teil nur in einer Vorabversion **[G]** | nein |
| **Zero** | schnell | kein Schreiben ohne Internet **[G]** | nein |
| **ElectricSQL** | offen | nur Lesen, Schreiben müssten wir selbst bauen **[G]** | nein |
| **Alles selbst bauen** | keine Abhängigkeit | genau der fehleranfälligste Teil. So entstand der heutige Abgleich | nein |

**Warum nicht mehr PowerSync zuerst?** Im November war ein eigenes, neues Supabase-Projekt geplant.
Du möchtest das bestehende weiterverwenden. Damit müsste PowerSync einen weitreichenden Zugang zu
deiner echten Datenbank bekommen und Gesundheitsdaten bei einem weiteren Anbieter speichern. RxDB
braucht beides nicht. PowerSync bleibt der Ersatz, falls RxDB die Prüfung nicht besteht.

**Entschieden wird durch einen Versuch, nicht auf dem Papier.** Die Prüffälle P3 bis P18 stehen in
[TEST_MATRIX.md](../TEST_MATRIX.md): offline anlegen, gleichzeitig ändern, doppelt senden, App
beenden, zwei Fenster, Sommerzeit. Der Versuch läuft mit erfundenen Daten in einer getrennten
Datenbank. Der Abgleich liegt hinter einer eigenen, schmalen Schnittstelle und bleibt austauschbar.

## 6. Supabase

| Frage aus dem Auftrag | Befund **[G]** | Vorschlag **[V]** |
|---|---|---|
| Weiterverwenden? | 14 MB groß, Paris, Gratis-Tarif | **ja**, neuer Bereich `lifeos` daneben |
| Anmeldung | 2 Konten, eines mit Daten | dasselbe Konto, zusätzlich Code per E-Mail |
| Zugriffsregeln | auf allen 10 Tabellen aktiv | im neuen Bereich ebenso, Besitzer ist Pflichtfeld |
| Server-Funktionen | eine, für Schritte | bleibt, dazu eine für die KI |
| Beziehungen | kaum, vieles steckt in Textfeldern | echte Verknüpfungen |
| Abgleich | Löschen und Neuanlegen | neu, siehe Abschnitt 5 |
| Sicherungen | **keine automatischen** im Gratis-Tarif | eigenes Backup sofort, Pro-Tarif vor dem Umstieg |

**Vorteil gegenüber einem neuen Projekt:** dein Login bleibt, die Schritte bleiben, der Kurzbefehl
bleibt. **Nachteil:** Alt und Neu teilen sich Tarif und Grenzen. Darum gilt: nur hinzufügen, nichts
Bestehendes ändern, jede Änderung vorher mit dir absprechen.

**Entwickelt und getestet wird nie dort,** sondern in einem zweiten, kostenlosen Projekt mit
erfundenen Daten. Zwei aktive Gratis-Projekte sind erlaubt, siehe ADR-004 in
[ARCHITECTURE_DECISIONS.md](../ARCHITECTURE_DECISIONS.md).

## 7. Neues Datenmodell, Entwurf

Die fachliche Fassung mit allen Angaben und Regeln steht in
[09, Abschnitt 10](09_PRODUKTSPEZIFIKATION.md). Hier die technische Gruppierung.

| Gruppe | Tabellen |
|---|---|
| **Planung** | Aufgaben, Termine, Kalender, Erinnerungen, Wiederholungsregeln |
| **Ordnung** | Lebensbereiche, Projekte, Verknüpfungen zwischen beliebigen Einträgen |
| **Leben** | Gewohnheiten und Protokoll, Ziele und Meilensteine, Tagebuch, Notizen, Listen, Bibliothek, Medikamente mit Plan und Protokoll, Fokus-Sitzungen, Wochenrückblick |
| **KI** | Gespräche, Vorschläge und deren Verlauf, Gedächtnis, Zustimmungen, Verbrauch |
| **Technik** | Einstellungen, Geräte, Konfliktprotokoll, Importläufe und Zuordnungsliste |

**Jeder Eintrag hat:** eine feste Kennung, auf dem Gerät erzeugt · Besitzer · angelegt, geändert,
gelöscht am · Versionsnummer · Herkunft (selbst, KI, Import, Apple).

**Regeln, die das alte Modell nicht kannte:**

1. **Geplant ist nicht fällig.** Aufgaben haben zwei getrennte Felder: „Ich mache es am“ und „Muss
   fertig sein bis“.
2. **Aufgabe, Termin und Erinnerung sind verschiedene Dinge,** können aber verknüpft sein.
3. **Ganztägig ist ein reines Datum.** Uhrzeiten werden mit Zeitzone gespeichert. So rutscht bei
   Reisen und Sommerzeit nichts um einen Tag.
4. **Eine Wiederholung ist eine Regel,** keine Kopie. Einen Tag abhaken ändert nie die anderen.
5. **Protokolle werden ergänzt, nicht überschrieben.** Das gilt für Gewohnheiten und Medikamente.

## 8. Kosten

| Posten | Wann | Betrag |
|---|---|---|
| Supabase Gratis | jetzt | 0 |
| Supabase Pro: tägliche Sicherung, keine Pause | bevor die neue App dein Hauptwerkzeug wird | 25 USD im Monat |
| Apple Developer Program | sobald die App dauerhaft aufs iPhone soll oder Freunde sie dort testen. Mit kostenloser Apple-ID läuft sie nur 7 Tage **[I]** | 99 USD im Jahr |
| Bauen der iPhone-App | auf deinem Mac kostenlos, sonst Expo mit rund 15 kostenlosen iPhone-Builds im Monat **[I]** | 0 |
| Web-Hosting, etwa Vercel, private Nutzung | ab Phase 4 | 0 **[I]** |
| KI | ab dem ersten echten Einsatz | 3 bis 13 USD im Monat, siehe [05](05_KI_ARCHITEKTUR.md) |
| PowerSync | nur falls Kandidat 2 nötig wird | 0 zum Testen, im Dauerbetrieb 49 USD im Monat |

**Entwicklung bis Phase 5: 0 USD möglich,** außer KI-Tests. **Dauerbetrieb:** rund 36 bis 46 USD im
Monat.

## 9. Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Abgleich verliert oder verdoppelt Daten | Versuch vor dem Bau, Ausgangskorb sichtbar, Papierkorb, Export |
| Web wirkt wie ein großes Handy | Desktop-Oberfläche als eigenes Arbeitspaket mit eigener Abnahme |
| Bausteine im Alpha-Stadium brechen | erst in Phase 7, App läuft ohne sie |
| Versionswechsel bei Expo | nur stabile Versionen, Wechsel als eigener Schritt |
| iPhone-Bau braucht Mac oder Dienst | geklärt: Du hast einen Mac mit Xcode. Den passenden Stand prüfen wir vor Phase 4 |
| Eingriff in die echte Datenbank | getrennter Bereich, nur hinzufügen, Backup, Freigabe |
| Gemeinsamer Gratis-Tarif wird eng | heute 14 MB, Verbrauch wird beobachtet |

## 10. Was ich nicht klären konnte

- Offizielle Punktgrößen des iPhone Duo. Apple veröffentlicht nur Pixel. Die Werte oben stammen aus deinen
  Videos, hochkant und halbes Fenster sind abgeleitet.
- Ob Expo mehrere Fenster derselben App auf iPad und Duo voll unterstützt. Dafür fand ich keine
  Dokumentation.
- Ob RxDB mit Supabase auf dem iPhone in jeder Lage hält. Die Dokumentation nennt für den
  Supabase-Baustein Browser und Node.js. Genau das prüft der Versuch.
- Seiten von Apple Developer sind aus meiner Umgebung nur über den Suchindex lesbar. Die Expo-Dokumentation
  lese ich in ihrer Quelle auf GitHub.

## 11. Quellen

Versionen: npm-Registry und veröffentlichte Pakete ·
[Expo-Kompatibilität](https://github.com/expo/expo/blob/main/packages/%40expo/sdk-compatibility/src/sdk-compatibility.json) ·
[Expo SDK 58](https://expo.dev/changelog/sdk-58) ·
[Expo und iPhone Duo](https://expo.dev/blog/supporting-iphone-duo) ·
[expo-symbols](https://docs.expo.dev/versions/latest/sdk/symbols/),
[expo-glass-effect](https://docs.expo.dev/versions/latest/sdk/glass-effect/),
[expo-calendar](https://docs.expo.dev/versions/latest/sdk/calendar/) ·
[Apple: Lizenz für Xcode und SDKs, Abschnitt 2.10](https://www.apple.com/legal/sla/docs/xcode.pdf) ·
[Apple: iPhone Duo](https://www.apple.com/de/iphone-duo/specs/),
[Vorstellung](https://www.apple.com/newsroom/2026/09/apple-unveils-iphone-duo/) ·
[Apple: Web-Apps am Mac](https://support.apple.com/de-de/104996) ·
[Tauri](https://v2.tauri.app/) ·
[React Native für macOS](https://microsoft.github.io/react-native-macos/) ·
[RxDB und Supabase](https://rxdb.info/replication-supabase.html),
[Speicher je Plattform](https://rxdb.info/storage-per-runtime.html) ·
[PowerSync: Status](https://docs.powersync.com/resources/feature-status),
[Supabase-Anleitung](https://docs.powersync.com/integrations/supabase/guide),
[Kosten](https://docs.powersync.com/resources/usage-and-billing) ·
[Supabase: eigene Bereiche](https://supabase.com/docs/guides/api/using-custom-schemas),
[Live-Änderungen](https://supabase.com/docs/guides/realtime/postgres-changes) ·
[WebKit zur 7-Tage-Regel](https://webkit.org/blog/10218/). Abgerufen am 27.12.2026.

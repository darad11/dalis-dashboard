# 09 · Produktentwurf (PRD)

**Stand:** 27. Dezember 2026, Phase 0. **Das ist ein Entwurf.** In Phase 1 gehen wir ihn gemeinsam durch
und machen daraus die verbindliche Fassung. Alles hier ist ein Vorschlag, außer es steht wörtlich in
deinem Auftrag. Was noch fehlt, steht in [Abschnitt 12](#12-was-in-phase-1-noch-dazukommt).

PRD heißt Product Requirements Document: die Beschreibung, was die App können muss und woran wir
merken, dass es fertig ist.

## 1. Vision

> **Capture everything. See what matters. Move forward.**
> Alles hineinwerfen. Sehen, was zählt. Weiterkommen.

Die App beantwortet jederzeit eine Frage: **Was muss ich wissen, was muss ich tun und was ist der
nächste sinnvolle Schritt?**

Sie ist dein persönliches Werkzeug, kein Teamprogramm. Sie nimmt dir das Ordnen ab, aber keine
Entscheidung.

**Woran wir merken, dass sie hilft** (vier Wochen nach dem Start, nur für dich gezählt, ohne
Analyse-Dienst):

| Zeichen | Ziel |
|---|---|
| Du benutzt sie von selbst | an mindestens 5 von 7 Tagen |
| Erfassen ist mühelos | vom Öffnen bis zum getippten Gedanken unter 5 Sekunden |
| Die KI trifft | mindestens 8 von 10 Vorschlägen übernimmst du unverändert |
| Nichts geht verloren | 0 verschwundene Einträge |

Diese Ziele antworten auf den Befund aus [01](01_STATUS_UND_BESTAND.md): Was automatisch läuft,
funktioniert. Was Handarbeit braucht, muss viel leichter werden.

## 2. Für wen und wann

**Zuerst nur für dich.** Ob später andere dazukommen, ist eine offene Entscheidung, siehe E1 in
[10](10_ROADMAP_UND_ENTSCHEIDUNGEN.md). Die Technik trennt Konten von Anfang an sauber.

| Situation | Gerät | Was die App leisten muss |
|---|---|---|
| Morgens, eine Minute | iPhone | der Tag auf einen Blick, ein nächster Schritt |
| Unterwegs, fünf Gedanken auf einmal | iPhone, Duo zu | hineinsprechen, Karten prüfen, fertig |
| Am Schreibtisch, Woche planen | Mac | Woche und Aufgaben nebeneinander, ziehen, Tastatur |
| Zwischendurch genauer hinsehen | Duo auf, iPad | gleicher Stand, mehr Zusammenhang |
| Ohne Netz | alle | lesen, erfassen, abhaken wie immer |
| Abends | iPhone | abhaken, Liegengebliebenes entscheiden, zwei Sätze ins Tagebuch |
| Sonntag | iPad, Mac | Rückblick mit echten Zahlen, nächste Woche mit dem Assistenten |

## 3. Navigation

```
Heute        der Tag, umschaltbar auf die Woche
Aufgaben     Inbox · Geplant · Wartet · Ohne Datum · Erinnerungen · Projekte
Assistent    Gespräch und offene Vorschläge
Leben        Kalender · Ziele · Gewohnheiten · Tagebuch · Notizen
             Medizin · Bibliothek · Fokus · Listen · Schritte · Rückblick

immer da     Eingabefeld mit Mikrofon · + Neu · Suche
```

- **Kleiner Bildschirm:** vier Punkte unten, das Eingabefeld direkt darüber, erreichbar mit dem Daumen.
- **Großer Bildschirm:** Seitenleiste mit denselben vier Punkten. Darunter höchstens vier Module, die
  du selbst anheftest. Vorschlag zu Beginn: Kalender und Fokus. So bleibt die Leiste kurz.
- **Kalender** liegt unter Leben, wie in deinem Auftrag. Ein Tipp auf das Datum in Heute öffnet ihn
  ebenfalls, weil er täglich gebraucht wird.
- **Tastatur am Mac und im Web:** `1` bis `4` Hauptpunkte · `N` neu · `T` heute · `/` Suche ·
  `⌘K` alle Befehle · `⌘↵` Vorschlag übernehmen · Leertaste abhaken. Einzelne Buchstaben gelten nur,
  wenn du gerade nicht schreibst, und lassen sich abschalten. `⌘N` und `⌘1` gehören im Browser schon
  dem Browser, deshalb nutzen wir sie dort nicht.

## 4. Kern und Module

| | Bereiche | Regel |
|---|---|---|
| **Kern**, immer an | Heute, Aufgaben, Kalender, Erinnerungen, Eingabe mit Inbox, Suche, Sicherung | ohne diese ist die App nicht nutzbar |
| **Assistent**, freiwillig | Schnelleingabe mit KI, Gespräch, Gedächtnis, Texte ordnen | erst nach Zustimmung. Ohne ihn läuft alles andere normal |
| **Module**, je an oder aus | Gewohnheiten, Ziele, Tagebuch, Notizen, Medizin, Bibliothek, Fokus, Projekte, Listen, Schritte, Wochenrückblick | ausschalten blendet aus und **löscht nichts** |
| **Geparkt** | Training, Maße, Ernährung, Haushalt | Daten bleiben gesichert, Modul nur bei Bedarf |

## 5. Der Kern im Einzelnen

### 5.1 Heute

**Zweck:** ein Tag, alle Arten von Einträgen, eine Reihenfolge.

- **Kopf:** Wochentag, Datum, kurze Begrüßung, am großen Bildschirm die Uhrzeit. Fortschritt als
  schlichte Zahl, etwa „5 von 9“.
- **Tagesleiste** zum Wischen: heute in der Mitte, Punkt bei Tagen mit Terminen, eigenes Zeichen bei
  Überfälligem. Auf dem iPhone 7 Tage, auf großen Flächen 14.
- **Nächster Schritt:** genau ein hervorgehobener Eintrag. Er folgt festen Regeln, nicht der KI:
  laufender oder gleich beginnender Termin, dann Überfälliges mit Frist, dann Einträge mit Uhrzeit,
  dann Wichtiges für heute. Ein Tipp auf „Warum?“ nennt den Grund.
- **Mit Uhrzeit:** Termine, Aufgaben, Gewohnheiten, Erinnerungen, Einnahmen in einer Zeitachse.
- **Jederzeit heute:** geplant für heute, ohne Uhrzeit.
- **Liegen geblieben:** alles Offene von früher. Je Eintrag: heute, anderer Tag, ohne Datum, loslassen.
- **Filter** mit Beschriftung: Alles, Termine, Aufgaben, Gewohnheiten, Erinnerungen, Gesundheit. Die
  Auswahl bleibt gespeichert. **Erledigtes** ist eingeklappt oder ausgeblendet, wie du willst.

**Fertig, wenn**

- ein Haken hier sofort überall gilt, weil es derselbe Datensatz ist,
- kein offener Eintrag je verschwindet, egal wie alt er ist,
- der nächste Schritt auch bei 40 Einträgen ohne Scrollen sichtbar ist,
- die Tagesleiste auf der schmalsten Breite mit dem Daumen bedienbar ist.

### 5.2 Aufgaben

| Feld | Bemerkung |
|---|---|
| Titel, Notiz, Unteraufgaben | Unteraufgaben sind einfache Häkchen |
| **Geplant** für einen Tag, Uhrzeit freiwillig | „Ich mache es am …“ |
| **Fällig** bis | „Es muss fertig sein bis …“ |
| Status | offen, als Nächstes, wartet, Idee, erledigt. Das ist deine heutige Matrix |
| Wichtig, Dauer, Wiederholung, Erinnerung | alles freiwillig, nichts wird erraten |
| Lebensbereich, Projekt, Tags, Links, Anhänge | Anhänge ab Phase 6, weil sie eigenen Speicher brauchen |

- Filter, Suche und Sortierung in jeder Ansicht. Verschieben durch Ziehen, Menü oder Tastatur.
- Unterschieden wird sichtbar: muss sein, ist eingeplant, hat eine echte Uhrzeit, hat kein Datum,
  wartet auf jemanden.
- **Wiederholung:** Eine Ausführung zu verschieben oder zu überspringen ändert die Regel nicht.

**Fertig, wenn**

- „geplant“ und „fällig“ überall getrennt angezeigt werden und eine Änderung des einen das andere nie
  verändert,
- dieselbe Aufgabe in Aufgaben, Heute, Woche und Projekt identisch ist,
- eine Aufgabe ohne Uhrzeit nie eine bekommt, die du nicht gesetzt hast.

### 5.3 Kalender

- Tag, Woche, Monat und Tagesleiste. Am Handy startet er mit Monat und Tagesliste, auf großen Flächen
  mit der Woche.
- Ganztägig, Beginn und Ende, Ort, Notiz, Wiederholung, Erinnerung, eigene farbige Kalender mit Filter.
- Österreichische Feiertage aus der heutigen, getesteten Logik.
- Anlegen durch Ziehen im Raster am Desktop, langes Drücken am Handy oder über das Eingabefeld.
- Fehlt das Ende, bleibt es leer. Die App erfindet keine Dauer.

**Apple Kalender** kommt in Phase 7. Regeln schon jetzt: Du wählst, welche Kalender gezeigt und
welche beschrieben werden. Zuerst nur lesen. Jeder Apple-Termin behält seine eigene Kennung, und was
aus Apple kommt, wird nie als neuer Termin zurückgeschrieben. Das verhindert Dubletten und Schleifen.
Im Web und am Mac siehst du, was dein iPhone abgeglichen hat, mit Zeitpunkt des letzten Abgleichs.
Ob danach auch Listen aus Apple Erinnerungen dazukommen, entscheidest du, wenn der Kalender läuft.

**Fertig, wenn**

- ein Termin am Tag der Zeitumstellung zur richtigen Uhrzeit steht. Prüftage: 28. März und
  31. Oktober 2027,
- ein ganztägiger Termin auf keinem Gerät um einen Tag rutscht,
- der Wechsel zwischen Tag, Woche und Monat den gewählten Tag behält.

### 5.4 Erinnerungen

- Einmalig oder wiederkehrend. Eigenständig oder an Aufgabe, Termin, Gewohnheit, Einnahme.
- Vorwarnung, Ruhezeiten und „Später“: in 10 Minuten, heute Abend oder morgen.
- Erledigt auf einem Gerät heißt: auf den anderen kommt keine Mitteilung mehr, sobald sie Netz haben.
- **Zurückhaltung:** höchstens eine Mitteilung je Eintrag, Gewohnheiten gesammelt. Nichts blinkt, um
  dich zurückzuholen.
- **Ehrlich anzeigen,** wenn ein Gerät nicht erinnern kann, zum Beispiel ohne Erlaubnis oder im Web
  ohne Netz.

Das iPhone merkt sich je App nur 64 geplante Mitteilungen
([Apple-Forum](https://developer.apple.com/forums/thread/811171), über den Suchindex gelesen). Die App
plant deshalb immer nur die nächsten ein und füllt nach.

**Fertig, wenn** 20 Testerinnerungen auf deinem iPhone pünktlich kommen, auch im Flugmodus und nach
einem Neustart, und keine doppelt.

### 5.5 Eingabe und Inbox

- Ein Feld für alles, auf jeder Seite. Tippen, Diktat des Geräts, später eigene Aufnahme.
- Mit KI: Vorschlagskarten. Ohne KI, ohne Netz oder bei erreichter Kostengrenze: Der Text landet
  unverändert in der **Inbox**. Später genügt ein Tipp, um ihn auswerten zu lassen.
- Die Inbox zeigt den Originaltext und lässt ihn in jede Art umwandeln.
- „+ Neu“ öffnet das passende Formular direkt, ganz ohne KI.

**Fertig, wenn** kein getippter Text verloren geht: nicht beim Falten, nicht beim Schließen der App,
nicht bei einem Fehler.

### 5.6 Suche

Eine Suche über alle Bereiche, auch ohne Netz, auch im Archiv. Gesperrte Bereiche wie das Tagebuch
erscheinen erst nach dem Entsperren.

## 6. Der Assistent

Aufbau, Status, Schutzregeln und Kosten stehen in [05](05_KI_ARCHITEKTUR.md). Hier steht, was du
erlebst.

**Beispiel aus deinem Auftrag, leicht gekürzt.** Du sagst: „Morgen um 10 Uhr habe ich einen Termin beim
Zahnarzt, am Freitag muss ich die Rechnung verschicken, ab Montag möchte ich wieder dreimal pro Woche
trainieren und erinnere mich bitte jeden Sonntag daran, meine Woche zu planen.“

| Karte | Inhalt | Was die App **nicht** tut |
|---|---|---|
| Termin | Zahnarzt, morgen, 10:00, Ende offen | keine Dauer erfinden |
| Aufgabe | Rechnung verschicken, **fällig** am Freitag | nicht auf einen Arbeitstag einplanen |
| Gewohnheit | Training, dreimal pro Woche, ab Montag | keine Wochentage festlegen |
| Erinnerung | Woche planen, jeden Sonntag. **Frage: Um wie viel Uhr?** | keine Uhrzeit raten |

Jede Karte hat eigene Knöpfe: **Übernehmen, Ändern, Verwerfen.**

| Fähigkeit | So verhält sie sich |
|---|---|
| Nachbessern | „Verschiebe das auf Donnerstag“ ändert die offene Karte. Schon Gespeichertes ändert sich nur über einen neuen Vorschlag mit Vorher und Nachher |
| Fragen | „Was steht heute an?“ „Welche Aufgaben sind überfällig?“ Antwort mit antippbaren Einträgen, nicht nur Text |
| Planen | „Plane meine Woche“ ergibt einzelne Vorschläge. Bestehende Termine bleiben, wo sie sind |
| Zusammenfassen | „Was habe ich in 30 Tagen geschafft?“ nur aus echten Einträgen, mit Anzahl |
| Texte ordnen | Titel, Tags, Gliederung, Kurzfassung und doppelte Stellen als Vorschlag neben dem Original. Dein Ton bleibt, das Original auch |
| Gedächtnis | standardmäßig aus. Jeder Satz einzeln bestätigt, lesbar, änderbar, löschbar |
| Unterhaltung | reines Plaudern ändert nichts und schlägt nichts vor |

**Fertig, wenn** die Testreihe aus [05, Abschnitt 11](05_KI_ARCHITEKTUR.md) bestanden ist und jede
Aktion einen der neun Zustände trägt, den du sehen kannst.

## 7. Die Module

### Gewohnheiten

Name, Beschreibung, Kategorie · Ja oder Nein, oder Menge · täglich, bestimmte Tage, Wochen- oder
Monatsziel · Beginn, Ende, Pause, Archiv · Erinnerung · verknüpftes Ziel. Ansichten: heute, Woche,
Monat, Jahreskarte. Serie, beste Serie, Quote.

- Lücken sind Lücken. Kein Rot, kein Verlust, keine Mahnung.
- Nachtragen und Korrigieren ist jederzeit möglich.

**Fertig, wenn** Umbenennen, Ändern oder Löschen den bisherigen Verlauf nicht verändert.

### Ziele

Beschreibung, Lebensbereich, Beginn, Zieltermin, Status, Meilensteine, verknüpfte Aufgaben und
Gewohnheiten, Verlauf, Archiv. Fortschritt aus Meilensteinen oder aus einer echten Zahl, zum Beispiel
deinen Schritten. Deine Step Challenge wird das erste Ziel dieser Art.

**Fertig, wenn** jede Zielseite vier Fragen beantwortet: Was will ich? Wie weit bin ich? Was hilft
dabei? Was ist der nächste Schritt?

### Tagebuch

Ein Eintrag je Tag oder mehrere, freier Text, Diktat, Tags, Suche, Verlauf, Export. Stimmung und
Energie nur, wenn du sie einschaltest. Eigene Sperre mit Face ID möglich. KI-Zugriff standardmäßig aus.

**Fertig, wenn** der Text auch nach „Ordnen“ im Original abrufbar ist.

### Notizen

Titel, Text, Kategorie, Tags, Suche, Archiv, Export. Verknüpfbar mit Aufgabe, Projekt, Ziel. **Eine
Notiz wird nie von selbst zum Tagebucheintrag.**

**Fertig, wenn** eine Verknüpfung von beiden Seiten sichtbar ist.

### Medizin

Medikament oder Supplement · Dosis nur so, wie du sie eingibst · Zeiten, Tage, Beginn, Ende, Pause ·
Erinnerung · Protokoll: genommen, ausgelassen, verschoben · Verlauf · Archiv.

- Keine Diagnosen, keine Dosisempfehlung, keine Wechselwirkungsprüfung.
- Die KI ändert nie einen Einnahmeplan. Sie darf nur einen Vorschlag mit **deinen** Angaben machen.

**Fertig, wenn** ein Eintrag nie vor seinem Beginn erscheint und das Protokoll jede Korrektur zeigt.

### Bibliothek

Bücher, Filme, Serien, Spiele, eigene Arten · Titel, Urheber, Cover, Status, Beginn, Abschluss,
Fortschritt, Bewertung, Favorit, Notizen, Suche und Filter. Bei Büchern: Seitenzahl, aktuelle Seite,
Zitate, Lesesitzungen. Suche nach Buchdaten im Netz kommt später, mit Prüfung vor dem Speichern.

**Fertig, wenn** 500 Einträge flüssig bleiben und in zwei Schritten auffindbar sind.

### Fokus

Pomodoro mit eigenen Längen, kurze und lange Pause, Geräusche · Start aus einer Aufgabe · Tages- und
Wochenauswertung aus echten Sitzungen · Verlauf.

**Fertig, wenn** der Timer Neustart, Falten und Gerätewechsel übersteht, weil die Startzeit gespeichert
ist und nicht ein laufender Zähler.

### Lebensbereiche und Projekte

Bereiche wie Arbeit, Gesundheit, Familie legst du selbst an. Projekte gehören zu einem Bereich.
Aufgaben, Notizen und Ziele lassen sich zuordnen und danach filtern. Zwei Ebenen, mehr nicht. Keine
fest eingebauten Beispiele.

### Listen, Schritte, Rückblick

- **Listen:** einfache Häkchenlisten wie heute, etwa zum Einkaufen.
- **Schritte:** dein Kurzbefehl läuft weiter. Tagesziel, Jahresziel und Jahreskarte bleiben. Eine
  direkte Verbindung zu Apple Health gibt es **noch nicht**, sie ist für Phase 7 geplant.
- **Wochenrückblick:** echte Zahlen der Woche, dazu dein Text. Der Assistent hilft nur auf Wunsch.

## 8. Wege durch die App

**A. Erster Start.** Höchstens vier Schritte, jeder überspringbar: (1) Name und Aussehen. Zeitzone,
Sprache und 24-Stunden-Format sind schon erkannt. (2) Module wählen. (3) Assistent erklärt, was er
sendet und an wen. „Jetzt nicht“ ist gleich groß wie „Einschalten“. (4) Erste Eingabe, sofort benutzbar. Nach Mitteilungen, Kalender und Health
wird erst gefragt, wenn du sie zum ersten Mal brauchst. Weitere Geräte: anmelden genügt. Import alter
Daten steht in den Einstellungen.
*Fertig, wenn du nach einer Minute deinen ersten eigenen Eintrag siehst.*

**B. Fünf Gedanken auf einmal.** Sprechen, Karten prüfen, zwei übernehmen, eine ändern, eine verwerfen,
eine Rückfrage beantworten. Danach steht da, was wirklich gespeichert wurde, mit „Rückgängig“.
*Fertig, wenn jede Karte unabhängig ist und erneutes Tippen nichts verdoppelt.*

**C. Ohne Netz, dann mit.** Drei Aufgaben erfassen, zwei abhaken, App schließen. Später am Mac ist
alles da. Ein kleiner Hinweis zeigt, was noch nicht hochgeladen ist.
*Fertig, wenn beide Geräte denselben Stand haben und nichts doppelt ist.*

**D. Falten beim Schreiben.** Duo zu, halber Satz im Eingabefeld, aufklappen, weiterschreiben,
zuklappen.
*Fertig, wenn Text, Schreibmarke, Auswahl und Liste nach 20 Wechseln erhalten sind.*

**E. Tag abschließen.** Offenes durchgehen: morgen, anderer Tag, ohne Datum, loslassen. Nichts wandert
von allein.
*Fertig, wenn die App nie selbst verschiebt.*

**F. Woche planen.** Links die Woche, rechts der Assistent oder die offenen Aufgaben. Ziehen oder
Vorschläge einzeln übernehmen.
*Fertig, wenn kein bestehender Termin ohne dein Zutun bewegt wurde.*

**G. Etwas geht schief.** Anbieter nicht erreichbar, Grenze erreicht, Konflikt zwischen zwei Geräten.
Die App sagt in einem Satz, was los ist, was sicher ist und was du tun kannst.
*Fertig, wenn Text und Vorschläge danach noch da sind.*

## 9. Wer darf was

| Rolle | Darf | Darf nicht |
|---|---|---|
| **Du** | alles in deinem Konto, auch exportieren und löschen | Daten anderer Konten sehen |
| **Assistent** | freigegebene Bereiche lesen, Vorschläge machen | speichern, freigeben, löschen, etwas verschicken |
| **Kurzbefehl für Schritte** | Schrittwerte hochladen | irgendetwas lesen |
| **Apple-Abgleich**, später | nur die Kalender, die du auswählst | andere Kalender anfassen |
| **Claude Code** beim Bauen | Testdatenbank mit erfundenen Daten | echte Daten ändern ohne deine Freigabe |

Kein Teilen, keine Teams, keine Verwalterrolle.

## 10. Plattformen, Sprache, Region

**Unterschiede je Gerät** stehen in [04, Abschnitt 3](04_ARCHITEKTUR.md). Grundsatz: gleiche Daten und
gleiche Regeln überall. Was ein Gerät nicht kann, zeigt es an, statt es zu verschweigen.

| Gerät | Muss sich anfühlen wie |
|---|---|
| iPhone und Duo zu | eine Hand, eine Spalte, Eingabe am Daumen |
| Duo auf | zwei Dinge gleichzeitig sehen, nicht dasselbe größer |
| iPad | Spalten, Tastatur, Trackpad, halbe Fenster. Apple Pencil für Handschrift in Textfeldern, soweit iPadOS das übernimmt |
| Mac und Web | Arbeitsplatz mit Seitenleiste, Rechtsklick, Kürzeln, Ziehen |

**Sprache:** Deutsch zuerst, mit Du. Alle Texte liegen an einer Stelle, Englisch ist später möglich.
**Region:** Europe/Vienna, 24 Stunden, Woche ab Montag, Datum wie „Fr, 8. Jänner“. Datum und Uhrzeit
werden an **einer** Stelle berechnet und dort getestet. „Morgen“, „übermorgen“, „nächsten Freitag“,
„in zwei Wochen“, „Ende März“ gehören zu den festen Testfällen.

## 11. Regeln, die immer gelten

Diese Punkte aus Abschnitt 25 deines Auftrags sind Abnahmebedingungen für **jede** Funktion:

1. Keine erfundenen Termine oder Wiederholungen, keine ungefragten Umplanungen.
2. Keine automatischen Änderungen an Gesundheit und Medikamenten.
3. Keine Dubletten, keine stillen Löschungen, keine unbemerkten Änderungen.
4. „Gespeichert“ steht erst nach der Bestätigung da. KI-Aktionen bestätigt der Server. Bei eigenen
   Eingaben zeigt die App getrennt an: „auf diesem Gerät“ und „abgeglichen“.
5. Bestätigtes wird durch spätere Nachrichten nie überschrieben.
6. Unklares Projekt bleibt leer. Bei echter Mehrdeutigkeit eine kurze Frage.
7. Bei Fehlern bleiben Text und Vorschläge erhalten.

Dazu mein Vorschlag: Gelöschtes liegt 30 Tage im Papierkorb, und jede KI-Aktion lässt sich rückgängig
machen.

**Eine Funktion ist erst fertig,** wenn sie auf allen Fenstergrößen, hell und dunkel, mit großer
Schrift, mit Touch, Maus und Tastatur, ohne Netz und auf einem zweiten Gerät geprüft ist, eine gute
leere Ansicht hat und die Tests dazu bestehen.

**Messbare Ziele,** nach dem Versuch in Phase 3 zu bestätigen:

| Was | Ziel |
|---|---|
| Heute lesbar nach dem Öffnen | unter 1 Sekunde |
| Haken oder neuer Eintrag sichtbar | unter 0,1 Sekunden |
| auf dem zweiten Gerät, beide online | unter 5 Sekunden |
| Kontrast, Größe der Tippflächen | mindestens 4,5 und 44 Punkte |

**Nicht geplant:** Teams und Teilen, Bezahlmodell, medizinische Beratung, automatische Zeitplanung,
Android. Die Technik verhindert Android nicht, es ist nur kein Ziel.

## 12. Was in Phase 1 noch dazukommt

- Jedes Formular mit allen Feldern, Pflichtangaben und Voreinstellungen.
- Texte für leere Ansichten, Fehler und die KI-Zustimmung.
- Regeln für den nächsten Schritt an 10 Beispieltagen durchgespielt.
- Wiederholungen vollständig: welche Muster, was bei Ausnahmen gilt.
- Fachliches Datenmodell mit allen Verknüpfungen, aufbauend auf [04, Abschnitt 7](04_ARCHITEKTUR.md).
- Einfache Skizzen je Hauptansicht, noch ohne endgültiges Design.
- Deine Antworten auf die offenen Produktfragen in [10](10_ROADMAP_UND_ENTSCHEIDUNGEN.md).

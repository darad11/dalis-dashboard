# 09 · Produktspezifikation (PRD)

**Stand:** 27. Dezember 2026, Phase 1. Das ist die vollständige Fassung. Verbindlich wird sie mit deiner
Freigabe. Gebaut ist noch nichts.

PRD heißt Product Requirements Document: die Beschreibung, was die App können muss und woran wir
merken, dass es fertig ist.

| Zeichen | Bedeutung |
|---|---|
| **gleich** | wie in der Bildschirm-Vorlage, ohne Abweichung |
| **Zusatz** | kommt dazu, ohne einen vorhandenen Bildschirm umzubauen |
| **offen** | die Funktion steht fest, das Aussehen wartet auf eine Aufnahme von dir |

Die Bildschirm-Vorlage mit allen Maßen, Farben und Texten ist privat. Sie liegt nicht in diesem
öffentlichen Repository.

## 1. Vision

> **Capture everything. See what matters. Move forward.**
> Alles hineinwerfen. Sehen, was zählt. Weiterkommen.

Die App beantwortet jederzeit eine Frage: **Was muss ich wissen, was muss ich tun und was ist der
nächste sinnvolle Schritt?** Sie ist dein persönliches Werkzeug, kein Teamprogramm. Sie nimmt dir das
Ordnen ab, aber keine Entscheidung.

**Zuerst gleich, dann deins.** Am Anfang sieht die App genau so aus und lässt sich genau so bedienen wie
die Vorlage. Danach ändern wir Schritt für Schritt, was dir nicht gefällt.

**Woran wir merken, dass sie hilft.** Gemessen vier Wochen nach dem Start, nur für dich gezählt, ohne
Analyse-Dienst:

| Zeichen | Ziel |
|---|---|
| Du benutzt sie von selbst | an mindestens 5 von 7 Tagen |
| Erfassen ist mühelos | vom Öffnen bis zum getippten Gedanken unter 5 Sekunden |
| Die KI trifft | mindestens 8 von 10 Vorschlägen übernimmst du unverändert |
| Nichts geht verloren | 0 verschwundene Einträge |

Diese Ziele antworten auf den Befund aus [01](01_STATUS_UND_BESTAND.md): Was automatisch läuft,
funktioniert. Was Handarbeit braucht, muss viel leichter werden.

## 2. Für wen und wann

| Wer | Wozu | Ab wann |
|---|---|---|
| **Du** | tägliches Werkzeug | mit der Probewoche in Phase 5 |
| **Freunde und Bekannte** | ausprobieren und sagen, was hakt | danach, nur auf Einladung, jeder mit eigenem Konto |
| **Öffentlichkeit** | nicht vorgesehen | wäre eine eigene Entscheidung, siehe [10](10_ROADMAP_UND_ENTSCHEIDUNGEN.md) |

Diese Situationen muss die App gut können:

| Situation | Gerät | Was die App leisten muss |
|---|---|---|
| Morgens, eine Minute | iPhone | der Tag auf einen Blick |
| Unterwegs, fünf Gedanken auf einmal | iPhone | hineinsprechen, Karten prüfen, genehmigen |
| Am Schreibtisch | Mac | Zeitplan und Jederzeit nebeneinander, Tastatur |
| Auf dem Sofa | iPad | gleicher Stand, mehr Platz |
| Ohne Netz | alle | lesen, von Hand erfassen, abhaken wie immer |
| Abends | iPhone | abhaken, zwei Sätze ins Tagebuch |
| Sonntag | iPad, Mac | nächste Woche mit dem Assistenten durchgehen |

## 3. Sieben Regeln zur Vorlage

1. **Deine Aufnahmen haben Vorrang.** Widerspricht dieses Dokument einer Aufnahme, gilt die Aufnahme.
2. **Was fehlt, wird nicht erfunden.** Es bleibt „offen“, bis du es aufnimmst oder mir sagst, wie es
   sein soll.
3. **Zusätze fügen sich ein.** Sie kommen als weitere Kachel, Zeile, Feld oder Menüpunkt dazu, immer
   nach dem Vorhandenen und aus denselben Bausteinen.
4. **Zusätze sind abschaltbar.** Sind sie aus, ist kein Unterschied zur Vorlage zu sehen.
5. **Name, Logo, Schrift, Farben und Texte** liegen je an einer zentralen Stelle. So bleiben spätere
   Änderungen klein.
6. **Fehler werden nicht nachgebaut.** Eine Nachricht im Gespräch erscheint nicht doppelt. Eine Uhrzeit
   zu einer vorhandenen Aufgabe erzeugt keine zweite. Nichts springt beim Scrollen, nichts ist angeschnitten,
   alle Texte sind deutsch. Das Schloss am Pomodoro und die Abo-Seite entfallen, weil bei uns nichts kostet.
7. **Änderungswünsche kommen einzeln.** Jede Änderung zeigt vorher und nachher und wird erst nach
   deinem Ja gebaut.

### Was dafür wegfällt

Einige Wünsche aus deinem Auftrag hat die Vorlage nicht. Weil du keine Abweichung möchtest, entfallen sie
zunächst. **Jeden davon kannst du als Zusatz zurückholen.**

| Wunsch aus deinem Auftrag | So ist es in der Vorlage |
|---|---|
| Uhrzeit neben der Begrüßung | nur Datum und Begrüßung |
| Tagesfortschritt auf „Heute“ | Fortschritt gibt es nur bei den Gewohnheiten |
| nächste Aktivität hervorgehoben | sie steht im Zeitplan, nach Uhrzeit |
| eigene Filter für Erinnerungen und Gesundheit | vier Filter: Gewohnheiten, Termine, Aufgaben, Medizin |
| Zeichen für überfällige Tage in der Tagesleiste | kein Zeichen. Überfälliges steht in „Jederzeit“, siehe Z9 |
| Wochen- und Monatsübersicht der Gewohnheiten | eine Karte mit dem ganzen Jahr |
| Lebensbereiche beim ersten Start auswählen | der erste Start fragt nach Name, Denkweise und Ziel, nicht nach Bereichen. Die Auswahl liegt in den Einstellungen, siehe Z16 |
| eigenständige Gestaltung, mehrere Richtungen zur Wahl | die Vorlage, mit deinem Namen, Logo und deiner Schrift |

## 4. Navigation

```
Heute         der gewählte Tag
Aufgaben      alle Aufgaben
{Name}        der Assistent, vorerst „Dali“
Leben         neun Kacheln
   Ziele · Gewohnheiten · Tagebuch · Notizen · Kalender
   Erinnerungen · Medizin · Bibliothek · Pomodoro

immer da      + Neu
```

- **Mac und aufgeklapptes iPhone Duo: gleich.** Seitenleiste mit den vier Hauptpunkten und acht Modulen.
  Erinnerungen gibt es wie im Vorbild nur als Kachel.
- **iPhone: gleich.** Eine Leiste unten mit den vier Hauptpunkten, in der Mitte „+“. Die Module liegen unter
  „Leben“.
- **iPhone Duo zugeklappt: gleich.** Dieselbe Leiste steht senkrecht am rechten Rand, „+“ sitzt darüber.
- **iPad: offen,** bis Aufnahmen da sind.
- **Zusatz:** Weitere Kacheln stehen nach den neun vorhandenen. In die Seitenleiste kommen sie nur, wenn
  du sie dort anheftest.
- **Einstellungen: offen.** Am iPhone führt vermutlich das Zahnrad auf „Leben“ dorthin. Geöffnet ist es auf
  keiner Aufnahme.
- **Tastatur: offen.** Das Vorbild hat eine Übersicht der Kurzbefehle, ihr Inhalt fehlt mir noch. Als
  Zusatz kommen dazu: `⌘K` Suche und Befehle, `⌘↵` genehmigen, Leertaste abhaken.

## 5. Zusätze auf einen Blick

Das ist die ganze Liste. **Was hier nicht steht, kommt nicht dazu.** Gefällt dir etwas nicht, streichst
du es. Nur Z1, Z3 und Z15 bleiben, weil dein Auftrag dort keine Ausnahme zulässt.

| Nr. | Zusatz | Woher | Wo er erscheint | Phase |
|---|---|---|---|---|
| Z1 | Vorschläge der KI einzeln ändern oder herausnehmen | Auftrag | Stift und Papierkorb beim Darüberfahren, am Handy beim Wischen. In Ruhe ist die Karte gleich | 5 |
| Z2 | KI kennt alle freigegebenen Bereiche, auch Bibliothek, Notizen, Ziele, Tagebuch | Auftrag | gleiche Karten, mehr Arten | 5, 6 |
| Z3 | Prüfung auf Vorhandenes, Vorher und Nachher | Auftrag | zweite Zeile der Karte | 5 |
| Z4 | Zustimmung je Bereich, Anbieter, Modell und Verbrauch sichtbar | Auftrag | Einstellungen | 5 |
| Z5 | Texte von der KI ordnen lassen | Auftrag | im Editor von Tagebuch und Notizen. Das Vorbild hat dort einen Knopf mit Funken, vielleicht genau dafür. Aufgenommen ist er nicht | 6 |
| Z6 | Gedächtnis der KI | Auftrag | Einstellungen, zu Beginn aus | 6 |
| Z7 | „geplant“ und „fällig“ getrennt | Auftrag | Feld „Fällig bis“ | 5 |
| Z8 | Status, Dauer, Unteraufgaben, Projekt, Bereich, Tags | Auftrag | zugeklappte Gruppe „Weitere Angaben“ am Ende des Formulars | 5, Anhänge 6 |
| Z9 | Überfälliges einzeln entscheiden: heute, anderer Tag, ohne Tag, nicht mehr nötig | Auftrag | Menü am Eintrag. Dass es stehen bleibt, zeigt das Vorbild am iPhone schon | 5 |
| Z10 | Tages- und Wochenansicht im Kalender | Auftrag | kleines Menü beim Tippen auf den Monatsnamen, außer das Menü „⋯“ des Vorbilds bietet sie schon | 5 |
| Z11 | eigene Kalender anlegen, umbenennen, ausblenden | Auftrag, heute vorhanden | Einstellungen. Kalender und Farbe je Termin hat das Vorbild schon | 5 |
| Z12 | österreichische Feiertage | heute vorhanden | eigene Zeile im Kalender | 5 |
| Z13 | Vorwarnung, „später erinnern“, Ruhezeiten | Auftrag | im vorhandenen Feld „Alarm“, an der Mitteilung und in den Einstellungen | 5 |
| Z14 | Rückgängig und Papierkorb | mein Vorschlag | kurzer Hinweis über der Eingabeleiste, Papierkorb in den Einstellungen | 5 |
| Z15 | vollständige Sicherung, Export, Konto löschen | Auftrag | Einstellungen | 5 |
| Z16 | Module ein- und ausblenden | Auftrag | Einstellungen | 5 |
| Z17 | Suche über alles | mein Vorschlag | `⌘K`, am iPhone siehe P6 | 6 |
| Z18 | Gewohnheiten: Beginn, Ende, Pause, Archiv, nachtragen | Auftrag | Formularende und Menü „⋯“ | 6 |
| Z19 | Ziele: Fortschritt aus echten Zahlen, verknüpfte Aufgaben, nächster Schritt, Verlauf, Archiv | Auftrag | weitere Karten am Ende der Detailseite | 6 |
| Z20 | Tagebuch und Notizen: Tags, Verknüpfungen, Archiv, freiwillig Stimmung und Energie | Auftrag | unter dem Text oder hinter dem vorhandenen Reglerknopf | 6 |
| Z21 | Medizin: Beginn, Ende, Pause, Archiv, „ausgelassen“ | Auftrag | Formularende und Menü „⋯“ | 6 |
| Z22 | Bibliothek: Urheber, Cover, Status, Beginn, Abschluss, Fortschritt, Seiten, Lesesitzungen, Zitate, Favorit | Auftrag | weitere Karten unter den Sternen | 6 |
| Z23 | Pomodoro: Geräusche, Verlauf, Start aus einer Aufgabe | Auftrag, heute vorhanden | in den Timer-Einstellungen, am Ende der Seite und im Menü der Aufgabe | 6 |
| Z24 | Projekte, Listen, Schritte, Wochenrückblick | Auftrag, heute vorhanden | weitere Kacheln. Projekte und Listen siehe P7 | 6 |
| Z25 | Siri, Teilen-Menü, Apple Health | Auftrag | außerhalb der App | 7 |

Apple Kalender, Apple Erinnerungen, Widgets und Live-Anzeige sind keine Zusätze, das Vorbild hat sie auch. Sie
kommen in Phase 7. Widgets und Live-Anzeige sind **offen**, bis es Aufnahmen gibt.

## 6. Kern, Assistent und Module

| | Bereiche | Regel |
|---|---|---|
| **Kern**, immer an | Heute, Aufgaben, Kalender, Erinnerungen, „+ Neu“, Einstellungen, Anmeldung, Abgleich, Sicherung | ohne diese ist die App nicht nutzbar |
| **Assistent**, freiwillig | Erfassen in einem Satz, Gespräch, Texte ordnen, Gedächtnis | erst nach Zustimmung. Ohne ihn läuft alles andere normal |
| **Module der Vorlage** | Gewohnheiten, Ziele, Tagebuch, Notizen, Medizin, Bibliothek, Pomodoro | zu Beginn sichtbar, einzeln ausblendbar |
| **Zusätzliche Module** | Projekte, Listen, Schritte, Wochenrückblick | zu Beginn aus, einzeln einschaltbar |
| **Geparkt** | Training, Maße, Ernährung, Haushalt | Daten bleiben gesichert, Modul nur bei Bedarf |

Ausblenden **löscht nichts**. Der Kern kommt zuerst, danach Modul für Modul, siehe
[10](10_ROADMAP_UND_ENTSCHEIDUNGEN.md).

## 7. Der Kern im Einzelnen

### 7.1 Heute

**Gleich:** Datum, Begrüßung mit einem Zeichen für die Tageszeit, Tagesleiste zum Wischen, vier Filter,
„Erledigt“ zum Einklappen, Eingabeleiste mit Mikrofon. Am Mac und am aufgeklappten Duo zwei Spalten,
„Zeitplan“ und „Jederzeit“. Am iPhone und am zugeklappten Duo eine Liste: zuerst alles ohne Uhrzeit, danach der
Zeitplan.

| Eintrag | Wo er steht |
|---|---|
| Termin, Aufgabe, Gewohnheit oder Einnahme **mit** Uhrzeit | Zeitplan, nach Uhrzeit |
| dasselbe **ohne** Uhrzeit | Jederzeit: Wichtiges zuerst, sonst in der Reihenfolge des Anlegens. So wirkt es auf den Aufnahmen |
| ganztägiger Termin | Zeitplan, ganz oben. **offen** |
| überfällige Aufgabe | Jederzeit, nur am heutigen Tag, ohne besonderes Zeichen. So ist es auf deiner iPhone-Aufnahme. Am frisch eingerichteten Duo fehlt sie, siehe P2 |
| Aufgabe ohne Tag | nur auf der Seite „Aufgaben“ |
| Erledigtes | unter „Erledigt“, durchgestrichen |

**Fertig, wenn**

- ein Haken hier sofort überall gilt, weil es derselbe Datensatz ist,
- eine nachgetragene Uhrzeit den Eintrag in den Zeitplan verschiebt, statt ihn zu verdoppeln,
- ein Filter nur ausblendet, nichts löscht und beim nächsten Öffnen noch so steht,
- jeder Tag der Leiste genau seine eigenen Einträge zeigt,
- kein offener Eintrag je verschwindet, egal wie alt er ist.

### 7.2 Aufgaben

**Gleich,** aufgenommen am iPhone und am Duo. Die Aufgaben stehen nach **Listen** gruppiert. Jede Liste hat eine
Farbe, eine Anzahl und ein eigenes „+“ und lässt sich zuklappen. Listen kannst du anlegen und neu sortieren. Am
Ende steht „Erledigt“. Am aufgeklappten Duo sind es zwei Spalten. **offen:** dieselbe Seite am Mac und die
Detailseite einer Aufgabe.

| Angabe | Pflicht | Vorgabe | Herkunft |
|---|---|---|---|
| Titel | ja | leer | gleich |
| Notiz, Link | nein | leer | gleich |
| Tag | nein | leer. Mein Vorschlag: der gewählte Tag, wenn du aus „Heute“ anlegst | gleich |
| Uhrzeit | nein | leer, die App erfindet keine | gleich |
| Wiederholung, Alarm | nein | aus | gleich |
| Liste | nein | deine Standardliste | gleich |
| Priorität in drei Stufen | nein | keine | gleich |
| Fällig bis | nein | leer | Zusatz |
| Status: offen, als Nächstes, wartet, Idee, erledigt | nein | offen | Zusatz, deine heutige Matrix |
| Unteraufgaben, Dauer, Projekt, Bereich, Tags | nein | leer | Zusatz |

- **Tag** heißt: Ich mache es am. **Fällig bis** heißt: Es muss fertig sein bis. Ändert sich das eine,
  bleibt das andere, wie es ist.
- Hat eine Aufgabe nur eine Frist, erscheint sie an diesem Tag in „Jederzeit“, mit „fällig heute“ in
  der zweiten Zeile.
- **Überfällig** ist, was offen ist und dessen Tag oder Frist vorbei ist. Nichts wandert von allein. Du
  wählst je Eintrag: heute, anderer Tag, ohne Tag, nicht mehr nötig.
- Ohne Tag und ohne Frist steht eine Aufgabe nur auf der Aufgabenseite.
- Suchen, filtern und sortieren nach Status, Frist, Projekt und Priorität. **Zusatz**, soweit das Vorbild es
  nicht hat. Anhänge kommen erst in Phase 6, weil sie eigenen Speicher brauchen.
- **Apple Erinnerungen:** Im Vorbild sind die Listen die aus Apple Erinnerungen. Bei uns sind es zuerst eigene.
  Wann die von Apple dazukommen, klärt P8.

**Fertig, wenn** dieselbe Aufgabe in Aufgaben, Heute und Kalender identisch ist und keine Aufgabe je eine
Uhrzeit bekommt, die du nicht gesetzt hast.

### 7.3 Kalender

**Gleich:** Monatsraster ab Montag, Einträge je Tag, am Mac daneben der gewählte Tag nach Arten gruppiert,
dieselben vier Filter wie auf „Heute“, Sprung zurück zu heute. **offen:** was ein Tipp auf einen Tag am iPhone
öffnet und was im Menü „⋯“ steht.

**Zusatz:** Ein Tipp auf den Monatsnamen öffnet ein kleines Menü mit Monat, Woche, Tag. Eigene Kalender
mit Farbe und Filter. Feiertage aus der heutigen, getesteten Logik. Am Mac lassen sich Einträge auf
einen anderen Tag ziehen.

- Fehlt das Ende eines Termins, bleibt es leer. Die Wochenansicht zeichnet ihn dann als kurzen Block,
  speichert aber keine Dauer.
- **Apple Kalender** kommt in Phase 7. Du wählst, welche Kalender gezeigt und welche beschrieben werden.
  Zuerst nur lesen. Jeder Apple-Termin behält seine eigene Kennung und wird nie als neuer Termin
  zurückgeschrieben. Das verhindert Dubletten und Schleifen. Im Web und am Mac siehst du, was dein
  iPhone abgeglichen hat, mit Zeitpunkt. Für Apple Erinnerungen gelten dieselben Regeln, siehe P8.

**Fertig, wenn**

- ein Termin am Tag der Zeitumstellung richtig steht. Prüftage: 28. März und 31. Oktober 2027,
- ein ganztägiger Termin auf keinem Gerät um einen Tag rutscht,
- der Wechsel zwischen Monat, Woche und Tag den gewählten Tag behält.

### 7.4 Erinnerungen

**Gleich,** aufgenommen am iPhone: vier Kacheln Heute, Geplant, Alle und Erledigt, je mit Anzahl, darunter deine
Listen. **offen:** die Seite am Mac.

**Deine Aufnahme klärt eine alte Frage.** „Aufgaben“ und „Erinnerungen“ zeigen dieselben Listen mit denselben
Anzahlen. Es ist also ein Bestand mit zwei Ansichten. Darum gibt es im Menü nur „Neue Erinnerung“ und keine
„Neue Aufgabe“.

**So bauen wir es auch:** Eine Erinnerung ist eine Aufgabe, auf Wunsch mit Alarm. Andere Mitteilungen hängen an
ihrem Termin, ihrer Gewohnheit oder ihrer Einnahme. So entsteht nichts doppelt.

- Einmalig oder wiederkehrend. Zusatz: Vorwarnung, Ruhezeiten, „später“ in 10 Minuten, heute Abend oder
  morgen.
- Erledigt auf einem Gerät heißt: Auf den anderen kommt keine Mitteilung mehr, sobald sie Netz haben.
- Höchstens eine Mitteilung je Eintrag, Gewohnheiten gesammelt.
- Kann ein Gerät nicht erinnern, sagt die App es. Im Web ohne Netz geht es zum Beispiel nicht.
- Das iPhone merkt sich je App nur 64 geplante Mitteilungen
  ([Apple-Forum](https://developer.apple.com/forums/thread/811171), über den Suchindex gelesen). Die App
  plant deshalb nur die nächsten ein und füllt nach.

**Fertig, wenn** 20 Testerinnerungen auf deinem iPhone pünktlich kommen, auch im Flugmodus und nach einem
Neustart, und keine doppelt.

### 7.5 „+ Neu“ und die Formulare

**Gleich:** Das Menü mit sechs Arten am Mac und fünf am iPhone. Medikamente legst du am iPhone im Modul an. Das
Fenster hat „Abbrechen“ links und „Speichern“ oder „Hinzufügen“ rechts. Alle Formulare sind aufgenommen. Von den
Auswahlmenüs dahinter fehlen noch einige.

| Formular | Angaben | Pflicht | Zusatz am Ende | Aufnahme |
|---|---|---|---|---|
| Termin | Titel, Ort, ganztägig, Beginn, Ende, Wiederholung, Kalender, Farbe, Priorität, Alarm, Link, Notiz | Titel | – | da |
| Erinnerung und Aufgabe | Titel, Notiz, Link, Tag, Uhrzeit, Wiederholung, Liste, Priorität, Alarm | Titel | fällig bis, weitere Angaben | da |
| Gewohnheit | Name, Beschreibung, Kategorie, Ja/Nein oder Menge, Zeitplan, Tage, Erinnerung, verknüpftes Ziel | Name | Beginn, Ende | da |
| Notiz | Titel, Text | Titel oder Text | Kategorie, Tags, Verknüpfung | da |
| Tagebuch | Titel, Text | Text | Stimmung, Energie, Tags | da |
| Medikament | Name, Art, Tage, Dosen mit Bezeichnung, Uhrzeit und Dosierung | Name | Beginn, Ende, Notiz | da |
| Ziel | Titel, Beschreibung, Kategorie, Frist, Status | Titel | Beginn, verknüpfte Aufgaben | da |
| Bibliothek | Titel, Notizen, Kategorie, Zeitplan | Titel | siehe Z22 | da |

Die Angaben stammen jetzt aus deinen Aufnahmen. Was dein Auftrag darüber hinaus verlangt, steht als Zusatz am
Ende.

- „Speichern“ geht erst, wenn das Pflichtfeld gefüllt ist.
- „Abbrechen“ verwirft. Schließt sich das Fenster ungewollt, etwa beim Falten oder bei einem Absturz, ist
  der Entwurf noch da.

**Fertig, wenn** kein getippter Text verloren geht: nicht beim Falten, nicht beim Schließen der App, nicht
bei einem Fehler.

### 7.6 Einstellungen, Konto, Sicherung

**Aussehen: offen.** Inhalt:

| Gruppe | Inhalt |
|---|---|
| Konto | Anmeldung, Geräte, abmelden, Konto löschen |
| Aussehen | dunkel, hell, wie das Gerät |
| Module | ein- und ausblenden, anheften |
| Assistent | Zustimmung je Bereich, Anbieter, Modell, Verbrauch, Gedächtnis |
| Mitteilungen | Ruhezeiten, Vorwarnung |
| Kalender | eigene Kalender, Feiertage |
| Daten | Sicherung, Export und Import, Papierkorb, Stand des Abgleichs |

**Fertig, wenn** eine Sicherung jeden Eintrag enthält, sich wieder einlesen lässt und danach dieselbe
Anzahl je Bereich ergibt. Und wenn „Konto löschen“ wirklich alles löscht.

### 7.7 Suche

**Gleich:** eigenes Suchfeld bei Tagebuch und Notizen. **Zusatz:** eine Suche über alle Bereiche, auch
ohne Netz, auch im Archiv. Gesperrte Bereiche erscheinen erst nach dem Entsperren.

## 8. Der Assistent

Technik, Schutzregeln und Kosten stehen in [05](05_KI_ARCHITEKTUR.md). Hier steht, was du erlebst.

### 8.1 Einschalten

**Gleich:** Seite mit einem Knopf, danach ein Fenster mit klarer Zustimmung. „Jetzt nicht“ ist
gleichwertig. Vorher wird nichts gesendet.

Der Text muss **stimmen**. Nach heutigem Stand lautet er bei uns sinngemäß: „Deine Nachricht und die
dafür nötigen Einträge gehen an OpenAI in den USA. Dort werden sie bis zu 30 Tage gespeichert und nicht
zum Training verwendet.“ Vor dem ersten Einsatz wird das noch einmal geprüft.

### 8.2 Erfassen

Das Beispiel aus deinem Auftrag, leicht gekürzt: „Morgen um 10 Uhr habe ich einen Termin beim Zahnarzt,
am Freitag muss ich die Rechnung verschicken, ab Montag möchte ich wieder dreimal pro Woche trainieren
und erinnere mich bitte jeden Sonntag daran, meine Woche zu planen.“

| Karte | Inhalt | Was die App **nicht** tut |
|---|---|---|
| Termin | Zahnarzt, morgen, 10:00 | keine Dauer erfinden |
| Aufgabe | Rechnung verschicken, **fällig** am Freitag | nicht auf einen Arbeitstag einplanen |
| Gewohnheit | Training, dreimal pro Woche, ab Montag | keine Wochentage festlegen |
| Erinnerung | Woche planen, jeden Sonntag. **Frage: Um wie viel Uhr?** | keine Uhrzeit raten |

**Gleich:** die Karten, darunter „Abbrechen“ und „Genehmigen“, und dasselbe Feld zum Nachbessern. Während der
Assistent nachdenkt, kannst du abbrechen.
**offen:** wie die Karten am iPhone aussehen, und wohin die Eingabe auf „Heute“ führt, ins Gespräch oder in ein
eigenes Fenster.
**Zusatz:** Eine Karte antippen öffnet sie zum Ändern. Papierkorb oder Wischen nimmt sie heraus.
„Genehmigen“ speichert, was übrig ist. Fehlt etwas Wichtiges, bleibt diese eine Karte offen, bis die Frage
beantwortet ist.

### 8.3 Alle Abläufe

| Ablauf | Beispiel | Was passiert | Fertig, wenn |
|---|---|---|---|
| **Erfassen** | siehe oben | je Gedanke eine Karte | nichts gespeichert ist, bevor du genehmigst |
| **Nachbessern** | „Verschiebe das auf Donnerstag“ | die offene Karte ändert sich | keine zweite Karte entsteht |
| **Gespeichertes ändern** | „Auto waschen um 17 Uhr“, die Aufgabe gibt es schon | Karte mit vorher und nachher | danach genau eine Aufgabe da ist |
| **Fragen** | „Was steht heute an?“ | Antwort aus echten Einträgen, sie lassen sich antippen | nichts erfunden ist |
| **Planen** | „Plane meine Woche“ | einzelne Vorschläge | bestehende Termine bleiben, wo sie sind |
| **Zusammenfassen** | „Was habe ich in 30 Tagen geschafft?“ | nur echte Einträge, mit Anzahl | die Zahlen nachzählbar sind |
| **Texte ordnen** | Knopf bei einer Notiz | Titel, Tags, Gliederung oder Kurzfassung als Vorschlag neben dem Original | das Original abrufbar bleibt |
| **Gedächtnis** | „Merk dir, dass ich montags frei habe“ | ein Satz, den du bestätigst | er einzeln löschbar ist |
| **Unterhaltung** | „Heute war ein guter Tag“ | normale Antwort | kein Vorschlag erscheint |

### 8.4 Zustände einer Aktion

Dein Auftrag nennt neun Zustände. So siehst du sie:

| Zustand | Anzeige |
|---|---|
| Draft | noch nichts, die Antwort entsteht gerade |
| Proposed | Karte, „Genehmigen“ ist aktiv |
| Needs clarification | kurze Frage im Gespräch, die Karte nennt, was fehlt |
| Approved, Executing | Karte gedimmt, „wird gespeichert“ |
| Completed | „gespeichert“, mit „Rückgängig“ |
| Failed | „nicht gespeichert“, mit „noch einmal“ |
| Rejected | „verworfen“ |
| Cancelled | „nicht mehr aktuell“, weil sich der Eintrag inzwischen geändert hat |

**Löschen und Medizin** fragen zusätzlich nach. Das Fenster nennt genau, was sich ändert.

### 8.5 Ohne KI

Ohne Zustimmung, ohne Netz oder bei erreichter Kostengrenze läuft alles andere normal. Deine Nachricht
bleibt im Gespräch stehen, mit dem Hinweis, dass sie wartet. Sie geht erst weiter, wenn du sie noch
einmal sendest.

**Der Assistent ist fertig, wenn** die Testreihe aus [05, Abschnitt 11](05_KI_ARCHITEKTUR.md) bestanden
ist.

## 9. Die Module

### 9.1 Gewohnheiten

**Gleich:** drei Ansichten Heute, Aktivitätskarte und Alle. Ja/Nein oder Menge. Bestimmte Tage, Wochenziel
oder Monatsziel. Detailseite mit Serie, längster Serie, Prozentwert, letzter Aktivität.

| Wert | So wird gerechnet |
|---|---|
| **Serie** | geplante Tage hintereinander, die erledigt sind. Nicht geplante Tage unterbrechen nicht. Solange der heutige Tag läuft, bricht nichts ab |
| bei Wochen- und Monatsziel | gezählt werden Wochen oder Monate, in denen das Ziel erreicht ist |
| **Längste Serie** | der höchste Wert bisher |
| **Prozent** | erledigte von geplanten Tagen seit Beginn. Das passt zu den Aufnahmen, sicher ist es erst mit mehr Tagen |
| Pause | Tage in der Pause zählen nicht mit |

Lücken sind Lücken. Kein Rot, keine Mahnung. Nachtragen ist jederzeit möglich.

**offen:** Wo du bei Wochen- und Monatsziel die Anzahl einträgst. Auf den Aufnahmen gibt es kein Feld dafür.
Mein Vorschlag: ein Feld „Wie oft?“ aus den vorhandenen Bausteinen.

**Fertig, wenn** Umbenennen, Ändern oder Löschen den bisherigen Verlauf nicht verändert. Ein neuer Zeitplan
gilt ab dem Tag der Änderung.

### 9.2 Ziele

**Gleich:** Auswahl nach Status und Kategorie, Karten mit Prozent, Balken und Meilensteinen, das Formular.
**offen:** die Detailseite. Dort kommen vermutlich die Meilensteine dazu, im Formular stehen sie nicht.

Fortschritt ist der Anteil erledigter Meilensteine. **Zusatz:** stattdessen eine echte Zahl, zum Beispiel
deine Schritte. Deine Step Challenge wird das erste Ziel dieser Art.

**Fertig, wenn** jede Zielseite vier Fragen beantwortet: Was will ich? Wie weit bin ich? Was hilft dabei?
Was ist der nächste Schritt?

### 9.3 Tagebuch

**Gleich:** Liste mit Suche, ruhiger Editor mit Mikrofon, Rückgängig und Wiederholen, Weitergeben als PDF,
Markdown, Text und Tabelle. **offen:** was die Knöpfe mit den Funken und den Reglern öffnen.

Stimmung und Energie sind freiwillig. Eine eigene Sperre mit Face ID ist möglich. Der Zugriff der KI ist
zu Beginn aus.

**Fertig, wenn** der Text auch nach „Ordnen“ im Original abrufbar ist.

### 9.4 Notizen

**Gleich:** wie das Tagebuch, mit eigenem Bereich und demselben Editor. **offen:** die Detailseite.

**Eine Notiz wird nie von selbst zum Tagebucheintrag.** Zusatz: verknüpfbar mit Aufgabe, Projekt, Ziel.

**Fertig, wenn** eine Verknüpfung von beiden Seiten sichtbar ist.

### 9.5 Medizin

**Gleich:** Medikament oder Nahrungsergänzung, aktive Tage, Dosen, Verlauf, abhaken auf „Heute“.

- Dosis nur so, wie du sie eingibst. Keine Diagnosen, keine Empfehlung, keine Prüfung auf
  Wechselwirkungen. Das ist ein Protokoll, keine Beratung.
- Die KI ändert nie einen Einnahmeplan. Sie darf nur einen Vorschlag mit **deinen** Angaben machen.
- Das Protokoll kennt: genommen, ausgelassen, verschoben. Korrekturen bleiben sichtbar.

**Fertig, wenn** eine Einnahme zu dem Tag zählt, für den sie geplant war, auch wenn du sie nach Mitternacht
abhakst.

### 9.6 Bibliothek

**Gleich:** Bücher, Filme, Serien, Spiele und eigene Kategorien, die du ordnen kannst. Notizen, ein bis
fünf Sterne, freiwilliger Zeitplan. **offen:** die gefüllte Liste.

**Zusatz:** siehe Z22. Eine Suche nach Buchdaten im Netz kommt frühestens später und nur mit Prüfung vor
dem Speichern.

**Fertig, wenn** 500 Einträge flüssig bleiben.

### 9.7 Pomodoro

**Gleich,** aufgenommen am iPhone und am Duo: Fokus, kurze und lange Pause, ein Ring mit der Zeit, Starten und
Zurücksetzen, Aufgaben auswählen, dazu Einstellungen für die Längen und den Endton. Vorgabe wie heute: 25, 5
und 15 Minuten. **offen:** die Seite am Mac. **Zusatz:** Geräusche, Tages- und Wochenauswertung aus echten
Sitzungen, Start aus einer Aufgabe.

**Fertig, wenn** der Timer Neustart, Falten und Gerätewechsel übersteht, weil die Startzeit gespeichert ist
und kein laufender Zähler.

### 9.8 Zusätzliche Module

- **Projekte:** Bereiche wie Arbeit oder Familie legst du selbst an. Projekte gehören zu einem Bereich.
  Zwei Ebenen, mehr nicht. Keine fest eingebauten Beispiele.
- **Listen:** einfache Häkchenlisten wie heute, etwa zum Einkaufen. Mein Vorschlag: als Aufgabenlisten, siehe
  P7.
- **Schritte:** Dein Kurzbefehl läuft weiter. Tagesziel, Jahresziel und Jahreskarte bleiben. Eine direkte
  Verbindung zu Apple Health gibt es **noch nicht**, sie ist für Phase 7 geplant.
- **Wochenrückblick:** echte Zahlen der Woche, dazu dein Text.

Ihr Aussehen setzt sich aus den Bausteinen der Vorlage zusammen. Du siehst es vorher als Bild.

## 10. Fachliches Datenmodell

Was die App speichert und wie es zusammenhängt. Die technische Umsetzung folgt in Phase 3.

| Gruppe | Ding | Wichtigste Angaben | Gehört zu |
|---|---|---|---|
| **Planen** | Aufgabe | Titel, Notiz, Link, Tag, Uhrzeit, Alarm, Priorität, fällig bis, Status, Dauer, erledigt am | Aufgabenliste. Freiwillig Projekt oder Bereich |
| | Aufgabenliste | Name, Farbe, Reihenfolge | – |
| | Unteraufgabe | Titel, Reihenfolge, erledigt am | Aufgabe |
| | Termin | Titel, Beginn, Ende, ganztägig, Ort, Farbe, Priorität, Alarm, Link, Notiz | Kalender |
| | Kalender | Name, Farbe, sichtbar, Herkunft: eigen oder Apple | – |
| | Wiederholung | Muster, Beginn, Ende | Aufgabe oder Termin |
| | Ausnahme | Tag, ausgelassen oder verschoben auf | Wiederholung |
| | Mitteilung, im Formular „Alarm“ | Zeitpunkt oder Abstand, zuletzt gemeldet | Aufgabe, Termin, Gewohnheit, Medikament |
| **Ordnen** | Bereich, Projekt | Name, Farbe, archiviert | Projekt gehört zu einem Bereich |
| | Verknüpfung | von, nach | zwei beliebige Einträge |
| | Tag | Name | Aufgabe, Notiz, Tagebuch |
| **Leben** | Gewohnheit | Name, Beschreibung, Kategorie, Ja/Nein oder Menge mit Einheit, Beginn, Ende, Pausen | Ziel, freiwillig |
| | Zeitplan der Gewohnheit | gilt ab, Tage oder Wochen- oder Monatsziel | Gewohnheit |
| | Häkchen | Tag, erledigt oder Menge | Gewohnheit |
| | Ziel | Titel, Beschreibung, Kategorie, Beginn, Zieltermin, Status, freiwillig Ist und Soll | – |
| | Meilenstein | Titel, Reihenfolge, erledigt am | Ziel |
| | Tagebucheintrag | Titel, Text, Tag, freiwillig Stimmung und Energie | – |
| | Notiz | Titel, Text, Kategorie, archiviert | – |
| | Textfassung | Original, neue Fassung, übernommen am | Tagebuch oder Notiz |
| | Medikament | Name, Art, Tage, Dosen mit Bezeichnung, Uhrzeit und Dosierung, Notiz, Beginn, Ende, Pausen | – |
| | Einnahme | geplant für, genommen um, Zustand | Medikament |
| | Medium | Titel, Notizen, Sterne, Zeitplan, Urheber, Status, Fortschritt | Kategorie |
| | Kategorie der Bibliothek | Name, Reihenfolge | – |
| | Fokus-Sitzung | Beginn, Länge, Art, beendet um | Aufgabe, freiwillig |
| | Liste und Eintrag | Name, Text, Reihenfolge, Häkchen. Entfällt, wenn P7 ein Ja bekommt | – |
| | Schritte | Tag, Anzahl, Herkunft | – |
| | Wochenrückblick | Woche, Text | – |
| **Assistent** | Unterhaltung, Nachricht | Titel, Text, Zeitpunkt, wartet oder gesendet | – |
| | Vorschlag | Art, Inhalt, Belegstelle im Text, Zustand, Verlauf | Nachricht |
| | Gedächtnissatz | Text, Herkunft, bestätigt am | – |
| | Zustimmung | Bereich, Textfassung, erteilt am, widerrufen am | – |
| | Verbrauch | Monat, Anzahl, Kosten | – |
| **Konto** | Person | Name, E-Mail, Zeitzone, Rolle | – |
| | Einstellungen | Aussehen, Module, Filter, Standardliste, Standardkalender, Timer, Ruhezeiten | Person |
| | Antworten vom ersten Start | Auswahl | nur dieses Gerät, kein Abgleich, nie an die KI |

**Regeln**

1. **Jeder Eintrag gehört genau einer Person** und hat eine feste Kennung, die auf dem Gerät entsteht. Dazu
   kommen angelegt, geändert, gelöscht und die Herkunft: selbst, KI, Import, Apple.
2. **Ein Ding, ein Datensatz.** Heute, Kalender und Aufgaben zeigen dasselbe, keine Kopien.
3. **Ganztägig ist ein reines Datum.** Uhrzeiten tragen ihre Zeitzone.
4. **Protokolle werden ergänzt, nicht überschrieben.** Das gilt für Häkchen, Einnahmen und Vorschläge.
5. **Löschen** legt für 30 Tage in den Papierkorb. Häkchen einer gelöschten Gewohnheit gehen mit und kommen
   beim Zurückholen wieder.
6. **Verknüpfungen lösen sich,** wenn eine Seite gelöscht wird. Die andere Seite bleibt.

**Wiederholungen**

| Frage | Regel |
|---|---|
| Muster | täglich, bestimmte Wochentage, alle n Tage, Wochen oder Monate, monatlich am Tag X, jährlich |
| Ende | nie, bis zu einem Datum, nach einer Anzahl |
| Einen Tag verschieben oder auslassen | ändert nur diesen Tag |
| Regel ändern | die App fragt: nur diesen oder ab hier. Vergangenes bleibt |
| Der 31. in kurzen Monaten | gilt am letzten Tag des Monats. Der 29. Februar gilt sonst am 28. |
| Verpasste Aufgabe | bleibt einmal als überfällig stehen, sie stapelt sich nicht |
| Uhr wird vorgestellt | eine Uhrzeit in der fehlenden Stunde gilt eine Stunde später |
| Uhr wird zurückgestellt | eine doppelte Uhrzeit gilt beim ersten Mal |

Die letzten beiden Zeilen folgen dem Kalender-Standard
[RFC 5545](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.5).

## 11. Wege durch die App

**A. Erster Start: gleich,** aufgenommen am iPhone Duo. Zehn kurze Seiten: Begrüßung, Name, zwei Fragen zu dir,
vier Aussagen zum Wischen, ein Ergebnis, helles oder dunkles Design, ein Beispiel, Rechte, Konto. Danach der
Rundgang in fünf Schritten, jederzeit überspringbar. Drei Dinge machen wir anders, sonst würde es nicht stimmen:

- Abo-Seite, Abfrage zum Tracking und die persönliche Nachricht des Herstellers entfallen.
- Deine Antworten bleiben auf dem Gerät. Einige sagen etwas über die Gesundheit.
- Die Seite mit den Rechten nennt nur, was unsere App dann schon kann. Jedes Recht ist freiwillig.

Zeitzone, Sprache und 24-Stunden-Format sind schon erkannt. Nach der KI wird erst gefragt, wenn du den
Assistenten zum ersten Mal öffnest.
*Fertig, wenn du auf jeder Seite weiterkommst, auch ohne Internet und ohne ein einziges Recht zu erlauben.*

**B. Fünf Gedanken auf einmal.** Sprechen, Karten prüfen, eine ändern, eine herausnehmen, eine Frage
beantworten, genehmigen. Danach steht da, was wirklich gespeichert wurde.
*Fertig, wenn erneutes Tippen nichts verdoppelt.*

**C. Von Hand.** „+ Neu“, Art wählen, Titel, speichern.
*Fertig, wenn das ohne Netz genauso schnell geht.*

**D. Ohne Netz, dann mit.** Drei Aufgaben anlegen, zwei abhaken, App schließen. Später ist am Mac alles da.
*Fertig, wenn beide Geräte denselben Stand haben und nichts doppelt ist.*

**E. Gewohnheit führen.** Anlegen, eine Woche abhaken, einen Tag nachtragen, Verlauf ansehen.
*Fertig, wenn Serie, Prozent und Aktivitätskarte zusammenpassen.*

**F. Woche planen.** „Plane meine Woche“, Vorschläge durchgehen, zwei herausnehmen, genehmigen.
*Fertig, wenn kein bestehender Termin ohne dein Zutun bewegt wurde.*

**G. Falten beim Schreiben.** Halber Satz im Eingabefeld, Fenstergröße wechselt, weiterschreiben.
*Fertig, wenn Text, Schreibmarke und Auswahl nach 20 Wechseln erhalten sind.*

**H. Etwas geht schief.** Anbieter nicht erreichbar, Grenze erreicht, zwei Geräte ändern dasselbe.
*Fertig, wenn die App in einem Satz sagt, was los ist, und nichts verloren ist.*

**I. Ein Freund testet.** Einladung öffnen, kurze Information zum Datenschutz lesen, Konto anlegen,
ausprobieren, Rückmeldung geben, Konto löschen.
*Fertig, wenn niemand etwas von einem anderen sieht und nach dem Löschen nichts übrig ist.*

## 12. Wer darf was

| Rolle | Darf | Darf nicht |
|---|---|---|
| **Du** | alles in deinem Konto, dazu Testpersonen einladen und entfernen | Einträge anderer in der App sehen |
| **Testperson** | alles im eigenen Konto, auch exportieren und löschen | andere Konten sehen, einladen |
| **Assistent** | freigegebene Bereiche **einer** Person lesen, Vorschläge machen | speichern, genehmigen, löschen, etwas verschicken |
| **Kurzbefehl für Schritte** | Schrittwerte hochladen | irgendetwas lesen |
| **Apple-Abgleich**, später | nur die Kalender, die du auswählst | andere Kalender anfassen |
| **Claude Code** beim Bauen | Testdatenbank mit erfundenen Daten | echte Daten ändern ohne deine Freigabe |

**Ehrlich gesagt:** Die Datenbank gehört dir. Technisch könntest du darin die Einträge deiner Testpersonen
lesen. Die App zeigt sie dir nicht, aber die Testpersonen müssen das vorher wissen. Mehr dazu in
[06](06_SICHERHEIT_DATENSCHUTZ.md).

Kein Teilen zwischen Konten, keine Teams.

## 13. Plattformen, Sprache, Region

Gleiche Daten und gleiche Regeln überall. Was ein Gerät nicht kann, sagt die App.

| Gerät | Aussehen | Besonders dort | Aufnahme |
|---|---|---|---|
| **Mac und Web,** breites Fenster | gleich | Tastatur, Darüberfahren, Ziehen | da, dunkel. Aufgaben, Erinnerungen und Pomodoro fehlen |
| **Web,** schmales Fenster | gleich | rückt zusammen | offen |
| **iPhone** | gleich, Leiste unten | Daumen, Diktat, Mitteilungen, später Widgets und Siri | da, hell. Gespräch mit Vorschlägen, Einstellungen und Detailseiten fehlen |
| **iPad** | gleich | hoch, quer, halbe Fenster, Tastatur, Trackpad. Handschrift in Textfeldern, soweit iPadOS das übernimmt | offen |
| **iPhone Duo,** zugeklappt | gleich, Leiste rechts | Falten ohne Verlust | da, dunkel. „+ Neu“, Formulare und Unterseiten fehlen |
| **iPhone Duo,** aufgeklappt | gleich, Seitenleiste und zwei Spalten | zwei Apps nebeneinander | quer da, dunkel. Hochkant fehlt |

Die technischen Unterschiede stehen in [04, Abschnitt 3](04_ARCHITEKTUR.md).

**Sprache:** Deutsch zuerst, mit Du. Alle Texte liegen an einer Stelle, Englisch ist später möglich.
**Region:** Europe/Vienna, 24 Stunden, Woche ab Montag. Datum und Uhrzeit werden an **einer** Stelle
berechnet und dort getestet. „Morgen“, „übermorgen“, „nächsten Freitag“, „in zwei Wochen“, „Ende März“ sind
feste Testfälle.

## 14. Hinweise und Fehler

Auf deinen Aufnahmen ist keine Fehlermeldung zu sehen. Diese Texte sind deshalb meine:

| Lage | Text |
|---|---|
| kein Netz | „Kein Internet. Du kannst weiterarbeiten, alles wird später abgeglichen.“ |
| Nachricht ohne Netz | „Wartet auf Internet. Dein Text ist gesichert.“ |
| KI antwortet nicht | „Der Assistent antwortet gerade nicht. Dein Text ist gesichert.“ |
| Kostengrenze erreicht | „Das Monatslimit für die KI ist erreicht. Von Hand geht alles wie immer.“ |
| Vorschlag nicht gespeichert | „Nicht gespeichert. Der Vorschlag ist noch da.“ |
| Eintrag gibt es schon | „Gibt es schon. Ändern oder neu anlegen?“ |
| zwei Geräte, gleiches Feld | „Auf einem anderen Gerät geändert. Es gilt die neuere Fassung, die andere findest du im Verlauf.“ |
| Mitteilungen aus | „Dieses Gerät darf nicht erinnern. Du kannst es in den Einstellungen des Geräts erlauben.“ |
| gelöscht | „Gelöscht“, mit „Rückgängig“ |
| nichts gefunden | „Nichts gefunden“ |

## 15. Wann etwas fertig ist

### 15.1 Regeln, die immer gelten

Aus Abschnitt 25 deines Auftrags, gültig für **jede** Funktion:

1. Keine erfundenen Termine oder Wiederholungen, keine ungefragten Umplanungen.
2. Keine automatischen Änderungen an Gesundheit und Medikamenten.
3. Keine Dubletten, keine stillen Löschungen, keine unbemerkten Änderungen.
4. „Gespeichert“ steht erst nach der Bestätigung da. Bei der KI bestätigt der Server. Bei eigenen Eingaben
   unterscheidet die App „auf diesem Gerät“ und „abgeglichen“.
5. Bestätigtes wird durch spätere Nachrichten nie überschrieben.
6. Unklares Projekt bleibt leer. Bei echter Mehrdeutigkeit eine kurze Frage.
7. Bei Fehlern bleiben Text und Vorschläge erhalten.

### 15.2 Abnahme jeder Funktion

| Prüfung | Bestanden, wenn |
|---|---|
| **Gleich wie die Vorlage** | automatischer Bildvergleich: 95 % aller Text- und Symbolstellen höchstens 2 Punkte daneben, Farben höchstens 3 von 255 Stufen |
| **Geräte** | auf jeder Fenstergröße geprüft, hell und dunkel, mit Touch, Maus und Tastatur |
| **Große Schrift** | mit der Schriftgröße des Geräts bleibt alles lesbar und erreichbar |
| **Ohne Netz und zwei Geräte** | nichts verloren, nichts doppelt |
| **Leere Ansicht** | vorhanden, mit den Texten der Vorlage |
| **Tests** | alle bestanden, keiner abgeschaltet |

**Lesbarkeit.** Einige Farbpaare der Vorlage liegen unter der Empfehlung für Kontrast. Weil du keine
Abweichung willst, bleiben sie zunächst. Mein Vorschlag als Zusatz: Schaltest du am Gerät „Kontrast erhöhen“
ein, nimmt die App kräftigere Farben.

### 15.3 Messbare Ziele

Nach dem Versuch in Phase 3 zu bestätigen:

| Was | Ziel |
|---|---|
| Heute lesbar nach dem Öffnen | unter 1 Sekunde |
| Haken oder neuer Eintrag sichtbar | unter 0,1 Sekunden |
| auf dem zweiten Gerät, beide online | unter 5 Sekunden |
| Tippflächen am iPhone | mindestens 44 Punkte, auch wenn das Zeichen kleiner ist |

## 16. Nicht geplant

Teams und Teilen, Bezahlmodell, medizinische Beratung, automatische Zeitplanung, Android. Die Technik
verhindert Android nicht, es ist nur kein Ziel.

## 17. Offene Produktentscheidungen

Keine davon hält Phase 2 auf. Ohne deine Antwort gilt mein Vorschlag.

| Nr. | Frage | Mein Vorschlag | Nötig bis |
|---|---|---|---|
| **P1** | Welche Zusätze aus Abschnitt 5 willst du nicht? | alle behalten | Phase 5 |
| **P2** | Bleiben überfällige Aufgaben auf „Heute“ stehen? Am iPhone ist es so, am frisch eingerichteten Duo nicht. Den Grund zeigt keine Aufnahme | ja, ohne besonderes Zeichen | Phase 5 |
| **P4** | Was sehen Testpersonen am Anfang? | alles außer Medizin und Tagebuch, weil das heikle Daten anderer Menschen sind | vor der ersten Einladung |
| **P5** | Dürfen Testpersonen die KI benutzen? | ja, mit eigener Zustimmung und 2 EUR Grenze je Person und Monat | vor der ersten Einladung |
| **P6** | Wo sitzt die Suche über alles am iPhone? | als weitere Kachel auf „Leben“, so bleibt der Kopf der Seite unverändert | Phase 6 |
| **P7** | Aufgabenlisten, Projekte und deine heutigen Listen: drei Dinge oder eines? | eines. Eine Aufgabenliste mit Bereich und Notiz ist ein Projekt. Deine heutigen Listen werden Aufgabenlisten | Phase 3 |
| **P8** | Kommen Listen aus Apple Erinnerungen in die App? | ja, in zwei Schritten. Einmal übernehmen, sobald die iPhone-App steht. Dauerhaft abgleichen in Phase 7, nach dem Kalender | Phase 5 |
| **P9** | Geht die App auch ohne Konto, wie im Vorbild? | am iPhone ja, dann ohne Abgleich und ohne Assistent. Im Web nein, weil ein Browser lokale Daten löschen darf | Phase 4 |

**P3 ist geklärt:** Erinnerung und Aufgabe sind dasselbe. Das zeigen deine Aufnahmen, siehe Abschnitt 7.4.

Projektentscheidungen wie Hosting, Konten und Kosten stehen in
[10, Abschnitt 8](10_ROADMAP_UND_ENTSCHEIDUNGEN.md).

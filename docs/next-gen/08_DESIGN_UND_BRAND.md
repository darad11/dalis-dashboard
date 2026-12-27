# 08 · Design- und Brand-Konzept

**Stand:** 27. Dezember 2026, Phase 0. Erste Richtungen. **Nichts davon ist entschieden.** Die
ausgearbeiteten Bildschirme kommen in Phase 2, danach wählst du.

![Tafel mit Namen, Icons, Farben, Schrift und einer Probe auf dem iPhone Duo](brand/marke-und-design.png)

## 1. Haltung

Die App soll sich anfühlen wie ein aufgeräumter Schreibtisch am Abend: dunkel, ruhig, und das Eine,
das jetzt zählt, liegt oben.

1. **Ein nächster Schritt.** Jeder Bildschirm hat höchstens eine gefüllte Signalfläche.
2. **Listen statt Kachelwand.** Linien und Abstand gliedern. Karten nur, wenn etwas wirklich
   zusammengehört und angefasst wird.
3. **Farbe hat eine Aufgabe.** Minze heißt „hier geht es weiter“, Bereichsfarben heißen „das gehört
   zu“. Sonst bleibt alles grau.
4. **Erledigtes wird leiser,** nicht bunt gefeiert.
5. **Echte Daten oder ein ehrlicher Leerzustand.** Keine Zierdiagramme.

## 2. Name

| Vorschlag | Dahinter | Gegenprobe |
|---|---|---|
| **Lotse** | bringt Schiffe sicher in den Hafen, passt zur Frage nach dem nächsten Schritt | international kaum bekannt |
| **Lichtung** | helle, freie Stelle im Wald, passt zu Überblick statt Überfülle | klingt mehr nach Ruhe als nach Vorankommen |
| **Tagfalter** | Tag und Falten in einem Wort, passt zum Duo | kann verspielt wirken |
| **Stetig** | jeden Tag ein kleines Stück | Alltagswort, vermutlich schwer zu schützen |

**Mein Favorit ist Lotse.** Kurz, freundlich, und er beschreibt genau die Aufgabe der App.

Ich habe jeden Namen grob im Netz gesucht und keine gleichnamige Planer-App gefunden. Das ist **keine
Markenprüfung**. Vor einer Veröffentlichung im App Store braucht es eine richtige Recherche. Für die
rein private Nutzung reicht der Name als Arbeitstitel.

Der Name steht in der neuen App an **einer** Stelle und lässt sich dort jederzeit tauschen. Bis zur
Entscheidung heißt das Projekt neutral „Life OS“.

## 3. App-Icon

| Richtung | Idee | Stärke | Schwäche |
|---|---|---|---|
| **Die Linie** | aus einer Schleife wird ein Weg mit einem Ziel, liest sich auch als kleines l | persönlich, sofort wiederzuerkennen, auch klein gut lesbar | wirkt handschriftlich, muss zur sachlichen Oberfläche passen |
| **Die Öffnung** | dunkler Raum, eine Tür steht offen, Licht fällt herein | Stimmung, eigenständig | in 29 Punkten Größe schon etwas fein |
| **Der nächste Schritt** | drei Balken wie eine Treppe, der nächste leuchtet | klarste Aussage, sehr gut lesbar | Balken sind eine häufige Form |

**Mein Favorit ist die Linie.** Die Dateien liegen als Vektoren in [brand](brand/). Keine Form ist von
Alune abgeleitet: keine Figur, kein Korallton.

## 4. Farbe

**Dunkel ist die Hauptansicht, Hell ist gleichwertig.**

| Rolle | Dunkel | Hell |
|---|---|---|
| Grund | `#000000` | `#F4F5F4` |
| Fläche 1, Spalten | `#111213` | `#FFFFFF` |
| Fläche 2, Karten und Felder | `#1A1B1D` | `#ECEEED` |
| Fläche 3, aktiv | `#242628` | wird in Phase 2 festgelegt |
| Linie | `#2E3133` | `#DADDDB` |
| Schrift: wichtig, Zusatz, leise | `#F3F5F4` · `#B3B9B6` · `#8A918E` | `#111413` · `#4A504D` · `#666D6A` |
| **Signal Minze** | `#4FD1A5` | `#0B7A59` |
| Warnung · Fehler | `#F2C14E` · `#FF7A70` | wird in Phase 2 festgelegt |

**Lesbarkeit, berechnet nach WCAG.** Mindestens 4,5 ist nötig:

| Kombination | Dunkel | Hell |
|---|---|---|
| wichtige Schrift auf Fläche 2 | 15,7 | 15,9 |
| Zusatz auf Fläche 2 | 8,6 | 7,1 |
| leise Schrift auf Fläche 2 | 5,4 | 4,5 |
| Minze auf Fläche 2 | 9,0 | 4,6 |
| Schrift auf Minze | 10,1 | 5,3 |

**Warum Minze?** Alune arbeitet mit einem Korallton, viele KI-Apps mit Violett und Blau. Minze ist von
beiden klar entfernt, leuchtet auf Schwarz stark und bleibt trotzdem ruhig.

**Lebensbereiche.** Nur als kleine Markierung, immer mit Name oder Symbol:

| Termine | Gewohnheiten | Ziele | Tagebuch | Notizen | Medizin | Bibliothek | Aufgaben |
|---|---|---|---|---|---|---|---|
| `#5E92D4` | `#AAAB3E` | `#F4D66C` | `#C0B2E6` | `#C1DDEA` | `#D47192` | `#B2783D` | ohne Farbe, Ring |

Diese Farben lassen sich auch bei Rot-Grün-Schwäche unterscheiden. Das ist berechnet, nicht mit
Menschen getestet. Meine erste Auswahl konnte es nicht: Dort fielen zwei Bereiche fast zusammen.

## 5. Schrift

| Zweck | Schrift | Größe |
|---|---|---|
| Titel und große Zahlen | **Instrument Sans**, halbfett, frei lizenziert | 34, 24, Zahlen 48 |
| alles andere | **Systemschrift** des Geräts, auf Apple-Geräten San Francisco | 17, 15, 13 |

Die Systemschrift ist gestochen scharf, kennt alle Schriftgrößen aus den iPhone-Einstellungen und lädt
sofort. Instrument Sans gibt den Titeln einen eigenen Ton. Uhrzeiten und Zahlen stehen in gleich
breiten Ziffern, damit Spalten nicht springen. Keine Serifenschrift.

## 6. Form und Bewegung

- **Abstände** in festen Stufen: 4, 8, 12, 16, 24, 32, 48. Dichte vor Leere, aber mit Luft zum Lesen.
- **Rundungen:** 10 klein, 14 Felder, 18 Karten, 28 Fenster. Außen immer größer als innen.
- **Tiefe** entsteht durch hellere Flächen, nicht durch Schatten. Kein Leuchten, kein Farbverlauf.
- **Glas** nur dort, wo iOS es selbst für Leisten verwendet.
- **Bewegung** erklärt, was passiert: eine Karte wandert in den Tag, ein Häkchen setzt sich. Unter
  0,3 Sekunden. „Bewegung reduzieren“ wird beachtet.
- **Symbole** aus einer Familie, gleiche Strichstärke, nur wo sie schneller sind als ein Wort.

## 7. Layout nach Fensterbreite

| Breite in Punkten | Beispiel | Aufbau |
|---|---|---|
| bis 600 | iPhone, Duo zugeklappt, halbes Duo-Fenster | eine Spalte, Leiste unten, Eingabefeld darüber |
| 600 bis 840 | Duo hochkant offen, iPad im Teilfenster | schmale Leiste links, eine breite Spalte, Details als Fläche von rechts |
| 840 bis 1100 | Duo quer offen, großes iPad hochkant | schmale Leiste, Liste, dazu Detail oder Assistent |
| ab 1100 | iPad quer, Mac, Web | Seitenleiste mit Text, zwei Spalten, Assistent bei Bedarf |

Der Wechsel zwischen den Stufen ändert nur die Anordnung, nie den Inhalt. Die genauen Grenzen legen
wir in Phase 2 an echten Bildschirmen fest.

## 8. Wie wir „KI-Einheitslook“ vermeiden

| Dein Ausschluss | Unsere Regel |
|---|---|
| Kartenraster | Listen mit Linien, höchstens eine Karte im sichtbaren Bereich hervorgehoben |
| Farbverläufe, violett-blaues Leuchten | keine Verläufe, eine Signalfarbe, kein Leuchten |
| Glas überall | nur Systemleisten |
| beliebige Icons | Farbe oder Symbol, nicht beides als Schmuck |
| riesige Abstände | feste Stufen, Dichte wird am Duo zugeklappt geprüft |
| Fake-Diagramme | Diagramm nur mit echten Werten und einer Frage, die es beantwortet |

## 9. Verhältnis zu den Richtungen vom Oktober

A, B und C waren noch nicht entschieden. Dein neuer Auftrag beschreibt die Richtung jetzt klarer:
tiefes Schwarz und Anthrazit wie in **A**. Dazu schlage ich die Signalfarbe Minze und die Titelschrift
aus **B** vor. Bernstein und Nachtblau aus **C** entfallen. Die alten Studien bleiben unverändert auf dem Branch
`concept/visual-prototype`.

## 10. Was in Phase 2 folgt

Mehrere ausgearbeitete Richtungen zur Wahl und Bildschirme für Heute, Assistent, Aufgaben,
Gewohnheiten, Ziele, Kalender, Tagebuch und Bibliothek. Jeweils für iPhone, iPad, Desktop und das
iPhone Duo in beiden Zuständen, dunkel und hell, auch mit großer Schrift.

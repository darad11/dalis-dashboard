# 08 · Design- und Brand-Konzept

**Stand:** 27. Dezember 2026, Phase 1. **Entschieden:** Aussehen und Bedienung folgen der Bildschirm-Vorlage
ohne Abweichung. Meine eigenen Richtungen aus Phase 0 sind zurückgestellt, siehe Abschnitt 8.

## 1. Was jetzt gilt

1. **Gleich wie die Vorlage.** Aufbau, Flächen, Farben, Abstände, Rundungen, Symbole, Zustände, Abläufe.
2. **Eigen sind** Name, Logo, App-Symbol und die Schrift der Titel. So hast du es festgelegt.
3. **Zusätze** entstehen aus denselben Bausteinen. Die Liste steht in
   [09, Abschnitt 5](09_PRODUKTSPEZIFIKATION.md).
4. **Danach ändern wir einzeln,** was dir nicht gefällt. Jede Änderung zeigt vorher und nachher.

Die Vorlage mit allen Maßen, Farben und Bildern ist privat. Du hast sie als Datei bekommen. Sie liegt nicht
in diesem öffentlichen Repository.

## 2. Wie weit die Vorlage ist

| Teil | Stand |
|---|---|
| **Web-App am Mac, dunkel** | vermessen: 12 Bildschirme, 13 Bausteine, dazu Farben, Schriftgrößen, Rundungen, Schatten, Symbole |
| **iPhone, hell** | vermessen: die vier Hauptseiten, alle Module, „+ Neu“, zwei Formulare, die Bewegungen |
| **iPhone Duo, dunkel** | vermessen: erster Start, Hauptseiten zugeklappt, alle Seiten und Formulare quer aufgeklappt |
| **Gegenprobe** | 20 Bildschirme aus den Werten nachgezeichnet und automatisch mit deinen Aufnahmen verglichen |
| **iPad, Gespräch mit Vorschlägen am Handy, Einstellungen, Detailseiten** | fehlen noch, siehe [10, Abschnitt 7](10_ROADMAP_UND_ENTSCHEIDUNGEN.md) |

**Ergebnis der Gegenprobe**

| | Bildschirme | Text- und Symbolstellen | im Mittel daneben | höchstens 1 Punkt | Flächenfarben, Abstand in Stufen von 255 |
|---|---|---|---|---|---|
| **Mac** | 6 | 435 | 0,5 Punkte | 98 % | 26 von 27 höchstens 3, eine 6 |
| **iPhone und Duo** | 14 | 431 | 0,4 Punkte | 99 % | 79 von 85 höchstens 3, die größte 9 an einer dünnen Linie |

Das ist ein Bildvergleich, kein Test einer fertigen App.

## 3. Schrift

Du hast geschrieben, dass dir die Schrift aus meinem Entwurf gefällt. Das setze ich so um:

| Zweck | Schrift |
|---|---|
| Titel und große Zahlen | **Instrument Sans**, halbfett, frei lizenziert |
| alles andere | **Systemschrift** des Geräts, auf Apple-Geräten San Francisco |

Größen und Zeilenabstände kommen aus der Vorlage. Uhrzeiten und Zahlen in Spalten stehen in gleich breiten
Ziffern. Keine Serifenschrift.

## 4. Name, Logo, App-Symbol

- **Vorerst** das Logo und das App-Symbol von Dali's Dashboard, zum Beispiel
  [icon-512.png](../../icons/icon-512.png). Sie stehen überall, wo das Vorbild Logo oder Figur zeigt.
- Der Assistent heißt vorerst „Dali“.
- Einen eigenen Namen und ein eigenes Zeichen kannst du jederzeit später wählen.

## 5. Eine Stelle für jede Entscheidung

Damit „sukzessive anpassen“ wirklich einfach bleibt, steht jedes dieser Dinge genau einmal im Programm:

| Was | Folge einer Änderung |
|---|---|
| Name | überall neu, auch in Sätzen |
| Logo und App-Symbol | ein Bild tauschen |
| Farben | eine Tabelle, dunkel und hell |
| Schrift und Größen | eine Tabelle |
| Abstände und Rundungen | eine Tabelle |
| Texte | eine Datei je Sprache |
| Symbole | eine Sammlung mit festen Namen |

**Symbole** im Web kommen aus zwei frei nutzbaren Sammlungen, [Tabler](https://github.com/tabler/tabler-icons)
mit MIT-Lizenz und [Lucide](https://github.com/lucide-icons/lucide) mit ISC-Lizenz. Etwa zehn zeichne ich
selbst, weil keine Sammlung sie passend hat. Die iPhone-App nimmt Apples eigene Symbole, so wie das Vorbild.
Warum das im Web nicht geht, steht in [04, Abschnitt 3](04_ARCHITEKTUR.md).

## 6. Lesbarkeit und Bedienhilfen

- **Kontrast:** Haupttext und Nebentext der Vorlage sind sehr gut lesbar. Einige andere Farbpaare liegen unter
  der Empfehlung von 4,5, vor allem weiße Schrift auf der Hauptfarbe. Weil du keine Abweichung willst, bleibt
  das zunächst so. Mein Vorschlag als Zusatz: Schaltest du am Gerät „Kontrast erhöhen“ ein, nimmt die App
  kräftigere Farben.
- **Große Schrift:** Die App folgt der Schriftgröße des Geräts. Bei der normalen Einstellung sieht sie aus wie
  die Vorlage.
- **Bewegung reduzieren** wird beachtet.
- **Farbe allein** trägt nie eine Information, es gibt immer ein Symbol oder einen Namen dazu. So macht es auch
  die Vorlage.

## 7. Fensterbreiten

Die App richtet sich nach Breite und Höhe des Fensters und nach den Rändern, die das Gerät freihält. Nie nach
dem Gerätenamen. Vier Aufbauten sind durch deine Aufnahmen bekannt. Der Rest ist mein Vorschlag, bis Aufnahmen
da sind.

| Fenster in Punkten | Beispiel | Aufbau | Grundlage |
|---|---|---|---|
| bis 600 breit, deutlich höher als breit | iPhone | eine Spalte, Leiste unten | Vorlage |
| bis 600 breit, niedrig | Duo zugeklappt, halbes Duo-Fenster | eine Spalte, Leiste senkrecht rechts | Vorlage, halbes Fenster Vorschlag |
| 600 bis 900 | Duo hochkant offen, iPad hochkant oder im Teilfenster | Seitenleiste zum Ausklappen, eine breite Spalte | Vorschlag |
| 900 bis 1100 | Duo quer offen, kleines Browserfenster | Seitenleiste, zwei Spalten. Hält das Gerät rechts einen Streifen für Kamera und Uhrzeit frei, stehen die Knöpfe der Seite dort | Vorlage, Browser Vorschlag |
| ab 1100 | Mac, Web, iPad quer | Seitenleiste, zwei Spalten, Knöpfe oben | Vorlage, iPad Vorschlag |

Der Wechsel zwischen den Stufen ändert nur die Anordnung, nie den Inhalt.

## 8. Zurückgestellt aus Phase 0

Nichts davon wird gebaut. Falls du später etwas Eigenes möchtest, ist es ein Startpunkt: die
[Tafel mit allen Entwürfen](brand/marke-und-design.png) und die
[ausführliche Fassung aus Phase 0](https://github.com/darad11/dalis-dashboard/blob/828c793/docs/next-gen/08_DESIGN_UND_BRAND.md).

| Thema | Entwurf | Stand |
|---|---|---|
| **Name** | Lotse, Lichtung, Tagfalter, Stetig | zurückgestellt. Keine Markenprüfung gemacht |
| **App-Symbol** | die Linie, die Öffnung, der nächste Schritt, als Vektoren in [brand](brand/) | zurückgestellt |
| **Farbwelt** | Schwarz und Anthrazit mit Minze | ersetzt durch die Vorlage |
| **Titelschrift** | Instrument Sans | **übernommen** |

Die Richtungen A, B und C vom Oktober entfallen ebenfalls, bis auf diese Schrift aus B. Die alten Studien
bleiben unverändert auf dem Branch `concept/visual-prototype`.

## 9. Was in Phase 2 folgt

Eine **klickbare Vorschau** mit erfundenen Daten, für Mac, iPhone und iPhone Duo. Darin gehst du durch alle
bekannten Bildschirme und sagst, ob es passt. Das iPad und die übrigen Ansichten kommen dazu, sobald deine
Aufnahmen da sind.

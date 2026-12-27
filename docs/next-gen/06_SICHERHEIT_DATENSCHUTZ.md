# 06 · Sicherheit und Datenschutz

**Stand:** 27. Dezember 2026, Phase 0. Das ist eine technische Einschätzung, keine Rechtsberatung.
**[G]** geprüft · **[I]** offizielle Seite, über den Suchindex gelesen · **[V]** Vorschlag · **[A]** Annahme.

## 1. Kurzfassung

- Deine heutige Datenbank ist sauber abgeschirmt: Alle 10 Tabellen haben Zugriffsregeln, jeder sieht
  nur eigene Zeilen **[G]**.
- Die größte Schwäche heute ist nicht der Zugriff, sondern das **fehlende automatische Backup**.
- Neu hinzu kommt ein echter Datenabfluss: Mit der KI gehen Texte an einen Anbieter in den USA. Das
  braucht Zustimmung, Sparsamkeit und eine ehrliche Erklärung.
- Medikamente, Supplements, Schritte, Stimmung: Das sind **Gesundheitsdaten**. Sie bekommen eine
  eigene, höhere Schutzstufe.

## 2. Schutzstufen

| Stufe | Beispiele | Regel für die KI |
|---|---|---|
| **1 Planung** | Aufgaben, Termine, Listen, Bibliothek | nach einmaliger Zustimmung |
| **2 Persönlich** | Notizen, Ziele, Gewohnheiten | je Bereich schaltbar, standardmäßig an |
| **3 Vertraulich** | Tagebuch, Gedächtnis | je Bereich schaltbar, standardmäßig **aus** |
| **4 Gesundheit** | Medikamente, Supplements, Schritte, Stimmung, Energie | eigene ausdrückliche Zustimmung, standardmäßig **aus** |

Steht ein Bereich auf „aus“, wird er weder gesendet noch vom Modell abrufbar gemacht. **[V]**

## 3. Deine 14 Anforderungen

| # | Anforderung | So wird sie gelöst **[V]** | Heute |
|---|---|---|---|
| 1 | keine Schlüssel im Frontend | nur der öffentliche Supabase-Schlüssel ist sichtbar, dafür ist er gemacht | erfüllt **[G]** |
| 2 | KI nur über den Server | eine Server-Funktion, sonst kein Weg | neu |
| 3 | Zugriffsregeln je Datensatz | jede neue Tabelle wird mit Regeln angelegt, `user_id` ist Pflicht | erfüllt; in 8 alten Tabellen darf `user_id` leer sein **[G]** |
| 4 | Prüfung bei jedem Zugriff | auch die Server-Funktion arbeitet mit **deinen** Rechten, nicht mit dem Generalschlüssel | teilweise |
| 5 | keine Inhalte in Protokollen | es werden nur Kennungen, Dauer, Kosten und Fehlercodes protokolliert | in der neuen App zu prüfen |
| 6 | Datensparsamkeit | Schnelleingabe sendet nur deinen Text und Projektnamen, Fragen nur das Nachgelesene | neu |
| 7 | ausdrückliche Zustimmung | vor der ersten Nutzung, je Bereich, jederzeit widerrufbar, mit Datum gespeichert | neu |
| 8 | verständliche Erklärung | Klartext: was, an wen, wie lange. Dazu „Was wurde gesendet?“ je Anfrage | neu |
| 9 | Gedächtnis freiwillig | standardmäßig aus | neu |
| 10 | einsehen, exportieren, löschen | vollständiger Export als Datei, Löschen je Bereich und komplett | Export vom Gerät vorhanden |
| 11 | sichere Anmeldung | Link oder Code per E-Mail, zweiter Faktor möglich; am iPhone liegt die Sitzung im geschützten Speicher | Passwort oder Link |
| 12 | Schutz vor eingeschleusten Befehlen | siehe [05, Abschnitt 10](05_KI_ARCHITEKTUR.md) | neu |
| 13 | keine ungeprüften KI-Schreibvorgänge | Freigabe je Vorschlag, ausgeführt vom Server | neu |
| 14 | nachvollziehbare Fehler | Status je Aktion, nichts geht still verloren | teilweise |

## 4. Wohin deine Daten gehen

| Ort | Was | Region | Stand |
|---|---|---|---|
| Deine Geräte | Kopie aller Daten | bei dir | heute unverschlüsselt im Browser. iPhone-Geräteschutz gilt, im Web zählt die Bildschirmsperre |
| Supabase | alles, was abgeglichen wird | Paris, EU **[G]** | Vertrag zur Auftragsverarbeitung verfügbar **[G]** |
| OpenAI | Text deiner Anfrage plus nötiger Kontext | USA, außer es wird Europa freigeschaltet | erst mit der KI, nur nach Zustimmung |
| Sync-Dienst | nur falls PowerSync nötig wird: eine Kopie der Daten | Irland, EU wählbar | nicht geplant, siehe [04](04_ARCHITEKTUR.md) |
| Hosting der Web-App | nur Programmdateien, keine Daten | je Anbieter | offen |

**OpenAI im Detail [I]:** API-Daten werden nicht zum Training verwendet, solange man das nicht
freigibt. Zur Missbrauchskontrolle bleiben sie bis zu 30 Tage gespeichert. „Keine Speicherung“ und
Verarbeitung nur in Europa gibt es nur nach Freigabe. Die offiziellen Seiten sind sich nicht einig,
welche Bedingungen dafür gelten.

## 5. Was wir **nicht** behaupten dürfen

- **Keine Ende-zu-Ende-Verschlüsselung.** Supabase könnte die Daten technisch lesen. Wer Suche, KI und
  mehrere Geräte will, kann das nicht gleichzeitig haben.
- **Keine „Zero Retention“** bei OpenAI, solange es dafür keinen bestätigten Vertrag gibt.
- **Kein „DSGVO-konform“** als Werbeaussage. Dafür braucht es mehr als Technik.

## 6. Rechtlicher Rahmen, kurz

- **Nur für dich privat:** Rein persönliche Nutzung fällt in der Regel unter die Haushaltsausnahme
  der DSGVO **[I]**. Sie wird eng ausgelegt. Die Anbieter bleiben trotzdem gebunden.
- **Sobald andere mitmachen,** etwa über den App Store, gilt die DSGVO voll. Dann braucht es
  Datenschutzerklärung, Verträge mit Supabase und OpenAI, Löschkonzept und eine Folgenabschätzung für
  Gesundheitsdaten **[A]**.
- **Gesundheitsdaten** (Art. 9 DSGVO) brauchen eine **ausdrückliche** Einwilligung **[I]**. Eine
  allgemeine Zustimmung zur App genügt nicht.
- **Übermittlung in die USA:** Der EU-Beschluss dazu gilt. Eine Klage dagegen liegt beim
  Europäischen Gerichtshof, ein Urteil habe ich nicht gefunden **[I]**. OpenAI stützt sich zusätzlich
  auf Standardvertragsklauseln **[I]**. Das Risiko ist klein, aber nicht null. Deshalb bleibt der
  Anbieter austauschbar.

## 7. Bedrohungen und Gegenmaßnahmen

| Risiko | Folge | Gegenmaßnahme **[V]** |
|---|---|---|
| Datenverlust ohne Backup | alles weg | Backup v2, danach automatische Sicherung, Wiederherstellung **üben** |
| Handy verloren | fremder Zugriff | Gerätesperre, optional Face ID für Tagebuch und Gesundheit, Abmelden aus der Ferne |
| Konto übernommen | alles lesbar | Anmeldung per Code, zweiter Faktor |
| KI schreibt etwas Falsches | falscher Termin | Freigabe je Karte, Prüfung im Code, Rückgängig |
| fremder Text gibt der KI Befehle | falscher Vorschlag | KI kann nichts verschicken und nichts freigeben |
| Kosten laufen davon | Rechnung | Obergrenze je Tag und Monat auf dem Server |
| Schlüssel gerät ins Repository | Missbrauch | Prüfung vor jedem Commit, Schlüssel nur im Geheimnisspeicher |
| Anbieter fällt aus oder ändert Preise | KI weg | App läuft ohne KI weiter, Zwischenschicht für Wechsel |

## 8. Was vor welchem Schritt fertig sein muss

| Vor | Muss erledigt sein |
|---|---|
| jeder Datenübernahme | geprüftes Backup aller Geräte und der Cloud |
| der ersten KI-Anfrage mit echten Daten | Zustimmung, Kostenbremse, Testreihe bestanden, Protokolle geprüft |
| Tagebuch und Medizin | Schutzstufen 3 und 4 aktiv, Entscheidung zur Verschlüsselung am Gerät |
| anderen Nutzern | rechtliche Prüfung, Verträge, Datenschutzerklärung |

## 9. Quellen

[Supabase: Backups](https://supabase.com/docs/guides/platform/backups),
[DSGVO](https://supabase.com/docs/guides/security/gdpr-compliance),
[API absichern](https://supabase.com/docs/guides/api/securing-your-api) ·
[OpenAI: Umgang mit Daten](https://developers.openai.com/api/docs/guides/your-data),
[Datenregion](https://developers.openai.com/api/docs/guides/data-residency),
[Vertrag](https://openai.com/policies/data-processing-addendum/) ·
[Datenschutzbehörde: KI](https://dsb.gv.at/faqs/faqs-zum-thema-ki-und-datenschutz),
[besondere Datenkategorien](https://dsb.gv.at/faqs/besondere-datenkategorien) ·
[DSGVO](https://eur-lex.europa.eu/eli/reg/2016/679/oj) ·
[Rechtsmittel C-703/25 P](https://eur-lex.europa.eu/eli/C/2025/6610/oj). Abgerufen am 27.12.2026.

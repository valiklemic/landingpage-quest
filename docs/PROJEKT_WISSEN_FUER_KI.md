# Landingpage Quest – Gesamtwissen für KI-Assistenten

> Zweck: Diese Datei bündelt alles, was aus den bisherigen Chats und aus dem Spiel selbst bekannt ist, damit eine neue KI-Sitzung ohne Vorwissen nahtlos weiterarbeiten kann. Stand: 2026-12-15. Sprache der Nutzerin/des Nutzers: Deutsch – Antworten immer auf Deutsch.
> Geheimnisse (Zugangscode, Passwörter) stehen bewusst **nicht** in dieser Datei. Siehe Abschnitt 9.

## 0. Kurzfassung (TL;DR)

- **Was:** „Landingpage Quest“ ist eine Ein-Datei-Web-App (`index.html`, ca. 100 KB), die als Spiel/Checkliste den Weg zu einer Landingpage-Kampagne für Altersvorsorge-Beratung (Altersvorsorgedepot, Produktstart 01.01.2027) abbildet. 46 Schritte in 7 Zweigen auf einer Karte; Ziel in der Mitte.
- **Wo:** Repo `valiklemic/landingpage-quest` (Branch `main`), live über GitHub Pages: `https://valiklemic.github.io/landingpage-quest/`. Gemeinsamer Spielstand über Supabase (Projekt `landingpage-quest`, Ref `wdyruhpekbxpmcqvalut`, eu-central-1).
- **Stand der Entwicklung:** Alle bisher gewünschten Funktionen sind fertig, gemergt und live geprüft: PWA, Handy-Layout, Live-Anwesenheit, eigene Figur pro Person (Valentino, Sandro, Jay).
- **Offenes Risiko (wichtig):** Das Supabase-Projekt `landingpage-quest` hat am 2026-12-15 den Status `INACTIVE` (pausiert). Solange das so ist, geht der Login der Online-Version nicht, und der gemeinsame Spielstand ist nicht abrufbar. Er geht bei einer Pausierung nicht verloren, aber das Projekt muss wiederhergestellt werden (Abschnitt 8).
- **Nicht von der KI prüfbar:** echtes Handy (iOS/Android), echter Login mit dem Zugangscode, echte Mehrpersonen-Nutzung. Das hat der Nutzer selbst zu prüfen.

## 1. Chronik: Wer wollte was, in welcher Reihenfolge

1. „Mache mir aus dem Game eine Web-App“ → PWA gebaut (Manifest, Service Worker, Icons, iOS-Meta, Installieren-Knopf, Offline-Hinweis).
2. Nutzer fragte, wie die App geöffnet wird (iPhone-Screenshot vom Login) → URL und Installation erklärt.
3. PR erstellt und gemergt (auf Zuruf „Ja“ / „Merge den PR“).
4. `/goal`: Online-Darstellung fertigstellen, Fehler in der Handyansicht beheben und gründlich prüfen; weitreichende Erlaubnis erteilt. Ergebnis: Handy-Layout überarbeitet (Abschnitt 4.3), umfangreich mit Playwright getestet.
5. Nutzer brauchte den Zugangscode → er stammt aus einer früheren Sitzung („Bubble Mindmap Checkliste“); der Nutzer hat ihn bekommen. Frage: Ist der Code für alle gleich? **Ja**, ein gemeinsamer Code, der Name ist nur ein freies Etikett.
6. „Live sehen, wer gerade spielt/arbeitet“ → Anwesenheitsfunktion (Abschnitt 5.4). Das Datenbank-SQL hat der Nutzer von Hand im Supabase-SQL-Editor ausgeführt, weil die Freigabe-Rückfrage der Supabase-Verbindung zweimal unbeantwortet blieb.
7. Beschwerde: Figuren bewegen sich auf dem eigenen Gerät, wenn jemand anderes woanders spielt. Wunsch: jeder hat eigene Figuren. Umgesetzt: eigene Position nur lokal; fremde Figuren folgen der Anwesenheit anderer. Danach „Die Figuren von mir bewegen sich mit“ → vermutlich veraltete Cache-Version (GitHub Pages `max-age=600`) → Update-Prüfung und sichtbare App-Version eingebaut. Die Rückmeldung dazu steht aus.
8. Figurwahl pro Person: Figur im Anzug bleibt; Figur im Hemd mit blonden Haaren; neue brünette Frau im eleganten Outfit.
9. Design-Korrekturen: Frau im smaragdgrünen Kleid, Gesichter nach vorn, Cyberpunk-Punkte am Kopf zunächst seitlich, dann ganz weg.
10. Umbenennung: Anzug = **Valentino**, Hemd = **Sandro**, Elegante Frau = **Jay**.
11. Letzte Bitte (dieser Stand): alle Infos aus Chat und Spiel in eine KI-lesbare Datei, „damit nichts an Fortschritt verloren geht“ → diese Datei.

**Offene Frage an den Nutzer (unbeantwortet):** Soll das Namensschild über der Figur auf der Karte statt des eingegebenen Personennamens den Figurnamen (Valentino/Sandro/Jay) oder beides zeigen? Aktuell zeigt es den Personennamen. Nicht ungefragt ändern.

## 2. Das Spiel inhaltlich

- **Thema:** Eine Beraterin/ein Berater (im Spiel „Sandro“ als persönliche Marke) baut eine Landingpage + bezahlte Kampagne (Google Ads zuerst, Meta ab Monat 2) für Gespräche zum neuen **Altersvorsorgedepot** (Reform Bundestag 27.3.2026, Bundesrat 8.5.2026 [prüfen], Produktstart 1.1.2027, löst Riester für Neuverträge ab, Bestand bleibt). Versprechen der Seite: ein Gespräch, kein Produkt.
- **Zeitplan laut Zielknoten:** Soft-Launch 01.–15.12., danach Anzeigen und Seite nach ersten Daten anpassen, ab 01.01.2027 Produktstart nutzen, Meta ab Monat 2 ausbauen. (Heute, 15.12.2026, ist dieses Fenster erreicht. Ob die Schritte erledigt sind, steht nur im Spielstand.)
- **Mechanik:** Ein Schritt ist `locked` (gesperrt), `open` (jetzt dran) oder `done` (geschafft). Er ist offen, wenn alle Voraussetzungen (`deps`) erledigt sind. „Schritt abschließen“ geht nur, wenn alle Pflichtfelder gefüllt sind (Häkchen müssen angehakt sein). Ein Schritt lässt sich nur wieder öffnen, wenn kein davon abhängiger Schritt erledigt ist. Der Zielknoten Z öffnet sich, wenn der jeweils letzte Schritt jedes Zweigs erledigt ist. Beim Abschluss von Z erscheint „🎉 Geschafft!“.
- **Zweige (7):** A Gesellschaft · B Inhalt & Strategie · E Videos · C Recht & Datenschutz · D Technik · F Werbung · G Lead-Prozess. Reihenfolge im Uhrzeigersinn startet oben. Innerhalb eines Zweigs ist die Kette linear (jeder Schritt hängt vom vorherigen ab), plus zweigübergreifende `needs`.
- **Wichtige Querverbindungen:** E1 braucht B2 · C1 braucht A4 · C4 braucht D4 · C7 braucht A3, B7, E3 · D1 braucht A5 · D6 braucht B7 · D7 braucht C6 · F1 braucht A7 · F4 braucht B1 · F6 braucht C8, D9 · G3 braucht A6 · G4 braucht D3 · G5 braucht D8.
- **Engpässe laut Inhalt:** A1 (Anfrage an die Gesellschaft) ist der Engpass für alles Weitere; die Freigabe der Gesellschaft (A3/C7/C8) dauert oft länger als der Seitenbau und entscheidet, ob der Dezember-Start hält; die Google-Ads-Financial-Services-Verifizierung (F1) braucht Vorlauf; Vermittlungsrecht (A4) wird oft zu spät geklärt.
- **Platzhalter-Konventionen im Inhalt:** `[prüfen]` = Aussage muss gegen Quelle geprüft werden; `[Annahme]` = Rechenbeispiel/Annahme. Keine Rendite-/Förder-/Steuerversprechen in Texten (Compliance-Haltung des Spiels).
- **Rechenbeispiele aus dem Spiel:** B4: Wert eines Gesprächs = Abschlussquote/100 × Vergütung. Beispiel: 500 € Budget, 3 € pro Klick, 10 Leads (50 €/Lead), 5 Termine → ca. 100 € pro Termin. F5: Testbudget 500 €/Monat, Tagesbudget ca. 16 €, höchstens 2–3 Anzeigengruppen, Bewertung erst nach 2–3 Monaten, Leitzahl = Kosten pro gebuchtem Termin.

## 3. Alle Schritte im Detail (aus dem Quelltext erzeugt)

Die folgenden Abschnitte sind **maschinell aus `index.html` (Konstanten `BR`, `RAW`, `CENTER`) erzeugt**, also wortgetreu. Bei Abweichung gilt der Quelltext. Feldschlüssel (`k`) sind die Schlüssel im Spielstand (`nodes[<id>].v[<k>]`).

### Zweig A – Gesellschaft 🏢 (Farbe #ffb454)

#### A1 ✉️ Anfrage an Gesellschaft senden
- Beschreibung: Schicke die offenen Fragen gesammelt an die Gesellschaft (Entwurf der E-Mail liegt vor). Das ist der Engpass für alles Weitere – so früh wie möglich.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): keine (Startschritt)
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `datum` · Gesendet am · Datum · **Pflicht**
  - `wen` · An wen (Name / Abteilung) · Text · **Pflicht**
- Hintergrundinfos im Schritt:
  - Welche Altersvorsorgedepot-Produkte sind ab 1.1.2027 abschlussfähig, darf ich vermitteln?
  - Welche Erlaubnis oder Anbindung ist nötig?
  - Wie läuft die Freigabe von Werbemitteln ab, wie lange dauert sie?
  - Welche Pflichtangaben und Formulierungen gelten für Online-Werbung?
  - Dürfen Name und Logo verwendet werden, unter welchen Bedingungen?
  - Wem gehören die Leads, wer ist datenschutzrechtlich verantwortlich, wie kommen Leads ins interne CRM?
  - Vorgaben zu Werbekonten (Kontoinhaber, Verifizierung) und KI-generierten Inhalten?

#### A2 👥 Ansprechpartner benannt
- Beschreibung: Wer bei der Gesellschaft ist für Compliance und Marketing zuständig?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `compliance` · Ansprechpartner Compliance (Name, Kontakt) · Text · **Pflicht**
  - `marketing` · Ansprechpartner Marketing (Name, Kontakt) · Text · **Pflicht**

#### A3 📋 Freigabeprozess & Pflichtangaben
- Beschreibung: Schriftlich klären: Wie läuft die Freigabe ab, wie lange dauert sie, welche Pflichtangaben gelten?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ablauf` · Ablauf der Freigabe · Langtext · **Pflicht**
  - `dauer` · Dauer / Fristen (z. B. 10 Werktage) · Text · **Pflicht**
  - `pflicht` · Pflichtangaben und Formulierungen für Online-Werbung · Langtext · **Pflicht**
- Hintergrundinfos im Schritt:
  - Freigabe dauert oft länger als der Seitenbau – bestimmt, ob der Dezember-Start hält.

#### A4 🔑 Vermittlungsrecht Altersvorsorgedepot
- Beschreibung: Darf Sandro das neue Altersvorsorgedepot vermitteln, und mit welchen Produkten?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A3
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ergebnis` · Ergebnis · Auswahl · **Pflicht** · Optionen: „Ja, darf vermitteln“ | „Ja, mit Bedingungen“ | „Noch unklar“ | „Nein“ (nur eine wählbar)
  - `produkte` · Welche Produkte sind ab 1.1.2027 abschlussfähig? · Langtext · **Pflicht**
  - `erlaubnis` · Nötige Erlaubnis / Anbindung · Text
- Hintergrundinfos im Schritt:
  - Wird oft zu spät geklärt – Stolperfalle.

#### A5 🏷️ Regeln: Konzernname, Logo, Produktnamen
- Beschreibung: Was ist erlaubt? Persönliche Marke von Sandro ist gesetzt, Konzernlogo nur nach Freigabe.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `regeln` · Regeln zu Name, Logo, Produktnamen · Langtext · **Pflicht**
  - `logo` · Logo-Nutzung · Auswahl · **Pflicht** · Optionen: „Kein Logo“ | „Logo nur nach Freigabe“ | „Logo erlaubt“ (nur eine wählbar)

#### A6 🗂️ Leads: Eigentum, Verantwortung, CRM
- Beschreibung: Wem gehören die Leads, wer ist datenschutzrechtlich verantwortlich, wie kommen sie ins interne CRM?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A5
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `wem` · Wem gehören die Leads? · Text · **Pflicht**
  - `verantw` · Datenschutzrechtlich Verantwortlicher · Text · **Pflicht**
  - `crm` · Umgang mit dem internen CRM bei externer Landingpage · Langtext · **Pflicht**
- Hintergrundinfos im Schritt:
  - CRM ist vorhanden, aber nur mit internen Mitteln nutzbar. Geplant: Leads in eigener EU-Datenbank zwischenspeichern, Übernahme ins CRM von Hand [prüfen mit Gesellschaft].

#### A7 🤖 Vorgaben Werbekonten & KI-Inhalte
- Beschreibung: Dürfen Google-/Meta-Konten selbst geführt werden (Kontoinhaber, Verifizierung)? Gibt es Regeln für KI-generierte Inhalte?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A6
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `konten` · Vorgaben zu Werbekonten · Langtext · **Pflicht**
  - `ki` · Vorgaben zu KI-Inhalten (z. B. Erklärvideo) · Langtext · **Pflicht**

### Zweig B – Inhalt & Strategie ✍️ (Farbe #45d6ff)

#### B1 🎯 Zielgruppe Phase 1 festlegen
- Beschreibung: Mit wem starten wir? Eine klare Zielgruppe macht Texte und Anzeigen schärfer.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): keine (Startschritt)
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ziel` · Zielgruppe · Auswahl · **Pflicht** · Optionen: „Riester-Besitzer ("behalten oder wechseln?")“ | „Familien mit Kindern (Kinderzulage)“ | „Selbstständige & Freiberufler (über Steuerthemen)“ | „Mehrere (siehe Notiz)“ (Mehrfachauswahl)
  - `warum` · Warum diese? · Langtext
- Hintergrundinfos im Schritt:
  - Versprechen der Seite: ein Gespräch, kein Produkt („Was bedeutet das für mich?“).
  - Schwerpunkt Vermögensaufbau, Versicherung kann im Gespräch dazukommen.

#### B2 🧲 Lead-Magnet festlegen
- Beschreibung: Was bekommt der Interessent für seine Eintragung?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `magnet` · Lead-Magnet · Auswahl · **Pflicht** · Optionen: „A: kostenloser 20-Minuten-Check“ | „B: PDF "Riester oder Altersvorsorgedepot: 7 Fragen"“ | „Beides (A als Hauptknopf, B als zweiter)“ (Mehrfachauswahl)
- Hintergrundinfos im Schritt:
  - Empfehlung: A zum Start, B als zweite Schaltfläche, Mini-Quiz (C) erst später.

#### B3 🔎 Reform-Fakten prüfen
- Beschreibung: Alle Zahlen und Daten gegen Bundesgesetzblatt und BMF prüfen, bevor sie auf die Seite kommen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `gesetz` · Gesetz: Datum Bundestag / Bundesrat / Verkündung · Text · **Pflicht**
  - `zulage` · Grundzulage (Betrag bestätigt?) · Text · **Pflicht**
  - `soa` · Sonderausgabenabzug (Höchstbetrag bestätigt?) · Text · **Pflicht**
  - `selbst` · Selbstständige beim Altersvorsorgedepot: Regel · Langtext · **Pflicht**
  - `quelle` · Quelle (Link / BGBl.-Fundstelle) · Text · **Pflicht**
- Hintergrundinfos im Schritt:
  - Bundestag 27.3.2026, Bundesrat 8.5.2026 – Einzelne Seiten nennen 24.4. [prüfen]
  - Produktstart 1.1.2027, löst Riester für Neuverträge ab, Bestand bleibt.
  - „Bis zu 540 € Grundzulage“: nur nach Abgleich verwenden [prüfen].
  - Sonderausgabenabzug „bis 1.800 €“ laut Berichten [prüfen].
  - Selbstständige: eine Quelle verlangt GRV-Pflichtversicherung, eine andere nicht [prüfen].
  - Basisrente Höchstbetrag 2026: 30.826 € / 61.652 €.

#### B4 💶 Wert eines Gesprächs berechnen
- Beschreibung: Der entscheidende Vergleich: Was ist ein geführtes Gespräch wert (Abschlussquote × Vergütung) gegenüber den Kosten pro Termin?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B3
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `quote` · Abschlussquote pro geführtem Gespräch (%) · Zahl · **Pflicht** · Platzhalter: „z. B. 25“
  - `verg` · Vergütung pro Abschluss (€) · Zahl · **Pflicht** · Platzhalter: „z. B. 600“
- Berechnung: Wert eines Gesprächs = Abschlussquote(%)/100 × Vergütung(€)
- Hintergrundinfos im Schritt:
  - Rechenbeispiel [Annahme]: 500 € Budget, 3 € pro Klick, 10 Leads (50 €/Lead), 5 Termine → ca. 100 € pro Termin.

#### B5 📸 Foto, Kurzvita, Registernummer
- Beschreibung: Echtes Foto, Name, Registernummer, Region, Arbeitsweise – das schafft Vertrauen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `foto` · Foto (Dateipfad oder Link) · Text · **Pflicht**
  - `vita` · Kurzvita (Werdegang, Region, Arbeitsweise) · Langtext · **Pflicht**
  - `regnr` · Registernummer(n) – bei mehreren je Zeile · Langtext · **Pflicht** · Platzhalter: „z. B. 34d: D-XXXX-XXXXX-XX / 34f: D-XXXX-XXXXX-XX“
- Hintergrundinfos im Schritt:
  - Fotos von Sandro sind vorhanden. Keine falsch gekennzeichneten Stockfotos, Bildrechte beachten.

#### B6 ✨ Headline-Varianten schreiben
- Beschreibung: Zwei Varianten für den A/B-Test. Kein staatlicher Eindruck, keine Versprechen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B5
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `h1` · Headline Variante 1 · Text · **Pflicht**
  - `h2` · Headline Variante 2 · Text · **Pflicht**
  - `sub` · Subline · Text

#### B7 📝 Seitentexte fertig
- Beschreibung: Alle Abschnitte des One-Pagers: Hero, Anlass, Ablauf, Für wen, Über mich, 6 Fragen, Vertrauen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B6
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Link / Dateiname der Texte · Text · **Pflicht**
  - `risiko` · Keine Rendite- oder Förderversprechen, Risikohinweise ergänzt · Häkchen · **Pflicht**
  - `quellen` · Reform-Aussagen mit Quelle belegt · Häkchen · **Pflicht**
- Hintergrundinfos im Schritt:
  - Aufbau: Kopfzeile → Hero → Anlass → So läuft es ab (Video) → Für wen → Über mich → Häufige Fragen → Vertrauen → Formular → Fußzeile.
  - Modellrechnungen und Rechner erst nach Freigabe einbauen.

### Zweig E – Videos 🎬 (Farbe #b58cff)

#### E1 📜 Skript Erklärvideo (60–90 Sek.)
- Beschreibung: Kurzes Skript: Was ändert sich, für wen lohnt ein Gespräch, wie läuft es ab.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): B2 – davon zweigübergreifend: B2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `skript` · Skript · Langtext · **Pflicht**
- Hintergrundinfos im Schritt:
  - Animiertes Erklärvideo mit Untertiteln oder Sprecher. Kein KI-Avatar, der wie Sandro wirkt.

#### E2 🎞️ Erklärvideo produzieren
- Beschreibung: Fertiges Video mit Untertiteln.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): E1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Link / Dateipfad · Text · **Pflicht**
  - `tool` · Tool / Sprecher · Text

#### E3 🎥 Begrüßungsvideo von Sandro
- Beschreibung: Kurzes echtes Begrüßungsvideo. Auch das Video braucht die Freigabe der Gesellschaft.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): E2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Link / Dateipfad · Text · **Pflicht**

### Zweig C – Recht & Datenschutz ⚖️ (Farbe #ff6aa8)

#### C1 🧾 Erlaubnis & Status klären
- Beschreibung: Welche Erlaubnis bzw. Anbindung gilt für Sandro?
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A4 – davon zweigübergreifend: A4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `status` · Status · Auswahl · **Pflicht** · Optionen: „§ 34d GewO“ | „§ 34f GewO“ | „Gebundener Vermittler (Haftungsdach)“ | „Sonstiges“ (Mehrfachauswahl)
  - `nr` · Registernummer(n) – bei mehreren je Zeile · Langtext · Platzhalter: „34d: D-XXXX-XXXXX-XX / 34f: D-XXXX-XXXXX-XX“
  - `notiz2` · Anmerkung · Langtext
- Hintergrundinfos im Schritt:
  - Du kannst mehrere Erlaubnisse gleichzeitig anwählen, z. B. § 34d und § 34f. Weitere Registernummern trägst du ins Feld oder in die Notizen ein.

#### C2 📄 Impressum (§ 5 DDG)
- Beschreibung: Mit Registernummer, Aufsichtsbehörde und Schlichtungsstellen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Entwurf (Link / Dateiname) · Text · **Pflicht**
  - `pflicht` · Registernummer, Aufsichtsbehörde, Schlichtungsstellen enthalten · Häkchen · **Pflicht**

#### C3 ℹ️ Erstinformation vorbereiten
- Beschreibung: Für den Erstkontakt gesetzlich nötig.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Dokument (Link / Dateiname) · Text · **Pflicht**

#### C4 🤝 AV-Verträge & Verarbeitungsverzeichnis
- Beschreibung: Auftragsverarbeitungsverträge mit allen eingesetzten Diensten, Verarbeitungsverzeichnis anlegen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C3, D4 – davon zweigübergreifend: D4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `dienste` · Dienste mit AV-Vertrag (Hosting, Terminbuchung, Datenbank, Tag Manager …) · Langtext · **Pflicht**
  - `stand` · Stand · Auswahl · **Pflicht** · Optionen: „Alle abgeschlossen“ | „Teilweise“ | „Entwurf“ (nur eine wählbar)

#### C5 🔒 Datenschutzerklärung
- Beschreibung: Passend zu den tatsächlich eingesetzten Diensten.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Entwurf (Link / Dateiname) · Text · **Pflicht**

#### C6 ✅ Einwilligungen dokumentierbar
- Beschreibung: Einwilligung nicht vorangekreuzt, Link zur Datenschutzerklärung. Kontakt nur mit ausdrücklicher dokumentierter Einwilligung (§ 7 UWG), E-Mail-Werbung mit Double-Opt-In. Telefon nur zur Terminbestätigung.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C5
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `text` · Wortlaut der Einwilligung · Langtext · **Pflicht**
  - `ablage` · Wo wird die Einwilligung protokolliert? · Text · **Pflicht**

#### C7 📬 Freigabeantrag einreichen
- Beschreibung: Seite, Anzeigen, Texte, Videos und Logo zur schriftlichen Freigabe an die Gesellschaft.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C6, A3, B7, E3 – davon zweigübergreifend: A3, B7, E3
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `datum` · Eingereicht am · Datum · **Pflicht**
  - `umfang` · Umfang (Seite, Anzeigen, Texte, Videos, Logo) · Langtext · **Pflicht**

#### C8 🏆 Schriftliche Freigabe erhalten
- Beschreibung: Ohne Freigabe geht nichts live.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): C7
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `datum` · Freigabe am · Datum · **Pflicht**
  - `ref` · Referenz / Aktenzeichen · Text · **Pflicht**
  - `auflagen` · Auflagen · Langtext

### Zweig D – Technik 🛠️ (Farbe #45f0c0)

#### D1 🌐 Domain sichern
- Beschreibung: Eigene sprechende Domain, Markenrichtlinien vorher klären.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A5 – davon zweigübergreifend: A5
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `domain` · Domain · Text · **Pflicht**
  - `reg` · Registrar · Text

#### D2 ☁️ EU-Hosting & HTTPS
- Beschreibung: Schnelle statische Seite, EU-Standort, Zugriffsschutz, Backups.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `anbieter` · Anbieter · Text · **Pflicht**
  - `standort` · Standort · Text

#### D3 📅 Terminbuchungs-Tool wählen
- Beschreibung: EU-Hosting, AV-Vertrag, Erinnerungen, Pufferzeiten.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `tool` · Tool · Text · **Pflicht**
  - `link` · Buchungslink · Text

#### D4 🗄️ Lead-Datenbank (EU-Region)
- Beschreibung: Zwischenspeicher mit Status und Löschfristen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D3
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `anbieter` · Anbieter / Region · Text · **Pflicht**
  - `frist` · Löschfrist für nicht reagierende Leads · Text · **Pflicht** · Vorgabe: „6 Monate“
  - `status` · Status-Stufen · Langtext · Vorgabe: „neu, erreicht, Termin gebucht, Gespräch geführt, Abschluss, verloren (mit Grund)“

#### D5 🍪 Consent-Banner
- Beschreibung: Mit Google Consent Mode v2, gleichwertige Buttons.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `tool` · Tool · Text · **Pflicht**

#### D6 🧱 One-Pager bauen
- Beschreibung: Mobile zuerst, feste Schaltfläche am Handy-Rand, echte Fotos, zwei Headline-Varianten.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D5, B7 – davon zweigübergreifend: B7
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Entwurf (Pfad / URL) · Text · **Pflicht**

#### D7 📝 Formular + Terminbuchung einbinden
- Beschreibung: Felder: Vorname, Telefon oder E-Mail, Thema, optional Terminwunsch. Danke-Seite mit Kalender, Sofortbestätigung per E-Mail, Spamschutz (Honeypot).
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D6, C6 – davon zweigübergreifend: C6
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `felder` · Möglichst wenige Felder, Einwilligung nicht vorangekreuzt · Häkchen · **Pflicht**
  - `danke` · Danke-Seite mit Kalender und Bestätigungs-E-Mail · Häkchen · **Pflicht**

#### D8 📈 Conversion-Tracking
- Beschreibung: Formular gesendet und Termin gebucht getrennt messen; Offline-Conversions später zurückmelden.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D7
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `gtm` · Tag Manager eingerichtet · Häkchen · **Pflicht**
  - `ads` · Google-Ads-Conversion (Formular / Termin getrennt) · Häkchen · **Pflicht**
  - `meta` · Meta Pixel + Conversions API · Häkchen · **Pflicht**

#### D9 🧪 Test: Handy, Desktop, Ladezeit
- Beschreibung: Ladezeit unter 2,5 Sekunden, Barrierefreiheit (BFSG prüfen), Kontraste, Tastaturbedienung.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): D8
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ladezeit` · Gemessene Ladezeit · Text · **Pflicht**
  - `geraete` · Auf Handy und Desktop getestet · Häkchen · **Pflicht**
  - `bfsg` · Barrierefreiheit / BFSG geprüft · Häkchen · **Pflicht**

### Zweig F – Werbung 📣 (Farbe #ff8a5c)

#### F1 🛡️ Google-Ads-Konto & Verifizierung starten
- Beschreibung: Financial-Services-Verifizierung (Deutschland, über G2RS) braucht Vorlauf – früh starten.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): A7 – davon zweigübergreifend: A7
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `start` · Verifizierung gestartet am · Datum · **Pflicht**
  - `status` · Stand · Langtext

#### F2 🔍 Keywords im Keyword-Planer prüfen
- Beschreibung: Suchvolumen in Berlin, Wettbewerb, Gebot oben; Inkognito-Suche mit Standort Berlin; Transparency Center.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): F1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ergebnis` · Ergebnis (Volumen, Gebote) · Langtext · **Pflicht**
  - `kanal` · Entscheidung · Auswahl · **Pflicht** · Optionen: „Google zuerst“ | „Meta zuerst (Suchvolumen zu klein)“ (nur eine wählbar)
- Hintergrundinfos im Schritt:
  - Anzeigengruppen zum Start: 1 Basisrente für Selbstständige, 3 Steuerlogik Altersvorsorgedepot, 4 Riester-Besitzer.
  - 2 Jahresend-Steuer nur, wenn Freigabe und Verifizierung vor 31.12. stehen.
  - Übereinstimmung: genau und Wortgruppe, kein weitgehend passend.

#### F3 🚫 Negativ-Keywords pflegen
- Beschreibung: Startliste anpassen und ergänzen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): F2
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `liste` · Negativ-Keywords · Langtext · **Pflicht** · Vorgabe: „kostenlos, pdf, vorlage, job, jobs, stellenangebot, ausbildung, karriere, versicherungsvertreter werden, quereinsteiger, forum, wiki, erfahrungen, vergleich, test, check24, finanztip, stiftung warentest, trade republic, scalable, kündigen, app, selbst abschließen“

#### F4 ✍️ Anzeigentexte & Motive
- Beschreibung: Keine Steuerversprechen, keine Zahlen ohne Beleg; „prüfen“, „Möglichkeiten“, „Check“ statt „sparen“/„garantiert“.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): F3, B1 – davon zweigübergreifend: B1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `texte` · Anzeigentexte · Langtext · **Pflicht**
  - `ok` · Keine Versprechen, keine Zahlen ohne Beleg · Häkchen · **Pflicht**

#### F5 💰 Testbudget & Entscheidungsregel
- Beschreibung: 500 € im Monat als Test, Tagesbudget etwa 16 €, höchstens 2–3 Anzeigengruppen. Bewertung erst nach 2–3 Monaten, Leitzahl: Kosten pro gebuchtem Termin.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): F4
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `budget` · Monatsbudget (€) · Zahl · **Pflicht** · Vorgabe: „500“
  - `tag` · Tagesbudget (€) · Zahl · Vorgabe: „16“
  - `regel` · Entscheidungsregel (wann erhöhen, wann stoppen) · Langtext · **Pflicht**
- Dynamischer Hinweis: zeigt den Gesprächswert aus B4 („Kosten pro Termin sollten deutlich darunter liegen“)

#### F6 🚀 Kampagne anlegen & starten
- Beschreibung: Standort Berlin + Umland („Präsenz“), Klicks maximieren mit Klick-Obergrenze. Erst nach Freigabe und Tracking.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): F5, C8, D9 – davon zweigübergreifend: C8, D9
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `verif` · Google-Verifizierung abgeschlossen · Häkchen · **Pflicht**
  - `start` · Startdatum · Datum · **Pflicht**
  - `gruppen` · Aktive Anzeigengruppen · Text · **Pflicht**

### Zweig G – Lead-Prozess 📞 (Farbe #b6f05f)

#### G1 ⏱️ Zuständigkeit: Antwort in 15 Minuten
- Beschreibung: Erstkontakt: kurze Meldung binnen 15 Minuten zu Geschäftszeiten.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): keine (Startschritt)
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `wer` · Wer reagiert? · Text · **Pflicht**
  - `zeiten` · Geschäftszeiten / Vertretung · Text · **Pflicht**

#### G2 📖 Gesprächsleitfaden & Dokumentation
- Beschreibung: Fester Leitfaden für das Gespräch (vor Ort oder per Video) und Dokumentation.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): G1
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Leitfaden (Link / Dateiname) · Text · **Pflicht**

#### G3 🧮 CRM-Status & Löschfristen
- Beschreibung: Status: neu, erreicht, Termin gebucht, Gespräch geführt, Abschluss, verloren (mit Grund). Nachfassen: zwei weitere Versuche, dann schließen.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): G2, A6 – davon zweigübergreifend: A6
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `status` · Status-Ablauf im CRM · Langtext · **Pflicht**
  - `frist` · Löschfrist · Text · **Pflicht**

#### G4 📨 Mail-Vorlagen & Erinnerungen
- Beschreibung: Sofortbestätigung, Erinnerung 24 h und 2 h vorher (SMS nur mit Einwilligung).
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): G3, D3 – davon zweigübergreifend: D3
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `link` · Vorlagen (Link / Dateiname) · Text · **Pflicht**

#### G5 📊 Wochenreport & Rückmeldung
- Beschreibung: Wöchentlich: Klickrate, Kosten pro Klick, Abschlussrate, Kosten pro Lead/Termin, Termine gebucht/wahrgenommen. Termine und Abschlüsse an die Werbekonten zurückmelden.
- Voraussetzungen (Schritte, die vorher erledigt sein müssen): G4, D8 – davon zweigübergreifend: D8
- Felder (Pflicht = muss gefüllt sein, bevor „Schritt abschließen“ geht):
  - `ort` · Wo liegt der Report? · Text · **Pflicht**
  - `offline` · Rückmeldung von Terminen/Abschlüssen geplant · Häkchen · **Pflicht**

### Ziel (Mitte der Karte) – Z 🎯 Landingpage live

- Beschreibung: Das Ziel: Seite und Kampagne laufen im Soft-Launch (Zeitplan: 01.–15.12.), danach anpassen und ab 01.01.2027 den Produktstart nutzen. Meta ab Monat 2 ausbauen.
- Voraussetzungen: A7, B7, E3, C8, D9, F6, G5 (jeweils der letzte Schritt jedes Zweigs)
  - `golive` · Go-live am · Datum · **Pflicht**
  - `kpi` · Erste Kennzahlen / Erkenntnisse · Langtext
- Hintergrundinfos:
  - Phase 3: Soft-Launch mit kleinem Budget.
  - Phase 4: Anzeigen und Seite nach ersten Daten anpassen.
  - Phase 5 (ab 01.01.2027): Budget nach Ergebnis anheben, ggf. Meta ausbauen.

### Abhängigkeitsübersicht (Kurzform)

| Schritt | wartet auf |
|---|---|
| A1 | – |
| A2 | A1 |
| A3 | A2 |
| A4 | A3 |
| A5 | A4 |
| A6 | A5 |
| A7 | A6 |
| B1 | – |
| B2 | B1 |
| B3 | B2 |
| B4 | B3 |
| B5 | B4 |
| B6 | B5 |
| B7 | B6 |
| E1 | B2 |
| E2 | E1 |
| E3 | E2 |
| C1 | A4 |
| C2 | C1 |
| C3 | C2 |
| C4 | C3, D4 |
| C5 | C4 |
| C6 | C5 |
| C7 | C6, A3, B7, E3 |
| C8 | C7 |
| D1 | A5 |
| D2 | D1 |
| D3 | D2 |
| D4 | D3 |
| D5 | D4 |
| D6 | D5, B7 |
| D7 | D6, C6 |
| D8 | D7 |
| D9 | D8 |
| F1 | A7 |
| F2 | F1 |
| F3 | F2 |
| F4 | F3, B1 |
| F5 | F4 |
| F6 | F5, C8, D9 |
| G1 | – |
| G2 | G1 |
| G3 | G2, A6 |
| G4 | G3, D3 |
| G5 | G4, D8 |
| Z | A7, B7, E3, C8, D9, F6, G5 |

Anzahl Schritte: 46 (45 + Ziel Z).

## 4. Technik der App (Frontend)

### 4.1 Dateien im Repo (`/home/user/landingpage-quest`, Branch `main`)
| Datei | Inhalt |
|---|---|
| `index.html` | die ganze App: CSS, HTML, JS inline; Inhalt der Schritte (`BR`, `RAW`, `CENTER`), Modell, Karte (SVG 2000×2000, Pan/Zoom/Pinch per Pointer-Events), Panel, Figuren, Sync, Anwesenheit, PWA-Skript, Update-Prüfung |
| `sw.js` | Service Worker, Cache `lpq-shell-v2`; Navigation netzwerk-first mit `cache:'no-store'`, Offline-Fallback auf gecachtes `index.html`; fremde Ursprünge (Supabase) werden nicht angefasst |
| `manifest.webmanifest` | Name „Landingpage Quest“, Kurzname „LP Quest“, `start_url ./`, standalone, Farben #0c0a1f / #13102e |
| `icons/` | `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` |
| `robots.txt` (Disallow: /), `.nojekyll` | vorhanden |
| `docs/PROJEKT_WISSEN_FUER_KI.md` | diese Datei |

### 4.2 Wichtige Betriebsregeln
- **Bei jedem Release `<meta name="app-build" content="…">` hochzählen.** Aktueller Wert zum Zeitpunkt dieser Datei: `2026-11-12.9`. Die App vergleicht ihn alle 60 s und bei Sichtbarkeitswechsel/Online mit einem `fetch(...,{cache:'no-store'})` der Seite und zeigt das Banner „Neue Version verfügbar / Jetzt neu laden“. Grund: GitHub Pages sendet `Cache-Control: max-age=600`. Die Version steht auch im Popover (Chip „X online“): „App-Version …“.
- Zwei Betriebsarten: lokal (Standard, Speicher `landingpage-quest-v1` im Browser) und **online/gemeinsam**, wenn `window.QUEST_CONFIG` gesetzt ist (so ist die veröffentlichte Seite; Speicherschlüssel `landingpage-quest-online-v1`). Die `QUEST_CONFIG` (Supabase-URL + öffentlicher „publishable“ Schlüssel) steht im Quelltext von `index.html`; der Schlüssel ist öffentlich vorgesehen, die Daten schützt RLS plus Zugangscode.
- Export/Import in der App: „⬇ MD“ (`kampagne-ergebnisse.md`, lesbare Zusammenfassung), „⬇ JSON“ (`kampagne-fortschritt.json`, maschinenlesbar), „⬆ Laden“ (JSON importieren), „↺“ (alles zurücksetzen). Auf dem Handy hinter dem „⋯“-Knopf. **Das ist der einfachste Weg, den Spielstand zu sichern.**
- Spielstand-Form (`S`): `{v:1, updatedAt, pos, nodes:{<id>:{done:bool, doneAt:ts, v:{<feldkey>:wert}, notes:string}}}`. Mehrfachauswahl-Felder sind Arrays von Optionstexten, Häkchen sind Booleans.

### 4.3 Handy-Anpassungen (alles geprüft mit Playwright: iPhone SE, Pixel 7, iPhone 14 Pro Max, iPad Mini, hoch und quer)
- Kompakter zweizeiliger Kopfbereich; Export-Knöpfe hinter „⋯“ (`#btnMore`), Abstandshalter `.br`; „Weiter“ als Kurzbeschriftung unter 400 px.
- Eingabefelder 16 px (verhindert iOS-Zoom), Touch-Ziele mindestens 44 px, Tap-Toleranz zum nächsten Knoten ca. 26 px.
- Panel mit `dvh` und Safe-Area-Abstand; Querformat: Seitenleiste unter dem Kopf (`--topH` per ResizeObserver); `viewOrigin()` zentriert auf den sichtbaren Bereich über dem Panel.
- Anmeldemaske scrollbar (`overflow-y:auto`, `margin:auto`), kompakte Variante bei kleiner Höhe.
- Fehlerfälle: Serverausfall zeigt „⚠ Keine Verbindung – Änderungen werden nachgeholt“, die Seite bleibt bedienbar, Änderungen werden nach Wiederverbindung gesendet (live getestet).

### 4.4 PWA
Manifest und Icons laden (HTTP 200), Service Worker registriert (Scope `/landingpage-quest/`), Offline-Start funktioniert, Chrome-Installierbarkeitsprüfung ohne Fehler, Installieren-Knopf (`beforeinstallprompt`), „Offline“-Plakette. Auf iPhone: Safari → Teilen → „Zum Home-Bildschirm“.

## 5. Online-Modus, Backend, Anwesenheit, Figuren

### 5.1 Supabase
- Projekt `landingpage-quest`, Ref/ID `wdyruhpekbxpmcqvalut`, Region eu-central-1, URL `https://wdyruhpekbxpmcqvalut.supabase.co`, angelegt 2026-11-12. Organisation `zopwfkglueqpyxjtywru`. Weitere Projekte in der Organisation: `frosch-app` (nicht verwandt, ebenfalls pausiert) und `life-in-sync` (nicht verwandt, aktiv).
- Alle Tabellen sind per RLS gesperrt; Zugriff **nur** über `SECURITY DEFINER`-Funktionen, die zuerst `quest_auth(p_code)` aufrufen. Zugangscode als bcrypt-Hash in `quest_config.code_hash`; Fehlversuche je IP in `quest_attempts`; nach 10 Fehlversuchen in 10 Minuten 10 Minuten Sperre.
- Aufruf der App: `POST {url}/rest/v1/rpc/<funktion>` mit Header `apikey` und `Authorization: Bearer <publishable key>`.

### 5.2 Funktionen (Stand der letzten Prüfung vom Chat, Datenbank war damals erreichbar)
| Funktion | Zweck |
|---|---|
| `quest_login(p_code)` | Code prüfen, Zustand laden. Falscher Code → HTTP 200 mit Fehlertext „Zugangscode falsch oder geändert.“ |
| `quest_get(p_code, p_since)` | Änderungen seit Zeitstempel holen (Polling-Schleife) |
| `quest_put_node(p_code, p_node, p_patch, p_who)` | Schritt-Daten schreiben (Patch-Merge, Autor wird gemerkt) |
| `quest_put_meta(...)` | Metadaten (früher Position `pos`; wird nicht mehr genutzt) |
| `quest_change_code(...)` | Code ändern |
| `quest_auth(p_code)` | interne Prüfung inkl. Fehlversuchszähler |
| `quest_presence(p_code, p_client, p_name, p_node default null, p_leave default false, p_fig default null)` | Anwesenheit melden und Liste der Online-Personen zurückgeben; für `anon`/`authenticated` freigegeben |
| `quest_presence_do(p_client, p_name, p_node, p_leave, p_fig default null)` | interne Arbeitsfunktion, **keine** Ausführungsrechte für anon/authenticated |

Tabelle `quest_presence(client_id pk, name, node, seen_at, fig)`: `fig` wird nur gespeichert, wenn `'a'`, `'h'` oder `'w'`, sonst null. Online = zuletzt gesehen vor höchstens 25 s; Zeilen älter als 1 h werden gelöscht. Leerer Name → „Gast“; zu kurze Client-ID → Fehler. Externe Prüfung mit dem öffentlichen Schlüssel: Tabellenlesen → 401, interne Funktion → 401, falscher Code → `{"ok":false,"error":"unauthorized"}`.

Hinweis: Migrationen über das Supabase-Werkzeug der KI liefen in ein Zeitlimit (Rückfrage unbeantwortet); der Nutzer führte das SQL selbst im SQL-Editor aus. Falls neue Migrationen nötig sind: SQL ausgeben und den Nutzer bitten, es zu ersetzen (nicht doppelt auszuführen).

### 5.3 Zugang
- Es gibt **einen gemeinsamen Zugangscode** (Format `XXXX-XXXX-XXXX-XXXX-XXXX`). Der Name beim Anmelden ist nur ein freies Etikett (max. 30 Zeichen).
- Der Code steht **nicht** in dieser Datei. Der Nutzer hat ihn. Er wurde ursprünglich in der früheren Sitzung „Bubble Mindmap Checkliste“ ausgegeben. Die KI darf den Code weder aus der Datenbank herausholen noch raten noch für Tests verwenden.

### 5.4 Anwesenheit (live sehen, wer spielt)
- Heartbeat alle 8 s, solange die Seite sichtbar ist; Änderungen der Auswahl werden entprellt (`markSel` → `schedulePres`); beim Verstecken/Verlassen „leave“ (fetch keepalive).
- Oben auf der Karte Chip „N online“; Popover listet Namen mit „bei: <Schritt>“ oder „schaut sich um“, Tippen springt zum Schritt, dort auch „Deine Figur“-Auswahl und App-Version.
- Eigene Position `S.pos` ist **nur lokal**. Der gemeinsame Meta-Wert `pos` wird weder geschrieben noch angewendet. Fremde Figuren stehen dort, wo die anderen laut Anwesenheit gerade sind (`p_node = S.pos`), nebeneinander verteilt über Plätze (Slot 0 rechts vom Knoten, 1 links, 2 weiter rechts, …).

### 5.5 Figuren
| Kennung | Figurname | Aussehen | Sprite |
|---|---|---|---|
| `a` | **Valentino** | Figur im Anzug (Standard) | `SPRITE.s` |
| `h` | **Sandro** | Figur im Hemd, blonde Haare (#e8c862) | `SPRITE.h` |
| `w` | **Jay** | brünette Frau, smaragdgrünes Kleid (#0b6e50 / #10916a), goldener Gürtel, dunkelgrüne Schuhe | `SPRITE.w` |

- Gesichter frontal und symmetrisch; Cyberpunk-Punkte am Kopf wurden komplett entfernt. Gehanimation über `.bob/.leg/.arm`.
- Wahl wird in `localStorage 'lpq-fig'` gespeichert (Standard `'a'`), Client-ID in `localStorage 'lpq-client'`. Auswahl auf der Anmeldemaske (`#gFig`) und im Popover.
- Ring und Namensschild in einer Personenfarbe (Farbton aus dem Namen abgeleitet, `hueOf`).
- Code-Ankerpunkte: `FIGS`, `SPRITE`, `parties[]`, `meP`, `mkParty`, `setPartyFig`, `setPartyLook`, `pickSlot`/`nodePos`, `moveParty`/`walk`/`teleport`, `syncOtherParties`, `figPickHTML`, `setMyFig`.

## 6. Arbeitsablauf für Änderungen (Git/Deploy)
- Arbeitsbranch: `claude/zealous-ride-11h0gc`. Veröffentlicht wird über PR + Squash-Merge nach `main` (GitHub Pages, Quelle `main`). **PRs nur auf Wunsch des Nutzers.**
- Nach jedem Squash-Merge hält der Remote-Branch noch die alte Vorgeschichte. Force-Push wird vom Sandbox-Prüfer verweigert, daher: `git merge -s ours origin/claude/zealous-ride-11h0gc`, dann normaler Push, dann PR + Squash-Merge, danach warten, bis Pages identischen Inhalt ausliefert.
- Zuletzt gemergt: PR #7 (Figurnamen), Commit `1f2b44c079a9268de6ddf1ab30ccd8955f717621`.
- Test-/Sandbox-Hinweise: Pages und Supabase sind aus der Sandbox nur über die Allowlist der Umgebung „landingpage-quest“ (`env_01QqXhgU5V3Pb6Q7fmSB919M`, Hosts `valiklemic.github.io`, `wdyruhpekbxpmcqvalut.supabase.co`) erreichbar. Playwright-Livetests brauchen `chromium.launch({proxy:{server:process.env.HTTPS_PROXY}})` und `ignoreHTTPSErrors:true`. Ein Shell-`sleep` ist blockiert, stattdessen `node -e "setTimeout(()=>{},10000)"`. Die früheren Testskripte lagen nur im Scratchpad und sind nicht im Repo erhalten.
- Beim Wechsel des Containers gehen alles Ungepushte und Dateien außerhalb des Repos verloren; nur Gepushtes bleibt.

## 7. Geprüft / nicht geprüft
**Geprüft (automatisiert, bestanden):** PWA lokal und live; Live-`index.html` und `sw.js` byte-gleich mit `main`; Anmeldevertrag gegen echtes Backend (nur mit falschem Code); Handy-Layouts auf fünf Geräteprofilen ohne horizontalen Überlauf und ohne Konsolenfehler; kompletter Spielablauf (Anmelden, Weiter, Tippen, Pflichtfelder füllen, Abschließen, Sync, „⋯“-Menü, Zoom); Ausfall und Nachsenden; Anwesenheit mit 2–3 simulierten Personen; Figuren bewegen sich nicht durch fremde Aktionen (0 `put_meta pos`-Aufrufe); Figurwahl wird gesendet, bei anderen angezeigt und gespeichert; Update-Banner; Datenbank: RLS an, keine direkten Rechte für anon/authenticated, Funktionslogik mit Testzeilen (danach gelöscht, 0 Zeilen übrig).
**Nicht prüfbar durch die KI:** echtes Gerät (Installation, Safe-Areas), Login mit echtem Code, echte Mehrpersonen-Nutzung. Der Nutzer wurde gebeten, das selbst zu prüfen. Rückmeldung zu „Figuren bewegen sich mit“ nach dem Update steht aus.

## 8. Aktuelles Risiko: Supabase-Projekt pausiert (entdeckt 2026-12-15)
- `list_projects` zeigt `landingpage-quest` mit Status **INACTIVE**; SQL und Tabellenabfrage scheitern mit „Database is possibly not accessible at the moment“.
- Folge: Die veröffentlichte Online-Version kann sich nicht anmelden/synchronisieren, bis das Projekt wiederhergestellt ist. Lokale Browserkopien des Spielstands (`landingpage-quest-online-v1`, plus Basis `landingpage-quest-online-base-v1`) liegen weiter auf den Geräten, die zuvor genutzt wurden.
- **Spielstand-Sicherung:** Der gemeinsame Spielstand ist in der Datenbank. Er ist in dieser Datei **nicht** enthalten, weil die Datenbank nicht erreichbar war. Nächste Schritte: (1) Nutzer bestätigt Wiederherstellung des Projekts (Supabase-Dashboard „Restore project“ oder `restore_project`-Werkzeug); (2) danach Spielstand lesen (Tabellen nur lesen, **`quest_config` nie auslesen**) bzw. in der App „⬇ JSON“ und „⬇ MD“ ausführen; (3) Ergebnis als Abschnitt 10 hier ergänzen.
- Hinweis: Gratis-Projekte werden bei Inaktivität pausiert und lassen sich eine begrenzte Zeit wiederherstellen. Zeitrahmen im Dashboard prüfen. Eine regelmäßige Aktivität/ein Upgrade verhindert erneutes Pausieren.

## 9. Regeln für KI-Assistenten in diesem Projekt (aus dem Chat)
1. Antworten auf Deutsch.
2. Zugangscode nie aus der Datenbank holen, nie raten, nie für Tests nutzen, nicht in Dateien/Commits/Logs schreiben.
3. Blockierte Aktionen (Force-Push, Credential-Zugriff) nicht umgehen; den dokumentierten Ausweg (`merge -s ours`) nutzen oder den Nutzer fragen.
4. PRs/Merges nur auf Wunsch. Bei jeder Auslieferung `app-build` erhöhen.
5. Persönliche Daten des Nutzers nicht an externe Dienste senden.
6. Datenbank-Änderungen: vorher bestehende Struktur prüfen; SQL dem Nutzer zum Ersetzen geben, falls das Werkzeug blockiert; danach nur lesend verifizieren.
7. Nichts als „fertig“ melden, was nicht auf Gerät/mit echtem Code geprüft werden konnte: klar benennen, was geprüft ist und was nicht.

## 10. Spielstand (Fortschritt der 46 Schritte)
**Noch nicht erfasst.** Siehe Abschnitt 8. Sobald das Projekt wiederhergestellt ist, hier Tabelle ergänzen: Schritt-ID · erledigt (ja/nein) · Zeitpunkt · ausgefüllte Felder · Notizen.

[Startseite](index.md) · [Technischer Entwurf](event-manager.md) · 13. Dezember 2026

# Was der Spielkern für den Event Manager schon liefert

**Zuerst die Chronik zuverlässig machen, dann einen Heimfall vom Todesfall bis zur Übergabe verfolgen.** Dieser erste Versuch braucht weder eine neue Spielregel noch eine neue Datenbank. Er zeigt, ob wir einen politischen Vorgang über mehrere Tage hinweg erkennen, ohne selbst in die Erbfolge einzugreifen.

Geprüft wurde der lokale Entwicklungsstand einschliesslich laufender Änderungen. Das ist eine statische Codeprüfung. Die folgenden Tests und Änderungen sind Vorschläge. Es gab keine Laufzeitmessung und keine Änderung am Spiel.

## 1. Die Chronik kann neue Meldungen übersehen

Die Chronik behält die letzten 500 Einträge der ganzen Welt. Beim 501. Eintrag fällt der älteste heraus. Die Anzeige für ungelesene Ereignisse prüft, ob die Liste gewachsen ist. Bei 500 bleibt ihre Länge gleich. Dadurch kann eine neue Meldung zum eigenen Land in der Chronik stehen, ohne dass der Zähler steigt. Der Fehler betrifft die Benachrichtigung. Der neue Eintrag wird weiterhin gespeichert.

**Vorschlag.** Jede Meldung erhält innerhalb der Partie eine fortlaufende Nummer. Der Lesestand bezeichnet die zuletzt gesehene Nummer. Gehen zwischen zwei Abrufen mehr Meldungen ein als in die Liste passen, muss die Anzeige eine Lücke erkennen können. Ein exakter Zähler für ältere ungelesene Meldungen zum eigenen Land erfordert dann zusätzliche Daten.

**Prüffall.** Chronik mit 500 fremden Meldungen füllen, Ereignisseite schliessen und einen eigenen Friedensschluss auslösen. Der Zähler muss um eins steigen, nach dem Lesen verschwinden und bei erneuter Anzeige desselben Spielstands bei null bleiben.

## 2. Wo Beobachtungen entstehen

Die Wirtschaft rechnet am ersten Tag jedes Monats ab. Der tägliche Ablauf verarbeitet unter anderem militärische und politische Änderungen. Am Quartalsende laufen die Szenarioregeln vor der Auswertung von Todesfällen und Erbfolge. Eine Regel an dieser Stelle sieht die anschliessende Erbfolge noch nicht.

Der vorhandene Szenariokatalog ist im geprüften Stand leer. Die Auswertung kann selbst Besitz ändern und Verträge auslösen. Ein Beobachter an dieser Stelle würde tägliche Zwischenstände verpassen und zwei verschiedene Aufgaben vermischen.

| Fall | Was der Kern schon festhält | Was dem Beobachter fehlt |
| --- | --- | --- |
| Erbfolge | Tod, Prüfung lebender Erben, möglicher Thronanspruch, vorgemerkter Heimfall und spätere Übergabe | Eindeutiger Bezug zwischen Person, betroffenem Amt, rechtlichem Grund und tatsächlichem Empfänger |
| Krieg | Kriegserklärung, Schlacht, Friedensschluss je Reichspaar, Besitzwechsel und Waffenruhe | Zusammengehörigkeit der Einträge bei mehreren Parteien, getrennten Friedensschlüssen und späteren Kriegen derselben Gegner |
| Versorgung | Pro Markt bis zu 24 Monatspaare aus fehlender Nahrung und Bedarf, auch im Spielstand | Beginn und Ende eines anhaltenden Mangels, verlässliche Unterscheidung möglicher Ursachen |

### Erbfolge als erster Versuch

Die Nachfolgeprüfung kann ein Lehen für eine Nebenlinie, den Lehnsherrn oder einen anderen Empfänger vormerken. Vor der Ausführung werden unter anderem Krieg, vorhandene Provinzen und Besetzung erneut geprüft. Ein vorgemerkter Übergang kann deshalb ausbleiben.

Heute entstehen bei der Ausführung Meldungen für die einzelnen Provinzen und den Heimfall. Derselbe Meldungstyp für Provinzwechsel wird auch bei Friedensbedingungen benutzt. Aus einer solchen Zeile allein lässt sich keine militärische Eroberung ableiten. Ebenso ist der tatsächliche Empfänger nicht zwingend der bisherige Lehnsherr.

Der erste Versuch soll Todesfall, Nachfolgeprüfung und Vollzug verbinden. Der Todeseintrag enthält derzeit Reich, Titel und Namen. Die Personenkennung muss erhalten bleiben, solange sie bei der Todesfeststellung noch bekannt ist. Bei mehreren Ämtern derselben Person muss der Beobachter die betroffenen Ämter ermitteln können. Eine erfolgreiche Übergabe darf erst nach ihrem Vollzug erscheinen.

**Gegenprobe.** Bei gleichen Ausgangsdaten einmal die Übergabe zulassen und einmal eine Besetzung vor der Ausführung einfügen. Nur der erste Lauf darf eine vollzogene Übergabe zeigen. Zusätzlich eine lebende erbberechtigte Person und eine bevorzugte Nebenlinie prüfen. Vergleichen, ob die Besitzstände mit und ohne Beobachter gleich sind.

### Krieg und Frieden

Ein Friedensvertrag zwischen mehreren Parteien kann mehrere paarweise Friedensmeldungen erzeugen. Beim Beenden werden Besetzungen und Schlachtwertungen bereinigt. Relevante Zusammenhänge deshalb vor der Bereinigung erfassen und nach erfolgreichem Abschluss gemeinsam bestätigen. Ein Vertragskennzeichen verbindet die betroffenen Reichspaare. Ein eigener Schlüssel je Kriegsbeginn trennt spätere Kriege derselben Gegner.

**Gegenprobe.** A und B kämpfen gegen C. Nur B schliesst Frieden mit C. Der Bericht darf den Krieg von A gegen C nicht beenden. Bei einem späteren neuen Krieg von B gegen C müssen alte Schlachtergebnisse beim ersten Krieg bleiben.

### Versorgung

Nach den Marktverkäufen ist bekannt, welcher Teil des Bedarfs ungedeckt blieb. Das vorhandene Zeitfenster reicht für eine erste Auswertung. Für mehrere Monate lässt sich die Summe der Fehlmengen durch die Summe des Bedarfs teilen. Bei Gesamtbedarf null gibt es keine aussagekräftige Quote. Die Monatsfolge bleibt wichtig, damit eine einmalige Spitze von anhaltender Unterversorgung unterscheidbar bleibt.

Die Quote allein erklärt weder die Ursache noch die Zahl hungernder Personen. Der geprüfte Quartalsablauf übergibt für den Einfluss von Hunger auf Herrschertode ausdrücklich keine Krisen. Aus einer zeitlichen Nähe zwischen Mangel und Tod darf daher kein solcher Zusammenhang entstehen.

**Gegenprobe.** Einen einzelnen schlechten Monat, mehrere Monate mit Defizit und eine Erholung vergleichen. Für einen fortdauernden Mangel soll eine Meldung aktualisiert werden. Schwellen für Beginn und Entwarnung erst nach Sichtung normaler Marktverläufe festlegen. Keine pauschale Meldung über eine Hungersnot beim ersten Defizit.

## 3. Entwurf für Bevy und SQLite

1. **Fakten sammeln.** Zunächst genügt ein kleiner Puffer im bestehenden Ablauf. Er erhält bestätigte Änderungen mit Spieltag, stabilen fachlichen Kennungen, Art und belegtem Auslöser. Vorgemerkte und vollzogene Änderungen getrennt führen. Bei paralleler Berechnung die Ergebnisse vor der Nummerierung in eine feste Reihenfolge bringen.
2. **Betroffene Fälle aktualisieren.** Nach Abschluss der jeweiligen Berechnung nur die betroffenen Ämter, Reichspaare oder Märkte prüfen. Das muss innerhalb längerer Zeitfortschritte geschehen, damit eine Krise, die zwischen zwei Bildschirmaktualisierungen beginnt und endet, erhalten bleibt.
3. **Speichern.** Der Kern schreibt den Zustand als JSON in SQLite. Zwischen Monatswechseln können Tage im Arbeitsspeicher bleiben. Für den ersten Versuch offene Fälle, letzte Nummer und wenige Belege mit dem bestehenden Zustand sichern. Bei fehlgeschlagener Speicherung darf kein separat gespeicherter Verlauf vorauseilen. Für alte Spielstände Startwerte festlegen und keine fehlende Vorgeschichte erfinden.
4. **Langzeitarchiv erst nach Messung.** Ein unbegrenzt wachsender Verlauf im JSON würde bei jeder Speicherung erneut geschrieben. Falls die Grösse relevant wird, abgeschlossene Fakten in einer eigenen SQLite-Tabelle derselben Transaktion ablegen. Nach Fall und Spieltag abrufen. Die Oberfläche erhält nur die benötigte Seite. Kein zusätzlicher Graphserver.
5. **Historische Quellen zuletzt zuordnen.** Erst nach Klärung von Rolle, Anlass und Zeitpunkt nach passenden Dokumenten suchen. Fehlt ein Beleg, bleibt die sachliche Meldung. Der Beobachter würfelt nicht, verändert keine Besitzrechte und löst keinen zusätzlichen Friedensschluss aus.

## 4. Reihenfolge und Nachweis

| Schritt | Woran wir Erfolg erkennen |
| --- | --- |
| 1. Meldungsnummer und Lesestand | Eigene Meldungen bleiben auch nach dem 500. Eintrag erkennbar. Ein erneuter Abruf zählt nichts doppelt. |
| 2. Heimfall beobachten | Tod, Vormerkung und Vollzug bleiben über einen Monatswechsel und erneutes Laden verbunden. Kein Vollzug bei gescheiterter Prüfung. |
| 3. Friedensschlüsse zuordnen | Ein Vertrag kann mehrere Reichspaare umfassen. Ein Separatfrieden lässt die übrigen Kriege offen. |
| 4. Marktverläufe auswerten | Einmaliger Ausschlag, anhaltender Mangel und Erholung bleiben unterscheidbar. |
| 5. Laufzeit und Quellen prüfen | Vergleich mit dem unveränderten Kern und einer vollständigen Auswertung derselben Regeln. Erst danach über Archivtabellen und aufwendigere Suche entscheiden. |

Für jeden Schritt dieselbe Partie tageweise und in grösseren Schritten laufen lassen, jeweils mit und ohne Neuladen. Weltzustand, Reihenfolge der Fakten und offene Fälle vergleichen. Bei einer absichtlich abgewiesenen Speicherung dürfen weder doppelte noch verwaiste Einträge entstehen. Auf demselben Android-Gerät Laufzeit pro Monat, langsame Quartalswechsel, Spitzenspeicher, Grösse des Spielstands und der Antwort an Godot messen. Derzeit liegen keine Messwerte für den Entwurf vor.

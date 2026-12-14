[← Startseite](index.md)

# Heraldik und Wappenbuch

**Stand vom 14. Dezember 2026.** Die Entwicklung ist pausiert. Die nächste Prüfung verbindet zwei Fragen. Darf ein Haus nach einem Erbfall jedes Feld seines Wappens noch führen? Kann man die Änderung auch auf der Karte erkennen?

## Wie sich ein Wappen verändert

Am 1. Januar 1400 beginnt die Partie mit den recherchierten Zuordnungen. Ein später belegtes Zeichen kann im Archiv stehen. Sein Belegdatum löst in der Partie keinen Wechsel aus. Für historische und neu gegründete Häuser gelten dieselben Regeln.

Ein Beispiel für die Prüfung ist eine Person, die zwei Reiche regiert und eines wieder verliert. Für jedes Feld muss sich nachvollziehen lassen, ob es aus der Familie, einem Amt oder dem Besitz eines Titels stammt. Ein unabhängig geerbtes Recht bleibt beim Titelverlust bestehen. Eine Heirat oder ein zusätzlicher Titel allein genügt für eine Vierung, also die Aufteilung in vier Felder, noch nicht.

Das Wappenbuch dient dazu, die Herkunft eines Zeichens mit den Ereignissen der Partie abzugleichen. Bei einer Eroberung sind das historische Zeichen des Orts und das Zeichen des neuen Herrschers getrennt zu betrachten.

## Was zum Spielbeginn erfasst ist

Die Zahlen geben die Zuordnungen in der geprüften Arbeitsfassung wieder. Sie enthalten auch Rekonstruktionen und hypothetische Ansätze. Die Provinzzahlen hängen vom damaligen Kartenstand ab.

| Bereich | Stand zum Spielbeginn | Einordnung |
| --- | ---: | --- |
| Reiche | 489 von 610 | 212 Gebietszeichen, 248 Träger oder Amt, 29 Stammzeichen |
| Häuser | 277 von 637 | Eigenes Startmodell. Weitere 30 nur im Archiv, 25 nur mit Stammzeichen, 9 mit Einzelbeleg, 296 ohne eigenen Nachweis |
| Städte | 137 von 4’405 | 5 weitere erst später belegt |
| Landschaften | 24 | 78 von 3’463 Provinzen im damaligen Kartenstand zugeordnet |
| Gründungstraditionen | 61 von 217 Kulturen | 57 westlich, 1 Mon, 2 lineare Siegeltraditionen, 1 Geschlechterwappen |
| Bistümer | 47 von 53 | Gebiets- oder Amtszeichen, davon 11 mit Amtszeichen |
| Hochstifte | 42 von 47 | Territoriales Zeichen |
| Klöster | 15 von 7’400 | Eigenes Zeichen am Start, 5 zusätzliche Archivverknüpfungen |

Bei den **121 Reichen ohne Startzeichen** ergab das Inventar 79 offene Fälle,
17 reine Archivbelege, 18 spätere Belege, 3 spätere Einzelbelege der Familie,
2 unsichere Datierungen und 2 Forschungshinweise.

## Was bisher geprüft wurde

In einer Weltpartie von 1400 bis 1405 wurden 344 Gründungen im Archiv und 70 Übergänge beobachtet. In drei Fällen wurde ein früherer Erbweg wieder aufgenommen. Navigation und Wiederladen funktionierten in diesem Lauf. Fünf Spieljahre reichen für die Beurteilung komplexer Nebenlinien nicht aus.

Vor den letzten Änderungen bestanden 67 Rust-Tests zur Heraldik und 152 Godot-Prüfskripte. Nach der Zusammenführung wurden Katalog und Karte erneut geprüft. Der vollständige Testlauf steht noch aus. Im Vergleich kleiner Symbole liessen sich die Bilder pixelweise unterscheiden. Wie gut Menschen sie im Spiel erkennen, bleibt offen. Das angestrebte gestalterische Niveau von Crusader Kings III ist noch nicht belegt.

## So geht es weiter

1. **Erbfolge nachstellen.** Eine Personalunion mit anschliessendem Titelverlust von beiden Reichen aus verfolgen. Spielstand, Tag, Person, Haus und Amt festhalten. Die Herkunft jedes Feldes vor und nach dem Laden vergleichen. Anschliessend vorverstorbene Eltern, Nebenlinien, erloschene Linien und erneuten Erwerb prüfen.
2. **Dieselben Zeichen ansehen.** Karte, Wappenbuch, Diplomatie, Personen- und Provinzansicht vergleichen. Schild, Banner und Flagge bei 20, 24 und 40 Pixeln auf abgeschnittene Figuren, lesbare Beizeichen und ausreichenden Kontrast prüfen.
3. **Gründungen über Generationen verfolgen.** Prüfen, ob örtliche Vorbilder zur Herkunft passen und das Zeichen bei späterer Wanderung stabil bleibt. Fehlende kulturelle Traditionen anhand belegter Beispiele ergänzen.
4. **Ortszeichen recherchieren.** Mit Ljubljana, Maribor, Triest und Wiener Neustadt beginnen. Das Landeswappen allein belegt kein Stadtwappen. Quelle, zeitliche Gültigkeit und Unsicherheiten pro Zuordnung dokumentieren.
5. **Auf einem Mittelklasse-Android-Gerät messen.** Bildzeiten beim Schwenken und Zoomen, Speicherbedarf und wiederholtes Laden nach Herrscherwechseln erfassen. Diese Messung fehlt bisher.

Die technische Übergabe im Spielprojekt steht in `docs/heraldik.md`. Sie enthält den Code-Einstieg, die Prüfbefehle und den Bezugspunkt `9e7f831b`.

Siehe auch [Welt im Jahr 1400](welt-1400.md), [Historische Quellen](originale.md) und [Technische Bestandsaufnahme](event-audit.md).

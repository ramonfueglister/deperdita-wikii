[Startseite](index.md) · [Ereignisse und Entscheidungen](ereignisse.md) · Technischer Entwurf vom 13. Dezember 2026

# Event Manager – Architektur und Funktionsweise

**Der Event Manager beobachtet die Spielwelt.** Wer ein Amt besetzt, einen Vertrag bricht oder eine Wahl anerkennt, entscheiden die Beteiligten nach den Regeln der Simulation. Der Event Manager erkennt, welche Veränderungen zusammengehören, wählt passende historische Quellen aus und zeigt dem Spieler, wo er eingreifen kann.

Die folgende Architektur ist ein Vorschlag. Ihre Leistung auf Android und der Nutzen der Quellenauswahl im Spiel sind noch offen.

## Der Testfall · Stirbt ein Papst, endet dann das Schisma?

Am 1. Januar 1400 stehen sich die Anhänger von Bonifaz IX. in Rom und Benedikt XIII. in Avignon gegenüber. Als Bonifaz 1404 stirbt, bleibt die römische Partei bestehen. Sie erhält mit Innozenz VII. einen Nachfolger. 1409 führt der Einigungsversuch in Pisa sogar zu einer dritten Linie. [Historisches Lexikon der Schweiz](https://hls-dhs-dss.ch/de/articles/017156/2009-02-23/)

Eine Regel, die nur die amtierenden Päpste zählt, würde beim ersten Todesfall fälschlich Entwarnung geben. Deshalb trennen wir Person, Amt, Anspruch und Anerkennung. Auch eine Gruppe, die eine Neuwahl betreibt, kann während der Vakanz politisch handlungsfähig bleiben.

| Was in der Simulation passiert | Was der Event Manager festhält |
| --- | --- |
| Die Partie beginnt 1400. | Der Streit besteht bereits. Seine belegte Vorgeschichte gehört zum Ausgangszustand. |
| Ein Amtsinhaber stirbt. | Seine Amtszeit endet. Der Konflikt bleibt unter derselben Kennung offen, solange seine Partei die Nachfolge weiter betreibt. |
| Seine Anhänger wählen einen Nachfolger. | Die neue Person tritt zur bestehenden Linie. Die Chronik verknüpft Tod, Wahl und Anerkennung. |
| Eine Versammlung wählt einen weiteren Kandidaten. | Erst die Reaktionen der Beteiligten zeigen, ob eine Einigung gelingt oder eine zusätzliche Partei entsteht. |
| Die Parteien erkennen eine gemeinsame Nachfolge an und verfolgen keine rivalisierende Nachfolge mehr. | Der Streit endet. Die Chronik nennt die entscheidenden Anerkennungen und Verzichtserklärungen. |

Pisa und Konstanz sind historische Vergleichsfälle. Kein bestimmtes Konzil, kein Austragungsort und kein Ende im Jahr 1417 sind vorgeschrieben. Offen bleibt, wann eine verbliebene Minderheit noch eine eigenständige Nachfolge durchsetzen kann. Ein einzelner fortbestehender Anspruch könnte auch nach dem Ende der Kirchenspaltung Bedeutung behalten.

## Wie die Teile zusammenarbeiten

| Teil | Aufgabe |
| --- | --- |
| Simulation | Berechnet Wahlen, Rechte, Verpflichtungen, Produktion und Versorgung. Hier wirken die Entscheidungen von Spieler und KI. |
| Event Bus | Meldet bestätigte Änderungen mit Zeitpunkt und beteiligten Personen, Orten oder Institutionen. |
| Historisches Gedächtnis | Hält fest, wer wen wann unterstützte, welches Recht galt und wodurch es entstand oder erlosch. |
| Mustererkennung | Prüft bei einer Änderung nur die betroffenen Regeln. Ein erkanntes Muster kann Teil eines grösseren Zusammenhangs sein. |
| Laufende Konflikte | Verknüpft neue Fakten mit dem bestehenden Fall und bewahrt dessen Identität über Personalwechsel und Spielstände hinweg. |
| Quellenauswahl | Prüft, welche Briefe, Urkunden oder Abbildungen zum konkreten Vorgang passen. |
| Relevanzfilter | Bündelt Meldungen für das eigene Land. Eine ausstehende Entscheidung bleibt bis zur Erledigung oder zum Ablauf sichtbar. |
| Chronik und Archiv | Zeigen Verlauf, Belege und fortbestehende Folgen. Eine gelesene oder ausgeblendete Meldung ändert keine Rechte. |

### Vom einzelnen Fakt zum Zusammenhang

Wenn Bern einen Bischof anerkennt, prüft der Event Manager den betroffenen Bischofssitz. Bei zwei konkurrierenden Ansprüchen auf dasselbe ausschliessliche Amt erkennt er einen Streit um die Besetzung. Erst wenn die Ansprüche nachweislich mit rivalisierenden kirchlichen Autoritäten verbunden sind, ordnet er den Streit auch dem Schisma zu. Für Bern kann die lokale Besetzung wichtiger sein als die übergeordnete Meldung.

Das ist mit *Story Sifting* gemeint. Dieselbe Regel für ein umstrittenes Amt kann auch bei einer Königswahl greifen. Ob eine Wahl gültig ist, ergibt sich aus der jeweiligen Wahlordnung. Ein eigener dramaturgischer Regisseur, geskriptete historische Abläufe und ein grafischer Event-Editor sind nicht vorgesehen.

### Was das Gedächtnis wissen muss

Eine Beziehung wie «Bern unterstützt Johann» besitzt einen Beginn, gegebenenfalls ein Ende und einen Beleg. Eine spätere Kehrtwende beendet die bisherige Beziehung. Sie bleibt für frühere Zeitpunkte abfragbar. So entsteht ein zeitlicher Graph, der sich zunächst mit den vorhandenen Mitteln in Rust, Bevy und SQLite abbilden lässt. Eine eigene Graphdatenbank ist vorerst nicht eingeplant.

Die zeitliche Reihenfolge allein beweist keine Ursache. Erhöht sich nach einer Missernte der Brotpreis, darf die Chronik die Ernte nur dann als Ursache nennen, wenn die Wirtschaftssimulation den Zusammenhang belegt. Ein Brief kann daneben die Vermutung eines Zeitgenossen wiedergeben.

## Welche Quelle erscheint?

1. Anlass, Institution, Rolle der Beteiligten, Region und Epoche grenzen die Auswahl ein. Auch die Nutzungsbedingungen der konkreten Fassung müssen passen.
2. Unter den geeigneten Quellen kann die inhaltliche Ähnlichkeit die Reihenfolge bestimmen. Dafür lassen sich Texte vorab erschliessen. Ein Sprachmodell im laufenden Spiel ist nicht vorgesehen.
3. Bei einer Anpassung von Ort oder Personen zeigt **ⓘ** das Original, den historischen Anlass, die Fundstelle und die Änderungen. Fehlt eine passende Vorlage, genügt eine kurze Tatsachenmeldung aus den Spieldaten.

Das [Dekret Haec sancta](https://sl.wikisource.org/wiki/Sacrosancta) passt, wenn eine Versammlung in der Frage der Kirchenspaltung ausdrücklich Autorität auch über den Papst beansprucht. Dass irgendwo ein Konzil tagt, reicht dafür nicht aus. [Weitere Beispiele im Archiv](archiv.md)

## Was vor einer Umsetzung zu prüfen ist

- **Korrektheit.** Dieselbe Ausgangslage einmal mit Neuwahl und einmal mit gemeinsam anerkanntem Nachfolger durchspielen. Nur im zweiten Fall darf der Streit enden. Auch nach Speichern und Laden in der Vakanz muss es derselbe Fall bleiben.
- **Vollständigkeit.** In Testläufen die gezielte Regelprüfung mit einer vollständigen Auswertung vergleichen. Beide müssen die gleichen Fälle finden, auch bei mehreren Änderungen am selben Tag.
- **Leistung.** Todesfälle und Wahlen direkt nach der Verarbeitung prüfen, Versorgungsentwicklungen nach der wirtschaftlichen Abrechnung. Auf Android Zeit pro Quartal, Lastspitzen, Speicherbedarf und Grösse langer Spielstände messen.
- **Quellenqualität.** Anhand historisch geprüfter Beispiele bewerten, wie oft das System Anlass und Perspektive trifft und wann es besser keine Quelle zeigt. Eine einfache Schlagwortsuche dient als Vergleich für die aufwendigere Ähnlichkeitssuche.

[Wissenschaftliche Grundlagen und Grenzen](forschung.md) · [Historische Originalquellen](originale.md)

[Technische Bestandsaufnahme zum Event Manager](event-audit.md) · Entwurf und Prüffälle

[Phase 3.1 · Historische Muster und Prüffälle](muster.md) · [Papers und historische Beispiele](forschung.md#historische-muster)

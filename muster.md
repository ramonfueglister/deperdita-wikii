[Startseite](index.md) · [Event Manager](event-manager.md) · Entwurf für Phase 3 vom 13. Dezember 2026

# Historische Muster erkennen

**Was kann die Chronik belegen?** Wenn eine Provinz nach 50 Jahren wieder zum selben Land gehört, kennen wir die Dauer und die Besitzerfolge. Ob das Land sie zurückerobert, geerbt, gekauft oder durch einen Vertrag zurückerhalten hat, ergibt sich erst aus dem Grund der Übergabe.

Ein historisches Beispiel liefert der [Lausanner Vertrag von 1564](https://hls-dhs-dss.ch/de/articles/024650/2009-03-17/). Savoyen gewann einen Teil seiner früheren Besitzungen auf dem Verhandlungsweg zurück. Eine Regel, die jeden Wechsel von A über B zurück zu A als Rückeroberung bezeichnet, würde gerade diesen Fall falsch erzählen.

## Was wir aus dem ersten Vorschlag ändern

| Erste Idee | Was sich beobachten lässt | Was offenbleibt |
| --- | --- | --- |
| Drei Kriege in 30 Jahren ergeben eine Rivalität | Wie oft zwei Parteien gegeneinander kämpfen, wie lange die Pausen dauern und welche Gebiete wiederholt betroffen sind | Ob derselbe Streit fortbesteht oder beide nur verschiedenen Bündnispartnern beistehen |
| Ein Land gewinnt eine Provinz zurück | Die vollständige Folge der bekannten Besitzer und die Dauer seit dem Verlust | Ob ein alter Anspruch fortbestand und auf welchem Weg das Land zurückkam |
| Mehrere Herrschertode bedeuten dynastischen Niedergang | Welche Personen gestorben sind und welche Ämter das Haus verloren oder behalten hat | Ob noch erbberechtigte Nebenlinien leben oder das Haus andernorts an Einfluss gewinnt |
| Gebietsverlust bedeutet Niedergang | Welche Gebiete, Einwohner und Einnahmen verloren gingen | Ob eine Teilung vereinbart war und wie sich das verbleibende Land entwickelt |
| Ein Todesfall löst eine Erbfolgekrise aus | Wer welchen Anspruch aufgrund dieses Todesfalls erhoben hat | Ob der Anspruch bestritten wird, anerkannt wird oder zu einem Krieg führt |

Drei Kriege in 30 Jahren sind ein möglicher Suchfilter. Für diese Grenze gibt es hier keinen historischen Beleg. Die Erkennung hält die tatsächlichen Zahlen fest. Erst bei der Auswahl der Meldungen entscheiden wir, was für den Spieler wichtig ist.

## Fünf Arten der Erkennung

| Verfahren | Frage an die Spielgeschichte | Beispiel |
| --- | --- | --- |
| Wiederholung | Wie oft und in welchen Abständen? | Neue Kriege desselben Reichspaars nach einem Friedensschluss |
| Abfolge | Was folgte worauf und welche Ursache ist belegt? | Tod, vollzogener Heimfall, Übergabe mehrerer Provinzen |
| Trend | Wie entwickelt sich eine Grösse über vergleichbare Zeiträume? | Anteil des ungedeckten Nahrungsbedarfs über mehrere Monate |
| Netzwerk | Welche Verbindung entsteht oder fällt weg? | Zwei Herrscher verlieren ihren letzten gemeinsamen lebenden Verwandten innerhalb der untersuchten Verwandtschaftsgrade |
| Strukturwandel | Verschieben sich die Anteile dauerhaft? | In einer Region arbeiten über längere Zeit mehr Menschen im Gewerbe und weniger in der Landwirtschaft |

Diese Verfahren lassen sich kombinieren. Bei einem Friedensschluss prüft der Event Manager zunächst die beteiligten Parteien und die übertragenen Provinzen. Damit lässt sich später feststellen, ob dasselbe Gebiet in mehreren Kriegen den Besitzer wechselte. Ob es jeweils der Kriegsgrund war, verlangt einen eigenen Beleg.

Die Erkennung löst weder einen weiteren Krieg noch einen Bonus aus. Änderungen der Welt kommen aus den Spielregeln und den Entscheidungen der Akteure. Der [technische Entwurf](event-manager.md) beschreibt die Trennung zwischen Simulation, Erkennung und Anzeige.

## Phase 3.1 · Reihenfolge der ersten Prüfungen

Die Reihenfolge ist ein Vorschlag. Die Tabelle beschreibt Prüffälle für eine spätere Umsetzung.

| Priorität | Muster | Benötigte Daten und Gegenprobe |
| ---: | --- | --- |
| 1 | Wiederholte Kriege | Beginn und Ende je Reichspaar. Eine weitere Schlacht im laufenden Krieg erhöht die Kriegszahl nicht. Die Beteiligung an einer Koalition gesondert ausweisen, soweit bekannt. |
| 2 | Rückkehr einer Provinz | Startbesitz und dauerhafte Übergaben. Auch A → B → C → A erkennen. Eine vorübergehende Besetzung genügt nicht. |
| 3 | Dauer des Friedens | Letztes belegtes Kriegsende bis zum nächsten Beginn oder bis heute. Ohne bekannten Beginn nur die beobachtete Mindestdauer nennen. Ein Waffenstillstand hat eine eigene Frist. |
| 4 | Mehrfacher Besitzerwechsel | Übergaben je Provinz zählen. Mehrere Meldungen desselben Vollzugs nur einmal werten. |
| 5 | Herrschertod mit Heimfall | Vom vollzogenen Heimfall zur Ursache und zu den betroffenen Provinzen. Eine Vormerkung, die wegen Besetzung entfällt, bleibt ohne Vollzug. |
| 6 | Herrschertod mit Thronanspruch | Den verknüpften Anspruch prüfen. Ein späterer Krieg mit demselben Nachbarn ist für sich kein Erbfolgekrieg. |
| 7 | Anhaltende Unterversorgung | Monatliche Fehlmenge und Bedarf pro Markt. Bei Bedarf null keine Quote bilden. Einzelne Ausschläge von aufeinanderfolgenden Defiziten trennen. |
| 8 | Erholung der Versorgung | Den Verlauf nach einem belegten Defizit beobachten. Ein guter Monat kann eine kurze Unterbrechung sein. Wegfall des Markts gesondert behandeln. |
| 9 | Erlöschen eines Herrscherhauses | Zunächst Daten zu lebenden Mitgliedern, Nebenlinien und regionalem Erbrecht prüfen. Der Verlust des letzten Amts belegt kein Aussterben. |
| 10 | Verlust einer dynastischen Verbindung | Verwandtschaft zu beiden Zeitpunkten rekonstruieren. Ein Todesfall kann eine Verbindung beenden, während andere fortbestehen. |

**Datenlücken.** In älteren Spielständen kann ein Teil der Vorgeschichte fehlen. Das Archiv kann verlorene Meldungen nicht rekonstruieren. Für Versorgung gibt es im Wirtschaftssystem ein Fenster von 24 Monaten. Aussagen über längere Trends benötigen weitere Daten. Bei den letzten beiden Mustern ist die Vollständigkeit der Familienbeziehungen noch zu klären.

**Test für alle Muster.** Dieselbe Partie in einzelnen Tagen, in längeren Schritten und mit erneutem Laden durchspielen. Eine vollständige Auswertung der verfügbaren Fakten muss dieselben Treffer liefern wie die laufende Prüfung. Jeder Treffer braucht Zeitraum, Beteiligte und die zugrunde liegenden Belege. Ändert man nur die Darstellung, muss die Spielwelt gleich bleiben.

## Weitere Kandidaten

Die Sammlung ist ein Arbeitsvorrat. Die [Literatur](forschung.md#historische-muster) untersucht einzelne Zusammenhänge in bestimmten Zeiten und Regionen. Für die übrigen Kandidaten fehlen teilweise noch Forschung, Spielregeln oder Daten.

| Bereich | Mögliche Beobachtungen |
| --- | --- |
| Krieg | Wiederkehrende Kriege, langer Frieden, Koalitionskrieg, Separatfrieden, erneuter Krieg nach Ablauf eines Waffenstillstands |
| Territorium | Rückgewinnung, Erbteilung, Wiedervereinigung, Exklavenbildung, Verlust des Kernlandes, territoriale Konzentration |
| Dynastien | Aussterben, Hauswechsel, Bildung einer Nebenlinie, Ausbreitung eines Hauses, Personalunion, Verlust einer Verwandtschaftsverbindung |
| Herrschaft | Regentschaft, Gegenkönigtum, Thronstreit, Herrscherwechsel, Zentralisierung, Verlagerung politischer Macht |
| Diplomatie | Bündniswechsel, dauerhafte Bündnisse, gemeinsame Gegner, diplomatische Isolation, Bündnisbruch |
| Lehenswesen | Heimfall, Neuverleihung, Verselbstständigung eines Vasallen, Wechsel des Lehnsherrn |
| Bevölkerung | Landflucht, Entvölkerung, Wiederbesiedlung, Urbanisierung, regionale Wanderung |
| Landwirtschaft | Aufeinanderfolgende Missernten, Vorratsabbau, Ernährungskrise, Erholung, Intensivierung der Landwirtschaft |
| Handel | Verlagerung von Handelswegen, Aufstieg einer Marktstadt, Importabhängigkeit, Annäherung regionaler Marktpreise |
| Produktion | Regionale Spezialisierung, Ersatz von Importen durch heimische Waren, Konzentration von Gewerbe, Industrialisierung |
| Finanzen | Wiederkehrende Verschuldung, Verpfändung, Einlösung eines Pfandes, Staatsbankrott, Abbau der Schuldenlast |
| Gesellschaft | Aufstieg des Bürgertums, Vermögenskonzentration, Streit um Privilegien, sozialer Aufstieg und Abstieg |
| Religion | Kirchenspaltung, konkurrierende Bischöfe, Reformbewegungen, Konfessionalisierung |
| Institutionen | Städtebünde, Autonomiebewegungen, Verfassungsänderungen, Entstehung parlamentarischer Institutionen |
| Wissen | Universitätsgründungen, Entstehung von Wissenszentren, Technologietransfer, Ausbreitung des Buchdrucks |

[Quellen und Forschungsgrenzen](forschung.md#historische-muster) · [Technische Bestandsaufnahme](event-audit.md)

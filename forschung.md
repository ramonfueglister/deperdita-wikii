[Startseite](index.md) · Recherche vom 13. Dezember 2026

# Geschichte und Entscheidungen in Strategiespielen

Welche Entscheidungen die Spieler tatsächlich beeinflussen können und welche sie als wichtig empfinden, sind zwei verschiedene Fragen. Für Deperdita wären beide zu prüfen. Die folgenden Arbeiten geben dafür Anhaltspunkte. Sie belegen keine interne Ereignissteuerung von Europa Universalis V oder Gilded Destiny.

## Wie viel Geschichte geben wir vor?

- [Rhett Loban, Europa Universalis IV and Deep Learning (2021)](https://doi.org/10.7202/1084837ar) untersucht das Spiel in der Erwachsenenbildung. Trotz alternativer Verläufe können grössere historische Zusammenhänge erkennbar bleiben. Für Deperdita wäre eine gute Frage nach einer Partie, warum sich eine bestimmte Stadt gegen ihren Landesherrn durchsetzen konnte.
- [Kirk M. Lundblade, Gods, Kings, and Historians (2024)](https://dl.digra.org/index.php/dl/article/download/2244/2241/2259) untersucht die Perspektiven in Crusader Kings III. Ein Brief kann zeigen, was ein Beteiligter damals wusste. Die Chronik kann später Zusammenhänge erklären, die ihm verborgen blieben.

## Wie kommen Geschichten zustande?

- [Kreminski und Wardrip-Fruin, Sketching a Map of the Storylets Design Space (2018)](https://mkremins.github.io/publications/Storylets_SketchingAMap.pdf) vergleichen einzeln einsetzbare Erzähleinheiten. Bei einem Erbstreit könnte ein Vermittler auftreten, sofern eine Person mit Beziehungen zu beiden Seiten verfügbar ist.
- [Kreminski, Wardrip-Fruin und Mateas, Toward Example-Driven Program Synthesis of Story Sifting Patterns (2020)](https://mkremins.github.io/publications/Synthesifter_INT2020.pdf) beschreiben, wie sich Suchmuster für Geschichten aus Beispielen ableiten lassen. Ein früherer Bürge tritt heute gegen den Erben auf. Der Rollenwechsel ist belegbar, das Motiv möglicherweise unbekannt.
- [Nelson, Ashmore und Mateas, Authoring an Interactive Narrative with Declarative Optimization-Based Drama Management (2006)](https://eis.ucsc.edu/papers/Nelson_Ashmore_Mateas_-_Authoring_DODM_-_AIIDE06.pdf) untersuchen gezielte Eingriffe zugunsten eines gewünschten Erzählverlaufs. Im Entwurf für Deperdita beschränken wir die Auswahl auf passende Meldungen und Szenen. Eine gelöste Krise darf gelöst bleiben.

## Wie prüfen wir die Wirkung einer Entscheidung?

[Cardona-Rivera und Kollegen, Foreseeing Meaningful Choices (2014)](https://cdn.aaai.org/ojs/12716/12716-52-16233-1-2-20201228.pdf) untersuchten 88 Personen in einem interaktiven Textabenteuer. Erkennbar unterschiedliche Folgesituationen stärkten das Gefühl, den Verlauf beeinflussen zu können. Ob sich das auf ein Strategiespiel überträgt, wäre zu testen.

Ein möglicher Versuch zum [Heimfall eines Lehens](ereignisse.md) verwendet zwei Fassungen derselben Entscheidung. Eine nennt nur die Handlungen, die andere zeigt zusätzlich, wer anschliessend die Einkünfte erhält und welche Ansprüche bestehen bleiben. Vor der Wahl fragen wir nach den erwarteten Folgen. Nach dem nächsten Laden prüfen wir, ob die Spieler den Streit noch erklären können. Davon getrennt vergleichen wir zwei Spielstände, die sich allein in dieser Entscheidung unterscheiden. So erkennen wir, ob die Erklärung unklar war oder ob beide Wege tatsächlich zum gleichen Ergebnis führten.

## Kann das Spiel solche Zusammenhänge laufend erkennen?

[Stories from the Bottom Up (FDG 2025)](https://eprints.soton.ac.uk/502632/2/3723498.3723809.pdf) untersucht, wie Regeln während einer Simulation Ereignisse zu grösseren Mustern verbinden können. Die Tests variieren unter anderem die Zahl der Akteure und die Kartengrösse. Das stützt das Verfahren. Wie gut es für die Welt von Deperdita auf einem Handy skaliert, bleibt zu messen.

[Narrative Gold Digging (FDG 2026)](https://www.lablablab.net/?p=778) untersuchte mit 24 Teilnehmenden sechs ausgewählte Geschichten. Die Studie fand keinen eindeutigen Vorteil der untersuchten Auswahl nach Überraschung und dramatischer Situation. Ob Spieler eine Meldung nützlich finden, müssen wir daher an konkreten Entscheidungen prüfen.

[Zum technischen Entwurf des Event Managers](event-manager.md)

## Historische Muster

Diese Arbeiten begründen Fragen für den [Musterkatalog](muster.md). Sie liefern keine universellen Schwellenwerte für die Welt ab 1400. Die Vorschläge zur Umsetzung in Deperdita sind unsere Ableitungen.

### Rivalitäten und Gebietswechsel

- Klein, Goertz und Diehl, [The New Rivalry Dataset: Procedures and Patterns](https://doi.org/10.1177/0022343306063935) (2006). Die Autoren erweitern die Bestimmung von Rivalitäten über die zeitliche Häufung von Konflikten hinaus. Die neuzeitliche Datengrundlage rechtfertigt keine feste Regel «drei Kriege in 30 Jahren» für mittelalterliche Herrschaften. Besser die Kriegsfolge, Streitgegenstände und Unterbrechungen getrennt festhalten.
- Scott F. Abramson, [The Economic Origins of the Territorial State](https://www.cambridge.org/core/journals/international-organization/article/div-classtitlethe-economic-origins-of-the-territorial-statediv/BAFAD6019A07EFA5219B247131839264) (2017). In Europa zwischen 1100 und 1790 konnten prosperierende Städte kleine eigenständige Herrschaften begünstigen. Gebiet, Wirtschaftskraft und politische Eigenständigkeit verdienen eigene Massstäbe.
- Als Einzelfall zeigt der [Lausanner Vertrag von 1564](https://hls-dhs-dss.ch/de/articles/024650/2009-03-17/), wie Savoyen Gebiete durch Verhandlungen zurückerhielt. Bei einem Besitzerwechsel unterscheiden wir Rückgabe, Rückeroberung, Erbschaft, Rückkauf, Pfandeinlösung und Wiedervereinigung nach Teilung, soweit die Überlieferung das zulässt.

### Erbfolge und Verwandtschaft

- Andrej Kokkonen und Anders Sundell, [Leader Succession and Civil War](https://doi.org/10.1177/0010414019852712) (2020). Für 28 europäische Staaten über rund 800 Jahre untersuchen sie das Bürgerkriegsrisiko beim Herrscherwechsel. Erbliche Nachfolgeregeln konnten es mindern. Im Spiel interessieren daher die geltende Ordnung, die Zahl berechtigter Personen und die Anerkennung des Ergebnisses.
- Seth G. Benzell und Kevin Cooke, [A Network of Thrones: Kinship and Conflict in Europe, 1495–1918](https://doi.org/10.1257/app.20180521) (2021). Die Autoren untersuchen, wie der Tod gemeinsamer Verwandter die Verbindungen zwischen Monarchen veränderte. Schwächere Verbindungen gingen mit häufigeren und längeren Kriegen einher. Das ist kein Beweis für das Motiv eines einzelnen Kriegs.
- Munis Faruqui, [Mughal Politics: Princes and Imperial State Formation](https://academic.oup.com/edited-volume/34708/chapter-abstract/371510964) (Buchkapitel). Eigene Haushalte und Bündnisse der Prinzen waren für die Herrschaftsbildung im Mogulreich bedeutsam. Eine offene Nachfolge allein als institutionelles Versagen zu werten, würde diese politische Ordnung verkennen.

### Versorgung, Handel und Produktion

- Bruce M. S. Campbell und Cormac Ó Gráda, [Harvest Shortfalls, Grain Prices, and Famines in Preindustrial England](https://doi.org/10.1017/S0022050711002178) (2011). Die englischen Ertragsreihen umfassen 1268–1480 und 1750–1850. Aufeinanderfolgende Ernteausfälle spielten bei besonders schweren Hungersnöten eine wichtige Rolle. Ernte, Vorräte, Preise und tatsächliche Unterversorgung separat prüfen. Eine Einfuhr kann den Mangel abwenden.
- Carol H. Shiue, [Local Granaries and Central Government Disaster Relief](https://doi.org/10.1017/S002205070400261X) (2004). In China im 18. und 19. Jahrhundert hatten Provinzen mit häufigerer zentraler Hilfe tendenziell geringere lokale Vorräte. Für eine vergleichbare Beobachtung brauchen wir Hilfslieferungen, Zuständigkeiten und Lagerbestände über längere Zeit.
- Réka Juhász, [Temporary Protection and Technology Adoption](https://doi.org/10.1257/aer.20151730) (2018). Während der napoleonischen Kriege bauten stärker vor britischer Konkurrenz geschützte Regionen des französischen Kaiserreichs ihre mechanisierte Baumwollspinnerei stärker aus. Für Deperdita wäre zu beobachten, ob nach einem Importausfall heimische Kapazität entsteht und über die Wiederöffnung des Handels hinaus bestehen bleibt.

### Kirchliche und weltliche Herrschaft

Anna Grzymala-Busse, [Tilly Goes to Church: The Religious and Medieval Roots of European State Fragmentation](https://www.cambridge.org/core/journals/american-political-science-review/article/tilly-goes-to-church-the-religious-and-medieval-roots-of-european-state-fragmentation/4EEE3598EF17E46DF0050C375C9FDD45) (2024). Die Studie untersucht den Einfluss päpstlicher Konflikte auf die territoriale Zersplitterung Europas. Für den [Schisma-Entwurf](event-manager.md) ist die Unterscheidung wichtig, ob sich nur kirchliche Gefolgschaft ändert oder auch weltliche Herrschaftsrechte verlagert werden.

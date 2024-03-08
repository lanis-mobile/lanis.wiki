Das Schulportal selber bietet keine direkte REST API, über die Daten einfach abgegriffen werden können. Stattdessen werden die HTML Dokumente heruntergeladen und deren Daten ausgelesen. Diesen Vorgang wird Parsing genannt.

### Regex vs. CSS selector & Browser like API's

Beim Parsen von HTML Dokumenten gibt es erstmal zwei grundlegende Ansätze.

**RegEx**


[Regex](https://en.wikipedia.org/wiki/Regular_expression) kann aus einem HTML String Informationen aufgrund ihrer Eigenschaften als String extrahieren oder testen. Gleichzeitig ist die [Regex](https://en.wikipedia.org/wiki/Regular_expression) Syntax für viele Entwickler (mich eingeschlossen) ein einziger Alptraum. ([RegEx Symbolbilder](https://www.reddit.com/r/ProgrammerHumor/search/?q=regex)) Das bedeutet nicht, dass RegEx per se schlecht ist. Tatsächlich kommen RegEx in der App relativ häufig vor.

Wenn es an das Parsen von komplexeren Datenstrukturen geht, dann ist RegEx jedoch schnell zu kompliziert bzw. zu unorganisiert. Stattdessen werden oft Parsing-Libraries wie [Beautiful Soup](https://pypi.org/project/beautifulsoup4/) oder [Dart's HTML](https://pub.dev/packages/html) verwendet, um Daten viel einfacher auszulesen.

- Pro's:
  - Mächtige und flexible Methode zum Analysieren von Texten.
  - Kann für einfache Muster schnell und **effizient** sein.
- Con's:
  - Schwierig zu lesen und zu verstehen, insbesondere für komplexe Muster.
  - Nicht spezifisch für HTML, daher kann es zu unerwarteten Ergebnissen führen.


**CSS selector & Browser like API's:**

CSS selektoren bieten eine einfachere und intuitivere Möglichkeit, HTML-Elemente zu selektieren und deren Inhalte zu extrahieren. Im Vergleich zu RegEx sind sie oft einfacher zu schreiben und zu lesen, besonders für Entwickler, die mit CSS und/oder JS vertraut sind. Browser-ähnliche APIs wie XPath und jQuery ermöglichen eine ähnliche Syntax und Funktionalität wie CSS-Selektoren, was die Arbeit mit HTML-Dokumenten weiter vereinfacht.
- Pro's:
  - Intuitive Syntax, besonders für Entwickler mit CSS-Kenntnissen.
  - Gut geeignet für das selektive Extrahieren von HTML-Elementen.
- Con's:
  - Kann an seine Grenzen stoßen, wenn es um komplexere Datenstrukturen geht.
  - Abhängig von der Struktur des HTML-Dokuments und kann daher bei Änderungen brüchig sein.


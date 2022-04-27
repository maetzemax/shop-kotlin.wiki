# Documentation

Der geschriebene Code sollte nach bestem Gewissen kommentiert werden, dabei sollte nicht übertrieben werden. Am besten sollten nur uneundeutige Vorgänge beschrieben werden, so kurz wie möglich. Bei den Hauptfunktionen sieht es etwas anders aus, dort soll die genaue Funktion dessen beschrieben werden, was die Verwendung an anderen Stellen erleichtert und nachvollziehbar macht. 

# Dokka und KDoc

Sind zwei von Kotlin angebotene Möglichkeiten eine Dokumentation generieren, dazu muss im Terminal folgender Befehl ausgeführt werden.

`./gradlew dokkaHtml dokkaHtmlMultiModule`

Ist der Build erfolgreich gewesen, werden die Daten hier (Projekt/build/dokka) automatisch generiert, du öffnen ist dann die index.html Datei, mit einem beliebigen Browser.

<img src="https://user-images.githubusercontent.com/73952287/162964650-a915b82d-82b3-496a-99a4-e1524e040dff.gif" width="300" height="600" />


# Übersicht

Dieses AddOn bietet ein paar Funktionen, welche innerhalb Citavis das Zusammenspiel von Wissenselementen und PDF-Dateien sowie die Weiterverwendung von Bearbeitungen an PDFs, welche außerhalb Citavis vorgenommen werden, erleichtern sollen. Insbesondere lassen sich externe PDF-Markierungen automatisch in Citavi-Annotationen und Wissenselemente mit Inhalt umwandeln, es lassen sich Wissenselemente als PDF-Markierungen mit Inhalt exportieren, und Annotationen und Wissenselemente lassen sich nachträglich verbinden. Weiterhin bietet das AddOn ein paar zusätzliche Sortierfunktionen an, inbsesondere werden Zitate nach Position innerhalb der PDF sortiert. Solange im Freitextfeld 8 die Anzahl der Spalten angegeben wird, funktioniert dies auch bei mehrspaltigem Text. 

Die Beschreibung nach verschiedenen Arbeitsphasen bietet einen Überblick über die Funktionen des AddOns.

* [1. Phase: Lesen einer PDF](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#1-phase-lesen-einer-pdf)
* [2. Phase: Markierungen als Zitate importieren](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#2-phase-markierungen-als-zitate-importieren)
    * [Optionen beim Import](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#optionen-beim-import)
* [3. Phase: Zitate und Wissenselemente sortieren und bearbeiten](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#3-phase-zitate-und-wissenselemente-sortieren-und-bearbeiten)
* [4. Phase: Zitate als PDF-Markierungen mit Textinhalt oder Bookmarks in die PDF re-exportieren](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#4-phase-zitate-als-pdf-markierungen-mit-textinhalt-oder-bookmarks-in-die-pdf-re-exportieren)
* [5. Phase: Zitate aus einem PDF-Dokument wiederherstellen](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#5-phase-zitate-aus-einem-pdf-dokument-wiederherstellen)
* [6. Phase: Die Arbeit am Dokument in Word](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#6-phase-die-arbeit-an-der-publikation-in-word)

Das AddOn ist in einem frühen Stadium. Ich habe dieses AddOn entwickelt, um mir meine Arbeit zu erleichtern. Beschränkungen gehen darauf zurück. Dieses AddOn ist nicht mit Projekten in der Citavi Cloud getestet worden. Pull Requests werden aber gerne entgegengenommen, sobald ich verstanden habe, wie GitHub funktioniert, und was ein Pull Request ist.

# Installation

Zur Installation des AddOns muss die Datei "[QuotationsToolbox.dll](https://github.com/Jay-Squared/QuotationsToolbox/releases/)" in den "AddOns"-Unterordner des Citavi-Programmverzeichnisses verschoben werden; im Regelfall lautet der Pfad dann "C:\Program Files (x86)\Citavi 6\AddOns\QuotationsToolbox.dll". Der Unterordner muss ggf. erstellt werden.

# Im Detail
Im Folgenden werden Funktionen des AddOns anhand der Arbeitsphasen, in welchen sie zum Einsatz kommen können, erläutert.

## 1. Phase: Lesen einer PDF

Citavi speichert standardmäßig alle Anhänge in einem eigenen Projektunterordner. Insbesondere bei großen Projekten möchte man manchmal aber die Möglichkeit haben, einzelne Anhänge selektiv in einen synchronisierten Clouddienst, wie etwa Dropbox, OneDrive, etc. zu verschieben. Der Befehl "Move local attachments of selected references to a different folder" im Titelmenü macht es möglich, die Anhänge von mehreren ausgewählten Titel auf einmal verschieben, ohne die Verknüpfung zwischen Datei und Citavi-Titel aufzuheben.

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Move%20attachments.png)

Durch das Verschieben lassen sich PDFs etwa bequem am Tablet lesen. PDFs mit Textebene lassen sich farbig markieren, so dass die Markierungen später automatisch in Zitate in Citavi umgewandelt werden können. Dabei bietet es sich an, für jede zukünftige Zitatart eine eigene Farbe zu verwenden. Wenn es kein direktes Zitat ist, also etwa ein Kommentar oder eine Zusammenfassung, sollte der Text des zukünftigen Wissenselements in das Textfeld der Markierung geschrieben werden. Wenn eine Markierung einer bestimmten Farbe später als Kommentar importiert wird, legt das AddOn gleichzeitig ein Wissenselement der Art "direktes Zitat" an, welches mit dem selben Text verknüpft wird, und als Inhalt den markierten Text erhält. Es ist also nicht notwendig – und auch nicht möglich – Kommentare als "Antwort" zum Text einer Markierung hinzuzufügen, wie dies etwa in Adobe Acrobat [möglich](https://helpx.adobe.com/at/acrobat/using/comments.html) ist, und diese Antworten als Wissenselement zu importieren.

Es bietet sich an, in der Lesephase am Tablet auch "andere" Annotationen, also etwa Pfeile, Unterstreichungen, etc. hinzuzufügen. Diese lassen sich zwar nicht als Zitate importieren, aber in Citavi mit der Funktion "Alle Annotationen anzeigen" von Hause aus anzeigen.

## 2. Phase: Markierungen als Zitate importieren

Nachdem die Lesephase abgeschlossen ist, kann die Datei über das Kontextmenü wieder in den Citavi-Ordner verschoben werden, muss aber nicht. Sodann lassen sich im Tool-Menü der PDF-Vorschau die PDF-Markierungen nach Zitatart getrennt importieren.

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Preview%20Menu.png)

Ein Klick auf den entsprechenden Befehl öffnet ein Fenster, in welchem die mit der entsprechenden Zitatart korrespondierende Farbe gewählt werden kann. Es können auch mehrere Farben für eine Zitatart benutzt worden sein, dann lassen sich mehrere Farben anwählen. Was ungünstig wäre, wäre wenn eine Farbe für mehrere Zitatarten stünde. Das AddOn kann Zitatarten leider nur anhand verschiedener Farben, nicht auf Grundlage einer inhaltlichen Auswertung, voneinander unterscheiden.

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Color%20Picker.png)

### Optionen beim Import

Das Farbauswahlfenster bietet noch weitere Optionen und zwar:

* [Redraw annotations](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#redraw-annotations)
* [Import empty annotations](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#import-empty-annotations)
* [Import highlight comment/text as core statement](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#import-highlight-commenttext-as-core-statement)

### Redraw annotations

Diese Option berechnet die Dimension der Markierung neu, indem es versucht, den rechten und linken Rand der Markierung zu begradigen (außer in der ersten und letzten markierten Zeile), Lücken in der Markierung zu schließen, und die Markierung so zu gestalten, dass innerhalb einer Gesamtmarkierung die Einzelmarkierung jeder Textzeile am Ende der Einzelmarkierung der vorherigen Zeile beginnt und am Anfang der nächsten endet. Das ist im Regelfall bei gescannten Dokumenten sinnvoll, weil der Im- und Export von Markierungen durch Citavi sonst dazu führen kann, dass die PDF-Markierungen später in anderen Readern “zerrissen” werden. Dieses Problem besteht unabhängig von der Verwendung des AddOns, dieses bietet nur eine Option an, das Problem zu umgehen.

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Ohne%20Redraw%20Annotations.png)

**_Exportierte Markierung ohne Neuberechnung der Annotation_**

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Mit%20Redraw%20Annotations.png)

**_Exportierte Markierung mit Neuberechnung der Annotation_**

### Import empty annotations

Diese Option bedeutet, dass Markierungen, welche im PDF-Reader nicht mit Text versehen wurden, in Citavi als Zitate importiert werden, denen Citavi als Text den in der PDF markierten Text zuweist. Das ist bei wörtlichen Zitaten sinnvoll, da man sonst im PDF-Reader den markierten Text stets als Text der Markierung übernehmen müsste. Einige wenige PDF-Reader, insbesondere [Adobe Acrobat](https://answers.acrobatusers.com/How-I-Copy-selected-text-Highlight-comment-pop-ups-box-Using-Acrobat-8-Reader-9-shared-review-q15510.aspx) (nicht aber Acrobat Reader) können den markierten Text automatisch als Text der Markierung übernehmen. Bei der Verwendung anderer PDF-Reader ist es sinnvoll, den Haken für wörtliche Zitate ausgewählt zu lassen, für die anderen Zitattypen aber nicht. So ist auch das Standardverhalten des AddOns. Zu beachten ist, dass das AddOn vorrangig immer den Text der Markierung importiert, selbst bei wörtlichen Zitaten und selbst wenn die Option "Import empty annotations" gewählt ist. So kann man etwa die meisten wörtlichen Zitatmarkierungen erst einmal leer lassen, aber bei einzelnen Markierungen schon den Text des zukünftigen Wissenselements in die Markierung schreiben, wenn geringfügige Änderungen am wörtlichen Zitat, etwa für eine Ellipse, etc., vorgenommen werden.

### Import highlight comment/text as core statement

Wenn ein Highlight Text enthält (ein PDF-Highlight kann Text enthalten, welcher vom markierten Text verschieden ist), so wird dieser Text, wenn die Option angewählt ist, als Kernaussage importiert, wohingegen der Haupttext des Wissenselements aus dem markierten Text besteht. So lassen sich bereits beim Lesen im Tablet die Kernaussagen bilden.

### Performanz

Der automatische Import, einmal angestoßen, dauert relativ lange. Als Anhaltspunkt dauert der Import von etwa 350 wörtlichen Zitaten aus einem 700-Seiten-Dokument auf einem 2015er Intel Core i5 über eine Minute. Selbst im besten Fall würde der Import Zeit dauern, aber neben der Zeit, welche zum Iterieren über jedes einzelne Element auf jeder Seite der PDF benötigt wird, ist ein weiterer Faktor, dass die beiden Optionen "Import empty annotations" und "Redraw annotions" jeweils ein eigenständiges Neuberechnen aller Annotationen erzwingen.

Für die Option "Redraw Annotations" sollte ersichtlich sein warum. 

Für die Option "Import Empty Annotations" liegt das an einem Bug in Citavi. Citavi kann von Haus den markierten Text von externen PDF-Markierungen nicht immer sinnvoll erkennen, weil es Zeile für Zeile der Markierung durchgeht, und dabei alle Zeichen, welche irgendwie in die Zeile reinragen, als Text der Zeile übernimmt. Das führt dazu, dass je nach Layout des Textes beim Umwandeln der externen PDF-Markierung in ein Wissenselement ziemlicher Unsinn dabei herauskommt. Dieses AddOn vermeidet das Problem, aber auf eine recht brutale Weise, indem es eine temporäre Markierung erstellt, welche Überlappungen so weit es geht versucht zu vermeiden. In meinen Tests funktioniert für einen links-nach-rechts, einspaltigen Text wesentlich besser als Citavis eigene Umwandlung von externen PDF-Markierungen, aber es ist auch rechenintensiver.

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Texterkennung.png)

_**Beispiel der fehlerhaften Umwandlung von externen PDF-Markierungen bei Nutzung der Citavi-internen Umwandlungsfunktion (oberes Wissenselement) und bei Nutzung des AddOns (unteres Wissenselement)**_

## 3. Phase: Zitate und Wissenselemente sortieren und bearbeiten

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Quotation%20Popup%20Menu%20Position.png)

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Quotation%20Popup%20Menu%20Comments.png)

![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Quotation%20Popup%20Menu%20Quick%20References.png)

Das AddOn ändert das Standardverhalten von Citavi in ein paar Aspekten. So wird im Reiter „Zitate, Kommentare…“ des Titels versucht, eine streng geometrische Sortierung der Wissenselemente zu erzwingen (welche auch per Strg+Shift+O herbeigeführt werden kann, wenn der Automatismus versagt). Des weiteren führt die Auswahl einer Annotation im Vorschaubereich oder im F11-Fenster dazu, dass das korrespondierende Wissenselement ausgewählt wird, und zwar sowohl in der Literatur- als auch in der Wissensverwaltung (in letzterer nur, wenn eine Kategorie aktiv ist)!

## 4. Phase: Zitate als PDF-Markierungen mit Textinhalt oder Bookmarks in die PDF re-exportieren

Das AddOn fügt dem Menü die Option hinzu, in allen in der Literaturverwaltung markierten Titeln die Markierungen in die PDF zu re-exportieren, sowie die Lesezeichen in der PDFs durch Lesezeichen, welche mit den roten Markierungen korrespondieren, zu ersetzen. Damit werden Markierungen und Lesezeichen in allen PDF-Readern sichtbar. Der Export der Markierungen exportiert auch den Text des Wissenselements mit. Das unterscheidet den Export des AddOns von der Citavi-eigenen Option. Vorhandene Annotationen werden allerdings aus der PDF gelöscht.

![Export der Zitate, Kommentare…](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/ExportQuotations.png)

## 5. Phase: Zitate aus einem PDF-Dokument wiederherstellen

Wenn in der 4. Phase die Wissenselemente als PDF-Markierungen in die PDF exportiert wurden, ist das Wiederherstellen der Zitate nur noch eine Frage des sinnvollen Wählens der Optionen beim Import: "Import empty annotations" und "Redraw annotations" müssen für jeden Zitattyp abgewählt werden.

Zu beachten ist, dass der Textinhalt von PDF-Markierungen keine Formatierung hat. Die Formatierung der Wissenselemente ginge in diesem Fall des Austauschs von Wissenselementen zwischen Projekten oder der Wiederherstellung von Wissenselementen aus der PDF also verloren. 

Mehrseitige Wissenselemente führen dazu, dass als Annotation nur die Markierung auf der ersten Seite des Zitats erscheint, die Teile auf den folgenden Seiten aber als "externe" Annotation, also Unterstreichung in der gleichen Farbe in Citavi angezeigt werden. Über den Befehl "Merge Annotations" im Tool-Menü des Vorschaubereichs lassen sich aber alle Annotationen, welche zusammengehören, wieder innerhalb des Wissenselements vereinigen. 

## 6. Phase: Die Arbeit an der Publikation in Word

Das AddOn fügt dem Filtertrichter in der Wissensorganisation einen weiteren Befehl hinzu: "By knowledge item IDs in clipboard" erwartet eine Liste von IDs in der Zwischenablage. Beim Klick auf den Filter zeigt die Wissensorganisation dann genau diese Wissenselemente mit diesen IDs an. Die IDs lassen sich in Word anhand eines [VBA-Makros](https://github.com/Jay-Squared/CitaviWordMacros/wiki#citavicopyknowledgeitemid) ermitteln. Somit kann man schnell von einem Nachweis mit Wissenselement in Word zum Wissenselement in Citavi wechseln, selbst wenn das Word-AddOn den Befehl "Wissenselement in Citavi öffnen" nicht anzeigt.

![Wissenselemente in der Wissensorganisation nach ID filtern](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/FilterByID.png)
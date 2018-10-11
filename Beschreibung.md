# Übersicht

Dieses AddOn bietet ein paar Funktionen, welches innerhalb Citavis das Zusammenspiel von Wissenselementen und PDF-Dateien, sowie die Weiterverwendung von Arbeit mit PDF-Dateien außerhalb Citavis, erleichtern soll. Insbesondere lassen sich externe PDF-Annotationen automatisch in Citavi-Annotationen und Wissenselemente umwandeln, es lassen sich Wissenselemente als PDF-Annotationen mit Inhalt exportieren, und Annotationen und Wissenselemente lassen sich nachträglich verbinden. Der Fokus liegt dabei derzeit auf direkten Zitaten und Kommentaren.

Das AddOn ist in einem frühen Stadium. Soweit ersichtlich funktioniert es relativ zuverlässig, wenn das Einsatzszenarion "ein Titel, ein PDF-Anhang, PDF-Anhang hat nur Highlights, keine andere Annotationen" lautet. In anderen Fällen kann es kommentarlos die Funktion verweigern, oder PDF-Annotationen, welche keine Highlights eines Textes sind, können verloren gehen. In dem Fall kann gerne ein Bug-Report als Issue übermittelt werden. Letztenendes ist das aber ein AddOn, welches ich entwickelt habe, um mir meine Arbeit zu erleichtern. Pull Requests werden aber gerne entgegengenommen, sobald ich verstanden habe, wie GitHub funktioniert.

# Installation

Zur Installation des AddOns muss die Datei "[QuotationsToolbox.dll](https://github.com/Jay-Squared/QuotationsToolbox/blob/master/QuotationsToolbox.dll)" in den "AddOns"-Unterordner des Citavi-Programmverzeichnisses verschoben werden; im Regelfall lautet der Pfad dann "C:\Program Files (x86)\Citavi 6\AddOns\QuotationsToolbox.dll". Der Unterordner muss ggf. erstellt werden.

# Im Detail
## Annotationen konvertieren im Titel-Menü
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Reference%20Menu.png)
### 1. Alle externen Annotationen in direkte Zitate umwandeln
### 2. Externe Annotationen in den ausgewählten Farbtönen mit Textinhalt als Kommentare importieren
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Comment%20Color%20Picker.png)
### 3. Wissenselemente und dazugehörige Citavi-Annotationen mit Textinhalt des Wissenselements in die PDF re-exportieren

## Zitate und verknüpfte Citavi-Annotationen im Zitate-Reiter der Literaturverwaltung bearbeiten
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Quotations%20Context%20Menu.png)

## Wissenselemente in der Wissensorganisation sortieren
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Knowledge%20Organiser.png)
### 1. Alle Wissenselemente innerhalb einer Kategorie nach Titel, innerhalb der Titel nach Position in der PDF sortieren
Der im Screenshot sichtbare Kreis verdeutlicht die pro Titel erzeugten Zwischenüberschriften.
### 2. Verknüpfte PDF im eigenen Fenster aufmachen
Für diejenigen, welche vergessen, dass dies auch mit Mausklick bei gedrückter Strg-Taste auf das Kettensymbol geht
### 3. Per Mausklick auf das verknüpfte Wissenselement springen (von Zitat zu Kommentar oder andersherum)
### 4. Nur die ausgewählten Wissenselemente nach Titel, innerhalb der Titel nach Position in der PDF
Diese Funktion erstellt keine Zwischenüberschriften.
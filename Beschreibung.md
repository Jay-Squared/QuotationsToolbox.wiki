# Übersicht

Dieses AddOn bietet ein paar Funktionen, welche innerhalb Citavis das Zusammenspiel von Wissenselementen und PDF-Dateien sowie die Weiterverwendung von Bearbeitungen an PDFs, welche außerhalb Citavis vorgenommen werden, erleichtern sollen. Insbesondere lassen sich externe PDF-Annotationen automatisch in Citavi-Annotationen und Wissenselemente mit Inhalt umwandeln, es lassen sich Wissenselemente als PDF-Annotationen mit Inhalt exportieren, und Annotationen und Wissenselemente lassen sich nachträglich verbinden. Der Fokus liegt dabei derzeit auf direkten Zitaten und Kommentaren.

Das AddOn ist in einem frühen Stadium. Soweit ersichtlich funktioniert es relativ zuverlässig, wenn das Einsatzszenario "ein Titel, ein PDF-Anhang, PDF-Anhang hat nur Highlights, keine andere Annotationen" lautet, und die PDF im Vorschaubereich, nicht im eigenen Fenster angezeigt wird. In anderen Fällen kann es kommentarlos die Funktion verweigern, oder PDF-Annotationen, welche keine Highlights eines Textes sind, können verloren gehen. In dem Fall kann gerne ein Bug-Report als Issue übermittelt werden. 

Ich habe dieses AddOn entwickelt, um mir meine Arbeit zu erleichtern. Die Beschränkungen gehen darauf zurück.

Pull Requests werden aber gerne entgegengenommen, sobald ich verstanden habe, wie GitHub funktioniert, und was ein Pull Request ist.

# Installation

Zur Installation des AddOns muss die Datei "[QuotationsToolbox.dll](https://github.com/Jay-Squared/QuotationsToolbox/releases/download/v0.1-alpha/QuotationsToolbox.dll)" in den "AddOns"-Unterordner des Citavi-Programmverzeichnisses verschoben werden; im Regelfall lautet der Pfad dann "C:\Program Files (x86)\Citavi 6\AddOns\QuotationsToolbox.dll". Der Unterordner muss ggf. erstellt werden.

# Im Detail
Im Folgenden werden die auf den Screenshots ersichtlichen und nummerierten Funktionen erläutert.

## Annotationen konvertieren im Titel-Menü
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Reference%20Menu.png)
### 1. Alle externen Annotationen in direkte Zitate umwandeln
Besser gucken, ob man nicht vorher auch 2. ausführen will. Sonst ist es zu spät.

### 2. Externe Annotationen in den ausgewählten Farbtönen mit Textinhalt als Kommentare importieren
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Comment%20Color%20Picker.png)

Dieser Befehl öffnet ein Auswahldialog, in der sich Farben auswählen lassen. Die angezeigten Farben sind die Farben der PDF-Markierungen in der PDF. Das Fenster ist nicht schön, funktioniert aber. Es sei dann, man hat zuviele verschiedene Farben benutzt. 

Nach Auswahl der Farben der zu bearbeitenden PDF-Markierungen erstellt der Befehl je einen Kommentar für jede PDF-Annotation, welche Textinhalt hat und in einer der ausgewählten Farben gehalten ist.  Wenn ein Kommentar zu der exakt gleichen Textauswahl bereits besteht wird der Textinhalt dieses Kommentars mit dem Textinhalt der PDF-Annotation überschrieben. Anders gesagt: Wissenselemente des Typs "Kommentar" in Citavi, welche mit einer Annotation in einer PDF verknüpft sind, lassen sich so in jedem PDF-Editor bearbeiten.

Beim Ausführen des Befehls wird, falls noch kein textbereichsäquivalenter Kommentar vorhanden war, zusätzlich ein direktes Zitat angelegt, welches mit dem gleichen Text verknüpft ist und als Inhalt den markierten Text erhält. Zitat und Kommentar werden ebenfalls miteinander verknüpft.

### 3. Wissenselemente und dazugehörige Citavi-Annotationen mit Textinhalt des Wissenselements in die PDF re-exportieren
Löscht alle vorhandenen PDF-Annotationen der Art "Markierung" (= Highlights) und eine zufällige Auswahl von PDF-Annotationen anderer Gattung (bspw. Freizeichnungsobjekte) – letzteres ist Bug, nicht Feature – und schreibt stattdessen neue PDF-Annotationen in die PDF, welche so aussehen wie die Citavi-Annotationen. Die neuen PDF-Annotationen erhalten den Text des Wissenselements als Inhalt. Bisher beschränkt sich der Export auf rote Elemente, direkte Zitate, und Kommentare. Dies wird aber bald ausgebaut. Wer diese Funktion nutzt, sollte den automatischen Export von Annotationen in Citavi ausschalten.

## Zitate und verknüpfte Citavi-Annotationen im Zitate-Reiter der Literaturverwaltung bearbeiten
Ein Rechtsklick auf ein Zitat in der Literaturverwaltung öffnet das Kontextmenü mit den zusätzlichen Befehlen.
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Quotations%20Context%20Menu.png)

### 1. Ausgewählte Wissenselemente nach verknüpfter Datei und Position innerhalb der PDF sortieren 
Sortiert vorrangig nach tatsächlicher Position, erst nachrangig nach Seitenbereich des Wissenselements.

### 2. Seitenzahl an Wissenselement aufgrund der Startseite des Titels und Seitenzahl in der PDF zuweisen
Wenn etwa ein Artikel auf S. 237 beginnt, und das Wissenselement mit einer Annotation auf S. 3 der PDF verknüpft ist, enthält es 239 als Seitenbereich.

### 3. Nummerierungsart und Seitenbereich des in der Position in der PDF vorherigen Wissenselements an das ausgewählte Wissenselement zuweisen
Das ergibt bspw. dann Sinn, wenn das Layout der PDF nicht mit dem Layout des Buches übereinstimmt (bspw. OUP eBooks) oder es Randnummern sind.

### 4. Fenster zur Eingabe eines Seitenbereichs öffnen und danach zur vorherigen Annotation springen
Das Öffnen eines Citavi-Zitats dauert gefühlte 0.5 Sekunden und man braucht die Maus. So viel Zeit hat heutzutage keiner. Dieser Befehl öffnet schnell ein kleines Fenster, in dem man eine Zahl eintippen kann, und springt danach auf das vorherige Wissenselement bzw. dessen Citavi-Annotation. So kann man blitzschnell mal eben 60 Zitate neu nummerieren, weil die alle nach Randnummern zitiert werden sollen. Das geht besonders fix, wenn man vorher im Freitextfeld 6 die gewünschte Nummerierungsart eingetragen und dann mit folgendem Makro die Nummerierungsart der ausgewählten Zitate auf Grundlage des Freitextfelds in einem Rutsch geändert hat.

```
using System;
using System.Linq;
using System.ComponentModel;
using System.Collections.Generic;
using System.Windows.Forms;

using SwissAcademic;
using SwissAcademic.Citavi;
using SwissAcademic.Citavi.Metadata;
using SwissAcademic.Citavi.Shell;
using SwissAcademic.Collections;

public static class CitaviMacro
{
	public static void Main()
	{	 
		List<KnowledgeItem> quotations = Program.ActiveProjectShell.PrimaryMainForm.GetSelectedQuotations();
		
		Reference reference = Program.ActiveProjectShell.PrimaryMainForm.GetSelectedReferences()[0];
		
		NumberingType numberingType = new NumberingType();
		bool ReplacePlaceRange = false;		
		
		switch(reference.CustomField6)
		{
			case "column":
				numberingType = NumberingType.Column;
				ReplacePlaceRange = true;
				break;
			case "margin":
				numberingType = NumberingType.Margin;
				ReplacePlaceRange = true;
				break;
			case "page":
				numberingType = NumberingType.Page;
				break;
		}
		
		foreach (KnowledgeItem quotation in quotations)
		{
			if (quotation.PageRange.NumberingType != numberingType)
			{
				quotation.PageRange = quotation.PageRange.Update(numberingType);
			}
		}		
	}
}
```

### 5. Kommentar mit selber Textstelle verknüpfen wie ein verknüpftes direktes Zitat
Wenn man aus einem Zitat heraus ein Kommentar erstellt, ist mysteriöserweise der Kommentar mit dem Zitat verknüpft, aber nicht mit der selben Textstelle in der PDF. Dieser Befehl holt das nach, so dass die Textstelle auch die Kommentarannotation erhält.

### 6. Ausgewählten Kommentar und Zitat verknüpfen
Genau ein Zitat, ein Kommentar auswählen. Dieser Befehl verknüpft die beiden miteinander. Dann kann man etwa 5. oder 8. ausführen.

### 7. Kommentar zu Zitat erstellen
Vermeidet die Situation, die 5. beseitigt. Der Kommentar wird direkt mit Zitat _und_ Text verknüpft.

### 8. Zwischen Zitat und verknüpftem Kommentar hin- und herspringen.

### 9. Text säubern.
Dieser Befehl liest eine Datei "CitaviReplacements.txt" im Ordner “%Userprofile%\Citavi 6” aus und führt Zeile für Zeile ein Suchen und Ersetzen nach regulären Ausdrücken durch. Das ist etwa sinnvoll, wenn man automatisch Fußnotenzeichen aus dem Text des Wissenselement durchführen will. Das geht bspw. so:

```
// Delete digits preceded by a punctuation mark (but only some), unless preceded by a digit (negative lookbehind) or followed by a punctuation character (negative lookahead)
(?<![0-9])([\.\,])([0-9]+)(?![\p{P}]);;$1

// Delete digits preceded by a punctuation mark – and whitespace– unless preceded by "fn", "n" or "p" (negative lookbehind) or followed by a punctuation character (negative lookahead)
(?<! p| n| fn)([\p{P}])([\s]+)([0-9]+)(?![\p{P}]);;$1$2
```

Syntax ist, dass jede Zeile mit // beginnend ignoriert wird, der Suchausdruck links, der Ersetzen-Ausdruck rechts von zwei Semikolons stehen sollte.

### 10. Kernaussage der markierten roten Elemente in englischer Überschriftenkapitalisierung schreiben
Wer die roten Highlights nutzt, um Überschriften im Text hervorzuheben, aber zuviel kriegt, wenn die Kapitalisierung im Original der englischen Sprache noch mehr Gewalt antut als der Hausstil des Guardians, der hat hieran seine Freude.

### 11. Ausgewählte Zitate in rote Elemente umwandeln
Wandelt das ausgewählte Zitat in ein rotes Element um, wobei der vollständige Text als Kernaussage übernommen wird. Das ist dann sinnvoll, wenn man die roten Elemente nur nutzt, um Überschriften zu highlighten.

### 12. Ausgewählte Zitate verbinden
Das ist insbesondere sinnvoll, wenn man vorher in einem Rutsch die PDF-Annotationen in direkte Zitate umgewandelt hat.

### 13. Zusammenfassung erstellen
Erstellt ein leeres Wissenselement der Art Zusammenfassung, welches mit dem selben Text wie die ausgewählten Zitate verbunden ist.

## Wissenselemente in der Wissensorganisation sortieren
Ein Rechtsklick auf eine Kategorie oder Wissenselemente zeigt das jeweilige Kontextmenü mit den zusätzlichen Befehlen. 
![](https://github.com/Jay-Squared/QuotationsToolbox/blob/assets/Knowledge%20Organiser.png)
### 1. Alle Wissenselemente innerhalb einer Kategorie nach Titel, innerhalb der Titel nach Position in der PDF sortieren
Der im Screenshot sichtbare Kreis verdeutlicht die pro Titel erzeugten Zwischenüberschriften.
### 2. Verknüpfte PDF im eigenen Fenster aufmachen
Für diejenigen, welche vergessen, dass dies auch mit Mausklick bei gedrückter Strg-Taste auf das Kettensymbol geht
### 3. Per Mausklick auf das verknüpfte Wissenselement springen (von Zitat zu Kommentar oder andersherum)
### 4. Nur die ausgewählten Wissenselemente nach Titel, innerhalb der Titel nach Position in der PDF
Diese Funktion erstellt keine Zwischenüberschriften.
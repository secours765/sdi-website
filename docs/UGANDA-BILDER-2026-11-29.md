# Uganda: zusätzliche Bilder der Entwicklungsgeschichte, 29.11.2026

Die Ergänzung und direkte Live-Veröffentlichung wurden ausdrücklich vom Auftraggeber freigegeben. Ausgangspunkt ist der Produktionsstand bf5ea9f.

| Jahresabschnitt | Originaldatei | Zusätzliche Webdatei | Bildunterschrift |
| --- | --- | --- | --- |
| 2013 | Mukono 2013 vorher.jpg | images/uganda-mukono-2013-vorher.webp | Mukono 2013 vor dem Umbau |
| 2014–2015 | Mukono 2015 nachher.jpg | images/uganda-mukono-2015-nachher.webp | Mukono 2015 nach dem Umbau |
| Berichtsstand 2026 | Prohpylaxe Unterricht.jpg | images/uganda-prophylaxeunterricht.webp | Prophylaxeunterricht |

Der abweichend geschriebene Originaldateiname „Prohpylaxe Unterricht.jpg“ wurde anhand des bereitgestellten Motivs zugeordnet. Die Zuordnung zum Abschnitt 2026 folgt dem Nutzerauftrag; daraus wird kein gesondert bestätigtes Aufnahmejahr abgeleitet.

## Pflege und Darstellung

Die bisherigen Ereignisse, Texte, Bilder und Bildunterschriften in `src/data/timeline.json` bleiben erhalten. `additionalImages` ergänzt Bilder direkt am zugehörigen Ereignis. Die Projektseitenvorlage stellt nur Einträge mit zusätzlichen Bildern als Bildgruppe dar. Alle anderen Ereignisse behalten ihre bisherige Darstellung.

Die Bildgruppen haben einheitliche 4:3-Rahmen: über 900 Pixel Bildschirmbreite zwei Spalten, darunter eine Spalte. `imageFit: "contain"` erhält das vollständige Hochformatmotiv von 2013. Die übrigen Bilder verwenden mittige, zur Rahmengröße passende Ausschnitte. Farben, Seitenstruktur und Galerien bleiben erhalten. Keine zusätzlichen sichtbaren Quellenangaben.

Die WebP-Dateien wurden mit Qualität 84 ohne Hochskalieren und ohne dauerhaften Zuschnitt erzeugt; EXIF/XMP/IPTC-Metadaten entfernt. Zusammen 319.714 Byte statt 572.637 Byte der Originale. Originale anhand von SHA-256 vor und nach der Verarbeitung unverändert bestätigt. Bildmaße und Herkunftsnachweise stehen in den bestehenden Bildkatalogen.

## Prüfung des freigegebenen Stands

- Inhaltsprüfung einschließlich Bildmetadaten, Dokumentprüfsummen, QR und Produktionsworkflow bestanden.
- Produktionsbuild für `https://www.secoursdentaire.de/` und Linkprüfung bestanden: 16 HTML-Seiten, 647 interne Ziele.
- Edge-Browserprüfung bei 320, 390, 768, 1024 und 1440 Pixeln bestanden: korrekte Jahreszuordnung, genau zwei Bilder pro betroffenem Abschnitt, exakte Bildunterschriften, gleiche Bildrahmen, passende Spaltenanordnung, sämtliche Bilder geladen, keine horizontalen Überläufe, keine JavaScript-Seitenfehler, axe-WCAG-A/AA-Prüfung ohne Verstöße.
- Screenshots aller drei ergänzten Abschnitte bei 390, 768 und 1440 Pixeln visuell geprüft.
- Alle bisherigen Chronologiedaten mit dem Ausgangscommit verglichen: unverändert. Sämtliche vorhandenen Uganda-Überschriften, Texte, Bilder und Bildunterschriften im Browser bestätigt.
- Haupttexte, Bildpfade/Alternativtexte und Links der 14 anderen Inhaltsseiten mit der bisherigen Live-Website abgeglichen: identisch. Keine Galerieänderungen.

Diese Ergebnisse dokumentieren die lokale Prüfung. Der zugehörige Pull Request und GitHub-Actions-Lauf dokumentieren die anschließende Übernahme nach `main`; die tatsächlich veröffentlichte Uganda-Seite ist danach gesondert zu kontrollieren.

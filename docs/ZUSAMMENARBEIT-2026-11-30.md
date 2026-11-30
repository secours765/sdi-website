# Zusammenarbeit und Organisationsname, 30.11.2026

Der Auftraggeber hat die folgenden Änderungen einschließlich direkter Veröffentlichung über `main` und GitHub Actions ausdrücklich freigegeben. Ausgangspunkt: Produktionscommit `d46f338`. Der bereits vorhandene lokale Dental-EMT-Entwurf wurde geprüft und im Rahmen dieses Auftrags vervollständigt.

## Inhalte und Pflegeorte

- Südsudan, Hintergrund: Die bestehende DKVB-Verlinkung zeigt nun „Deutschen Komitee zur Verhütung von Blindheit e.V. (DKVB)“, grammatikalisch eingebettet in den vorgegebenen Satz. Die Ziele `https://www.dkvb.org` und `https://www.stiftung-augenlicht.org` bleiben erhalten. Pflegeort: `src/pages/projekte/[slug].astro`.
- Startseite: „Unterstützung transparent machen“, „Zusammenarbeit fördern“ und „Wissen zugänglich machen“ sind Hauptüberschriften. Alle sieben Hauptüberschriften im Hauptinhalt nutzen dieselbe Klasse `home-section-heading` mit der bestehenden H2-Typografie. Die Spendenkomponente erhält diese Klasse nur auf der Startseite über die optionale Eigenschaft `headingClass`; andere Seiten behalten ihre Gestaltung.
- „Zusammenarbeit fördern“ ist genau einmal unmittelbar zwischen dem gesamten Pressebereich und dem Dokumentationsbereich eingebunden. Der Beschreibungstext entspricht dem Nutzerauftrag. Textlink und Logo führen zu `https://www.dental-emt.org` und öffnen einen neuen Tab mit `noopener noreferrer`.
- „Berichte und Presse“, Dokumenttitel, PDF-Dateien und Links bleiben unverändert. Das Aufklappfeld bleibt per Maus und Tastatur bedienbar.
- Pflegeort für den Startseitenabschnitt und dessen Gestaltung: `src/pages/index.astro`.

## Logo

Verwendetes Original: `Dental EMT.jpg`, 452 × 192 Pixel. Die im bisherigen Entwurf genannte PNG-Quelle wurde durch den tatsächlich verwendeten Dateinamen und seine SHA-256-Prüfsumme ersetzt. Veröffentlichung ausschließlich der daraus erzeugten `public/images/dental-emt.webp` (31.678 Byte), verlustfrei ohne EXIF/XMP/IPTC. Decodierte Bildpunkte einschließlich Farben sind identisch mit dem bereitgestellten JPEG; Seitenverhältnis und vollständiges Motiv bleiben erhalten. Originalprüfsumme vor und nach Verarbeitung identisch. Bildmaße und Herkunft werden in den bestehenden Bildkatalogen geführt.

## Durchgeführte lokale Prüfungen

- Inhaltsprüfung, Produktionsbuild für `https://www.secoursdentaire.de/` und Linkprüfung bestanden: 16 HTML-Seiten, 648 interne Ziele.
- Startseite und Südsudan bei 1440, 768 und 390 Pixeln in Edge geprüft: exakte Texte, gleiche berechnete Typografie aller sieben Startseiten-Hauptüberschriften, richtige Abschnittsreihenfolge, nur ein neuer Abschnitt, Logoformat und Linkziele korrekt, sämtliche Bilder geladen, keine horizontalen Überläufe oder JavaScript-Seitenfehler, axe-WCAG-A/AA-Prüfung ohne Verstöße.
- Desktop-, Tablet- und Smartphone-Screenshots erstellt; Gestaltung der geänderten Bereiche visuell kontrolliert.
- Pressebereich per Tastatur geöffnet; Dokumenttitel und Linkziele mit dem unveränderten Katalog verglichen. Presse-PDF per HTTP abgerufen, PDF-Dateityp und SHA-256 bestätigt.
- Alle drei externen Organisations-Websites mit HTTP 200 erreichbar.
- Texte, Bildpfade/Alternativtexte und Links aller 15 Inhaltsseiten gegen den sauberen Produktionsbuild verglichen. Ausschließlich der neue Startseitenbereich und der ausgeschriebene Organisationsname sind inhaltlich hinzugekommen.

Der Pull Request und der anschließende Pages-Lauf dokumentieren die Veröffentlichung. Die tatsächliche Live-Seite ist nach erfolgreichem Deployment erneut zu prüfen; die hier festgehaltenen lokalen Ergebnisse allein bestätigen keine Veröffentlichung.

## Nachfolgende Gestaltungskorrektur des Pressebereichs

Am 30.11.2026 ausdrücklich beauftragt und zur direkten Veröffentlichung freigegeben: Ausschließlich „Unterstützung transparent machen“ erhält die vorhandene kleine rote `eyebrow`-Typografie statt der großen Hauptüberschrift. Der gesamte Presseabschnitt nutzt `--light` (#f4f7f6), mit 40 Pixeln Innenabstand beziehungsweise 24/20 Pixeln auf schmalen Bildschirmen. Das Aufklappfeld „Berichte und Presse“ nutzt `--green` (#214f44) mit weißer Schrift, auch beim Darüberfahren. Pflegeort ausschließlich `src/pages/index.astro`.

Diese Korrektur ersetzt die vorherige Vorgabe einer großen Presseüberschrift. „Zusammenarbeit fördern“ und alle übrigen Bereiche behalten ihre Gestaltung. Dokumente, Links und Aufklappfunktion bleiben erhalten.

Prüfung dieses Änderungsstands: Inhaltsprüfung, Produktionsbuild und 648 interne Ziele bestanden. Edge-Browser- und Sichtprüfung bei 1440, 768 und 390 Pixeln für geöffnetes und geschlossenes Pressefeld; Tastatur- und Mausbedienung, Kontrast, Farben und Schriftgröße gegen die bestehenden Gestaltungselemente geprüft. Keine Überläufe, JavaScript-Seitenfehler oder axe-WCAG-A/AA-Verstöße. Tatsächlicher PDF-Download und PDF-Abruf einschließlich SHA-256 erfolgreich. Berechnete Gestaltung des vollständigen Zusammenarbeitsbereichs bei allen drei Breiten mit der bisherigen Live-Seite verglichen: unverändert. Texte, Bildpfade/Alternativtexte und Links aller 15 Inhaltsseiten gegen die bisherige Live-Website verglichen: identisch. Der Produktionslauf und die anschließende Live-Kontrolle gehören zum Veröffentlichungsabschluss.

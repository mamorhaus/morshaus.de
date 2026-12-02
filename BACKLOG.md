# Backlog und Website-Kritik

Stand: 24. November 2026. Grundlage ist die Live-Website: Hauptnavigation,
Startseite, Verteiler, Termine, Kontakt, Bestellliste und Rechtstexte sowie
stichprobenartig Produkt- und Empfehlungsseiten. Elf Seiten wurden zusätzlich
bei 375 px Breite geprüft. Es wurden keine Bestellungen versendet; dies ist
keine vollständige Barrierefreiheits-, Sicherheits- oder Rechtsprüfung.

## Gesamteindruck

Die ruhige Bildsprache, die einheitlichen Naturtöne und die persönlichen Texte
geben der Seite einen erkennbaren Charakter. Die Karten und der persönliche
Bestellweg passen gut zum Angebot. Die wichtigsten nächsten Schritte sind
verlässliche Inhalte, aktuelle Termine und eine klarere Orientierung.

## Priorität 1 – Vertrauen und Bestellbarkeit

- [ ] **Vergangene Termine aus der aktuellen Auswahl entfernen oder deutlich
  kennzeichnen.** Auf [Termine](https://morshaus.de/termine/) waren am
  Prüfungstag unter anderem Termine vom 13. August und 10. Oktober 2026 noch
  sichtbar und zur Bestellliste hinzufügbar. Zukünftige Termine bevorzugen;
  vergangene Termine gegebenenfalls in ein separates Archiv verschieben.
- [ ] **Platzhalterprodukte vervollständigen.** Auf
  [Kabusecha](https://morshaus.de/tee/kabusecha/) erscheinen noch „Kabusecha 1“
  und „Kabusecha 2“ mit kopierten Angaben. Sortentexte, Bilder, Eigenschaften,
  Mengen und Preise vor einer Freigabe je Produkt fachlich prüfen und ersetzen.
- [ ] **Verfügbarkeit in bestehenden Bestelllisten erneut prüfen.** Gesperrte
  Bogenschießen-Termine lassen sich nicht neu hinzufügen; bereits im Browser
  gespeicherte Einträge bleiben aber bestehen. Vor dem Erstellen der Nachricht
  veraltete Einträge erkennbar machen und eine sichere Aktualisierung anbieten,
  ohne Nutzerdaten stillschweigend zu löschen.
- [ ] **Rechtstexte und Datenschutz fachlich prüfen lassen.** Die
  [Datenschutzerklärung](https://morshaus.de/datenschutz/) formuliert sehr
  pauschal, dass keinerlei Daten erhoben würden; Hosting, Browser-Speicherung,
  Kontaktwege und gegebenenfalls weitere Dienste anhand der tatsächlichen
  Einrichtung prüfen. Auch AGB und Widerrufstexte fachlich gegenprüfen lassen.

## Priorität 2 – Orientierung und Inhalte

- [ ] **Fehlende Ziele auf dem Teeverteiler klären.** Auf
  [Tee](https://morshaus.de/tee/) haben „Hojicha“ und „Gewürz“ derzeit keinen
  Produktlink. Bei zukünftigen Angeboten einen klaren Hinweis ergänzen oder die
  Karten erst nach Fertigstellung verlinken; keine leeren Links vortäuschen.
- [ ] **Utensilien und Sets fertigstellen.** Auf dem
  [Verteiler](https://morshaus.de/utensilien-teaser/utensilien/) zeigen To-Go,
  Fairness, Regal, Tee To-Go und Gong Fu „Produktseite folgt“. Inhalte und
  Verfügbarkeit nach und nach ergänzen oder bewusst als Vorschau ausweisen.
- [ ] **Startseite schärfen.** Die Bildbereiche wirken stimmig, erklären mit
  kurzen Aussagen wie „Tee beziehen“ aber nur wenig. Ein kurzer Einstieg zu
  Angebot und Bestellweise sowie ein sichtbarer Weg zu Seminaren könnten neuen
  Besuchern helfen. Den persönlichen Charakter beibehalten.
- [ ] **Bestellweg verständlich halten.** Kontakt und Startseite sprechen vom
  „Shop“, während die [Bestellliste](https://morshaus.de/bestellliste/) eine
  persönliche Anfrage per Signal oder E-Mail vorbereitet. Einheitliche
  Formulierungen und ein früher Hinweis „unverbindliche Anfrage“ vermeiden
  falsche Erwartungen.
- [ ] **Texte redigieren.** Beispiele: „Austattung“ auf
  [Kontakt](https://morshaus.de/kontakt/) und „Zu weit oder als Gruppe“
  auf [Begegnung](https://morshaus.de/begegnung/). Rechtschreibung, Abstände
  und Bezeichnungen einmal seitenübergreifend prüfen.
- [ ] **Empfehlungsangaben bestätigen.** Bei der
  [Waage](https://morshaus.de/utensilien-teaser/waage/) das konkret abgebildete
  S2-Modell und dessen Messbereich mit dem Produkt abgleichen. Den
  Herstellernachweis aktuell halten.

## Priorität 3 – Barrierefreiheit und Technik

- [ ] **Seitentitel und Überschriften verbessern.** Die Startseite liefert
  derzeit einen leeren Browser-Titel und keine H1. Mehrere andere Seiten haben
  zwar eine für Screenreader vorhandene H1, auf Mobil aber keinen sichtbaren
  Seitentitel; insbesondere bei Unterseiten wie der Waage die Orientierung
  prüfen. Doppelte H1 auf mehreren Rechtstextseiten vereinheitlichen.
- [ ] **Logo-Link verständlich benennen.** Der Startseiten-Link im Header
  enthält ein Bild mit leerem Alternativtext und hat keinen eigenen Namen.
  Einen zugänglichen Namen wie „Morshaus – Startseite“ vergeben.
- [ ] **Mixed Content beseitigen.** Der Browser meldet auf den geprüften
  HTTPS-Seiten ein Headerbild mit HTTP-Adresse und stellt es automatisch auf
  HTTPS um. Medien- und Theme-Einstellungen auf HTTPS korrigieren.
- [ ] **Tastatur und Screenreader systematisch testen.** Navigation,
  Produktreiter, Lightbox, Karussells, Filter und Bestellliste mit Tastatur,
  Screenreader und reduzierter Bewegung durchgehen; Fokus, Beschriftungen,
  Kontraste und Fehlermeldungen prüfen.
- [ ] **Updates kontrolliert planen.** Die Live-Administration meldete
  sieben verfügbare Aktualisierungen. Zuerst Sicherung erstellen und
  Kompatibilität in einer Testumgebung prüfen, dann gezielt aktualisieren.
- [ ] **Automatische Regressionstests ergänzen.** Besonders Verfügbarkeit,
  Variantenwechsel, Bestellliste und responsive Karussells mit wenigen
  verlässlichen Browser- und Integrationstests absichern.

## Prüfung und Grenzen

- Alle Hauptseiten und geprüften Produkt-/Empfehlungslinks antworteten mit
  HTTP 200. Die beiden nicht verlinkten Teeziele für Hojicha und Gewürz
  antworteten bei direkter Prüfung mit 404.
- Bei 375 px wurde auf den elf geprüften Seiten kein horizontaler
  Seitenüberlauf festgestellt. Das ersetzt keine vollständige Geräteprüfung.
- Das Bogenschießen ist auf Live für neue Bestelllisteneinträge gesperrt;
  vorhandene Bestelllisten wurden nicht verändert.
- Keine Bewertung der tatsächlichen rechtlichen Konformität, Ladezeiten oder
  vollständigen Produktdaten ohne weitere Fach- und Funktionstests.

## Ältere lokale Änderungen – einzeln geprüft

Diese Änderungen bestanden bereits vor dem letzten Push und wurden nicht
verworfen oder veröffentlicht:

1. `README.txt`: Lokale Fassung entfernt Erläuterungen zu Zusatzreiter,
   Aufgüssen und einklappbaren Produkttexten.
2. `assets/css/front-page.css`: Entfernt eine Desktop-Verschiebung und
   Breitenanpassung der Startseitenbilder.
3. `assets/css/product.css`: Stellt ein älteres Produktlayout und eine ältere
   Lightbox-Darstellung wieder her; Stile für Textvorschau, Aufgüsse und
   Lightbox-Thumbnails fehlen lokal.
4. `assets/js/product.js`: Entfernt unter anderem die Logik für Textvorschau,
   Wissenswertes, Aufgüsse, Lightbox-Thumbnails und mobilen Halte-Zoom.
5. `page-product-utensil.php`: Entfernt die zugehörigen Template-Elemente für
   Zusatzreiter, Textvorschau und Lightbox-Thumbnails.
6. `page-sencha.php`: Enthält dieselben Rücknahmen für die Teeproduktseite.

Die vier produktbezogenen Dateien gehören funktional zusammen. Vor einer
Entscheidung über Übernahme oder Verwerfen gemeinsam mit dem Live-Stand prüfen;
ein unbeabsichtigter Push könnte bereits veröffentlichte Funktionen zurücknehmen.

MORSHAUS PILOT 0.1.1

Nur für LocalWP / Staging verwenden.

Installation:
1. ZIP unter Design > Themes > Theme hinzufügen > Theme hochladen installieren.
2. Theme „Morshaus Pilot“ aktivieren.
3. Unter Design > Menüs ein Menü der Position „Hauptnavigation“ zuweisen.
   Mobil zeigt die Navigation den aktiven Hauptmenüpunkt und nur die Hauptmenüpunkte.
   Mobil am Bestelllisten-Symbol und auf Desktop am Menüpunkt erscheint die
   Gesamtzahl der Produkte und Termine, wenn die Bestellliste nicht leer ist.
4. Das Theme liest Logo, Headerbild und die sieben Startseiten-Panel-IDs aus den bisherigen Twenty-Seventeen-Theme-Mods.

Auf Desktop erscheint das Teeblatt außer auf Produktseiten als dezentes Wasserzeichen im Inhaltsbereich.
Bei reduzierter Bewegung bleibt es möglichst in der Bildschirmmitte.

Seminartermine: Weise dem Termin die passende Veranstaltungskategorie zu, z. B.
„Am Tisch > Grundlagen“ oder „In Stille > Bogen/Zeremonie“. Die Themenauswahl
auf der Seminarseite filtert nach diesen Kategorien.
Unter „Veranstaltungen > Seminar-Verfügbarkeit“ lässt sich Bogenschießen
separat freigeben oder sperren; seine Termine können gesperrt nicht neu zur
Bestellliste hinzugefügt werden.
Die Rückmeldung zum Hinzufügen eines Termins erscheint neben dem
Bestelllisten-Button und blendet sich nach drei Sekunden aus.

Produkte: Die Sencha-Seite nutzt die vorhandenen Produktdaten und Medien aus
WordPress. Unter „Produkte“ können Ausführungen, Modelle, Mengen, Preise,
Extras und Texte bearbeitet werden. Die Produktübersicht zeigt Varianten nach
Ausführung, ohne Mengen und Preise. Geschmack und zusätzlicher Reiter stehen
im Tee-Editor nebeneinander. Ältere Tee-Ausführungen „Einfach“ und „Besonders“
werden als „Alltag“ und „Erlesen“ angezeigt. Ältere Zubereitungen im Feld
„Wissenswertes“ bleiben erhalten; entsprechend gekennzeichnete
Geschmacks- und Zubereitungsangaben stehen in ihren jeweiligen Reitern. Beschreibung und
Merkmale stehen bei Tee und Utensilien unter der Beschreibung oberhalb des
Bestellblocks; Tee hat zusätzlich einen Geschmacksreiter.
Zubereitung erscheint, wo sie relevant ist.
Die Piktogramme der Produktmerkmale entsprechen der Auswahl in der Verwaltung;
die Beschreibung wird vollständig angezeigt und nicht automatisch gekürzt.
Aktivierte Merkmal-Hinweise erscheinen als Tooltip am Info-Symbol. Bilder für
Dose, Klammer und Brandstempel lassen sich je Variante in der Produktverwaltung
unter „Extras“ auswählen; beim Anklicken erscheint das Bild in der Galerie,
nicht in der Extras-Auswahl.
Sind mehrere Produktfotos vorhanden, können sie bei Produkten ohne Varianten
und ohne angezeigte Variantenauswahl unter dem Hauptbild ausgewählt werden.
In der vergrößerten Bildansicht zeigt die Maus eine Lupe für Bilddetails.
Ab fünf Varianten zeigt die Auswahl unter dem Produktbild ein endloses Karussell.
Bei weniger Varianten wird das ausgewählte Thumbnail größer dargestellt.
Varianten können angeklickt sowie per Wischgeste oder Pfeiltasten gewählt werden.
Utensilien mit dem Shortcode [morshaus_produkt id="..."] erhalten die gemeinsame
Produktansicht mit Stückpreis und den im Produkt aktivierten Brandstempeln.
Teekarten verlinken auf die gleichnamigen Produkte: Sencha nutzt die vorhandene
Sencha-Seite, weitere Tees eine veröffentlichte Unterseite von „Tee“ mit der
Produkt-ID als Titelform und dem Shortcode [morshaus_produkt id="..."].
Die Verfügbarkeit der Teekarte gilt auch auf ihrer Produktseite.
Die Karten im Utensilienverteiler sind den vorhandenen Produktseiten zugeordnet;
für noch nicht angelegte Produkte steht dort „Produktseite folgt“.
Waage und Isolierkanne führen zu bearbeitbaren Empfehlungsseiten ohne Bestellung
und tragen auf dem Verteiler ein grünes Empfehlungsbanner.
Mobil lassen sich die Karten jeder Tee- und Utensilienkategorie seitlich wischen;
auf Desktop gleiten weitere Karten per Pfeil ins Bild; Punkte markieren die
Position. Bei reduzierter Bewegung erfolgt der Wechsel ohne Animation.

Bewusste Grenzen des Piloten:
- Keine Übernahme von styling.php oder landingpage.php.
- Sencha und die vorhandenen Utensilien sind die Produktseiten des Piloten;
  weitere Teeprodukte und fehlende Utensilien folgen.
- Normale Seiten besitzen ein neutrales Standardtemplate.
- Bei Problemen jederzeit wieder Twenty Seventeen Child aktivieren.

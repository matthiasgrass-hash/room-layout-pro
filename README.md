# SiteDoc – Planung & Projektdokumentation (Medizintechnik)

Einfaches Grundriss-Programm für den Browser, gemacht fürs iPad mit Apple Pencil.

- Wände mit dem Stift zeichnen – Linien werden automatisch begradigt (0°/45°/90°)
- Geschlossene Formen werden zu Räumen mit Fläche in m²; kleine geschlossene Formen (bis 90 cm) werden zu Säulen (eckig oder rund)
- Abgerundete Ecken beim Zeichnen in einem Zug werden zu sauberen Ecken
- Maße per Eingabe setzen (Innen- oder Achsmaß); Maßzahl im Plan antippen und direkt neues Maß eingeben
- Gesamtmaße durchlaufender Seiten; beim Ändern einer Länge wird die gegenüberliegende Wand mitgezogen (abschaltbar)
- Säulen, Schornstein, Treppe und Wandvorsprung als Bauteile
- Raumvorlagen: Rechteck, Quadrat, L/T/U-Form, Dreiecke, Trapez, Erker, Sechseck …
- Türen und Fenster rasten in Wänden ein
- Standardmöbel aus dem Menü (Wohnen, Schlafen, Küche, Bad, Arbeiten)
- Ausgewählte Wände, Türen, Fenster, Möbel und Räume per Stift oder Finger verschieben (Wände auch zentimetergenau); Endpunkt einer ausgewählten Wand ziehen ändert Länge und Winkel
- Medizintechnik (Einfügen → Medizintechnik, unterteilt in CT, Mammo, MRT, Nuclear): CT GE Revolution ACT maßstäblich aus der Feasibility-Zeichnung (178,4 × 426 cm inkl. Tischverfahrweg), frei verschieb- und drehbar (fein: 0,5°-Schritte am Drehgriff, ±1°/±5°-Tasten, Eingabe mit Nachkommastelle); im DXF auf Layer MEDIZINTECHNIK
- CT GE Revolution Ascend (215,2 × 431,6 cm inkl. Patiententisch; Tischverfahrweg und Freifläche gestrichelt) – maßstäblich aus der GE-Planungs-DWG
- Mammographie GE Senographe Pristina (72 × 131,2 cm, Service-/Freiflächen gestrichelt) und das zugehörige Bedienpult mit Strahlenschutzwand und Monitorarm (123,7 × 59,1 cm; Monitor links per Spiegeln) – maßstäblich aus der GE-Planungs-DWG übernommen, als zwei getrennte Objekte unabhängig platzier- und drehbar
- Raumname frei eingeben oder aus der Auswahl wählen (Untersuchungsraum, Bedienraum, Technikraum, Arztzimmer, Warten, Umkleide); bei ausgewähltem Raum lässt sich die Beschriftung frei im Raum verschieben
- Möbel „Arbeitsplatz mit PC“: Tischplatte 160 × 80 cm (Länge/Tiefe = Tischplatte, Maße werden angezeigt) mit Monitor, Tastatur, Maus und Bürostuhl davor
- Maße feststellen: im Wand-Fenster „🔓 Maß feststellen“ (im Raum-Fenster für alle Wände des Raums) – die Wand behält ihre Länge, Verschieben/Strecken, das sie ändern würde, wird blockiert; Schloss-Symbol am Maß, Lösen über denselben Knopf. Wird ein Maß geändert und die Gegenseite ist festgestellt, bleibt die Gegenseite unverändert (die Querwand passt sich an, statt die Gegenseite mitzuziehen)
- Standardgröße wechseln: auf die Beschriftung einer Tür („86 · LM 81,1“) oder eines Fensters („B 120“) tippen und die nächste Normgröße wählen – oder im Eigenschaften-Fenster unter „Standardgröße“
- Wand zusammenführen: geteilte, gerade durchlaufende Wandstücke im Wand-Fenster wieder zu einer Wand verbinden
- Tür oder Fenster ausgewählt: blaue Abstandsmaße von beiden Kanten bis zur Oberfläche der nächsten Wand; Maß antippen und neuen Abstand eingeben verschiebt die Öffnung zentimetergenau
- Innentüren nach DIN 18101 mit Türblattbreite: WC-Tür 61 cm, Badtür 73,5 cm, Zimmertür 86 / 98,5 / 111 cm (Baurichtmaß 62,5 / 75 / 87,5 / 100 / 112,5 cm); im Plan steht an jeder Tür Türblatt und lichtes Maß, z. B. „86 · LM 81,1“ (lichtes Maß = Türblatt − 4,9 cm)
- Wand verschieben: die Wand eines Raums bewegt sich als Ganzes (auch wenn eine Nachbarwand sie in Stücke teilt), Wandstücke anderer Räume bleiben stehen, an Anschlüssen entsteht automatisch ein Versatz (Option „Ganze Seite mitverschieben“ nimmt die gesamte gerade Seite mit); Ecken bleiben verbunden, angrenzende Wände werden länger/kürzer (Winkel bleibt), Maße und Maßkette passen sich automatisch an; beim Ziehen rastet die Wand bündig in der Flucht anderer paralleler Wände ein („bündig“)
- Wand teilen (Wand-Fenster → „Teilen bei … cm“, leer = Mitte): Teilungspunkt ziehen ergibt eine Ecke, Teilstück verschieben einen Versatz mit neuer Querwand
- Räume wie ein Puzzle zusammensetzen: einen Raum an einen anderen schieben – er rastet an der Wand ein, die gemeinsame Wand wird zu einer einzigen Wand; verbundene Räume bewegen sich danach gemeinsam (inkl. Türen, Fenster und Möbel)
- Wand lösen: gemeinsame Wand antippen → „Raum … lösen“ (oder im Raum-Fenster „Vom Nachbarraum lösen“) – der Raum bekommt wieder eigene Wände, rückt 30 cm ab und lässt sich einzeln verschieben
- Flächen farbig füllen (10 Farben) und Bodenmuster (Parkett, Fliesen, Dielen); Möbel einfärben
- Helle und dunkle Darstellung (Mond-Symbol oben rechts)
- Bibliothek mit Vorschaubildern für Räume, Türen, Fenster und Möbel
- Speichern, Speichern unter … & Öffnen (Datei → Projekt): das ganze Projekt in einer .json-Datei – Plan, Fotos mit Beschriftung, Notizen (Text und Skizze), PDF-Unterlage, Projektname, Deckblatt-Angaben, eigenes Logo und PDF-Auswahl; Bilder stecken als Base64-Text in der Datei. Verlustfrei, per Mail teilbar und auf jedem Gerät wieder vollständig zu öffnen. „Speichern unter …“ lässt Ort und Dateinamen wählen (Chrome/Edge: Systemdialog; iPad: Name eingeben, Ort im Teilen-Menü „In Dateien sichern“). Zusätzlich speichert die App automatisch im Browser.
- Projektname (optional): erscheint im Kopf von Bild, PDF und DXF (Layer PLANKOPF) und im Dateinamen
- PDF-Grundriss importieren (Datei → Projekt): Aus einem Vektor-PDF (z. B. aus CAD exportiert) werden **Wände (mit Dicke), Räume (mit Namen aus dem PDF), Türen und Fenster** erkannt und als ganz normale, bearbeitbare Plan-Elemente angelegt.
  - Steht im PDF ein Maßstab (z. B. „M 1:50“), wird er erkannt und auf Wunsch übernommen.
  - Sonst fragt die App zwei Referenzmaße ab: jeweils Anfang und Ende einer bekannten Strecke antippen und die Länge in cm eingeben – daraus wird der Maßstab berechnet (bei zwei Referenzen quer zueinander wird eine Verzerrung ausgeglichen).
  - Das PDF bleibt als blasse Vorlage darunter, damit man das Ergebnis abgleichen kann (Datei → Vorlage: Deckkraft, Verschieben, Neu kalibrieren, In Wände umwandeln, Aus-/Einblenden, Entfernen). Die Vorlage wird nicht exportiert.
  - Gescannte PDFs enthalten keine Linien-Daten: Sie werden kalibriert als Vorlage eingefügt, die Wände zeichnet man darauf nach.
- Foto / Bild importieren (Datei → Projekt): JPEG, PNG oder direkt ein Foto der Kamera als Vorlage; Kalibrierung über 2 Referenzmaße, Vorlage in 90°- und ½°-Schritten drehbar.
  - Möbel und Einrichtung aus dem PDF werden nicht übernommen (nur als Vorlage sichtbar).
- Logo im Export: GE-Logo (`ge-logo.png`) unten rechts in Bild und PDF; abschaltbar oder über „Ändern …“ durch ein eigenes Logo ersetzbar
- Export als Bild (PNG), maßstäbliches PDF als Vektorgrafik mit Vorschau vor dem Speichern (1:50/1:100/1:200; gestochen scharf, kleine Datei; Raumnamen, Flächen und Möbelbezeichnungen inklusive) und CAD-Datei (DXF, mm, mit Layern)
- Alles löschen (Papierkorb oben rechts, mit Rückfrage), Rückgängig/Wiederholen, automatisches Speichern im Browser

## Bedienung

| Eingabe | Aktion |
|---|---|
| Stift oder Finger ziehen | Wand zeichnen |
| Tippen | Wand, Raum oder Möbel auswählen |
| Zwei Finger / Mausrad | Zoomen (das Symbol ⛶ oben neben „Datei“ zeigt den ganzen Plan) |

**Deckblatt „Projektreport“:** Projektname, Datum, Logo und automatisches Inhaltsverzeichnis. Optional (nur wenn ausgefüllt, Datei-Menü → „Angaben fürs Deckblatt“): Standort/Adresse und „Erstellt von“ (Name, Funktion, Telefon, E-Mail – wird für neue Projekte vorausgefüllt); die platzierten Medizintechnik-Geräte werden automatisch aufgelistet.

**PDF-Inhalt wählen:** In der PDF-Vorschau lassen sich Deckblatt, Grundriss, Notizen und Fotos einzeln an- und abwählen – z. B. nur die Fotos als A4-PDF. Die Vorschau aktualisiert sich sofort, die Auswahl wird gemerkt.

**Speichern & senden:** In der PDF-Vorschau öffnet „Speichern & senden“ auf dem iPad das Teilen-Menü (Mail, Nachrichten, AirDrop, „In Dateien sichern“ …) mit vorbereitetem Betreff und Text. Am PC wird das PDF gespeichert und danach das Teilen-Menü bzw. das Mailprogramm geöffnet – dort das PDF anhängen.

**Fotos:** Das Kamera-Symbol oben in der Leiste öffnet die Projektfotos – der runde Kamera-Knopf unten startet die eingebaute Kamera (jedes Auslösen übernimmt das Foto sofort), „Mediathek“ übernimmt vorhandene Bilder. Jedes Foto wird auf max. 2048 px (JPEG 80 %) verkleinert (typisch 250–450 KB), kann beschriftet werden, wird mit „Speichern“ in der Projektdatei abgelegt und im PDF-Export auf eigenen A4-Seiten (zwei Fotos pro Seite, mit Nummer und Beschriftung) angehängt. Die Zahl am Symbol zeigt die Anzahl der Fotos. Mit „Als JPEG exportieren“ (im Fotos-Fenster oder unter Datei → Exportieren → Fotos) gibt es alle Fotos als einzelne JPEG-Dateien, benannt nach Nummer und Beschriftung – auf dem iPad über das Teilen-Menü („Bilder sichern“, Dateien, Mail, AirDrop), am PC als ZIP-Ordner.

**Notizen:** Das Notiz-Symbol oben neben „Datei“ öffnet ein Fenster für Projektnotizen – als Text (Tastatur oder auf dem iPad per Apple Pencil/Scribble; mit Knöpfen „Rückgängig“, „Letztes Wort löschen“ und „Neue Zeile“) oder als handschriftliche Skizze (Stift in Schwarz/Blau/Rot, Radierer, Rückgängig). Notizen werden automatisch gesichert und mit „Speichern“ in der Projektdatei abgelegt; ein Punkt am Symbol zeigt, dass Notizen vorhanden sind. Im PDF-Export erscheinen die Notizen auf eigenen A4-Seiten hinter dem Plan (Text, darunter die Skizze als Vektorgrafik).

Das Seitenfenster (Wand, Raum, Objekt) lässt sich über den Pfeil nach oben in der Titelzeile auf diese Zeile einfahren; der Pfeil nach unten oder Tippen auf den Titel klappt es wieder auf. Der Zustand bleibt gespeichert.

Sobald ein Apple Pencil benutzt wird, zeichnet nur noch der Stift und ein Finger verschiebt den Plan. Einstellbar über das Regler-Symbol → „Finger auf dem Display“.

## Als App auf iPad/iPhone installieren

1. Die App-Adresse in **Safari** öffnen (z. B. `https://<benutzername>.github.io/room-layout-pro/`).
2. **Teilen** ⬆︎ → **„Zum Home-Bildschirm“** → **Hinzufügen**.

Danach startet „SiteDoc“ mit eigenem Symbol im Vollbild ohne Browserleiste. Nach dem ersten Start funktioniert die App auch **ohne Internet** (Zeichnen, Speichern, PDF-Export, PDF-Import); Updates werden beim nächsten Start mit Internet automatisch geladen. Pläne, Notizen und Fotos liegen lokal auf dem Gerät – für eine Sicherung „Datei → Speichern“ nutzen.

**Update holen:** Die App lädt bei jedem Start mit Internet automatisch die neueste Version. In der Home-Bildschirm-App ggf. vorher ganz schließen (App-Übersicht → nach oben wischen). Alternativ: Regler-Symbol → „Auf Update prüfen und neu laden“ (zeigt auch den App-Stand). Pläne, Notizen und Fotos bleiben dabei erhalten.

Technik: `manifest.webmanifest` (Name, Symbole, Vollbild), `sw.js` (Offline-Speicher), Symbole in `icons/` (Vorlage als SVG in `icons/src/`). Wurde die App schon vorher zum Home-Bildschirm hinzugefügt, zeigt iOS ein neues Symbol erst nach Entfernen und erneutem Hinzufügen.

## Online stellen (GitHub Pages)

Settings → Pages → *Deploy from a branch* → Branch `main`, Ordner `/ (root)` → Save.
Danach ist die App unter `https://<benutzername>.github.io/room-layout-pro/` erreichbar.

Die App besteht aus `index.html`, `jspdf.umd.min.js` (jsPDF 2.5.1, MIT-Lizenz, für den PDF-Export) und `vendor/pdfjs/` (pdf.js 3.11.174, Apache-2.0, für den PDF-Import; wird erst beim Import geladen). Kein Build-Schritt nötig.

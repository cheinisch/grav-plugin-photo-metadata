# 0.2.8

- Release-Prüfung: nur require-Ziele (.php) prüfen, Ordnerpfade vom Autoloader ignorieren

# 0.2.7

- Reiter Alle Bilder: alle Bilder aller Seiten mit Suche und Nachladen
- Autoloader für classes/: Controller auch laden, wenn Routen aus dem API-Cache kommen
- Popup: Feld location_name (Ortsname) beschreibbar
- Tags im Popup als Chip-Eingabe (Enter/Komma fügt hinzu, × entfernt)
- Popup: Schalter allow_exif/allow_gps, weitere Felder (Blende, Copyright, Kamera, Auflösung, Tags ...)
- Overlay am .frame anhängen (ShadowRoot hat kein insertAdjacentHTML)
- Metadaten-Popup als Overlay statt dialog, Fehler sichtbar; Seiten-Edit-Button entfernt
- Seiten-Edit-Button öffnet die Admin-Seite, Metadaten-Popup separat benannt
- Metadaten-Popup mit mehr Feldern, Datei-Infos (Größe, Maße, Datum), Kopier-Buttons
- Seitenindex vor der Suche einschalten (API schaltet Seiten für API-Anfragen ab)
- Ausführliche Diagnose im Log, wenn eine Seite nicht gefunden wird
- Fehlermeldung nennt die gesuchte Route
- Seitenliste wie im Admin: Titel, Pfad, Status, Seitensymbole lila
- Seitenauflösung mit find(route, true): auch nicht veröffentlichte Seiten
- Miller-Spalten: linke Spalte mit fester Breite, zweite Ebene sichtbar

# 0.2.6

- Ordner ohne eigene Seite (ancestor_only) nicht als Seite laden
- Seitenbaum wie im Admin2 lazy laden (API /pages, children_of, search)
- Seitenliste aus den Seitenordnern lesen
- Seitenliste ohne root() laden

# 0.2.5

- Seitenliste über den Seitenbaum laden, Detail rechts, Fehler sichtbar

# 0.2.4

- Admin2-Layout für die Foto-Metadaten-Seite übernehmen
- Seitenliste als Miller-Spalten wie im Admin2
- Seitenliste im Admin als Baum anzeigen

# 0.2.3

- Route-Registrierung nur laden, wenn der Controller vorhanden ist
- Reapply "Admin2-Seite Foto-Metadaten: Seiten, Bilder und Sidecar-YAML bearbeiten"

# 0.2.2

- Grav-Paket mit Laufzeit-Ordnern bauen
- Revert "Admin2-Seite Foto-Metadaten: Seiten, Bilder und Sidecar-YAML bearbeiten"

# 0.2.1

- Admin2-Seite Foto-Metadaten: Seiten, Bilder und Sidecar-YAML bearbeiten

# 0.2.0

- Plugin nur für Grav 2 mit Admin2

# 0.1.4

- Button-Skript erst nach DOMContentLoaded starten

# 0.1.3

- Seiten-Route aus Admin-URL mit /edit korrekt lesen
- Medienbutton an neue Admin-Kartenstruktur anpassen

# 0.1.2

- Kamera-Button in Medienkarten über CSS statt <i>-Element
- Button in Admin-Medienkarten öffnet Foto-Metadaten
- Batch-Editor für Foto-Metadaten im Admin
- EXIF- und GPS-Schalter pro Seite überschreibbar machen

# 0.1.1

- Release-Workflow mit Changelog und Release-Notes
- Grundgerüst: Einstellungen für EXIF- und GPS-Anzeige

# Changelog

## 0.1.0

- Erste Version: Einstellungen für EXIF- und GPS-Anzeige, Variable `photo_metadata` für Templates.

# Malkasten

Eine Ausmal-App für Kinder. Sie läuft im Browser und lässt sich wie eine App auf dem Handy installieren (PWA). Man wählt ein Bild, tippt eine Farbe an und tippt dann auf eine Fläche, die sich füllt.

**Live ausprobieren:** https://ausdi.github.io/auto-ausmalbilder/

## Was die App kann

- Sechs gezeichnete Motive, ein leeres Blatt und beliebig viele eigene Ausmalbilder
- Zwei Werkzeuge, zwischen denen man unten links wechselt:
  - **Eimer:** Fläche antippen, sie füllt sich mit der gewählten Farbe
  - **Stift:** frei malen in drei Stärken. Der Stift malt unter den Linien, sie bleiben also immer schwarz sichtbar
- 13 Farben und Radierer (die weiße Farbe)
- Rückgängig (nimmt die letzte Füllung oder den letzten Strich zurück), Alles leeren und Teilen (um das Bild zu sichern, wo das Gerät es unterstützt)
- Eigene Bilder hochladen:
  - **Strichzeichnungen** (schwarze Linien auf weißem Grund) werden direkt übernommen
  - **Fotos** werden in Farbflächen zerlegt, wie ein Mosaik, mit einem Regler für die Detailmenge
- Läuft nach dem ersten Öffnen auch ohne Netz, zum Beispiel im Auto
- Eine kurze Einführung beim ersten Hochladen, die auch erklärt, wie man Ausmalbilder von einer KI erstellen lässt

## Auf dem Handy installieren

- **iPhone:** Link in Safari öffnen, *Teilen*, *Zum Home-Bildschirm*
- **Android:** Link in Chrome öffnen, Menü, *App installieren* (oder *Zum Startbildschirm*)

## Eigene Ausmalbilder

### Bild von einer KI erstellen lassen

Eine KI mit Bildfunktion bitten, zum Beispiel so:

> Zeichne ein Ausmalbild für Kinder: [Motiv]. Dicke, geschlossene schwarze Linien, weißer Hintergrund, keine Grautöne, keine Schattierung.

Je dicker und geschlossener die Linien sind, desto besser lässt sich ausmalen. Offene Stellen in den Linien führen dazu, dass die Farbe in die Nachbarfläche läuft.

### Nur für diesen Besuch

In der App auf **Foto** tippen und das Bild auswählen. Es bleibt, bis die App geschlossen wird. Bis zu sechs Bilder gleichzeitig.

### Dauerhaft in der App

Die Bilddatei als `motiv1.png`, `motiv2.png`, `motiv3.png` und so weiter in dieses Repository legen, im selben Ordner wie `index.html`.

- Die Nummern müssen lückenlos sein. Bei der ersten fehlenden Nummer hört die App auf zu suchen.
- Erlaubt sind `.png` und `.jpg`, bis `motiv40`.
- Das Seitenverhältnis ist egal, das Bild wird komplett angezeigt.
- Ein Bild entfernen: Datei löschen und die folgenden umbenennen, damit keine Lücke bleibt.
- Nach dem Hochladen die App einmal mit Netz öffnen und bei Bedarf neu laden.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Die ganze App, ohne weitere Abhängigkeiten, Schrift eingebettet |
| `sw.js` | Speichert die App für den Betrieb ohne Netz. Mit Netz wird immer die neueste Version geladen |
| `manifest.webmanifest` | Name, Farben und Icons für die Installation |
| `icons/` | App-Icons |
| `motiv1.png` bis `motiv5.png` | Mitgelieferte Ausmalbilder |

## Grenzen

- Fotos ergeben Farbflächen, keine Umrisszeichnung. Das gelingt bei klaren Formen gut, bei Fell oder vielen Details weniger.
- Ausgemalte Bilder bleiben nur, solange die App geöffnet ist. Mit dem Teilen-Knopf lässt sich ein Bild vorher sichern.
- Viele geöffnete und bemalte Bilder brauchen Arbeitsspeicher. Auf älteren Geräten kann der Browser die Seite dann im Hintergrund beenden.
- Der Stift reagiert nur auf einen Finger gleichzeitig.
- Die erste Öffnung braucht Internet.
- Die App sperrt das Handy nicht. Damit Kinder die App nicht verlassen, hilft *Geführter Zugriff* (iPhone) oder *App-Fixierung* (Android).

## Datenschutz

Alle Bilder werden auf dem Gerät verarbeitet. Es gibt keine Konten, keine Werbung, kein Tracking und keine Übertragung an einen Server.

## Technik

Eine einzige HTML-Datei mit JavaScript ohne Bibliotheken. Der Eimer füllt zusammenhängende helle Flächen, der Stift mischt seine Farbe mit der Helligkeit der Vorlage, deshalb bleiben die Linien oben. Die Umwandlung von Bildern läuft im Browser: Strichzeichnungen werden bereinigt und kleine Lücken geschlossen, Fotos werden geglättet, in Farbflächen zerlegt und mit Linien umrandet. Die Schrift ist Baloo 2 (SIL Open Font License).

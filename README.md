# Interaktive 3D-Stadtszene mit Three.js

Ein Computergrafik-Projekt: eine vollständig durch Code aufgebaute, interaktive
3D-Stadtszene im Low-Poly-Stil – mit Gebäuden, Straßen, einem Park, einem Café,
beweglichen Fahrzeugen, einer funktionierenden Ampelsteuerung und einem
umschaltbaren Tag- und Nachtmodus.

## 🔗 Live-Demo

**[https://computergrafikprojekt.netlify.app/](https://computergrafikprojekt.netlify.app/)**

Die Szene läuft direkt im Browser – ohne Installation.

## 🎮 Steuerung

| Eingabe | Funktion |
|---|---|
| **Maus (ziehen)** | Kamera um die Szene drehen |
| **Mausrad** | Zoomen |
| **Leertaste** | Zwischen Tag- und Nachtmodus umschalten |

## ✨ Funktionen

- **Drei Gebäude** (u. a. eine Bank und ein Café) mit prozedural erzeugten
  Fenstern und zur Straße ausgerichteten Glastüren
- **Straßennetz** mit prozedural erzeugten Mittellinien
- **Park** mit Brunnen, Bänken und Bäumen
- **Fahrende Fahrzeuge** (Autos und ein Lastwagen) mit endlosem Verkehrsfluss
- **Funktionierende Ampelsteuerung** über eine Zustandsmaschine
- **Tag- und Nachtmodus** mit Mond, prozedural verteilten Sternen und
  selbstleuchtenden (emissiven) Fenstern, Schildern und Laternen
- **Verbesserte Bildqualität** durch Tone Mapping und Schatten (Shadow Mapping)

## 🛠️ Verwendete Technologien

- **[Three.js](https://threejs.org/)** (r0.165, geladen über CDN / Importmap)
- **JavaScript** (ES-Module) und **HTML**
- Entwicklung mit **Visual Studio Code** und der Erweiterung **Live Server**
- Hosting über **Netlify**

Die gesamte Geometrie wurde ausschließlich im Code aus geometrischen Grundkörpern
(Box, Cylinder, Sphere, Cone) aufgebaut. Es wurden **keine fertigen 3D-Modelle**
heruntergeladen.

## ▶️ Lokal ausführen

Da das Projekt ES-Module verwendet, muss es über einen lokalen Webserver laufen
(nicht direkt per Doppelklick auf die Datei). Am einfachsten mit der
VS-Code-Erweiterung **Live Server**:

1. Repository herunterladen oder klonen
2. Den Ordner in Visual Studio Code öffnen
3. `index.html` mit **Live Server** öffnen (Rechtsklick → „Open with Live Server")

## 📄 Projektbericht

Eine ausführliche Dokumentation des Projekts (Aufbau, Konzepte und
Herausforderungen) befindet sich im **[Projektbericht](./Projektbericht_Computergrafik.pdf)**
in diesem Repository.

## 📁 Projektstruktur

```
.
├── index.html        # Die gesamte Szene (HTML + JavaScript)
├── Projektbericht_Computergrafik.pdf
└── README.md
```

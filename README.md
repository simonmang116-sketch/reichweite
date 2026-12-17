# Reichweite

Erreichbarkeitskarte (Isochronen): Wie weit komme ich von einem Punkt in X Minuten mit Auto, ÖPNV, Fahrrad oder zu Fuß?

**App:** https://simonmang116-sketch.github.io/reichweite/

## Nutzung
1. Seite in Safari öffnen, über „Teilen → Zum Home-Bildschirm“ als App ablegen.
2. Beim ersten Start die API-Schlüssel eintragen (Zahnrad). Sie werden nur lokal im Browser gespeichert, nie im Code.
3. Startpunkt per Tippen, Suche oder Standort setzen, Modus und Zeit wählen.

## Datenquellen
- Karte: [MapLibre GL](https://maplibre.org) + [OpenFreeMap](https://openfreemap.org), Daten © OpenStreetMap-Mitwirkende
- Auto (≤ 60 min), Fahrrad und zu Fuß (bis 5 h), Ortssuche: [OpenRouteService](https://openrouteservice.org) über `api.heigit.org`
- ÖPNV und Auto > 60 min (bis 4 h): [TravelTime](https://traveltime.com)

Ohne Echtzeitverkehr. Fahrplanbasierte ÖPNV-Berechnung zur gewählten Abfahrtszeit.

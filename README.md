# Rohmilch Chess ♞

Schach im Browser – online mit Freunden oder lokal auf einem Gerät.

## Spielen
1. **Online-Spiel erstellen** klicken
2. Den Link an deinen Freund schicken
3. Sobald er den Link öffnet, geht's los (der Ersteller spielt Weiß)

Bei „Neue Partie" werden die Farben getauscht. Es gibt außerdem einen Chat.

## Technik
- Eine einzige Datei: `index.html`
- Regeln: [chess.js](https://github.com/jhlywa/chess.js)
- Verbindung: [PeerJS](https://peerjs.com) (direkt von Browser zu Browser, kein eigener Server nötig)

## Online stellen (GitHub Pages)
Settings → Pages → Source: „Deploy from a branch" → Branch `main`, Ordner `/ (root)` → Save.
Danach ist das Spiel unter `https://azlukas.github.io/RohmilchChess/` erreichbar.

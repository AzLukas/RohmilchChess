# Rohmilch Chess ♞

Schach im Browser – online mit Freunden oder lokal auf einem Gerät.

## Spielen
1. **Online-Spiel erstellen** klicken
2. Code oder Link an deinen Freund schicken
3. Sobald er beitritt, geht's los (der Ersteller spielt Weiß)

Bei „Neue Partie" werden die Farben getauscht. Es gibt einen Chat.
Wer die Seite neu lädt, landet wieder in derselben Partie.

## Firebase einrichten (einmalig)
1. https://console.firebase.google.com → **Projekt hinzufügen** (Google Analytics kannst du ausschalten)
2. Links **Build → Realtime Database → Datenbank erstellen** → Standort *europe-west1* → **Im Testmodus starten**
3. Im Tab **Regeln** diese Regeln einfügen und **Veröffentlichen**:
   ```json
   {
     "rules": {
       "games": {
         "$code": { ".read": true, ".write": true }
       }
     }
   }
   ```
4. Zahnrad → **Projekteinstellungen** → unten bei „Meine Apps“ das **</>**-Symbol (Web-App) → Name eingeben → registrieren
5. Den angezeigten `firebaseConfig`-Block in **firebase-config.js** einfügen (Datei auf GitHub öffnen → Stift-Symbol → ersetzen → Commit)

## Technik
- `index.html` – das ganze Spiel
- Regeln: [chess.js](https://github.com/jhlywa/chess.js)
- Online: Firebase Realtime Database

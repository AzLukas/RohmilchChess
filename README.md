# Rohmilch Chess 🐄

Schach im Browser für dich und deine Freunde – mit Rating, Freundesliste und Milch.

## Was es kann
- **Profil** mit Namen und Rating (Start: 1000, Elo mit K=32)
- **Ränge:** Magermilch → Vollmilch → Rohmilch (1100) → Sahne (1300) → Butter (1500) → Käsemeister (1700)
- **Deine Herde:** Freunde über ihren Namen hinzufügen, sehen wer online ist, direkt herausfordern
- **Spiel per Code oder Link**, Revanche mit Farbtausch, Remis anbieten, Aufgeben, Chat
- **Sieg-Bildschirm** mit Milchregen und Rating-Änderung
- **Rangliste** aller Spieler
- Züge per Antippen oder Ziehen, deutsche Notation (D, T, L, S)
- **Zu zweit an einem Gerät** (ohne Wertung)

Partien zählen fürs Rating ab 2 Zügen.

## Anmelden auf einem anderen Gerät
Profil (oben rechts) → Login-Code kopieren → auf dem anderen Gerät „Ich habe schon ein Profil“.

## Technik
- `index.html` – das ganze Spiel
- `firebase-config.js` – Firebase-Zugangsdaten (nicht geheim)
- Regeln: [chess.js](https://github.com/jhlywa/chess.js)
- Figuren: [cburnett](https://github.com/lichess-org/lila/tree/master/public/piece/cburnett) von Colin M.L. Burnett (CC BY-SA 3.0)
- Online: Firebase Realtime Database. Alle Daten liegen unter `games/`, die bestehenden Regeln reichen:
  ```json
  { "rules": { "games": { "$code": { ".read": true, ".write": true } } } }
  ```

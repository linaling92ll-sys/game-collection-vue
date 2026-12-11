# Min Spel Samling
Min Spel Samling är en webbplats för dig som älskar spel och vill samla favoritspelen på ett och samma ställe.
Webbplatsen är byggd med Vue 3 som en Single Page Application (SPA).

## Publicerad webbplats
Webbplatsen är publicerad på Netlify och kan besökas här:
[Spel Samling](https://spelsamling.netlify.app/)

Backend-API:et är publicerat på Render:
[API](https://game-collection-api-qwdp.onrender.com/)
Skriv /games för att få fram spelen i databasen

## Funktioner
- Startsida med banner och information om webbplatsen
- Spelsamling där alla sparade spel visas
- Möjlighet att lägga till nya spel
- Möjlighet att ange titel, genre, betyg och som spelet är avklarat eller inte
- Möjlighet att ta bort spel med en bekräftelse ruta
- Felmeddelande och bekräfteler vid olika händelser
- Om-sida med information och reflektion om Vue

## Tekniker
Projektet är utvecklat med följande tekniker:
- Vue 3- JavaScript-ramverk för att bygga användargränssnitt
- Vite- Utvecklingsmiljö och byggverktyg
- Vue Router- Hantering av navigering mellan webbplatsens olika sidor
- JavaScript- Funktionalitet och logik
- HTML- Webbplatsens struktur
- CSS- Styling och responbsiv design
- Fetch API- Kommunikation med backend-API:et
- REST API- Hämtning, tillägg och borttagning av spel

## Installation och uppstart
### Förutsättningar
För att köra projektet behöver du:
- Node.js
- npm
- Game Collection API

### Installera projektet
1. Klona repositoryt från GitHub.

2. Öppna projektmappen i terminalen.

3. Installera beroenden:
```bash
npm install
```

### Starta webbplatsen

Starta utvecklingsservern med:
```bash
npm run dev
```
Webbplatsen körs normalt på:

http://localhost:5173/

### Backend

Webbplatsen kommunicerar med Game Collection API, som körs separat från Vue-projektet.

Vid lokal utveckling används:

http://localhost:3000/




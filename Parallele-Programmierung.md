# Übungen

* [IMDb Revisited](https://stackblitz.com/edit/imdb-revisited)  
In dieser Übung wird eine Abfrage gegen [Open Movie Database API](https://www.omdbapi.com) mit [axios](https://www.npmjs.com/package/axios) gemacht. Deine Aufgabe: ersetze das Promise in der Funktion `imdbQuery` mit `async`/`await`.  
⭐️ **Bonus-Aufgabe:** Für Filme ohne Poster wird im Feld `Poster` der Text "N/A" zurückgeliefert (siehe z.B. das Ergebnis der Suche nach "Shawshank"). In der Karteiansicht sieht es dann nicht gut aus. Nutze das gelernte Handwerk, um für solche Filme ein Fallback-Poster mit der URL https://source.unsplash.com/O3Vn2Dp1YSU/200x300 anzuzeigen.

* [IMDb Reloaded](https://stackblitz.com/edit/imdb-reloaded)  
In dieser Übung wird die Abfrage mit [fetch](https://developer.mozilla.org/de/docs/Web/API/Fetch_API) gemacht. Deine Aufgabe ist gleich geblieben: ersetze die Promises mit `async`/`await`. Da die fetch API im Vergleich zu Axios eine lower-level API ist, ist diese Aufgabe auch etwas schwieriger.

🔑 Sollte der voreingestellte API Key nicht funktionieren, kannst du auch einen den folgenden API Keys verwenden:
* 239ae221
* 8b1c53b0
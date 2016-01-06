## Deutsches Datumsformat
Jekyll bzw. Liquid läuft gegen ein US(?)-Locale und somit sind Datumswerte mit Namen immer englisch. Um das Problem zu umgehen, gibt es eine include-Datei (_date_ger.html_), die ein gegebenes Datum in ein sprechendes Format umzuwandeln.


Beispiel:
`{% include date_ger.html date=post.date %}` Hier wird der Datumswert eines Post-Eintrags übergeben. **Hinweis:** Die eingebundene Datei erwartet das Parameter _date_.
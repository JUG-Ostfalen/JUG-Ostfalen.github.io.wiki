## Deutsches Datumsformat
Jekyll bzw. Liquid läuft gegen ein US(?)-Locale und somit sind Datumswerte mit Namen immer englisch. Um das Problem zu umgehen, gibt es eine include-Datei (_date_ger.html_), die ein gegebenes Datum in ein sprechendes Format umzuwandeln.


Beispiel:
`{% include date_ger.html date=post.date %}` Hier wird der Datumswert eines Post-Eintrags übergeben. **Hinweis:** Die eingebundene Datei erwartet das Parameter _date_.

## Location am Post definieren
Es ist möglich, Locations, die wir voraussichtlich nur einmal erwähnen, aber trotzdem detailliert beschreiben möchten, im Post selber zu definieren.

    location:
        name: Hotel Dormero Hannover
        street: Hildesheimer Str. 34
        city: 30169 Hannover
        url: https://www.dormero.de/hotel-hannover/

Die Möglichkeiten, `location` mit einem key aus der _\_config.yml_ zu versehen oder nur einen String zu hinterlegen, sind weiterhin gegeben.

## HackTalk Events
Die HackTalks sind als Layout vordefiniert, d.h. es muss `layout: hacktalk` in den Postoptionen angegeben werden. Zusätzlich werden die Felder `xing_link:` für den Anmeldungslink und `city` (_bs_ oder _wob_) respektiert. Wird das `city` Feld nicht gepflegt oder es steht **nicht** wob drin, so wird standardmäßig das BS Logo herangezogen.

Damit wir schnell aus den ASCII Newsletter einen Artikel generieren können, gibt es einen kleinen Script im __/newsletter_-Ordner `convert_newsletter.rb`. In der aktuellen Form, muss man nur diesen Befehl ausführen und er schaut nach einer _newsletter.txt_ mit dem Inhalt des ASCII Newsletter aus dem Verteiler. Dieser wird (relativ stumpf) konvertiert und dann mit dem aktuellen Datum als neuer Post abgelegt, so dass dieser auch gepusht werden kann. Der Autor ist in diesem Fall dann der iJUG e.V.
Falls es nicht das heutige Datum sein soll, kann dem Script auch noch ein Parameter in Form von dd.mm.YYYY hinzugefügt werden (bspw. `./convert_newsletter.rb 15.04.2017`).

**Hinweis**: Der Script muss im Verzeichnis __newsletter/_ ausgeführt werden, da er sich relativ in den __posts/_ Ordner hangelt.

**Nochn Hinweis**: die `newsletter.txt` muss ebenfalls in dem `__newsletter/_` Verzeichnis abgelegt werden.

### tl;dr;
`./convert_newsletter.rb <dd.mm.YYYY>`
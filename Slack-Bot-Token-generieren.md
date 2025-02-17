> Zum Senden der Benachrichtigungen wird die Slack App verwendet

> Durch den Slack Bot Token können Benachrichtigungen, welche auf meinem Server generiert wurden, den Weg zu deinem Handy finden. Kein anderer sollte ihn kennen

> Die Einrichtung ist etwas komplizierter, jedoch ist dies die einzige kostenlose Möglichkeit

> Für diesen Schritt braucht man "zwingend" einen Pc / Laptop. Mit nur einem Handy + iPad funktioniert die Einrichtung leider auch nicht


## Am Handy:

1. Slack App runterladen
   - [‎IOS](https://apps.apple.com/de/app/slack/id618783545)
   - [Android](https://play.google.com/store/apps/details?id=com.Slack&hl=de&pli=1)

2. In der App einen neuen Account erstellen
   1. Mit Google / Email Account erstellen
   2. …
   3. Auf "Workspace erstellen" klicken
   4. Hier sich irgendeinen Namen aussuchen
   5. Oben rechts auf "Überspringen" klicken
   6. Hier "ausfall" eingeben
   7. Benachrichtigungen einschalten
3. Wenn du nun angemeldet bist, klicke rechts oben auf dein Profilbild
4. Auf „Benachrichtigungen“ klicken
5. Unter „Allgemeine Einstellungen“ auf „Zeitplan für Benachrichtigungen“ klicken
6. Beginn auf 00:00 und Ende auf 23:30 setzen

## Am Pc / Laptop:

3. [Slack anmelden](https://slack.com/signin#/signin)
4. Auf den gerade am Handy erstellten Workspace klicken
5. Auf "Slack auch in deinem Browser verwenden" klicken
6. Die gerade geöffnete Seite nicht weiter beachten und stattdessen die [Slack API Website](https://api.slack.com/apps) öffnen:



5. Auf "Create an App" klicken
6. Auf "From Scratch" klicken
7. Hier "Untis Notify" eingeben
8. Den Workspace mit dem selbst ausgewähltem Namen anklicken
9. Auf "Create App" klicken
10. In der linken Leiste "OAuth & Permissions" auswählen
11. Zu "Scopes" runterscrollen und bei "Bot Token Scopes" auf "Add an OAuth Scope" klicken
12. `chat:write.public` aus der Liste auswählen & Bestätigen
13. Wieder hochscrollen und unter "OAuth Tokens" auf "Install to test" klicken
14. Auf "Allow" klicken
15. Die lange Zeichenkette in dem Feld, welche mit "xoxb" beginnt ist dein `Slack Bot Token`
16. Diesen **kopieren und auf [untis-notify.de](https://untis-notify.de/) einfügen** und speichern. Dazu am besten die Website direkt am Pc / Laptop aufrufen und reinkopieren. Beim Abtippen könnten sonst Fehler entstehen
17. Alles am Pc / Laptop kann nun geschlossen werden

## Am Handy:

Jetzt müssen jeweils eigene Channels (= Ordner / Gruppen) für die verschiedenen Ereignisse erstellt werden. Es müssen alle Channels erstellt werden, auch wenn man nur für bestimmtes benachrichtigt werden möchte. Erstelle jeweils einen eigenen Channel für:

- ausfall (ist bereits am Anfang erstellt worden und kann somit ausgelassen werden)
- vertretung
- raumänderung
- sonstiges
1. Slack App öffnen
2. Channel erstellen:
   1. Auf "Channel hinzufügen" klicken
   2. Auf "Channel erstellen" klicken
   3. Namen des Channels eingeben (wichtig, dass sie genau so geschrieben werden, wie es oben in der Liste steht)
   4. Auf "Weiter" klicken
   5. "Offen" ausgewählt lassen und auf "Erstellen" klicken
   6. Auf "x" klicken
   7. Nun befindest du dich im gerade erstellten Channel.
   8. In dem Feld "Nachricht an …" folgendes eingeben (Text kopieren und einfügen; dieser Schritt ist sehr wichtig und muss für jeden Channel einzeln gemacht werden): `/invite @untis-notify`
   9. Absenden
   10. Nächsten Channel aus der Liste oben erstellen
3. Der "ausfall"-Channel wurde ja wie erwähnt bereits am Anfang erstellt, jedoch muss dort auch einmal `/invite @untis-notify` reingeschrieben werden
3. Gehe zurück auf [untis-notify.de](https://untis-notify.de/)
4. Melde dich wieder an und klicke "Testbenachrichtigung senden"


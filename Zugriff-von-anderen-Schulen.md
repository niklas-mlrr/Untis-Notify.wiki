## Es besteht die Möglichkeit, den Benachrichtigungsservice Untis Notify auch von anderen Schulen aus zu nutzen.
### Jedoch ist dies leider nur möglich, wenn man Zugriff auf einen persönlichen Stundenplan in Untis, und nicht nur auf einen für die gesamte Klasse hat.<br><br>


#### Zuerst muss der Name des Untis-Servers und der Name der Schule in Kurzform herausgefunden werden:

Diese findet man in der URL der Untis Login-Seite der jeweiligen Schule:<br>
Gehe dazu auf die [Untis-Seite](https://webuntis.com) und suche hier deine Schule.<br>
In der URL der Untis-Login-Seite deiner Schule müsstest du nun deinen Untis-Servernamen und Schulnamen in Kurzform finden.<br><br>
Für meine Schule lautet die URL "**trg-osterode**.webuntis.com/WebUntis/?school=_**trg-osterode**_#/basic/login".<br>
Meine Schule ist auf Untis als "Gymnasium Osterode" hinterlegt, daher lautet die Kurzform "trg-osterode" und der Servername lautet "trg-osterode" (siehe URL).<br>

Früher waren Schul- und Servername noch separat voneinander. Nun sind diese in den meisten Fällen identisch. Es gibt jedoch immer noch Schulen, bei denen eine Trennung dieser nötig ist. Daher lasse ich hiermit die Option bestehen, Schul- und Servername separat voneinander einzugeben.


Beim Anmelden von Untis Notify muss nun einmalig die URL von<br> 
[untis-notify.de/login](https://untis-notify.de/login) zu <br>
[untis-notify.de/login?schoolName=[Name deiner Schule]&serverName=[Name des Untis-Servers]](https://untis-notify.de/login?schoolName=nameDeinerSchule&serverName=nameDesUntisServers) geändert werden.<br>
Bei nachfolgenden Anmeldungen müssen diese URL-Parameter nicht mehr mit angegeben werden.<br>

Werden serverName und schoolName nicht angegeben, werden standardmäßig die Angaben meiner Schule (trg-osterode, trg-osterode) verwendet.
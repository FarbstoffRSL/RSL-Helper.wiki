- [Wichtiges!](#wichtig)
- [Voraussetzungen](#voraussetzung)
- [Wie starte ich nun die neueste Version des Helpers?](#neue_version)
- [Wie lege ich die Adminrechte fest?](#rechte)
- [Das Update hat nicht funktioniert. Was soll ich tun?](#update)
- [Der RSLHelper läuft, aber das Spiel startet nicht. Was ist da los?](#start)
- [Ich bekomme eine Socket Fehlermeldung, was soll ich machen?](#socket_fehler)
- [Ich bekomme beim Start des Helpers eine Code 5 Fehlermeldung. Was nun?](#code5_fehler)
- [Mein Virenscanner meldet einen Virus oder Trojaner im Helper! Was ist mit meiner Sicherheit?](#sicherheit)
- [Ich bekomme Zugriffsfehler, wenn ich den Helper starte und dieser updaten will. Warum?](#antivirus)
- [Ich kann die Datei nicht herunterladen. Mein Browser sagt immer, dass das eine unsichere Datei ist.](#herunterladen)
- [Ich bekomme immer eine "Not logged in" oder "Nicht eingeloggt" Fehlermeldung, wenn ich den Updater starten will](#nicht_eingeloggt)
- [Ich habe keine rslhelper.exe in meinem Verzeichnis, aber eine rslhelpernew.exe. Ist das richtig?](#rslhelpernew)
- [Ich habe den Helper gestartet, er sagt aber "No champion data". Was mache ich falsch?](#keine_helden)
- [Wenn ich den Helper öffne, stürzt das Spiel und der Helper ab. Was kann ich machen?](#crashes)
- [Der Helper startet, aber ich bekomme keine Daten vom Spiel. Und nun?](#waittime)


***

<a name="wichtig"></a>
## Wichtig!

Es gibt keinen Installationsprozess mehr. Die rslhelper.exe ist der RSLHelper and lädt einmalig (oder nach einem Update) die Daten herunter, die er benötigt.

Um Konfusionen zu vermeiden, deinstalliert bitte alle alten Versionen. Dazu gehört auch, dass Ihr einen evtl. vorhandenen Shortcut, Link oder Icon auf Eurem Desktop oder unter dem Startmenü von Windows löscht. Dieser ist von einer alten Version und zeigt damit auf eine veraltete Helper-Version oder sogar auf ein nicht mehr existentes Verzeichnis.

Nun erstellt Ihr ein Verzeichnis für Euren neuen Helper. Dieser Dateipfad ist Euch freigestellt, wir empfehlen allerdings ein Verzeichnis unter Dokumente.
(z.B. Dokumente\RSL_Helper)

Keine gute Idee ist es, den Helper auf ein Cloudlaufwerk zu installieren (OneDrive, GoogleDrive, etc.) Da hier durch die Synchronisation Zugriffsfehler auftreten können. Legt das Verzeichnis auch nicht auf dem Desktop an. Und im Programme Verzeichnis solltet Ihr den Helper auch nicht ablegen.

! Merkt Euch dieses Verzeichnis oder schreibt es auf !

<a name="voraussetzung"></a>
## Voraussetzungen

Ihr benötigt für die Funktion des RSLHelper das Visual C++ Redist Packet, welches Ihr von Microsoft kostenlos downloaden könnt. Nach der Installation bitte den PCs neu starten. 

Das C++ Runtime Packet bekommt Ihr hier: https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170

<a name="neue_version"></a>
## Wie starte ich nun die neueste Version des Helpers?

Ihr braucht nur noch die RSLHelper.exe. Es gibt kein Initial-Setup und auch keinen Updater mehr. Die neueste Version findet Ihr immer aktuell im Farbstoff Discord-Channel #news-bugs-links-helper. 

Diese ladet ihr herunter. Bei den meisten wird er wahrscheinlich im Download Verzeichnis abgelegt. Es kann durchaus sein, dass die Version im Download eine veraltete ist. Das macht aber nichts, da sich der Helper beim erste Start selbst updatet.

Ihr kopiert nun die RSLHelper.exe in das von Euch neu erstellte Verzeichnis. Dann startet Ihr direkt aus diesem Verzeichnis den Helper als Admin und der wird nun alle Dateien herunterladen, die für den RSLHelper notwendig sind. Er wird auch updaten, sich selbstständig schließen und neu starten.

Wenn der Helper einwandfrei arbeitet, könnt Ihr Euch natürlich einen neuen Shortcut anlegen. Das Verzeichnis habt Ihr Euch ja gemerkt!

<a name="rechte"></a>
## Wie lege ich die Adminrechte fest?

Ihr öffnet die Eigenschaften der rslhelper.exe, geht auf den Karteireiter »Kompatibilität« und setzt den Haken bei »Programm als Administrator ausführen«. Dann bestätigt ihr die Einstellungen.

![](https://github.com/FarbstoffRSL/RSL-Helper/blob/master/adminrechte.jpg)

<a name="update"></a>
## Das Update hat nicht funktioniert. Was soll ich tun?

Schließ den RSLHelper und starte die »finishupdate.bat«". Diese Batchdatei löscht die alte rslhelper.exe, benennt die rslhelpernew.exe um und startet anschließend den RSLHelper.

<a name="start></a>
## Der RSLHelper läuft, aber das Spiel startet nicht. Was ist da los?

Es kann vorkommen, dass der Start von PlariumPlay sehr lange braucht. Wartet etwa 5 Minuten ab. Ist das Spiel dann noch nicht gestartet, schließt den RSLHelper und startet ihn erneut.

<a name="socket_fehler"></a>
## Ich bekomme eine Socket Fehlermeldung, was soll ich machen?

Diese Fehlermeldung besagt, dass Ihr ein Problem mit der Verbindung zum Update Server habt und diesen dadurch schwerer oder, in Einzelfällen, gar nicht erreichen könnt. Überprüft bitte, ob in Euren Firewalleinstellungen der Port 8989 freigeschaltet ist. Das kann auch in den Einstellungen Eures Routers so sein. Alternativ dazu könnt Ihr eine andere Internetverbindung aufbauen (z.B. Handy-Tunnel oder VPN) und es dann noch einmal versuchen.

<a name="code5_fehler"></a>
## Ich bekomme beim Start des Helpers eine Code 5 Fehlermeldung. Was nun?

Bei dieser Fehlermeldung fehlt Euch im Normalfall das Visual C++ Redist Packet, welches Ihr von Microsoft kostenlos downloaden könnt. Nach der Installation dieses Packetes und anschließendem Neustart des PCs sollte der Fehler verschwunden sein. Auch, wenn das Packet schon auf Eurem Rechner installiert ist, half bisher immer eine Neuinstallation von VC++.

Das C++ Runtime Packet bekommt Ihr hier: https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170

<a name="sicherheit"></a>
## Mein Virenscanner meldet einen Virus oder Trojaner im Helper! Was ist mit meiner Sicherheit?

Da der Helper als .exe heruntergeladen wird, springen Virenscanner gern darauf an und melden vermeintliche Viren oder Trojaner. Der Helper ist natürlich nicht von Microsoft verifiziert, das würde Unsummen kosten. Hier müsst Ihr Eurem Virusprogramm beibringen, dieses Programm bzw. die Programme trotzdem zuzulassen. Farbstoff hat nie und wird nie einen Trojaner oder Virus einbauen.

Letzter Virentest hier: https://www.virustotal.com/gui/file/085432e99869f060185cba8e91c742eb74b3cb897cccdb314346899cdb812017?nocache=1

Stellt in den Einstellungen Eures Virenscanners eine Ausnahme für rslhelper.exe und updatecopy.exe ein.

<a name="antivirus"></a>
## Ich bekomme Zugriffsfehler, wenn ich den Helper starte und dieser updaten will. Warum?

Höchstwahrscheinlich blockt Euer Virenscanner die Ausführung von rslhelper.exe. Stellt in Eurem Antivirus Programm eine Ausnahme für das Programm ein und startet dann den RSL Helper erneut.

<a name="herunterladen"></a>
## Ich kann die Datei nicht herunterladen. Mein Browser sagt immer, dass das eine unsichere Datei ist.

Hier gibt es, je nach Browser, immer die Möglichkeit, den Download trotzdem zuzulassen. Es ist eine ähnliche Warnung, wie bei den vermeintlichen Viruswarnungen. Da müsst Ihr bei Google nachsuchen, wie es bei Eurem Browser funktioniert.

<a name="nicht_eingeloggt"></a>
## Ich bekomme immer eine "Not logged in" oder "Nicht eingeloggt" Fehlermeldung, wenn ich den Updater starten will

Dann benutzt Du noch eine alte Version und hast Dich nicht an diese Anleitung gehalten. Bitte scrolle nach oben und befolge die Anweisungen. ;)

<a name="rslhelpernew"><a>
## Ich habe keine rslhelper.exe in meinem Verzeichnis, aber eine rslhelpernew.exe. Ist das richtig?

Nein, das ist nicht richtig. Das bedeutet, dass das Update der rslhelper.exe nicht geklappt hat. Meist liegt das an fehlenden Rechten für die finishupdate.bat

<a name="keine_helden"></a>
## Ich habe den Helper gestartet, er sagt aber "No champion data". Was mache ich falsch?

Einmal einen Lauf im Raid (Kampagne oder Dungeon, ganz wie Ihr wollt) mit Raid starten. Der Helper holt sich dann die Daten und zeigt diese nach erfolgtem Lauf an.

Sollte diese Meldung im Multi Level XP auftreten, dann überprüft bitte, ob Ihr auch wirklich Champions mit Level 1 zur Verfügung habt.

<a name="crashes"></a>
## Wenn ich den Helper öffne, stürzt das Spiel und der Helper ab. Was kann ich machen?

Einige haben das Problem, dass das Spiel abstürzt, wenn der Helper geöffnet wird. Im Moment hilft da nur, RAID und PlariumPlay zu beenden. Danach könnt Ihr den Helper wieder starten.

1. Raid, PlariumPlay und RSL Helper beenden
2. RSL Helper öffnen

Dies muss bei jedem Neustart geschehen.

<a name="waittime"></a>
## Der Helper startet, aber ich bekomme keine Daten vom Spiel. Und nun?

Bitten den Helper, Raid und PlariumPlay schließen. Dann in das Verzeichnis Dokumente\RSLHelper\Config wechseln und die rslhelper.ini mit einem Texteditor öffnen.

Unter dem Punkt [Raid] sollte ein Eintrag sein:

StartWaitTime=1000

Sollte diese Zeile nicht dort stehen, dann kann diese einfach hinzugefügt werden.

Dieser Wert kann in 500er Schritten erhöht werden, bis die Champs beim Start des Helpers angezeigt werden.

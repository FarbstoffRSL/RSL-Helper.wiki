- [Warum werden mir keine Daten im Helper angezeigt?](#keine_daten)
- [Muss der Helper in der Firewall freigegeben werden?](#firewall_freigabe)
- [Warum habe ich Raid.exe sehr oft in meiner Firewall?](#firewall_multi)
- [Warum springt das Raid-Fenster in den Vordergrund wenn AutoSell aktiviert ist?](#autosell_springt)
- [Warum funktioniert AutoSell bei mir nicht?](#autosell)
- [Wie funktioniert das mit dem AutoSell](#howToAutosell)
- [Kann man RSL-Helper mit einem Microsoft-Online Konto nutzen?](#microsoft)
    - [Windows 10 Home Admin-Konto aktivieren](#microsoft_admin)
    - [Windows 10: Admin-Konto verwenden ](#microsoft_admin_use)
- [Das Helperfenster wird falsch angezeigt](#dpi)
- [Wie starte ich den RSL Helper permanent als Admin?](#run_as_admin)


***

<a name="keine_daten"></a>
## Warum werden mir keine Daten im Helper angezeigt?
Dies kann verschiedene Gründe haben.  
[mehr Infos folgen]

<a name="firewall_freigabe"></a>
## Muss der Helper in der Firewall freigegeben werden?
Nein, der Helper greift aktuell nur auf die Raid.exe zu und greift den Traffic ab. Er baut keine Verbindung zum Internet auf. Somit ist eine Freigabe in der Firewall nicht notwendig.

<a name="firewall_multi"></a>
## Warum habe ich Raid.exe sehr oft in meiner Firewall?
Das liegt an der den Updates die von Plarium kommen. Immer wenn ein neues Update von Plarium erscheint, wird ein neuer Ordner erstellt (220, 221, 222, 223... usw) in den dann die neue Raid.exe kommt. Dann wird dieser Ordner in der Firewall freigegeben. Typischerweise passiert das wenn Ihr den Client startet und er das erste mal versucht auf das Internet zuzugreifen. Dann bekommt man diese typische Meldung ob man das zulassen möchte. Hier wird der alte Eintrag nicht entfernt. Aber wenn Ihr wollt könnt Ihr diese Einträge aus der Firewall löschen da diese nicht weiter benötigt werden.

<a name="autosell_springt"></a>
## Warum springt das Raid-Fenster in den Vordergrund wenn AutoSell aktiviert ist?
Normal hat der Raid Client eingebaute Tastenkürzel mit denen viele Sachen gemacht werden können wir zb. in den Fenstern hin und her springen, Auto an und aus schalten, Skills der Champs auswählen die genutzt werden sollen usw. Leider gibt es für die Artikel Verkaufen Funktion kein solchen Shortcut. Somit muss hier der Mausklick simuliert werden. Aus diesem Grund öffnet sich das Fenster, die Maus springt an entsprechende Stelle im Fenster und führt die benötigten Clicks aus. Deshalb wird, wenn man Verkaufen an hat, die Maus benötigt und darum springt das Fenster in den Fordergrund.

<a name="autosell"></a>
## Warum funktioniert AutoSell bei mir nicht?
Wenn man die Funktion **AutoSell** verwenden möchte und sie anklickt, dann wird das Fenster auf eine bestimmte Größe gebracht.   
Grund dafür ist, viele Spieler haben unterschiedliche Monitor-Größen. Somit wäre beim Klick auf die Verkaufsfläche immer eine andere Koordinate die richtige. Um das zu umgehen, wir der Client auf eine bestimmte Große gesetzt. So sind die Koordinaten in dem Fenster auf jedem Bildschirm gleich und ein sauber Verkauf kann gewährleistet werden. Wenn du also diese Funktion verwendest, darfst du das Fenster (so lange er verkaufen soll) nicht Maximieren oder in eine andere Größe bringen. Wenn du die Größe ausversehen geändert hast, deaktiviere und aktiviere den Verkauf erneut.

<a name="howToAutosell"></a>
## Wie funktioniert das mit dem AutoSell?
Beim Klick auf **AutoSell Artefacts** wird die Größe des Fensters angepasst. Um Einstellungen vorzunehmen, auf **Setup AutoSell** klicken und entsprechende Einstellungen vornehmen.  
Wenn man 5* auswählt, werden alle Artefakte inkl. der 5* Artefakte verkauft. Man kann den Seltenheitsgrad noch eingrenzen.  
Bei der Auswahl der Flat-Stats werden alle Items verkauft die in Ihren Main-Stat die ausgewählten Flat-Stats haben.  

### Ausnahmen: 
Waffen, Helme und Schilde und Artefakte dessen Flat-Stat Geschwindigkeit ist. Auch Artefakte mir Geschwindigkeit in den Sub-Stats werden nicht verkauft.

<a name="microsoft"></a>
## Kann man RSL-Helper mit einem Microsoft-Online Konto nutzen?
Ja, Ihr Müsst in die "Computerverwaltung" gehen, dann in die "Lokalen Benutzer und Gruppen". 
Dort sollte im Ordner "Benutzer" euer Account stehen, den Ihr aktuell nutzt. 

Dieser muss im Ordner "Gruppen" in der Gruppe "Administratoren" hinzugefügt werden, damit Ihr die Rechte bekommt. 
Danach einmal den Rechner neustarten und erneut versuchen. 

**Solltet Ihr aus fehlenden Rechten euren Account nicht hinzufügen können führt vorher dieses aus um euch eine lokales Adminkonto einzurichten** 
<a name="microsoft_admin"></a> 
### Windows 10 Home Admin-Konto aktivieren
Unter Windows 10 Home existiert der Eintrag in der Computerverwaltung nicht. Hier müssen Sie den Umweg über die Kommandozeile gehen. Der Umweg funktioniert natürlich auch unter Windows 10 Pro. Zur Aktivierung des Administrator-Kontos rufen Sie nach dem Drücken der "Windows"-Taste+X die Eingabeaufforderung (Administrator) bzw Powershell (Administrator) in aktuelleren Windows-10-Versionen auf. Dort geben Sie nun folgenden Befehl ein:

```net user administrator /active:yes```

Über

```net user administrator [passwort]```

können Sie das Admin-Konto auch mit einem Passwort schützen. Ersetzen Sie dabei ```[passwort]``` einfach durch das gewünschte Passwort.

<a name="microsoft_admin_use"></a>
### Windows 10: Admin-Konto verwenden  
Sobald Sie das Administrator-Konto aktiviert haben, können Sie sich über das neue Konto mit dem Benutzernamen **Administrator** als solcher auf dem Windows-10-Rechner anmelden. Sollten Sie das Admin-Konto mit einem Kennwort geschützt haben, dann müssen Sie dabei das festgelegte Kennwort bei der Anmeldung eingeben.  

Wenn Sie das Administrator-Konto nicht mehr benötigen, dann können Sie es in der Eingabeaufforderung (Administrator) nach Eingabe des folgenden Befehls wieder deaktivieren:

```net user administrator /active:no```

<a name="dpi"></a>
## Das Helperfenster wird falsch angezeigt
Das Problem liegt in der Regel an der Auflösung bzw. an der Skalierung. Das Tritt dann auf denn die Skalierung nicht bei 100% steht. Jedoch steht sie ja meistens aus einem bestimmten Grund auf den entsprechenden Einstellung. um das Problem jetzt zu beheben, geht man wie folgt vor.  
Rechte Maustaste auf die RSL_Helper.exe, dann auf den Tab **Kompatibilität**. Dort klick man dann auf **Hohe DPI-Einstellungen ändern**  
![dpi_one](https://raw.githubusercontent.com/Dwza/Farbstoff-RSL-Helper/assets/EigenschaftenSetupRSLHelperDpi.png)  
worauf sich ein weiteres Fenster öffnet. In diesem dann unten einen Haken bei **Hohe DPI-Skalierung überschrieben** setzen und in der Dropdownliste wählt man dann System (erweitert).  
![dpi_two](https://raw.githubusercontent.com/Dwza/Farbstoff-RSL-Helper/assets/EigenschaftenSetupRSLHelperDpi2.png)  
Dann alles mit OK bestätigen und den Helper starten. Dann sollte das Skallierungsproblem keines mehr sein.
<a name="run_as_admin"></a>
## Wie starte ich den RSL Helper permanent als Admin?

Mit der rechten Maustaste auf die RSL_Helper.exe klicken und auf den Tab **Kompatibilität** wechseln.  
Dort dann auf **Programm als Administrator ausführen** klicken  

![as_admin](https://raw.githubusercontent.com/Dwza/Farbstoff-RSL-Helper/assets/RSLHelperAsAdmin.png)  

mit **OK** bestätigen.  
Von nun an sollte das Programm immer als Admin gestartet werden.


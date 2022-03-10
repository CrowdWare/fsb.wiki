Nach dem Du die Anwendung nun gestartet hast, werden wir ein neues Projekt anlegen.  
Fülle hierfür einfach die Felder im Dialog aus. Du kannst die Werte später unter Einstellungen noch anpassen und das Thema unter Aussehen neu auswählen.  
Standardmässig wird für das Projekt ein Verzeichnis unterhalb des Installtionspfades des FlatSiteBuilders mit dem Seiten-Titel angelegt.  
`/home/[Benutzer]/FlatSiteBuilder/sources/[Seiten-Titel]`  
Nachdem das Projekt angelegt wurde, rate ich Dir das komplette Verzeichnis, in dem das Projekt angelegt wurde auf einen anderen Platz auf Deiner Festplatte zu verlagern.  
Dieses Verzeichnis kannst Du dann komplett in die Cloud zum Beispiel auf Github.com hochladen, um es zum einen zu sichern und auch um es im Falle von Github auf Github.pages veröffentichen.  
Nachdem du das Verzeichnis verschoben hast, kannst Du das Projekt erneut laden, in dem Du im Dashboard auf **Load** klickst.  

### Inhalt bearbeiten
Wechsel hierzu in der Navigation auf Inhalt.  
Im Arbeitsbereich siehst Du nun eine Liste mit Seiten. In diesem Fall ist dort ein Eintrag mit der Bezeichnung Index zu sehen.  
Dies ist die Landingpage für Deine Webseite.  
Die Quelldatei für diese Seite findest Du unter:  
`[ProjektPfad]/pages/index.qml`  Siehe [Quelldateien](https://github.com/CrowdWare/fsb/wiki/Quelldateien)  

Mit einem Doppelklick auf den Listeneintrag oder mit einem Klick auf das Element-Bearbeiten-Symbol öffnest Du den Seiten-Editor.  

Der Seiten-Editor zeigt zum einen ein paar Attribute, wie Titel und Autor und zum anderen ist der Inhalt in Sektionen, Zeilen, Spalten und Module unterteilt.  
Zusätzlich kann noch das Menu für diese Seite ausgewählt werden und das Muster.   
Zurzeit gibt es allerings nur ein einziges Menü. Und bei einer Seite wählt man eigentlich das Muster **default** und bei Beiträgen das Muster **post**. Hierzu später mehr, bei [Mehrsprachigkeit](https://github.com/CrowdWare/fsb/wiki/Mehrsprachigkeit).  

### Sektionen  
Mit Sektionen unterteilen wir die Seite thematisch. Jede Sektion sollte eine Überschrift haben und dort drunter dann Text und Bilder.  
Sektionen können auch in voller Breite dargestellt werden, um zum Beispiel eine Slideshow (Dia-Show) anzuzeigen oder um eine Grafik über die ganze Breite anzuzeigen, während die Texte eher in einem einheitlichem Rahmen mit fester Breite platziert werden.  

### Zeile  
Eine Sektion kann man in mehrere Zeilen einteilen. Mit einer Zeile wird somit die Sektion thematisch unterteilt.  

### Spalten
Eine Zeile kann wiederum in mehrere Spalten unterteilt werden.  
Man kann zum Beispiel links eine Grafik anzeigen und rechts daneben einen Text zu der Grafik platzieren.  
Man kann im Spalten-Einfügen-Dialog aus 11 Mustern eine Spaltenanordnung auswählen.  
Diese Spalten passen sich dann je nach Gerät, auf dem die Webseite angezeigt wird, automatisch an die Breite des Gerätes an (responsible).  
Werden auf einem Desktop Computer bis zu 4 Spalten angezeigt, so sieht man auf dem Mobil-Telefon lediglich eine Spalte und die anderen drei Spalten werden untereinander angezeigt.  

### Module
Als Module kann man zwischen Text (einfaches HTML und Javascript), Markdown (eine sehr simple Formatierungssprache), einem Bild-Editor, einem Karussel und diversen anderen Modulen, die als Plugins nachinstalliert werden können, auswählen.  
Wir werden im weiteren Verlauf den Markdown-Editor verwenden, der es unter anderem auch ermöglicht, einfaches HTML zu benutzen.  

### Markdown  
Im Markdown-Editor kann Du ganz einfach Texte eingeben, die auf Deiner Webseite angezeigt werden sollen.  
Möchtest Du ein Wort in **Fettschrift** anzeigen, dann fügst Du vor und hinter dem Wort zwei Sterne '**' ein.  
Möchtest Du ein Wort *kuriv* anzeigen, dann fügst Du vor und hinter dem Wort ein Stern '*' ein.
Du kannst das Wort auch mit einem Doppelklick markieren und den entsprechenden Button oberhalb des Eingebafeldes klicken, damit automatisch die jeweiligen Sterne eingefügt werden.  

Der Button Link fügt ein Beispiel für einen Hyperlink (Referenz auf eine andere HTML-Datei) ein.  
Der Button Bild fügt eine Beispiel für ein Bild ein.
Der Bitton Tabelle fügt ein Beispiel für eine Tabelle ein.  
Die Beispiele müssen dann nur noch manuell angepasst werden. Bei dem Hyperlink sollte dann zum Beispiel eine vollständige URL (Internetadresse) eingegeben werden. Und bei dem Bild sollte ein relativer Pfad auf ein Bild eingegeben werden, welches auch dem selben Server liegt oder ein absoluter Pfad (inkl. https://), sollte die Grafik auf einem anderen Server liegen.  

Möchte man eine Überschrift anzeigen, so setzt man vor die Überschrift ein Rautesymbol '#'.  
Für einen Untertitel nimmt man zwei Rauten '##' und für einen Unter-Untertitel drei Rauten '###'.  

Mehr Details zu Markdown findest Du hier in der [Markdown Dokumentation](https://www.markdownguide.org/basic-syntax/)  


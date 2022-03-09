Willkommen in der FlatSiteBuilder Dokumentation!
Vielen Dank für Dein Interesse an unserem Content Management System.

## Installation
Bevor Du FlatSiteBuilder verwenden kannst, müsst Du es herunterladen.
Die Releases befinden sich hier: https://github.com/CrowdWare/fsb/releases
### Linux
Lade einfach die Datei FlatSiteBuilder.setup herunter und führe sie auf Deinem Computer aus. (Datei speichern als)
Wenn es nicht lauffähig sein sollte, musst Du die Rechte für diese Datei im Terminal setzen.
`chmod +x FlatSiteBuilder-Linux-2.2.0.Setup`
Dann kannst Du das Setup per Doppelklick auf das Icon oder mit diesem Befehl im Terminal ausführen.
`./FlatSiteBuilder-Linux-2.2.0.Setup`
Befolge die Anweisungen auf dem Bildschirm, um alle Dateien zu entpacken.

## Ausführen der App
Um die App auszuführen, musst Du in das Installationsverzeichnis wechseln.
`cd /home/[Benutzer]/FlatSiteBuilder`
So führst Du die ausführbare Datei aus.
`./FlatSiteBuilder`

## Übersicht
Der FlatSiteBuilder besteht im wesentlichen aus zwei Bereichen. Der Navigation, welche standardmässig auf der linken Seite des Bildschirms zu finden ist und dem Arbeitsbereich, der den größten Teil des Bildschirms einnimmt.  
Im Grunde genommen diente uns Wordpress als Vorlage für den FlatSiteBuilder. Wenn Du Wordpress bereits kennst, dann wirst Du Dich hier schnell Analogien erkennen.  
Der Unterschied ist, das Wordpress komplett im Browser läuft und der FlatSiteBuilder lokal auf deinem Rechner läuft, was die Performance beim Erstellen von Webseiten dratisch erhöht. Auch ist es ein Vorteil, das die Änderungen erst nach dem Publishen online verfügbar sind.

### Dashboard
Auf dem Dashboard kannst du ein Projekt laden (Load), ein Projekt neu erstellen (Create New), die Vorschau für die Webseite öffnen (Preview), das Webseite neu generieren (Build Site) und sie veröffentlichen (Publish).  
 
### Inhalt
Hier kannst Du Seiten und Beiträge erstellen und bearbeiten.   
Seiten sind Webseiten, die einen festen Platz im Webauftritt bekommen, während Beiträge die so genannten Blog-Einträge darstellen.  
Blogs können wie Neuigkeiten auf einer Seite als Liste in Kurzform dargestellt werden und der Nutzer kann dort in der Liste auf den Beitrag klicken, um die Details (den kompletten Beitrag) zu sehen.  

### Aussehen
Hier kannst Du die Menus bearbeiten und das Thema (Muster) wechseln.

### Einstellungen
Hier kannst Du die ein paar Eigenschaften der Webseite einstellen.


## Erste Schritte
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
`[ProjektPfad]/pages/index.qml`  
QML bedeutet, das die Datei mit **Q**T **M**arkup **L**anguage gespeichert wurde. Dies ist eine Textdatei mit einem Format, das JSON sehr ähnlich ist.  
Das Projekt selber wird in der Datei `Site.qml` gespeichert.  
Die Menus findest Du in der Datei `Menus.qml`.  
Blogbeiträge werden im Verzeichnis `posts` abgelegt.  

In dem Verzeichnis `layouts` kannst Du später Layout-Dateien ablegen, um entweder die standardmässigen Layouts des Themas zu überschreiben oder aber eigene Layouts nutzen zu können. Dazu später mehr.

Im dem Verzeichnis `includes` kannst Du später HTML-Datei ablegen, die Du als Vorlage in einer LayoutDatei einfügen kannst. Auch können hier include-Dateien vom Thema abgelegt werden, mit der die include-Dateien vom Thema überschrieben werden. Auch hierzu später mehr.  

In dem Verzeichnis `content` kannst Du Dateien ablegen, die dann auf der Zielwebseite im Wurzelverzeichnis landen. Hier kannst Du z.B. PDF-Dateien ablegen oder im Falle von Github-Pages die Datei CNAME, in der der Domainname abgelegt wird.  

In dem Verzeichnis assets werden CSS (Cascading Style Sheets), JS (JavaScript), FONTS (Schriftarten) und Grafiken abgelegt.  

Und zu guten Letzt wird die Webseite beim Generieren im Verzeichnis `docs` abgelegt. Hier findest Du zb. die Datei index.html, die Du mit einem Doppelklick in Deinen Browser laden kannst.  
Den Pfad für das Verzeichnis kannst Du unter Einstellungen anpassen. Bei Github-Projekten bietet es sich an, das Verzeichnis docs ein Verzeichnis höher anzulegen. `../docs`

Im nachfolgenden Github Repo siehst Du, wie wir die Verzeichnisskruktur für unsere Verein angelegt haben:  
[https://github.com/CrowdWare/web](https://github.com/CrowdWare/web)  
Dort gibt es ein Verzeichnis mit dem Namen **web**, indem sich die Quelldateien für das Webseiten Projekt befindet und auf gleicher Ebene befindet sich hier das Verzeichnis **docs**, in dem die Webseite gehostet wurde.  
Unter Github, Settings, Pages haben wir nun das Verzeichnis **docs** aus dem Master-Branch ausgewählt, um die Webseite zu hosten.  

![](http://fsb.crowdware.at/assets/images/pages.png)  


### Thema überschreiben
#### Layout überschreiben
Todo
#### Include überschreiben
Todo
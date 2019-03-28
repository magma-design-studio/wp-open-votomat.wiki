Gehe zu `Open Votomat › Settings`

***

# Design

## Theme / Template

Mit diesem Plugin werden zwei Templates geliefert: _twentynineteen_ und _twentyfourteen_.

### _twentyfourteen_ 

_twentyfourteen_ ist das Template, das zur Kommunalwahl 2014 verwendet wurde. Es wurde damals mit dem PHP-Framework _symfony_ umgesetzt und für diese Plugin-Umsetzung portiert. Dieses Template wird nicht mehr weiterentwickelt.

### _twentynineteen_

_twentynineteen_ ist das das Template zur Kommunalwahl 2019 und basiert auf dem Frontend-CSS-Framework [_Bootstrap_](https://getbootstrap.com/).

### Dein eigenes Template

Um das Template zu überschreiben, lege einen Ordner mit dem Namen `wpov` in deinem Theme-Verzeichnis (oder Child-Theme) an. So vermeidest Du, dass Deine Anpassung beim nächsten Update überschrieben wird.

## Rolle

An dieser Stelle kann zukünftig die Art der Integration gewählt werden. Zur Zeit kann lediglich _Selbstständig_ gewählt werden. Darüber werden alle Einstellungen des Themes überschrieben (aber nicht gelöscht).

Eine Einbindung per Shortcode oder Widget ist geplant.

# Inhalte

## App-Name

Standard: _kein_

Der Begriff, der an dieser Stelle hinterlegt wird, dient Wortmarke / Logo in der Kopfzeile oben links.
Wenn kein Logo definiert wurde, wird der App-Name an dessen Stelle eingesetzt.

## Show GitHub-Link _(optional)_

Standard: _nein_

GitHub ist eine Software-Entwicklungs-Plattform. Auf dieser Website stellen wir den Programmcode frei zur Verfügung, damit Interessent*innen mitarbeiten und es so verbessern können.
Damit möglichst viele von diesem Plugin erfahren, würden wir uns freuen, wenn Du dieses Häkchen auswählst.

## Logo _(optional)_

Standard: _kein_

An dieser Stelle kannst Du das Logo deines Projekts hinterlegen. Als Bildformat eignen sich JPEG und PNG im Farbmodus RGB.

## Intro Text _(optional)_

Standard: _kein_

Dieser Text erscheint auf der Startseite deines Projekts. Hier kannst du z.B. einen kurzen oder langen Einleitungstext formulieren.

# Sponsoren _(optional)_

Standard: _keine_

Wenn dein Projekt von Organisationen, Unternehmen o.ä. unterstützt wird, oder du über die Absender*innen informieren möchtest, kannst du an dieser Stelle deren Logos und Websites hinterlegen.

## Sponsor hinzufügen

Bei jedem Sponsor es die Möglichkeit einen Namen, ein Logo und eine URL zur Website zu hinterlegen. Alle diese Werte sind optional – sinnvollerweise sollte aber zumindest ein Logo oder ein Name hinterlegt sein.

Das Feld `Überschrift vor diesem Sponsor` dient als Zeilentrenner, wenn z.B. zwischen Hauptsponsoren und Nebensponsoren unterschieden werden soll.

Über das Feld `Spaltenbreite` kann der Raum, die das Logo oder der Name einnimmt definiert werden. Dafür ist wichtig zu wissen, dass Website auf einem 12-spaltigen Raster basiert. Wenn ich nun für meinen Sponsor 2 Spalten auswähle, erhält dieser Platz über zwei Spalten. Ein eventuelles Logo wird dann auf diese Größe skaliert.

In der mobilen Ansicht oder auf Ausgabegeräten mit kleineren Bildschirmen verhält sich das Layout responsiv. D.h. die Ausgabe passt sich automatisch über Skalierungen und Umbrüche an, um eine entsprechend optimierte Darstellung zu erreichen.
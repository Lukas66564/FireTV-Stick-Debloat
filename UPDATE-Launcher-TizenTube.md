# Update: Neuer Launcher und werbefreies YouTube

Das ursprüngliche Konzept aus der [README](README.md) wurde übernommen: Debloating über ADB, Blockierung auf DNS-Ebene über Pi-hole. Hier steht nur, was dazugekommen ist.

## Ziel

Ich wollte die normale Amazon-Startseite durch einen eigenen Launcher ersetzen. Amazon macht das aber absichtlich schwer, damit man im eigenen Ökosystem bleibt.

## Was nicht funktioniert hat

Ich habe mehrere normale Wege ausprobiert, bevor ich zu der Lösung unten gekommen bin:

- Die Amazon-Startseite einfach per `pm disable-user` deaktivieren: ging nicht, das Paket ist geschützt.
- Die Home-Taste der Fernbedienung umleiten: ging ebenfalls nicht.
- Ein Skript auf einem dauerhaft laufenden Server, das per ADB erkennt, wenn die Amazon-Startseite offen ist, und automatisch den neuen Launcher öffnet: Das hat zwar funktioniert, war aber extrem unzuverlässig und keine echte Lösung.

## Wie ich es am Ende gelöst habe

An dieser Stelle muss ich ehrlich sein: Ich habe nicht selbst verstanden, was technisch passiert ist. Ich habe zuerst **Wolf Launcher** per ADB-Sideload installiert. Um die Amazon-Startseite trotzdem loszuwerden, habe ich mit dem KI-Modell **DeepSeek V4.1 Flash Uncensored** einen temporären Root-Exploit für den Fire TV Stick erstellt und ausgeführt. Damit konnte ich den eigentlich geschützten `pm disable-user`-Befehl doch noch auf die Amazon-Startseite anwenden.

Die technische Zusammenfassung dazu stammt komplett von der KI, nicht von mir, und ich gebe sie deshalb als eigenen, klar abgegrenzten Abschnitt wieder:

> Es handelte sich um einen Kernel-Exploit (CVE-2026-43499), der eine Schwachstelle in der Futex-Priority-Inheritance-Logik des Kernels ausnutzt, um temporär Root-Rechte zu erlangen. Der Exploit patcht nur die Rechte des eigenen Prozesses, führt den gewünschten Befehl als Root aus und ist danach wieder verschwunden. Es entsteht keine dauerhafte Root-Shell, SELinux bleibt aktiv, und es wird nichts am Systempartition verändert. Deshalb übersteht die Änderung Neustarts, ohne dass der Stick dauerhaft "gerootet" bleibt oder ein Risiko für einen Bootloop entsteht.

Root bestand also nur für den einen Moment, in dem der Befehl ausgeführt wurde. Nach dem Neustart des Fire TV Sticks war die Amazon-Startseite weg, und Wolf Launcher startete automatisch.

## FLauncher statt Wolf Launcher

Nachdem die Amazon-Startseite weg war, konnte ich ganz normal zwischen Launchern wechseln, ohne weitere Tricks. Ich habe daraufhin mehrere Launcher ausprobiert und bin am Ende bei **FLauncher** gelandet, den ich jetzt dauerhaft nutze.

## Werbefreies YouTube mit TizenTube/Cobalt

Zusätzlich habe ich **TizenTube Cobalt** in der Fire-TV-Version per ADB-Sideload installiert. Damit kann ich YouTube jetzt ohne Werbung schauen, inklusive SponsorBlock.

## Alexa-Steuerung

Den Fire TV Stick lasse ich jetzt wieder direkt über Alexa steuern, inklusive Steuerkreuz und den normalen Tasten. Das funktioniert inzwischen von Haus aus, ohne Umweg. Den Home-Assistant-Server, den ich dafür genutzt hatte, habe ich deshalb wieder entfernt.

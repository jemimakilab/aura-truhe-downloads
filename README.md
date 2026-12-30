# Aura-Truhe – Android-Downloads

Dieses Repository stellt die installierbaren Android-Versionen von Aura-Truhe bereit. Es enthält **keinen App-Quellcode**. Der Quellcode wird separat und nicht öffentlich verwaltet.

## Aktueller Download: 0.5.1

- [Android-APK herunterladen](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.5.1/aura-truhe-v0.5.1.apk)
- [Release-Hinweise und Downloads](https://github.com/jemimakilab/aura-truhe-downloads/releases/tag/v0.5.1)
- [SHA-256-Prüfsumme](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.5.1/SHA256SUMS-0.5.1.txt)

Version 0.5.1 ist ein Vorabrelease. Neu ist der Daily Login: Vom 1. bis 28. jedes Monats wartet täglich ein Türchen mit 5.000 Essenz und 15 Minuten Autoklicker; nach 7, 14, 21 und 28 abgeholten Tagen gibt es zusätzlich 1, 2, 3 und 4 Stunden Autoklicker, nach allen 28 Tagen außerdem 100.000 Essenz. Vom 1. bis 3. Januar steigt auf der Truhenseite ein buntes Neujahrs-Feuerwerk hinter der Truhe auf, abschaltbar in den Einstellungen. Darin verstecken sich vier seltene Figuren: Nur eigene Tipps können sie auslösen, und beim ersten Fang gibt es die passende Truhe. Die Meisterschaft hat jetzt zehn Stufen von Bronze bis Unendlichkeit, weiterhin reine Zierde. Beim ersten Start an jedem neuen Tag legt die App eine Sicherung des Spielstands im eigenen Speicher an und behält die letzten sieben Tage; wiederherstellen oder teilen lässt sie sich im Profil unter Einstellungen → Spielstand. Behoben sind abgeschnittene Wortenden bei eingeschalteter Android-Fettschrift und der Rückkehr-Bericht, der manchmal leer noch einmal aufging. Chancen aller Auren und Autoklicker und das Ziehtempo sind unverändert. Weiterhin enthalten sind die vier Reiter Truhe, Sammlung, Ziele und Profil, Autoklicker-Pause, die große Fundanzeige ab 1:500.000, Mythen-, Zeitfenster- und Weihnachts-Auren, Adventskalender, Erfolge mit Einblendung, Uhrschutz, Tipp-Ladeleiste, Sprüche und Pech-Meter. Die App fragt nur nach Internet, Netzwerkstatus, Vibration und Audio-Einstellungen. Alle Neuerungen sind in der App im Profil unter Einstellungen → Über erneut lesbar. Bestehende Spielstände und verdiente Freischaltungen bleiben erhalten.

## Installation und Updates

1. Vor einem Update zur Sicherheit den Spielstand in der App exportieren und außerhalb der App speichern.
2. Die Datei `aura-truhe-v0.5.1.apk` herunterladen und auf Android öffnen. Falls nötig, die Installation aus dieser Quelle erlauben. In Obtainium diese Repository-Adresse als Quelle nutzen und Vorabversionen einschließen.
3. Eine vorhandene, kompatibel signierte Aura-Truhe ab 0.1.0-alpha.1 kann aktualisiert werden. Nicht vorher deinstallieren und keine App-Daten löschen, da dabei lokale Spielstände verloren gehen können. Die Updates 0.4.1 → 0.4.2 → 0.4.2.1 → 0.4.3 → 0.5.0 → 0.5.1 wurden im Android-Emulator mit erhaltenem Spielstand geprüft; ein neuer physischer Handytest steht aus.

Paketkennung: `de.jemimakilab.auratruhe`. Enthaltene Architekturen: ARM64 und x86_64. Die ursprüngliche, anders signierte Referenz-App ist kein kompatibles In-place-Update-Ziel; hier ist ein expliziter Spielstandexport/-import erforderlich.

## Download prüfen

SHA-256 der APK 0.5.1:

`8c4d8bff42beff7ec433c5fc61d5196f65ce24bca6cfb6b8c796203d41302108`

Unter Linux mit APK und Prüfsummendatei im selben Ordner:

    sha256sum -c SHA256SUMS-0.5.1.txt

Die bei GitHub automatisch angezeigten Dateien „Source code (zip/tar.gz)“ enthalten ausschließlich die Dateien dieses Download-Repositories, nicht den App-Quellcode. Zum Installieren die APK auswählen.

Die öffentliche Bereitstellung der APK ist keine Freigabe des App-Quellcodes oder eine Open-Source-Lizenz.

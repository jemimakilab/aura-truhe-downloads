# Aura-Truhe – Android-Downloads

Dieses Repository stellt die installierbaren Android-Versionen von Aura-Truhe bereit. Es enthält **keinen App-Quellcode**. Der Quellcode wird separat und nicht öffentlich verwaltet.

## Aktueller Download: 0.4.3

- [Android-APK herunterladen](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.4.3/aura-truhe-v0.4.3.apk)
- [Release-Hinweise und Downloads](https://github.com/jemimakilab/aura-truhe-downloads/releases/tag/v0.4.3)
- [SHA-256-Prüfsumme](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.4.3/SHA256SUMS-0.4.3.txt)

Version 0.4.3 ist ein Vorabrelease und erweitert das Weihnachtsupdate. Jedes Adventstürchen gibt jetzt zusätzlich eine Stunde Autoklicker. Die Weihnachtstruhe ist in der Ruhmeshalle frei wählbar. Im Weihnachtsmodus klingeln beim Tippen zufällig drei Schlittenglöckchen. Rang- und Tipp-Leiste stehen nebeneinander, und alle offenen Zeitfenster sind sichtbar. Der Musik-Hotfix aus 0.4.2.1 ist enthalten. Seit 0.4.2: Offline-Zeit wird jetzt in Sekunden statt Minuten nachgeholt, mit exakt denselben Chancen und Funden. Bis zum 26. Dezember gibt es einen abschaltbaren Weihnachtsmodus mit Schnee und eigener Melodie. Vom 1. bis 24. Dezember gibt es einen Adventskalender mit 24 eigenen Türchen-Auren und 24 Stunden Autoklicker als Geschenk, wenn alle Türchen geöffnet wurden. Dazu kommen 17 Weihnachts-Auren für Advente, Feiertage, Silvester, Neujahr und die Weihnachtszeit sowie drei neue Wochentags-Auren (Máni, Saturn, Sunna). Weiterhin enthalten sind Mythen- und Zeitfenster-Auren, Erfolge mit Einblendung, Uhrschutz, Tipp-Ladeleiste, Sprüche und Pech-Meter. Die App fragt nur nach Internet, Netzwerkstatus, Vibration und Audio-Einstellungen. Alle Neuerungen sind in der App unter Einstellungen → Über erneut lesbar. Bestehende Spielstände und verdiente Freischaltungen bleiben erhalten.

## Installation und Updates

1. Vor einem Update zur Sicherheit den Spielstand in der App exportieren und außerhalb der App speichern.
2. Die Datei `aura-truhe-v0.4.3.apk` herunterladen und auf Android öffnen. Falls nötig, die Installation aus dieser Quelle erlauben. In Obtainium diese Repository-Adresse als Quelle nutzen und Vorabversionen einschließen.
3. Eine vorhandene, kompatibel signierte Aura-Truhe ab 0.1.0-alpha.1 kann aktualisiert werden. Nicht vorher deinstallieren und keine App-Daten löschen, da dabei lokale Spielstände verloren gehen können. Die Updates 0.4.1 → 0.4.2 → 0.4.2.1 → 0.4.3 wurden im Android-Emulator mit erhaltenem Spielstand geprüft; ein neuer physischer Handytest steht aus.

Paketkennung: `de.jemimakilab.auratruhe`. Enthaltene Architekturen: ARM64 und x86_64. Die ursprüngliche, anders signierte Referenz-App ist kein kompatibles In-place-Update-Ziel; hier ist ein expliziter Spielstandexport/-import erforderlich.

## Download prüfen

SHA-256 der APK 0.4.3:

`47aaa8f54b3a41d88e31f15ba71ef40ed72182516135f8c80577924be62f1f19`

Unter Linux mit APK und Prüfsummendatei im selben Ordner:

    sha256sum -c SHA256SUMS-0.4.3.txt

Die bei GitHub automatisch angezeigten Dateien „Source code (zip/tar.gz)“ enthalten ausschließlich die Dateien dieses Download-Repositories, nicht den App-Quellcode. Zum Installieren die APK auswählen.

Die öffentliche Bereitstellung der APK ist keine Freigabe des App-Quellcodes oder eine Open-Source-Lizenz.

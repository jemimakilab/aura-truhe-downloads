# Aura-Truhe – Android-Downloads

Dieses Repository stellt die installierbaren Android-Versionen von Aura-Truhe bereit. Es enthält **keinen App-Quellcode**. Der Quellcode wird separat und nicht öffentlich verwaltet.

## Aktueller Download: 0.5.0

- [Android-APK herunterladen](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.5.0/aura-truhe-v0.5.0.apk)
- [Release-Hinweise und Downloads](https://github.com/jemimakilab/aura-truhe-downloads/releases/tag/v0.5.0)
- [SHA-256-Prüfsumme](https://github.com/jemimakilab/aura-truhe-downloads/releases/download/v0.5.0/SHA256SUMS-0.5.0.txt)

Version 0.5.0 ist ein Vorabrelease und sortiert die Oberfläche neu. Unten stehen jetzt vier Reiter: Truhe, Sammlung, Ziele und Profil. Erfolge liegen unter Ziele, Ruhmeshalle und Statistik sind im Profil zusammengelegt, die Einstellungen öffnest du im Profil über das Zahnrad. Die Truhenseite bleibt frei, jeder Tipp auf den Bildschirm zählt; offene Zeitfenster erscheinen dort nur noch, solange dir die Aura fehlt. Die Sammlung zeigt oben, was gerade erhältlich ist, und darunter Alben. Den Autoklicker kannst du im Menü der Autoklicker-Zeile pausieren und wieder starten; pausiert landet neue Laufzeit im Vorrat. Eine neue Aura ab 1:500.000 füllt den Bildschirm, mit Fünf-Sekunden-Ring, Halten und Überspringen. Dazu kommen Meisterschaft (Bronze, Silber, Gold nach Anzahl der Funde, reine Zierde), ein ausführlicher Rückkehr-Bericht und „Letzte Funde“ im Profil. Chancen und Ziehtempo sind unverändert. Weiterhin enthalten sind Mythen-, Zeitfenster- und Weihnachts-Auren, Adventskalender, Erfolge mit Einblendung, Uhrschutz, Tipp-Ladeleiste, Sprüche und Pech-Meter. Die App fragt nur nach Internet, Netzwerkstatus, Vibration und Audio-Einstellungen. Alle Neuerungen sind in der App im Profil unter Einstellungen → Über erneut lesbar. Bestehende Spielstände und verdiente Freischaltungen bleiben erhalten.

## Installation und Updates

1. Vor einem Update zur Sicherheit den Spielstand in der App exportieren und außerhalb der App speichern.
2. Die Datei `aura-truhe-v0.5.0.apk` herunterladen und auf Android öffnen. Falls nötig, die Installation aus dieser Quelle erlauben. In Obtainium diese Repository-Adresse als Quelle nutzen und Vorabversionen einschließen.
3. Eine vorhandene, kompatibel signierte Aura-Truhe ab 0.1.0-alpha.1 kann aktualisiert werden. Nicht vorher deinstallieren und keine App-Daten löschen, da dabei lokale Spielstände verloren gehen können. Die Updates 0.4.1 → 0.4.2 → 0.4.2.1 → 0.4.3 → 0.5.0 wurden im Android-Emulator mit erhaltenem Spielstand geprüft; ein neuer physischer Handytest steht aus.

Paketkennung: `de.jemimakilab.auratruhe`. Enthaltene Architekturen: ARM64 und x86_64. Die ursprüngliche, anders signierte Referenz-App ist kein kompatibles In-place-Update-Ziel; hier ist ein expliziter Spielstandexport/-import erforderlich.

## Download prüfen

SHA-256 der APK 0.5.0:

`54d90b53ca9365b4a72d4506325400adcab7d72e4c5b64acb7125f78bbcae3bb`

Unter Linux mit APK und Prüfsummendatei im selben Ordner:

    sha256sum -c SHA256SUMS-0.5.0.txt

Die bei GitHub automatisch angezeigten Dateien „Source code (zip/tar.gz)“ enthalten ausschließlich die Dateien dieses Download-Repositories, nicht den App-Quellcode. Zum Installieren die APK auswählen.

Die öffentliche Bereitstellung der APK ist keine Freigabe des App-Quellcodes oder eine Open-Source-Lizenz.

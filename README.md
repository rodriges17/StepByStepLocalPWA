# Step by Step Local PWA

Step by Step hilft dir, Tanzfiguren mit eigenen Videos, Beschreibungen und Tags zu speichern und offline zu üben. Diese PWA speichert deine Figuren auf deinem Gerät und benötigt kein Konto.

## App öffnen und installieren

[Step by Step Local PWA öffnen](https://rodriges17.github.io/StepByStepLocalPWA/)

Unter Android kannst du die App im Chrome-Menü installieren. Auf iPhone oder iPad öffnest du sie in Safari und wählst **Teilen → Zu Home-Bildschirm hinzufügen**. Aktiviere **Als Web-App öffnen**, falls der Schalter angezeigt wird. Nach dem ersten vollständigen Laden ist sie offline nutzbar. [Installation und erste Schritte](https://rodriges17.github.io/StepByStepCloudPWA/anleitungen/installation.html)

## Figuren und Speicher

- Pro Figur kannst du mehrere Videos, eine Beschreibung, Tags und einen Lernstand speichern. Die Freitextsuche durchsucht Figurentitel. Tags und Lernstände haben eigene Filter.
- Der Lernplayer bietet Videowahl, Wiedergabegeschwindigkeit, Hoch- und Querformat, Fit/Crop sowie Gesamt- und A–B-Schleifen.
- Figuren liegen im App-Speicher oder in einem verbundenen Geräteordner. Geräteordner hängen vom Browser und seinen Berechtigungen ab.
- Einzelne Figuren lassen sich als ZIP teilen. Ein vollständiges Backup enthält zusätzlich die Lernstände.

[Figuren anlegen und üben](https://rodriges17.github.io/StepByStepCloudPWA/anleitungen/ueben.html) · [Speicher, Backup und Figuren-ZIP](https://rodriges17.github.io/StepByStepCloudPWA/anleitungen/speicher.html)

### Wechsel von der bisherigen App-Adresse

Öffne deine bisher installierte App oder die [bisherige Web-Adresse](https://rodriges17.github.io/StepByStepCloudIOS/) und exportiere in den Einstellungen ein vollständiges Backup. Stelle das Backup in der neuen App wieder her und prüfe, ob die Figuren und Videos vorhanden sind. Die neue Adresse verwendet einen eigenen Speicherpfad. Lösche die bisherige Installation und ihre Websitedaten erst nach der Prüfung.

## Entwicklung

```sh
npm ci
npm test
python3 -m http.server 4173
```

Öffne lokal [http://localhost:4173/pwa/](http://localhost:4173/pwa/). Der App-Code liegt in `pwa/`. Für die Browser-Tests beende den manuellen Server. Installiere die Browser mit `npx playwright install chromium webkit` und starte die Tests mit `npm run test:browser`. Die Medienfixtures für CI werden mit FFmpeg erzeugt. Der [Pages-Workflow](.github/workflows/pwa.yml) zeigt die Einrichtung, testet auf Chromium und WebKit und prüft nach Veröffentlichung den Importdialog auf der Live-Seite. In den Pages-Einstellungen ist **GitHub Actions** als Veröffentlichungsquelle vorgesehen.

Die aktuellen Ergebnisse stehen unter [GitHub Actions](https://github.com/rodriges17/StepByStepLocalPWA/actions/workflows/pwa.yml).

## Figuren zwischen PWAs teilen

In der Figurenübersicht **⋮ → Figur teilen** wählen. Alle Videos sind zunächst ausgewählt; einzelne können abgewählt werden. **ZIP vorbereiten** erstellt ein Paket mit unveränderten Originalvideos, Name, Beschreibung, Tags, Videonamen und Reihenfolge. Persönlicher Lernstand und interne IDs werden nicht übertragen. Maximal 250 MiB (in der Oberfläche „250 MB“), 100 Videos.

Danach **ZIP teilen** wählen, wenn das Gerät Datei-Teilen unterstützt. WhatsApp wird im Systemdialog gewählt. Alternativ **ZIP speichern** und in WhatsApp als **Dokument** anhängen. Die App lädt dabei keine Videos auf einen eigenen Server hoch.

Empfänger speichern den Anhang in „Dateien“, öffnen die PWA und wählen **Figur importieren**. Alle neuen Videos müssen in der Vorschau bestätigt werden. Erst **Figur speichern** legt eine neue lokale Figur an, mit Lernstand **Neu**. Vorhandene Figuren werden nicht überschrieben. Bei einem wiedererkannten Paket fragt die App nach, ob eine weitere Kopie angelegt werden soll. Ein Abbruch legt keine dauerhaften Videos an.

Der ZIP-Austausch funktioniert zwischen den PWAs und der aktuellen Android-App. Die native Swift-iOS-App unterstützt das Format noch nicht. Direktes Teilen und die Zuverlässigkeit großer Pakete müssen zusätzlich auf echten Smartphones geprüft werden.

### Austauschformat v1

Standard-ZIP, Methode STORE (keine Komprimierung), UTF-8-Dateinamen, ohne ZIP64, Verschlüsselung, Kommentare, Extra-Felder oder Data Descriptors. Enthalten sind `figure.json` und `videos/1.mp4` usw. `figure.json` enthält `format: "salsa-figure"`, `version: 1`, `title`, `description`, `tags` und `videos: [{path, name, type, size}]`. Unterstützte MIME-Typen: MP4, QuickTime, M4V, WebM, Ogg. Das jeweilige Gerät muss das Video zusätzlich abspielen können.

Der Import prüft Größe, Struktur, Pfade, Anzahl, CRC32-Prüfsummen und Schema vor dem Öffnen des Entwurfs. Fremde oder nachträglich neu komprimierte ZIP-Dateien werden abgewiesen. Der Wiederholungshinweis verwendet SHA-256 über normalisierte Metadaten, Größen und CRC32; er ist keine Authentizitätsprüfung. Der Fingerabdruck wird zusammen mit der Figur gespeichert und beim Bearbeiten erhalten.

# ZeroFIDO: voller Flipper-Vault als NFC-Fehlerbild

## Auf echter Hardware bestätigt, 15.12.2026

Auf einem Samsung Galaxy S20 FE 5G (SM-G781B/r8q, Android 16/API 36)
funktionierte die NFC-Verbindung zu ZeroFIDO. Die Registrierung und der
Signaturtest scheiterten jedoch an beschädigten beziehungsweise nicht
vollständig gespeicherten Schlüsseldaten auf dem Flipper.

Getestet wurde die bereits installierte lokale KaliLock-Variante mit
`versionCode=293` und eine vorhandene RogueMaster-Firmware `rm-420`,
Commit `116357db`, API 88.30. Diese Dokumentation veröffentlicht keine neue
Android-APK und behauptet keinen Hardwaretest anderer Buildstände.

## Diagnose anhand des Ablaufs

- Android hatte NFC eingeschaltet und der App die NFC-Berechtigung erteilt.
  Die gestartete Fähigkeitsabfrage blieb im Reader-Modus aktiv.
- Ein physischer NFC-Kontakt lieferte eine vollständige `CTAP_INFO`-Antwort
  mit FIDO 2.1/2.0 und `hmac-secret`. Auch `PIN_AUTH_TOKEN_OK` wurde beobachtet.
- Registrierungsversuche endeten anschließend mit `CTAP2_STATUS_0x28`
  (`KEY_STORE_FULL`), der bisherige Signaturtest mit `CTAP2_STATUS_0x2E`
  (`NO_CREDENTIALS`). Die Codes allein beweisen weder die genaue Speicherursache
  noch einen Fehler der NFC-Hardware.
- Im ZeroFIDO-Datenverzeichnis lagen mehrere 0-Byte-Dateien. Die auf Android
  gespeicherte Credential-ID entsprach einer solchen leeren Datei.
- Der Vault war entsperrt. Sein Overlay leitete
  `/ext/apps_data/zerofido` nach `/mnt/zerofido` um.
- Eine Messung über `storage_common_fs_info(storage, "/mnt", ...)` ergab
  `total_bytes=66846720` und **`free_bytes=0`**. Gleichzeitig war auf der
  SD-Karte noch reichlich Platz vorhanden. Voll war das separate
  verschlüsselte 64-MiB-Dateisystem.
- Eine separate Testdatei ließ sich zunächst mit 35 Byte schreiben und per
  Prüfsumme lesen. Nach Umbenennen über den Overlay-Pfad hatte das Ziel
  jedoch 0 Byte, ohne gemeldeten CLI-Fehler. Direktes Umbenennen innerhalb
  von `/mnt` meldete `access denied`. Damit waren Speicherung und
  Veröffentlichung der Dateien tatsächlich fehlerhaft.

`mEnableReader=false` außerhalb einer laufenden NFC-Aktion und Wechsel zwischen
Reader-Flags 135 und 0 reichen als Fehlerdiagnose nicht aus: Die App aktiviert
den Reader für die gewählte Aktion und deaktiviert ihn unter anderem beim
Pausieren oder nach deren Abschluss. Auch die ADB-Meldung, ein vorhandener
Activity-Task sei nach vorne geholt worden, belegt keinen NFC-Fehler.

## Datenbewahrende Wiederherstellung

1. Installierte APK, vorhandene Registrierung und ZeroFIDO-Daten vor Änderungen
   sichern. PINs, private Schlüssel, SharedPreferences und rohe Gerätelogs
   gehören nicht ins Repository.
2. ZeroFIDO schließen. Den tatsächlichen Vault-Status und den freien Platz im
   gemounteten Vault prüfen. Freie SD-Kapazität ist eine zusätzliche Voraussetzung,
   kein Ersatz für diese Messung.
3. Für die hier getestete Firmware die vorhandene CLI-Funktion
   `vault resize 256` verwenden. Das ist eine Funktion des angepassten
   Flipper-Firmwarestands, keine Android-/NetHunter-Funktion und keine
   universell verfügbare ZeroFIDO-Anweisung.
4. Vorhandene Staging-Dateipaare eines älteren Versuchs erhalten. Im konkreten
   Fall blockierten `.vault.resize.img` und `.vault.resize.key` den Start.
   Es gab keinen Commit-Marker; beide ungenutzten Dateien wurden unter eigenen
   Sicherungsnamen aufbewahrt. Aktive Vault-Dateien wurden dabei nicht ersetzt.
   Bei einem vorhandenen Commit-Marker stattdessen zuerst den Recovery-Zustand
   der passenden Firmware klären.
5. Den Flipper während Kopie und Prüfung angeschlossen und entsperrt lassen.
   Erst nach erfolgreicher vollständiger Verifikation wird das neue Dateipaar
   aktiviert. Die getestete Funktion behält den vorherigen verschlüsselten Vault
   als `.vault.previous.img` und `.vault.previous.key` auf der SD-Karte.
6. Freien Platz und denselben Schreib-/Umbenennungstest erneut prüfen.
   Danach ZeroFIDO wieder öffnen.
7. Bereits leere Schlüsseldateien werden durch zusätzlichen Platz nicht
   wiederhergestellt. Die betroffene Registrierung nach Sicherung durch eine
   neue ersetzen und diese mit einem separaten NFC-Signaturtest prüfen.
   Vorhandene andere Schlüssel und PIN-Konfiguration wurden nicht gelöscht.

Eine vorhandene `.counter`-Datei darf nicht einfach gelöscht oder zurückgesetzt
werden, um einen Schlüssel wieder sichtbar zu machen: Sie schützt den
Signaturzähler gegen Rücksetzung. Die Reparatur hat diese Prüfung nicht umgangen.

## Ergebnis nach der Reparatur

- Die Migration verifizierte 2.071 Dateien und 257 Verzeichnisse mit insgesamt
  59.544.019 Byte Nutzdaten und meldete `RESIZE COMPLETE 256 MiB`.
- Nachher: `total_bytes=268320768`, `free_bytes=193830912`, also rund 185 MiB frei.
- Der identische 35-Byte-Schreib-/Umbenennungstest erhielt anschließend
  Dateigröße und Prüfsumme vollständig.
- Die neue Registrierung per NFC mit Flipper-PIN lieferte eine vollständige
  Antwort und `PASSKEY_ANGELEGT`.
- Ein erneuter physischer NFC-Kontakt für die unabhängige GetAssertion-Prüfung
  lieferte **`FIDO_SIGNATUR_GUELTIG counter=1`**. Auch der gespeicherte Android-Status
  bestätigte `verified=true` und `counter=1`.

Für diesen Fehler waren weder eine neue Android-APK noch ein zusätzlicher NFC-Systempatch,
ein Werksreset oder das Löschen der App-Daten nötig. Der Test bestätigt
Registrierung und Signaturprüfung; automatische Android-Passworteingabe und
Boot-Entsperrung wurden in diesem Durchlauf nicht getestet.

# Rosenweg Karten und Google Play

Stand: 10.12.2026. Ab 1.6.8 baut `.github/workflows/release.yml` (Rosenweg/Website
`android-release.yml`) nach dem Merge auf main die APK für Rosenweg /apps und ein AAB für Google Play
(Gradle `-ProsenwegPlay=true`, eigener Lauf). Das AAB geht als Entwurf in die Spur *Interner Test*,
sobald die App (ch.rosenweg4303.karten) in der Play Console besteht; vorher Warnung und Artefakt
`rosenweg-karten-play` (erster Upload von Hand).

## Was die Play-Fassung weglässt

- **Rosenweg Updater** (`ch.rosenweg4303:updater`, kommt über `cloud`): mit `-ProsenwegPlay=true`
  ausgeschlossen, also kein `REQUEST_INSTALL_PACKAGES` und keine Update-Seite.
  `src/play/AndroidManifest.xml` entfernt das Recht zusätzlich. Dafür ist `cloud` von 0.14.0 auf
  0.15.2 gehoben (ruft den Updater nur noch per Name auf).
- `BuildConfig.ROSENWEG_PLAY` ist `true`.

## Angaben in der Play Console

1. Keine eingeschränkten Rechte (`NFC` ist normal).
2. **Prüfzugang**: Die App ist nur für Technik und Präsident (UniFi Access). Prüfer brauchen ein
   Vorführkonto oder eine Vorführung, sonst sehen sie nur den Anmeldeschirm. Empfehlung: nur
   *Interner Test*, keine Produktion.
3. **Datensicherheit**: Kartennummern und Namen gehen an den Rosenweg-Server (UniFi Access).

## Signatur

Bei *Play App Signing* den Rosenweg-Schlüssel hochladen (PEPK): `ch.rosenweg4303.permission.ANLAGE`
von Rosenweg Gerät gibt sonst nichts heraus.

# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · **Deutsch** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** ist eine Android-App zur Installation und Verwaltung von [Horizon](https://github.com/Thysrael/Horizon) auf einem eigenen VPS. Sie verbindet sich per SSH oder eingerichtetem HTTPS, installiert Horizon und den Agenten oder verbindet sich mit einem vorhandenen Agenten. Quellen, KI-Anbieter und Profile lassen sich konfigurieren; Sammlungen können manuell oder nach Zeitplan laufen.

Horizon sammelt Inhalte auf dem VPS, bewertet und filtert sie, ergänzt sie bei Bedarf, entfernt Duplikate und erstellt Ausgaben in der gewählten Sprache.

[APK herunterladen](https://github.com/DEGSOL/HorizonManager/releases/latest) · [Alle Releases](https://github.com/DEGSOL/HorizonManager/releases)

## Funktionen

- VPS-Verwaltung mit SSH-Passwort oder Schlüssel, SHA-256-Fingerprint-Prüfung, Installation und Aktualisierung des Agenten.
- Quellen wie RSS, Telegram, Reddit und Hacker News sowie Verarbeitungsprofile.
- KI-Anbieter, Modelle und API-Schlüssel; OpenRouter- und UnoRouter-Kataloge; ChatGPT-Anmeldung, sofern verfügbar.
- Manuelle oder geplante Digests, Feed, Archiv, Suche, Filter, Favoriten und Offline-Lesen.
- Aufgabenprotokolle, Diagnose, Token-Statistiken sofern gemeldet, Aufgabenabbruch und Konfigurations-Rollback.
- Verschlüsselte Backups lokaler Hovq-Daten und der VPS-Einstellungen.

## Funktionsweise

Hovq prüft den SSH-Fingerprint und tunnelt standardmäßig zu `127.0.0.1:18777` auf dem VPS. Der Agent-Port muss nicht öffentlich sein. Der Agent (FastAPI/SQLite) verwaltet API, Konfiguration, Geheimnisse, Protokolle, Warteschlange und Zeitplan und startet Horizon in einem separaten Worker. Hovq synchronisiert fertige Ausgaben und speichert Seiten für Offline-Lesen. HTTPS ist über einen eigenen Reverse Proxy und TLS möglich.

## Voraussetzungen und Installation

- Android 8.0 oder neuer.
- VPS mit Ubuntu Server 24.04 LTS oder Debian 12, x86_64/ARM64, systemd und SSH.
- Zugriff auf OS-Repositories, GitHub und PyPI. Der Installer prüft mindestens 432 MiB RAM und 1,5 GiB freien Speicher; dies garantiert keine ausreichende Leistung.
- Docker und Domain sind beim SSH-Tunnel nicht erforderlich.

1. APK aus dem [neuesten Release](https://github.com/DEGSOL/HorizonManager/releases/latest) installieren.
2. VPS in Hovq mit Adresse, SSH-Port und Benutzer hinzufügen. Passwort oder privaten Schlüssel wählen.
3. SHA-256-Fingerprint mit dem Wert im Provider-Panel vergleichen. Unbekannte Schlüssel nicht akzeptieren.
4. Installation bestätigen und bei Bedarf sudo-Passwort eingeben. Hovq überträgt Dateien per SFTP und richtet systemd, Horizon und Abhängigkeiten ein. SSH muss die Weiterleitung zu `127.0.0.1:18777` erlauben. Vorhandene Agenten können ohne Neuinstallation verbunden werden.
5. Unter **Einstellungen → KI-Verarbeitung** Anbieter und Modell wählen, API-Schlüssel hinterlegen oder – falls verfügbar – ChatGPT anmelden. Modellkatalog laden und gespeichertes Modell testen.
6. Unter **Nachrichten und Quellen** RSS, Telegram oder eine andere verfügbare Quelle hinzufügen und ein Profil wählen.
7. Sammlung starten, Fortschritt im Journal prüfen und den fertigen Digest im Feed öffnen.
8. Wochentage oder Intervall und Startzeit festlegen. Der Zeitplan läuft auf dem VPS, auch wenn Hovq geschlossen ist.

## KI, Benachrichtigungen und Backups

Profile unterstützen ausführliche oder einzeilige Nachrichtentexte. Für die erste Bewertung werden bis zu 2.000 Zeichen, für die Anreicherung bis zu 8.000 Zeichen verwendet. Tokenzahlen erscheinen nur, wenn der Anbieter sie meldet.

Benachrichtigungen unter **Einstellungen → Oberfläche → Benachrichtigungen** aktivieren und Android-Berechtigung erteilen. Bei Verbindungsverlust verbindet sich Hovq erneut; WorkManager führt Ersatzprüfungen aus.

Hovq 1.0.1 kann mit gleichem Zertifikat über 0.4.5–1.0.0 installiert werden; ältere Versionen benötigen eine Neuinstallation. App 1.0.0/1.0.1 enthält Agent 0.1.26. Lokale und VPS-Backups sind getrennt und verschlüsselt; das VPS-Backup ist kein vollständiges Systemabbild. Port 18777 nicht öffentlich freigeben.

## Quellcode

JDK 17 oder 21, Android SDK 36 und Build Tools 36.0.0:

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

Signaturvariablen: `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD`, `HM_RELEASE_KEY_PASSWORD`.

[Architektur](../../docs/ARCHITECTURE.md) · [Tests](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [Prüfung](../../docs/VERIFICATION.md)

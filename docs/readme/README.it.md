# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** è un’app Android per installare e gestire [Horizon](https://github.com/Thysrael/Horizon) sul proprio VPS. Si collega tramite SSH o HTTPS configurato, installa Horizon e l’agente oppure si collega a uno già esistente. Permette di configurare fonti e IA, avviare raccolte manualmente o secondo una pianificazione, leggere digest e gestire il server.

Horizon raccoglie contenuti sul VPS, li valuta e filtra, li arricchisce se necessario, elimina duplicati e crea digest nella lingua scelta.

[Scarica APK](https://github.com/DEGSOL/HorizonManager/releases/latest) · [Release](https://github.com/DEGSOL/HorizonManager/releases)

## Funzionalità

- Gestione VPS: SSH con password o chiave, verifica impronta SHA-256, installazione e aggiornamento agente.
- Fonti RSS, Telegram, Reddit, Hacker News e profili di elaborazione.
- Provider IA, modelli, chiavi API, cataloghi OpenRouter/UnoRouter e accesso ChatGPT se disponibile.
- Avvio manuale o pianificato, feed, archivio, ricerca, filtri, preferiti e lettura offline.
- Registro attività, diagnostica, statistiche token se restituite, annullamento e ripristino configurazione.
- Backup cifrati dei dati locali e delle impostazioni VPS.

## Come funziona

Hovq verifica l’impronta SSH e crea normalmente un tunnel verso `127.0.0.1:18777` sul VPS: la porta dell’agente non è pubblica. L’agente (FastAPI/SQLite) gestisce API, configurazione, segreti, log, coda e pianificazione; avvia Horizon in un worker separato. Hovq sincronizza i digest e memorizza le pagine per la lettura offline. HTTPS richiede un reverse proxy e TLS configurati autonomamente.

## Requisiti e installazione

- Android 8.0 o successivo.
- VPS Ubuntu Server 24.04 LTS o Debian 12, x86_64/ARM64, systemd e SSH.
- Accesso ai repository del sistema, GitHub e PyPI. L’installer verifica almeno 432 MiB RAM e 1,5 GiB liberi: non è una garanzia di prestazioni.
- Docker e dominio non necessari con tunnel SSH.

1. Installa l’APK dalla [release più recente](https://github.com/DEGSOL/HorizonManager/releases/latest).
2. Aggiungi il VPS in Hovq con indirizzo, porta SSH e utente; scegli password o chiave privata.
3. Confronta l’impronta SHA-256 SSH con quella nel pannello del provider. Non accettare chiavi sconosciute.
4. Conferma l’installazione e inserisci sudo se richiesto. Hovq trasferisce i file via SFTP e configura systemd, Horizon e dipendenze. SSH deve consentire il forwarding a `127.0.0.1:18777`. Un agente esistente può essere riutilizzato.
5. In **Impostazioni → Elaborazione AI**, scegli provider e modello, aggiungi la chiave API o accedi a ChatGPT se disponibile. Testa il modello.
6. Aggiungi una fonte in **Notizie e fonti**, scegli un profilo e avvia la raccolta.
7. Segui le fasi nel registro e apri il digest nel Feed.
8. Configura giorni o intervalli: la pianificazione viene eseguita sul VPS anche con l’app chiusa.

## IA, notifiche e backup

I profili consentono testo dettagliato o di una frase. La valutazione usa fino a 2.000 caratteri e l’arricchimento fino a 8.000. Le statistiche token appaiono solo se restituite dal provider.

Attiva **Impostazioni → Interfaccia → Notifiche** e concedi il permesso Android. Hovq si riconnette dopo un’interruzione; WorkManager esegue controlli di riserva.

L’APK 1.0.1 si installa sopra 0.4.5–1.0.0 con lo stesso certificato; le versioni precedenti richiedono un’installazione pulita. L’agente 0.1.26 è incluso in 1.0.0/1.0.1. I backup locali e VPS sono separati e cifrati; il backup VPS non è un’immagine completa. Non esporre la porta 18777.

## Compilazione

JDK 17 o 21, Android SDK 36 e Build Tools 36.0.0:

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

Variabili firma: `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD`, `HM_RELEASE_KEY_PASSWORD`.

[Architettura](../../docs/ARCHITECTURE.md) · [Test](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [Verifica](../../docs/VERIFICATION.md)

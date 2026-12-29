# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** est une application Android pour installer et gérer [Horizon](https://github.com/Thysrael/Horizon) sur votre VPS. Elle se connecte par SSH ou HTTPS configuré, installe Horizon et son agent ou rejoint un agent existant. Elle permet de configurer les sources et l’IA, de lancer la collecte manuellement ou selon un calendrier, de lire les bulletins et d’administrer le serveur.

Horizon collecte les contenus sur le VPS, les évalue et les filtre, les enrichit si nécessaire, supprime les doublons et prépare des bulletins dans la langue choisie.

[Télécharger l’APK](https://github.com/DEGSOL/HorizonManager/releases/latest) · [Versions](https://github.com/DEGSOL/HorizonManager/releases)

## Fonctionnalités

- Gestion VPS : SSH par mot de passe ou clé, vérification de l’empreinte SHA-256, installation et mise à jour de l’agent.
- Sources RSS, Telegram, Reddit, Hacker News et profils de traitement.
- Fournisseurs IA, modèles, clés API, catalogues OpenRouter/UnoRouter et connexion ChatGPT si le compte y a accès.
- Lancement manuel ou planifié, fil, archives, recherche, filtres, favoris et lecture hors ligne.
- Journal des tâches, diagnostics, statistiques de jetons si disponibles, annulation et retour de configuration.
- Sauvegardes chiffrées des données locales et des paramètres VPS.

## Fonctionnement

Hovq vérifie l’empreinte SSH et crée par défaut un tunnel vers `127.0.0.1:18777` sur le VPS : le port de l’agent n’est pas public. L’agent (FastAPI/SQLite) gère API, configuration, secrets, journaux, file de tâches et calendrier, puis lance Horizon dans un worker séparé. Hovq synchronise les bulletins et met en cache les pages pour une lecture hors ligne. HTTPS est possible avec votre propre reverse proxy et TLS.

## Prérequis et installation

- Android 8.0 ou ultérieur.
- VPS Ubuntu Server 24.04 LTS ou Debian 12, x86_64/ARM64, systemd et SSH.
- Accès aux dépôts système, GitHub et PyPI. L’installateur vérifie au moins 432 Mio de RAM et 1,5 Gio libres ; cela ne garantit pas les performances.
- Docker et domaine inutiles avec le tunnel SSH.

1. Installez l’APK depuis la [dernière version](https://github.com/DEGSOL/HorizonManager/releases/latest).
2. Ajoutez le VPS dans Hovq avec adresse, port SSH et utilisateur ; choisissez mot de passe ou clé privée.
3. Comparez l’empreinte SHA-256 SSH avec celle du panneau fournisseur. N’acceptez pas une empreinte inconnue.
4. Confirmez l’installation et saisissez sudo si demandé. Hovq transfère les fichiers par SFTP et configure systemd, Horizon et ses dépendances. SSH doit autoriser le transfert vers `127.0.0.1:18777`. Un agent existant peut être réutilisé.
5. Dans **Paramètres → Traitement IA**, choisissez fournisseur et modèle, ajoutez la clé API ou connectez ChatGPT si disponible. Testez le modèle.
6. Ajoutez une source dans **Actualités et sources**, choisissez un profil et lancez la collecte.
7. Suivez les étapes dans le journal puis ouvrez le bulletin dans le fil.
8. Configurez les jours ou intervalles : le calendrier s’exécute sur le VPS, même si l’application est fermée.

## IA, notifications et sauvegardes

Les profils permettent un texte détaillé ou une phrase. L’évaluation utilise jusqu’à 2 000 caractères et l’enrichissement jusqu’à 8 000. Les statistiques de jetons ne s’affichent que si le fournisseur les renvoie.

Activez **Paramètres → Interface → Notifications** et autorisez Android. Hovq se reconnecte en cas de coupure ; WorkManager effectue des vérifications de secours.

L’APK 1.0.1 s’installe sur 0.4.5–1.0.0 avec le même certificat ; les versions antérieures exigent une installation propre. L’agent 0.1.26 est fourni avec 1.0.0/1.0.1. Les sauvegardes locales et VPS sont distinctes et chiffrées ; la sauvegarde VPS n’est pas une image complète. N’exposez pas le port 18777.

## Compiler

JDK 17 ou 21, Android SDK 36 et Build Tools 36.0.0 :

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

Variables de signature : `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD`, `HM_RELEASE_KEY_PASSWORD`.

[Architecture](../../docs/ARCHITECTURE.md) · [Tests](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [Vérification](../../docs/VERIFICATION.md)

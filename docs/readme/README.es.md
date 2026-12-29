# Hovq 1.0.1

[Русский](../../README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [Қазақша](README.kk.md) · [Татарча](README.tt.md)

**Hovq** es una aplicación Android para instalar y administrar [Horizon](https://github.com/Thysrael/Horizon) en tu VPS. Se conecta por SSH o HTTPS configurado, instala Horizon y el agente o se conecta a uno existente. Permite configurar fuentes e IA, ejecutar recopilaciones manualmente o con horario y leer resúmenes.

Horizon recopila contenido en el VPS, lo evalúa y filtra, lo amplía cuando hace falta, elimina duplicados y genera resúmenes en el idioma elegido.

[Descargar APK](https://github.com/DEGSOL/HorizonManager/releases/latest) · [Versiones](https://github.com/DEGSOL/HorizonManager/releases)

## Funciones

- Administración VPS: SSH con contraseña o clave, verificación de huella SHA-256, instalación y actualización del agente.
- Fuentes RSS, Telegram, Reddit, Hacker News y perfiles de procesamiento.
- Proveedores IA, modelos, claves API, catálogos OpenRouter/UnoRouter e inicio de sesión ChatGPT si está disponible.
- Ejecución manual o programada, feed, archivo, búsqueda, filtros, favoritos y lectura sin conexión.
- Registro de tareas, diagnóstico, estadísticas de tokens si se reciben, cancelación y reversión de configuración.
- Copias cifradas de los datos locales y de la configuración VPS.

## Cómo funciona

Hovq verifica la huella SSH y normalmente crea un túnel a `127.0.0.1:18777` en el VPS; el puerto del agente no queda expuesto. El agente (FastAPI/SQLite) gestiona API, secretos, registros, cola y programación, y ejecuta Horizon en un worker separado. Hovq sincroniza resúmenes y guarda páginas para leer sin conexión. HTTPS requiere tu propio proxy inverso y TLS.

## Requisitos e instalación

- Android 8.0 o posterior.
- VPS Ubuntu Server 24.04 LTS o Debian 12, x86_64/ARM64, systemd y SSH.
- Acceso a repositorios del sistema, GitHub y PyPI. El instalador comprueba al menos 432 MiB RAM y 1,5 GiB libres; no garantiza el rendimiento.
- Docker y dominio no son necesarios con el túnel SSH.

1. Instala el APK desde la [última versión](https://github.com/DEGSOL/HorizonManager/releases/latest).
2. Añade el VPS en Hovq con dirección, puerto SSH y usuario; elige contraseña o clave privada.
3. Compara la huella SHA-256 SSH con la del panel del proveedor. No aceptes huellas desconocidas.
4. Confirma la instalación e introduce sudo si se solicita. Hovq transfiere archivos por SFTP y configura systemd, Horizon y dependencias. SSH debe permitir el reenvío a `127.0.0.1:18777`. Puedes conectar un agente existente sin reinstalar.
5. En **Ajustes → Procesamiento de IA**, elige proveedor y modelo, añade la clave API o inicia sesión en ChatGPT si tu cuenta tiene acceso. Prueba el modelo guardado.
6. Añade una fuente en **Noticias y fuentes**, elige un perfil e inicia la recopilación.
7. Consulta las etapas en el registro y abre el resumen terminado en el Feed.
8. Configura días o intervalos: la programación se ejecuta en el VPS aunque la app esté cerrada.

## IA, notificaciones y copias

Los perfiles permiten texto detallado o de una frase. La evaluación utiliza hasta 2.000 caracteres y la ampliación hasta 8.000. Las estadísticas de tokens solo aparecen si el proveedor las devuelve.

Activa **Ajustes → Interfaz → Notificaciones** y concede el permiso Android. Hovq se reconecta si se pierde la conexión; WorkManager realiza comprobaciones de respaldo.

El APK 1.0.1 se instala sobre 0.4.5–1.0.0 con el mismo certificado; las versiones anteriores requieren instalación limpia. El agente 0.1.26 está incluido en 1.0.0/1.0.1. Las copias locales y VPS son distintas y cifradas; la copia VPS no es una imagen completa. No expongas el puerto 18777.

## Compilar

JDK 17 o 21, Android SDK 36 y Build Tools 36.0.0:

```bash
cd android
./gradlew :app:assembleRelease :app:testReleaseUnitTest :app:lintRelease
```

Variables de firma: `HM_RELEASE_KEYSTORE`, `HM_RELEASE_KEY_ALIAS`, `HM_RELEASE_STORE_PASSWORD`, `HM_RELEASE_KEY_PASSWORD`.

[Arquitectura](../../docs/ARCHITECTURE.md) · [Pruebas](../../docs/TESTING.md) · [Upstream](../../docs/UPSTREAM.md) · [Verificación](../../docs/VERIFICATION.md)

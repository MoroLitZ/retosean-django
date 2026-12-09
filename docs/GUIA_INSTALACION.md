# Guía de instalación y puesta en marcha de RetosEAN

Esta guía es para quien nunca ha trabajado en el proyecto y quiere tener la plataforma funcionando en su propio computador. Explica cómo descargar el código y crear la base de datos. También explica cómo cargar los datos de demostración, abrir el sitio y entrar con cada rol. No hace falta saber Rust.

Al terminar tendrás RetosEAN en http://127.0.0.1:8080, con cinco cuentas de demostración (administrador, empresa, profesor, estudiante y experto) y datos de ejemplo para recorrer el ciclo completo de un reto.

> Esta guía es para uso local, de demostración o de evaluación. Para publicar el sitio en internet (HTTPS, correo real, copias de seguridad), sigue [`rust/DEPLOY.md`](../rust/DEPLOY.md) después de esta guía.

---

## Contenido

1. [Qué es lo que vas a instalar](#1-qué-es-lo-que-vas-a-instalar)
2. [Elige una ruta](#2-elige-una-ruta)
3. [Descarga el código](#3-descarga-el-código)
4. [Ruta A: con Docker (recomendada)](#4-ruta-a-con-docker-recomendada)
5. [Ruta B: instalación nativa](#5-ruta-b-instalación-nativa)
6. [Entra al sitio](#6-entra-al-sitio)
7. [Correo electrónico](#7-correo-electrónico)
8. [Tareas programadas (opcional)](#8-tareas-programadas-opcional)
9. [Detener, reiniciar y empezar de cero](#9-detener-reiniciar-y-empezar-de-cero)
10. [Problemas frecuentes](#10-problemas-frecuentes)
11. [Referencia rápida de variables y comandos](#11-referencia-rápida-de-variables-y-comandos)

---

## 1. Qué es lo que vas a instalar

RetosEAN tiene dos piezas:

| Pieza | Qué es |
|---|---|
| El programa `retosean` | Un único ejecutable escrito en Rust. Contiene el servidor web y también las páginas, estilos y scripts del sitio. No necesita Node, Python ni internet para funcionar. |
| PostgreSQL | La base de datos donde se guardan usuarios, retos, entregables, etc. Los archivos que suben los usuarios se guardan en una carpeta aparte (`.rust-media`). |

El mismo ejecutable tiene varios comandos. En esta guía usarás cuatro:

| Comando | Qué hace | Cuándo |
|---|---|---|
| `init-db` | Crea la base de datos (si no existe) y sus tablas | Una sola vez |
| `migrate` | Aplica cambios de esquema pendientes | Después de actualizar el código |
| `seed-demo` | Carga las cuentas y los datos de demostración | Una sola vez, con la base vacía |
| `serve` | Arranca el sitio web | Cada vez que quieras usarlo |

`init-db` y `seed-demo` **nunca borran datos**: si la base ya tiene tablas o usuarios, se niegan a continuar y lo dicen.

---

## 2. Elige una ruta

| | Ruta A: Docker | Ruta B: nativa |
|---|---|---|
| Qué instalas | Git y Docker Desktop | Git, Rust, un compilador de C y PostgreSQL |
| Dificultad | Baja: Docker trae PostgreSQL ya configurado | Media: instalas y configuras PostgreSQL tú mismo |
| Primer arranque | Entre 5 y 15 minutos (descarga imágenes y compila dentro del contenedor) | Entre 1 y 5 minutos de compilación |
| Arranques siguientes | Segundos | Segundos |
| Recomendada para | Probar o evaluar la plataforma | Desarrollar o modificar el código |

Si no estás seguro, usa la **Ruta A**.

---

## 3. Descarga el código

Necesitas [Git](https://git-scm.com/downloads). En una terminal (PowerShell en Windows; Terminal en macOS o Linux):

```bash
git clone https://github.com/MoroLitZ/retosean-django.git
cd retosean-django
```

Si no quieres instalar Git, en la página del repositorio usa **Code → Download ZIP** y descomprímelo. En adelante, "la carpeta del proyecto" es la carpeta `retosean-django`, y todo el código está dentro de su subcarpeta `rust/`.

---

## 4. Ruta A: con Docker (recomendada)

### 4.1 Instala Docker

- **Windows o macOS:** instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) y ábrelo. Espera a que diga *Engine running*. En Windows, si lo pide, acepta activar WSL 2 y reinicia.
- **Linux:** instala Docker Engine y el complemento Compose (`docker compose`), siguiendo la [documentación oficial](https://docs.docker.com/engine/install/).

Comprueba que funciona:

```bash
docker compose version
```

Debe mostrar `Docker Compose version v2.…`. La guía se probó con Docker 28.5 y Compose 2.40.

### 4.2 Crea el archivo con la contraseña de la base de datos

En la Ruta A no hace falta ningún `.env`. Solo necesitas un archivo `rust/db_password.txt` con la contraseña que tendrá la base de datos de Docker. Inventa una; no tiene que coincidir con ninguna otra. Así no queda ninguna contraseña débil por defecto, y el archivo ya está excluido de git.

Entra a la carpeta `rust` y crea el archivo **sin salto de línea al final**:

```bash
cd rust
printf '%s' 'EscribeAquiUnaClaveLarga2026' > db_password.txt
```

En PowerShell:

```powershell
cd rust
Set-Content -Path db_password.txt -Value 'EscribeAquiUnaClaveLarga2026' -NoNewline
```

> **Importante.** No lo crees con el Bloc de notas ni con `echo clave > db_password.txt`: suelen añadir un salto de línea (en Windows, `
`) y PostgreSQL lo guardaría como parte de la contraseña, mientras que la aplicación lo quita. Las dos claves no coincidirían.
>
> Si te saltas este paso, Docker crea en su lugar una **carpeta** vacía llamada `db_password.txt` y la base de datos no arranca. La [sección 10](#10-problemas-frecuentes) explica cómo arreglarlo.

### 4.3 Levanta la base de datos, crea las tablas y carga la demostración

Desde la carpeta `rust`, ejecuta estos cuatro comandos en orden:

```bash
docker compose up -d db
docker compose run --build --rm web init-db
docker compose run --rm web seed-demo
docker compose up -d web
```

Qué hace cada uno y qué deberías ver:

1. **`up -d db`** descarga PostgreSQL 18 y lo arranca en segundo plano. La primera vez tarda en descargar la imagen.
2. **`run --build --rm web init-db`** compila la aplicación dentro de Docker (la primera vez es lo que más tarda) y crea las tablas. Al final debe decir `Created Rust schema in retosean_rust`.
3. **`run --rm web seed-demo`** carga los datos de demostración. Debe decir `Demo created. Accounts: admin.demo, empresa.verificada, profesor.demo, estudiante.demo, experto.demo. Password: RetosEAN2026`.
4. **`up -d web`** arranca el sitio en segundo plano.

Comprueba que está vivo:

```bash
docker compose ps
```

Los dos servicios (`db` y `web`) deben aparecer como `running` (y, tras unos segundos, `healthy`). Ahora sigue en la [sección 6](#6-entra-al-sitio).

### 4.4 Uso diario con Docker

| Para… | Ejecuta, desde `rust/` |
|---|---|
| Detener el sitio | `docker compose stop` |
| Volver a arrancarlo | `docker compose start` |
| Ver el registro del servidor (incluye los correos simulados) | `docker compose logs -f web` |
| Actualizar a una versión nueva del código | `git pull`, luego `docker compose run --build --rm web migrate` y `docker compose up -d --build web` |

---

## 5. Ruta B: instalación nativa

### 5.1 Instala Rust y un compilador de C

1. Instala Rust con [rustup](https://rustup.rs/). Necesitas **Rust 1.85 o superior** (el proyecto usa la edición 2024; se probó con 1.99). Si ya lo tienes, actualízalo con `rustup update`.
2. Instala el compilador de C que Rust necesita para algunas dependencias:
   - **Windows:** las [Build Tools de Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/), con la carga de trabajo **"Desarrollo para el escritorio con C++"**. El instalador de rustup lo ofrece; acepta.
   - **macOS:** `xcode-select --install`.
   - **Linux (Debian/Ubuntu):** `sudo apt install build-essential`.

Comprueba en una terminal nueva:

```bash
cargo --version
```

### 5.2 Instala PostgreSQL y crea el usuario de la aplicación

1. Instala [PostgreSQL](https://www.postgresql.org/download/). Se probó con la **versión 18**. En Windows, el instalador pide una contraseña para el usuario `postgres`: anótala.
2. Abre una consola de PostgreSQL como administrador:
   - **Windows:** abre *SQL Shell (psql)* desde el menú Inicio y pulsa Enter en todo hasta que pida la contraseña de `postgres`.
   - **macOS/Linux:** `sudo -u postgres psql` (o `psql postgres` si lo instalaste con Homebrew).
3. Crea el usuario que usará RetosEAN. Cambia la contraseña por una tuya:

   ```sql
   CREATE ROLE retosean WITH LOGIN PASSWORD 'cambia-esta-clave' CREATEDB;
   ```

   El permiso `CREATEDB` es necesario porque `init-db` crea la base de datos por ti. No crees la base a mano.

4. Sal con `\q`.

### 5.3 Configura la aplicación

Desde la carpeta del proyecto:

```bash
cd rust
cp .env.example .env          # en PowerShell: Copy-Item .env.example .env
```

Abre `rust/.env` y revisa estas líneas:

```dotenv
RUST_DB_NAME=retosean_rust        # nombre de la base que se creará
DB_HOST=localhost
DB_PORT=5432
DB_USER=retosean
DB_PASSWORD=cambia-esta-clave     # la misma del paso 5.2
RUST_BIND=127.0.0.1:8080          # dirección y puerto del sitio
RUST_SECURE_COOKIE=false          # imprescindible en local (ver nota)
```

> **Sobre `RUST_SECURE_COOKIE`.** En local el sitio se abre por `http://`, no por `https://`. Con el valor `true`, que es el predeterminado del programa, el navegador recibe la cookie de sesión marcada como segura y no la devuelve por HTTP. El síntoma es que el login parece no hacer nada. El archivo de ejemplo ya trae `false`; déjalo así en tu computador y usa `true` solo detrás de HTTPS.

El programa lee `.env` de la carpeta desde donde se ejecuta y también el `.env` de la carpeta superior, por eso los comandos de abajo se ejecutan desde `rust/`.

### 5.4 Crea la base, carga la demostración y arranca

Desde `rust/`:

```bash
cargo run --locked -- init-db
cargo run --locked -- seed-demo
cargo run --locked -- serve
```

- **La primera orden compila todo el proyecto.** Tarda entre 1 y 5 minutos la primera vez, según el equipo; las siguientes, segundos. Al terminar debe decir `Created Rust schema in retosean_rust`.
- `seed-demo` debe terminar con `Demo created. Accounts: …`.
- `serve` deja el sitio corriendo y la terminal ocupada; es normal. Para detenerlo, pulsa `Ctrl+C`.

**Atajo en Windows.** Desde la carpeta del proyecto, `.\rust\Start-Retos.ps1 -Initialize` hace los tres pasos (la primera vez) y `.\rust\Start-Retos.ps1` solo arranca el sitio. Si PowerShell bloquea el script, ejecuta antes `Set-ExecutionPolicy -Scope Process Bypass` en esa misma ventana.

**Versión optimizada (opcional).** La compilación normal es de depuración: funciona igual, pero el login tarda un par de segundos, porque las contraseñas se protegen con 1 000 000 de iteraciones de PBKDF2. Para que vaya rápido, agrega `--release` a los comandos (`cargo run --locked --release -- serve`), o usa `Start-Retos.ps1 -Release`. La primera compilación en modo release tarda bastante más.

Ahora sigue en la [sección 6](#6-entra-al-sitio).

---

## 6. Entra al sitio

1. Abre **http://127.0.0.1:8080** en el navegador.
2. Comprueba, si quieres, que el servidor y la base responden: http://127.0.0.1:8080/health debe mostrar `{"database":"postgresql","runtime":"rust","status":"ok"}`.
3. Entra con cualquiera de estas cuentas. Todas tienen la contraseña **`RetosEAN2026`**, y también puedes escribir el correo en lugar del usuario (por ejemplo, `admin.demo@example.test`).

| Usuario | Rol | Qué puede hacer |
|---|---|---|
| `admin.demo` | Administrador | Aprobar retos y documentos de empresas, gestionar usuarios, ver indicadores, reportes, presupuesto y hackathones |
| `empresa.verificada` | Empresa (con documentos verificados) | Publicar retos, ver su avance, comentar entregables |
| `profesor.demo` | Profesor | Integrar retos a sus cursos, armar equipos, calificar entregables |
| `estudiante.demo` | Estudiante | Explorar retos, postularse, entregar avances, ver certificados |
| `experto.demo` | Experto | Votar como jurado en los hackathones asignados |

**Un recorrido de diez minutos.** Abre cada cuenta en una ventana de incógnito distinta para no cerrar la sesión anterior:

1. Como `empresa.verificada`, crea un reto y envíalo a revisión.
2. Como `admin.demo`, apruébalo.
3. Como `profesor.demo`, intégralo a un curso.
4. Como `estudiante.demo`, postúlate y entrega.
5. Vuelve con el profesor y califica.

El manual de usuario de cada rol está en [`docs/DOCUMENTACION.md`](DOCUMENTACION.md), parte I.

> **Estas cuentas son públicas.** Cualquiera que lea el repositorio conoce su contraseña. Úsalas solo en tu computador; nunca ejecutes `seed-demo` en un servidor accesible desde internet.

---

## 7. Correo electrónico

Si `EMAIL_HOST` está vacío en `.env`, que es como viene, la aplicación **no envía correos**: los escribe en el registro del servidor (la terminal de `serve`, o `docker compose logs web`). Por seguridad, en ese registro los enlaces de recuperación de contraseña y de verificación aparecen con el código oculto. Esto tiene una consecuencia:

- **Las cuentas creadas con "Registrarse" (estudiante o empresa) quedan sin verificar** y no pueden iniciar sesión hasta abrir el enlace del correo, que en local no llega. Para probar la plataforma usa las cuentas de demostración de la sección 6.
- **Los profesores que se registran** quedan pendientes hasta que un administrador los apruebe desde *Usuarios*, y eso sí funciona en local.

Si necesitas que una cuenta registrada en local pueda entrar, márcala como verificada directamente en la base, **solo en tu computador**:

```sql
UPDATE usuarios SET correo_verificado = true WHERE username = 'el_usuario';
```

En la Ruta A esa orden se ejecuta con `docker compose exec db psql -U retosean -d retosean_rust`. En la Ruta B, con `psql -U retosean -d retosean_rust`.

Para enviar correos reales en la Ruta B, completa en `rust/.env` los datos de tu servidor SMTP (`EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `DEFAULT_FROM_EMAIL`) y reinicia el sitio. En la Ruta A esas variables van en la sección `environment:` del servicio `web` de `rust/compose.yml`, seguidas de `docker compose up -d web`.

---

## 8. Tareas programadas (opcional)

Dos funciones dependen de tareas que, en un servidor real, se programan con el Programador de tareas de Windows o con `cron`. En local puedes ejecutarlas a mano cuando quieras ver su efecto:

| Tarea | Ruta B (desde `rust/`) | Ruta A (desde `rust/`) | Frecuencia en producción |
|---|---|---|---|
| Avanzar las etapas de los hackathones y publicar resultados | `cargo run --locked -- advance-hackathons` | `docker compose run --rm web advance-hackathons` | Cada hora |
| Recordatorios de fechas de cierre (7, 3 y 1 día antes) | `cargo run --locked -- send-reminders` | `docker compose run --rm web send-reminders` | Una vez al día |

---

## 9. Detener, reiniciar y empezar de cero

| Para… | Ruta A (desde `rust/`) | Ruta B |
|---|---|---|
| Detener el sitio | `docker compose stop` | `Ctrl+C` en la terminal de `serve` |
| Volver a arrancar | `docker compose start` | `cargo run --locked -- serve` desde `rust/` |
| Borrar **todo** (datos y archivos) y empezar de cero | `docker compose down -v`, y luego repetir la sección 4.3 | Cambiar `RUST_DB_NAME` en `.env` por un nombre nuevo (por ejemplo `retosean_demo2`) y repetir la sección 5.4 |

En la Ruta B, la base anterior queda intacta en PostgreSQL. Si quieres borrarla, en `psql`: `DROP DATABASE retosean_rust;`, y borra la carpeta `rust/.rust-media`.

---

## 10. Problemas frecuentes

| Lo que ves | Causa | Solución |
|---|---|---|
| El login no hace nada o vuelve a pedir la contraseña | `RUST_SECURE_COOKIE=true` en un sitio servido por `http://` | Pon `RUST_SECURE_COOKIE=false` en `rust/.env` y reinicia (sección 5.3) |
| El servicio `db` se reinicia sin parar, y `rust/db_password.txt` es una carpeta | Arrancaste Docker antes de crear el archivo de la sección 4.2 | Desde `rust/`: `docker compose down -v`, borra la carpeta `db_password.txt`, crea el archivo como indica la sección 4.2 y repite la sección 4.3 |
| `init-db` o el sitio dicen `password authentication failed` en Docker | `db_password.txt` termina en salto de línea, o lo cambiaste después de crear la base | Vuelve a crear el archivo sin salto de línea (sección 4.2) y luego `docker compose down -v` y la sección 4.3 (la clave solo se fija la primera vez que arranca la base) |
| `error during connect … dockerDesktopLinuxEngine` | Docker Desktop no está abierto | Ábrelo y espera a que diga *Engine running* |
| `password authentication failed for user "retosean"` | `DB_PASSWORD` no coincide con la del usuario de PostgreSQL | Corrige `DB_PASSWORD` en `rust/.env`, o cambia la clave en `psql`: `ALTER ROLE retosean PASSWORD '…';` |
| `permission denied to create database` | Al usuario le falta `CREATEDB` | En `psql` como administrador: `ALTER ROLE retosean CREATEDB;` |
| `init-db requires an empty database; no existing tables were changed` | La base indicada en `RUST_DB_NAME` ya tiene tablas | Si ya la habías creado, salta `init-db` y ejecuta `migrate`; si quieres empezar de cero, usa otro `RUST_DB_NAME` |
| `seed-demo requires an empty usuarios table` | La demostración ya está cargada | No hace falta repetirla: arranca con `serve` |
| `Address already in use` / el puerto 8080 está ocupado | Otro programa usa el puerto | Cambia `RUST_BIND=127.0.0.1:8081` en `.env` y abre http://127.0.0.1:8081. En Docker, cambia `"127.0.0.1:8080:8080"` por `"127.0.0.1:8081:8080"` en `rust/compose.yml` |
| `linker 'link.exe' not found` (Windows) | Faltan las Build Tools de Visual Studio | Instálalas (sección 5.1) y abre una terminal nueva |
| `error: failed to parse the edition` o mensajes sobre `edition2024` | Rust demasiado antiguo | `rustup update` |
| Un formulario responde `Solicitud de otro sitio rechazada` (403) | El sitio está detrás de un proxy o túnel que cambia la cabecera `Host` | Configura el proxy para conservar `Host` o enviar `X-Forwarded-Host`, y pon `RUST_TRUST_PROXY=true` en `rust/.env` |
| El login tarda 2 o 3 segundos | Compilación de depuración y PBKDF2 con 1 000 000 de iteraciones | Es normal; para que vaya rápido usa `--release` (sección 5.4) |
| Te registraste y no puedes entrar | La cuenta espera verificación por correo | Ver la sección 7 |

Si el problema no está aquí, el registro del servidor dice casi siempre la causa. Míralo en la terminal de `serve` (Ruta B) o con `docker compose logs web` (Ruta A).

---

## 11. Referencia rápida de variables y comandos

Variables de `rust/.env` (lista completa en [`rust/DEPLOY.md`](../rust/DEPLOY.md)). En la Ruta A no se usan: Docker solo necesita el archivo `rust/db_password.txt` (sección 4.2).

| Variable | Para qué sirve | Valor local típico |
|---|---|---|
| `RUST_DB_NAME` | Nombre de la base de datos | `retosean_rust` |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Conexión a PostgreSQL (Ruta B) | `localhost`, `5432`, `retosean`, tu clave |
| `RUST_BIND` | Dirección y puerto del sitio | `127.0.0.1:8080` |
| `RUST_SECURE_COOKIE` | Cookie de sesión solo por HTTPS | `false` en local, `true` en producción |
| `RUST_MEDIA_DIR` | Carpeta de archivos subidos | `.rust-media` |
| `EMAIL_HOST` y demás `EMAIL_*` | Servidor de correo | Vacío (los correos van al registro) |

Comandos (desde `rust/`; en la Ruta A anteponer `docker compose run --rm web` en lugar de `cargo run --locked --`):

```text
cargo run --locked -- init-db              crea la base y sus tablas (una vez)
cargo run --locked -- migrate              aplica cambios de esquema tras actualizar
cargo run --locked -- seed-demo            carga la demostración (una vez)
cargo run --locked -- serve                arranca el sitio
cargo run --locked -- advance-hackathons   tarea horaria de hackathones
cargo run --locked -- send-reminders       tarea diaria de recordatorios
```

Más documentación:

- [`docs/DOCUMENTACION.md`](DOCUMENTACION.md): manual de usuario por rol y guía para desarrolladores.
- [`rust/README.md`](../rust/README.md): referencia técnica, pruebas y verificación.
- [`rust/DEPLOY.md`](../rust/DEPLOY.md): publicación en un servidor con HTTPS.

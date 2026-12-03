![CI](https://github.com)

# Biblioteca del aula

[![CI](https://github.com/guillermofoix/biblioteca-referencia/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/guillermofoix/biblioteca-referencia/actions/workflows/ci.yml)

AplicaciÃ³n web sencilla para gestionar los libros de un aula: listar, buscar por tÃ­tulo o autor, aÃ±adir, editar y borrar libros. EstÃ¡ hecha con Flask y guarda los datos en PostgreSQL.

## Requisitos

- Python 3.12
- PostgreSQL 14 o superior, con una base de datos vacÃ­a creada de antemano (por ejemplo, `biblioteca`) y un usuario con permisos sobre ella.

## Dependencias

EstÃ¡n fijadas en `requirements.txt`:

- Flask 3.0.3
- psycopg 3.2.3 (`psycopg[binary]`), para hablar con PostgreSQL
- python-dotenv 1.0.1, para leer un fichero `.env` si existe (opcional)
- gunicorn 23.0.0, servidor de producciÃ³n con el que arranca la app dentro de la imagen Docker

## Variables de entorno

| Nombre         | Para quÃ© sirve                                                                                                                                      | Ejemplo                                                     |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `DATABASE_URL` | DirecciÃ³n de conexiÃ³n a PostgreSQL. **Obligatoria**: sin ella `python app.py` se niega a arrancar; con gunicorn la app arranca, pero responde 503.  | `postgresql://usuario:contraseÃ±a@localhost:5432/biblioteca` |
| `SECRET_KEY`   | Clave para firmar los mensajes que se muestran al usuario. Si no se define, se usa una clave de desarrollo; en producciÃ³n hay que poner una propia. | `una-clave-larga-y-secreta`                                 |

En local se pueden definir en un fichero `.env` en la raÃ­z del proyecto (copia `.env.example` y cambia los valores).

## Ejecutarla en local

1. Crea la base de datos en PostgreSQL y copia `.env.example` a `.env` con tus datos.
2. Crea y activa un entorno virtual:

   **Linux / macOS**

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

   **Windows (PowerShell)**

   ```powershell
   py -3.12 -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. Instala las dependencias:
   ```
   pip install -r requirements.txt
   ```
4. Arranca la aplicaciÃ³n:
   ```
   python app.py
   ```
5. Abre <http://localhost:5000> en el navegador.

## Puerto

La aplicaciÃ³n escucha en el puerto **5000**.

## Base de datos

La tabla `libros` se crea sola la primera vez que la app se conecta a la base de datos; no hay que ejecutar ningÃºn script SQL.

## Comprobar el estado

La ruta `GET /health` indica si la app estÃ¡ viva y puede hablar con la base de datos (ejecuta un `SELECT 1`). En local: <http://localhost:5000/health>. Responde en JSON:

| CÃ³digo | Respuesta                                  | Significado                                                                                                                                                                |
| ------ | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 200    | `{"status": "ok", "db": "ok"}`             | Todo bien.                                                                                                                                                                 |
| 503    | `{"status": "error", "db": "unreachable"}` | La app no puede usar la base de datos: no llega, las credenciales son incorrectas o no tiene permisos (tambiÃ©n si falta `DATABASE_URL`). El motivo real queda en los logs. |

No la usa una persona, sino un programa: mÃ¡s adelante la usaremos en el healthcheck de Docker y en la monitorizaciÃ³n, para saber de forma automÃ¡tica si la app funciona.

## Seguridad automÃ¡tica

- **Trivy** (en el job `build` del CI): escanea la imagen Docker reciÃ©n construida en busca de vulnerabilidades conocidas (CVE), tanto en la imagen base como en las librerÃ­as de Python. Si encuentra alguna de gravedad alta o crÃ­tica que ya tenga arreglo, el CI se pone en rojo.
- Trivy tambiÃ©n busca **secretos** (claves, contraseÃ±as) que se hayan colado dentro de la imagen, ademÃ¡s de vulnerabilidades.
- **Dependabot** (`.github/dependabot.yml`): cada lunes comprueba si hay versiones nuevas de las dependencias de Python, de la imagen base y de las acciones de GitHub, y abre un PR para actualizarlas.

**Si Trivy pone el CI en rojo**, mira en el log del job quÃ© paquete tiene el fallo y en quÃ© versiÃ³n estÃ¡ arreglado:

1. **LibrerÃ­a de Python**: sube su versiÃ³n en `requirements.txt`.
2. **Paquete del sistema (Debian) que ya tiene arreglo**: no hace falta tocar el `Dockerfile`. La imagen base es `python:3.12-slim`, una etiqueta que Docker Hub reconstruye cuando salen parches de Debian. El CI construye siempre sin cachÃ© (cada ejecuciÃ³n usa una mÃ¡quina nueva de GitHub y descarga la versiÃ³n actual de la imagen base), asÃ­ que basta con volver a ejecutar el workflow (**Re-run jobs** en la pestaÃ±a Actions) cuando la imagen oficial se haya actualizado. Si sigue en rojo, es que aÃºn no se ha reconstruido: espera un dÃ­a o dos y repite.
3. **Secreto dentro de la imagen**: quÃ­talo del repositorio o aÃ±Ã¡delo al `.dockerignore` y, sobre todo, cÃ¡mbialo (contraseÃ±a o clave nueva): si ha estado en una imagen, hay que darlo por filtrado.
4. Solo si no se puede arreglar, aÃ±ade el CVE a `.trivyignore` con un comentario que justifique el motivo. Ignorar un CVE sin justificarlo no estÃ¡ permitido.

**Dependabot y la imagen base**: como el `Dockerfile` usa la etiqueta `python:3.12-slim`, Dependabot solo propondrÃ¡ cambios de versiÃ³n de Python (por ejemplo, de 3.12 a 3.13), no los parches del sistema (esos llegan solos al reconstruir, como se explica arriba). Esos PR hay que revisarlos con calma, porque cambian la versiÃ³n del lenguaje: conviene cambiar tambiÃ©n `python-version` en el CI y `target-version` en `pyproject.toml`, para que los tests se ejecuten con la misma versiÃ³n que la imagen.

**Para revisar un PR de Dependabot**: comprueba que el CI estÃ¡ en verde, lee en la descripciÃ³n del PR quÃ© cambia en la nueva versiÃ³n (sobre todo si es una versiÃ³n mayor, que puede romper cosas) y comprueba en tu EC2 que la aplicaciÃ³n sigue funcionando antes de fusionarlo. Esto importa sobre todo en los cambios de versiÃ³n mayor de Flask, psycopg o gunicorn.

## Publicar una versiÃ³n

Cuando el cÃ³digo de `main` estÃ¡ listo para usarse, se publica una **versiÃ³n**: una imagen Docker con un nÃºmero fijo que queda guardada en el registro de contenedores de GitHub (GHCR). Lo hace el workflow `.github/workflows/release.yml`.

### NÃºmeros de versiÃ³n (semver)

Usamos **versionado semÃ¡ntico** (semver): `MAYOR.MENOR.PARCHE`, por ejemplo `1.4.2`. Cada nÃºmero dice quÃ© tipo de cambio trae la versiÃ³n:

| NÃºmero     | CuÃ¡ndo se sube                                                                       | Ejemplo en esta app                                                                   |
| ---------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **PARCHE** | Se arregla un fallo sin cambiar cÃ³mo se usa la app.                                  | La bÃºsqueda no encontraba autores con tilde y ahora sÃ­: `1.4.2` â†’ `1.4.3`.            |
| **MENOR**  | Se aÃ±ade algo nuevo y todo lo anterior sigue funcionando igual.                      | Se aÃ±ade un campo opcional "editorial" a los libros: `1.4.3` â†’ `1.5.0`.               |
| **MAYOR**  | Hay un cambio que rompe lo anterior: quien la despliegue tiene que cambiar algo.     | Se cambia `DATABASE_URL` por variables separadas (`DB_HOST`, `DB_USER`...): `1.5.0` â†’ `2.0.0`. |

Al subir un nÃºmero, los de su derecha vuelven a 0. La etiqueta en Git lleva una `v` delante (`v1.4.3`); la imagen, no (`1.4.3`). Si la etiqueta no tiene el formato `vX.Y.Z`, el workflow falla con un mensaje de error y no publica nada.

### Crear una release en GitHub

1. AsegÃºrate de que el CI de `main` estÃ¡ en verde.
2. En el repositorio, ve a **Releases** (columna derecha) â†’ **Draft a new release**.
3. En **Choose a tag**, escribe la etiqueta nueva (por ejemplo, `v1.0.0`) y pulsa **Create new tag: v1.0.0 on publish**. Comprueba que el destino (**Target**) es `main`.
4. Pulsa **Generate release notes**: GitHub escribe la lista de cambios a partir de los PR fusionados desde la versiÃ³n anterior. Puedes retocarla.
5. Pulsa **Publish release**.

### QuÃ© hace el workflow

Al publicar la release, en la pestaÃ±a **Actions** aparece una ejecuciÃ³n del workflow **Release**, que:

1. Comprueba que la etiqueta tiene el formato `vX.Y.Z` y calcula el nombre de la imagen: `ghcr.io/usuario/repositorio`, siempre en minÃºsculas (GHCR no admite mayÃºsculas).
2. Construye la imagen con dos etiquetas: la versiÃ³n (`:1.0.0`) y `:latest`.
3. La escanea con Trivy, igual que el CI. **Si encuentra vulnerabilidades graves, se para y no publica nada.**
4. Inicia sesiÃ³n en GHCR con el token temporal que GitHub crea para cada ejecuciÃ³n (no hay que configurar ningÃºn secreto) y sube las dos etiquetas.
5. Escribe un resumen en la pÃ¡gina de la ejecuciÃ³n con el nombre de la imagen y el comando `docker pull`.

> **Aviso: la primera publicaciÃ³n puede fallar con `denied`.** La primera vez, el `docker push` puede terminar con un error `denied` en el Ãºltimo paso aunque las capas se hayan subido. No pasa nada: el paquete ya queda creado y vinculado al repositorio. Entra en la ejecuciÃ³n fallida en **Actions** y pulsa **Re-run failed jobs**; la segunda vez funciona.

La imagen se ve en la pestaÃ±a **Packages** de tu perfil de GitHub y en la columna derecha del repositorio (secciÃ³n **Packages**).

### Visibilidad del paquete: privado o pÃºblico

La primera vez que se publica, el paquete se crea **privado**. Para cambiarlo: abre el paquete â†’ **Package settings** â†’ **Danger Zone** â†’ **Change visibility**.

- **Privado**: solo quien tenga permiso puede descargarlo. Para hacer `docker pull` desde la EC2, antes hay que ejecutar `docker login ghcr.io` con tu usuario y un **token personal** (Settings â†’ Developer settings â†’ Personal access tokens) con el permiso `read:packages`. Ese token se queda guardado en la EC2, asÃ­ que hay que tratarlo como una contraseÃ±a.
- **PÃºblico**: cualquiera puede descargarlo sin iniciar sesiÃ³n, asÃ­ que en la EC2 basta con `docker pull`. Es lo mÃ¡s cÃ³modo para este proyecto, pero solo si la imagen no contiene nada secreto (Trivy tambiÃ©n lo comprueba, y los secretos van en variables de entorno, nunca dentro de la imagen).

### Â¿`:latest` o una versiÃ³n concreta?

`:latest` es cÃ³modo para probar (`docker pull ghcr.io/usuario/repositorio:latest` siempre trae la Ãºltima), pero **en producciÃ³n se despliega una versiÃ³n concreta**, por ejemplo `:1.4.3`:

- Sabes exactamente quÃ© cÃ³digo estÃ¡ funcionando en el servidor.
- `:latest` cambia cada vez que se publica, asÃ­ que dos servidores (o el mismo servidor en dos dÃ­as distintos) podrÃ­an estar ejecutando versiones diferentes sin que nadie se dÃ© cuenta.
- Si la versiÃ³n nueva falla, **volver atrÃ¡s** es tan sencillo como arrancar otra vez la anterior (`:1.4.2`), que sigue guardada en GHCR. Con `:latest` no sabrÃ­as a quÃ© versiÃ³n volver.

## Desplegar en la EC2

La EC2 no construye la imagen: descarga de GHCR la que publicÃ³ el workflow de release, que ya ha pasado los tests y el escaneo de Trivy. AsÃ­, lo que se ejecuta en la EC2 es exactamente lo que se probÃ³.

1. **Ten Docker instalado** en la EC2, con el plugin de Compose (`docker compose version` debe responder).
2. **Consigue el `docker-compose.yml`** clonando el repositorio (solo hace falta ese fichero y `.env.example`, pero clonar es lo mÃ¡s sencillo):
   ```bash
   git clone https://github.com/guillermofoix/biblioteca-referencia.git
   cd biblioteca-referencia
   ```
3. **Crea el `.env`** a partir del ejemplo y rellena `DATABASE_URL`, `SECRET_KEY`, `IMAGEN` y `VERSION`:
   ```bash
   cp .env.example .env
   nano .env
   ```
   La contraseÃ±a de RDS no debe contener `@ : / # ? %`, porque rompen la URL de `DATABASE_URL`, ni `$`, porque Docker Compose lo interpretarÃ­a como el comienzo de una variable. Si tiene alguno, cÃ¡mbiala.

   Si el paquete de GHCR es privado, antes tienes que hacer `docker login ghcr.io` (ver [Visibilidad del paquete](#visibilidad-del-paquete-privado-o-pÃºblico)).
4. **Descarga la imagen**:
   ```bash
   docker compose pull
   ```
5. **Arranca el contenedor** en segundo plano:
   ```bash
   docker compose up -d
   ```
6. **Comprueba que estÃ¡ sano**:
   ```bash
   docker compose ps
   ```
   Al principio la columna STATUS pone `(health: starting)`. Espera unos 30 segundos y repite hasta que ponga `(healthy)`. Si pone `(unhealthy)`, la app no puede usar la base de datos: mira `docker compose logs app`. Docker **no** reinicia el contenedor por estar unhealthy; solo lo marca.

### Cambiar de versiÃ³n o volver atrÃ¡s

Edita `VERSION` en el `.env` (por ejemplo, de `1.0.0` a `1.1.0`, o de vuelta a `1.0.0` si la nueva falla) y repite:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Compose ve que la imagen ha cambiado y sustituye el contenedor por uno nuevo con la otra versiÃ³n. La base de datos no se toca: estÃ¡ en RDS.

### Probar cambios antes de publicar una release

Si quieres probar en la EC2 un cambio que aÃºn no estÃ¡ en ninguna release, construye la imagen a mano con la etiqueta `dev` (usa el mismo valor de `IMAGEN` que tienes en `.env`):

```bash
docker build -t ghcr.io/guillermofoix/biblioteca-referencia:dev .
```

Pon `VERSION=dev` en el `.env` y arranca con `docker compose up -d` (**sin** `pull`: esa imagen solo existe en la EC2, no en GHCR). Cuando termines, vuelve a poner una versiÃ³n publicada.

## Despliegue automÃ¡tico

Al publicar una release, el despliegue en la EC2 tambiÃ©n es automÃ¡tico (con una aprobaciÃ³n por medio):

```
publicar (mÃ¡quina de GitHub)  ->  aprobaciÃ³n en "produccion"  ->  desplegar (runner de la EC2)
```

El job `desplegar` de `release.yml` llama al workflow reutilizable `.github/workflows/deploy.yml`, el mismo que se usa para desplegar a mano o volver atrÃ¡s.

### El runner de la EC2

Un **runner** es el programa que ejecuta los jobs de GitHub Actions. Normalmente GitHub presta una mÃ¡quina (`ubuntu-latest`); aquÃ­ hemos instalado uno **self-hosted** en la EC2, con las etiquetas `self-hosted` y `produccion`. Los jobs con `runs-on: [self-hosted, produccion]` se ejecutan en la EC2, asÃ­ que pueden usar su Docker directamente.

**No hace falta abrir ningÃºn puerto en la EC2**: el runner es quien se conecta a GitHub (por HTTPS, hacia fuera) y le pregunta si hay trabajo pendiente. GitHub nunca se conecta a la EC2. El grupo de seguridad sigue igual que antes.

El despliegue vive en una carpeta fija, `/home/ubuntu/despliegue-biblioteca`, con su `docker-compose.yml` y un `.env` que escribe el propio workflow a partir de los secrets. El proyecto de Compose se llama siempre `biblioteca` (`-p biblioteca`).

> **Antes del primer despliegue automÃ¡tico**, para el contenedor que arrancaste a mano en [Desplegar en la EC2](#desplegar-en-la-ec2) (`docker compose down` en la carpeta del repositorio clonado). Si sigue en marcha, ocupa el puerto 5000 y el nuevo no podrÃ¡ arrancar.

### El environment `produccion`

Un **environment** es un "entorno de destino" con sus propias reglas y secrets. Se configura en el repositorio:

1. **Settings** â†’ **Environments** â†’ **New environment**, con el nombre `produccion`.
2. En **Deployment protection rules**, marca **Required reviewers** y aÃ±ade quiÃ©n puede aprobar despliegues (por ejemplo, tÃº). Guarda.
3. En **Environment secrets**, aÃ±ade `DATABASE_URL` (la conexiÃ³n a RDS) y `SECRET_KEY`. Solo los jobs que declaran `environment: produccion` pueden leerlos. Recuerda que la contraseÃ±a de `DATABASE_URL` no puede llevar `@ : / # ? %` ni `$` (el workflow la escribe tal cual en el `.env`).

### Aprobar un despliegue

Cuando termina el job `publicar`, la ejecuciÃ³n se queda en **Waiting** con el aviso *Review required*. Entra en la ejecuciÃ³n (pestaÃ±a **Actions**), pulsa **Review deployments**, marca `produccion` y pulsa **Approve and deploy**. Si pulsas **Reject**, la imagen queda publicada en GHCR, pero no se despliega.

El job comprueba que el contenedor llega a `healthy` (gracias al healthcheck y a `--wait`). Al terminar, el resumen de la ejecuciÃ³n muestra la versiÃ³n desplegada, la anterior y el estado del contenedor.

### Volver atrÃ¡s a mano (rollback)

**Actions** â†’ **Deploy** (columna izquierda) â†’ **Run workflow** â†’ escribe la versiÃ³n anterior **sin la v** (por ejemplo, `1.0.0`) â†’ **Run workflow**. TambiÃ©n pide aprobaciÃ³n. Solo se puede volver a versiones que tienen release: el workflow descarga el `docker-compose.yml` de la etiqueta `vX.Y.Z`.

> **La primera versiÃ³n desplegable es la 1.1.0.** Las versiones anteriores (como la `1.0.0`) no se pueden desplegar con el workflow, porque su `docker-compose.yml` todavÃ­a construÃ­a la imagen (`build: .`) en vez de usar la de GHCR.

### Rollback automÃ¡tico

Si la versiÃ³n nueva no llega a `healthy` en 120 segundos (o falla la descarga de la imagen), el workflow:

1. Muestra en el log las Ãºltimas lÃ­neas de la app, para ver por quÃ© ha fallado.
2. Vuelve a poner en el `.env` la versiÃ³n que habÃ­a antes y la arranca de nuevo. La imagen anterior sigue en la EC2, asÃ­ que no hace falta descargar nada.
3. Termina **en rojo** con un error que dice a quÃ© versiÃ³n ha vuelto. Aunque la app funcione, la versiÃ³n nueva no estÃ¡ desplegada y hay que enterarse.

Si era el primer despliegue (no habÃ­a versiÃ³n anterior), solo informa del fallo.

### Aviso de seguridad

Un runner self-hosted ejecuta en **tu** EC2 el cÃ³digo del workflow. En un repositorio pÃºblico, cualquiera puede abrir un pull request con un workflow modificado, asÃ­ que:

- Activa **Settings** â†’ **Actions** â†’ **General** â†’ **Require approval for all external contributors**: los workflows de personas de fuera no se ejecutan sin que tÃº los apruebes.
- **Nunca** uses `runs-on: self-hosted` en un workflow que se dispare con `pull_request`: el cÃ³digo de un desconocido se ejecutarÃ­a en tu servidor, con acceso a Docker y a tus secrets. El CI (`ci.yml`) usa siempre mÃ¡quinas de GitHub (`ubuntu-latest`).

Reto de despliegue: ver [docs/RETO_DESPLIEGUE.md](docs/RETO_DESPLIEGUE.md)



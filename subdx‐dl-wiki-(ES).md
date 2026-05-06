¡Bienvenido a la wiki de subdx-dl!

# Configurar el bypass

## Configurar métodos de bypass

### 1. bypass semiautomático

- Primero, debe configurar un navegador Chromium para obtener las credenciales.

```bash
sdx-dl --conf-bypass
```

- Se le solicitará la ruta del ejecutable del navegador:

```bash
Introduzca la ruta del navegador
Eje. Windows: C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe
    Linux: /usr/bin/google-chrome:
```

> Si no introduce la ruta del ejecutable del navegador, recibirá un mensaje de error.

- Segundo, debe ejecutar la omisión y esperar hasta que aparezca el mensaje: _Bypass successful!_

```bash
sdx-dl --bypass
```

- Y listo, ahora puede realizar búsquedas normales.

### 2. bypass manual

- Debe acceder al sitio web de subdivx, abrir las opciones de desarrollador (DevTools) en su navegador y copiar las cookies y el agente de usuario del navegador.

- Copia los valores de las cookies cf_clearance y sdx.
- Copia el agente de usuario del navegador..

#### Copia manual de cookies


<img width="528" height="222" alt="manual_cookies_en" src="https://github.com/user-attachments/assets/fd53c101-3a5c-4e08-840b-f718908c657f" />


#### Copia el agente de usuario del navegador.


<img width="872" height="136" alt="manual_user_agent_en" src="https://github.com/user-attachments/assets/78b41fc0-e00a-40b4-99c9-5ac2b2f7623e" />


- Después, pasa las cookies y el agente de usuario con este comando:

```bash
sdx-dl --bypass manual
```

- Puedes forzar el bypass (método semiautomático o manual) con este comando:

```bash
sdx-dl --bypass manual force 
```

Ó

```bash
sdx-dl --bypass force
```

### 3. Uso de la API de SubX

- Puedes usar la API de SubX creando una clave de API y pasándola a la configuración de subdx-dl. La clave se puede obtener del sitio: [SubX site](https://subx-api.duckdns.org/)

```bash
sdx-dl -c SubX the.key.API
```

- En el comando anterior, reemplaza the.key.API con la clave proporcionada por SubX.

> Si no pasas una clave de API, recibirás una advertencia y el método de bypass no funcionará.

> Después de pasar el comando de configuración de SubX con la clave API, todas las búsquedas se realizarán con este método. Para revertirlo, utilice el comando:

```bash
sdx-dl -r SubX
```

### 4. Bypass automático

- Desde la versión [2.0.7](https://github.com/Spheres-cu/subdx-dl/releases/tag/2.0.7), la aplicación puede ejecutar el bypass de forma automática cuando las credenciales expiran.

- Eso es todo sobre los métodos de bypass.

# Completamiento de comandos

- Puedes activar el completamiento de comandos en la consola para bash (Linux) o cmd (Windows) usando los siguientes archivos de completamiento:

- Para bash (Linux): [sdx-dl.bash-completion](https://raw.githubusercontent.com/Spheres-cu/subdx-dl/refs/heads/main/.resources/sdx-dl.bash-completion?raw=true)

> En Linux, simplemente coloca sdx-dl.bash-completion en algún lugar y agrégalo como fuente (source) en .bashrc o .profile.

- Para cmd (Windows) usando [clink](https://github.com/chrisant996/clink): [subdx-dl.lua](https://raw.githubusercontent.com/Spheres-cu/subdx-dl/refs/heads/main/.resources/subdx-dl.lua?raw=true)

> En Windows con clink instalado, simplemente copie subdx-dl.lua en %LOCALAPPDATA%\clink

> Puede encontrar estos archivos en la carpeta .resources del proyecto.

# Clave API de TMDB

Esta guía te mostrará los pasos necesarios para obtener una clave API de [The Movie Database (TMDB)](https://www.themoviedb.org/).

Una clave API de TMDB es necesaria para que la aplicación (subdx) pueda realizar búsquedas de películas y series de televisión en IMDb.

## Requisitos previos

- Una dirección de correo electrónico válida.
- (Opcional) Una cuenta de TMDB: crearás una durante el proceso si no tienes una.

## Instrucciones paso a paso

### 1. Visita el sitio web de TMDB
Abre tu navegador y accede a [https://www.themoviedb.org/](https://www.themoviedb.org/).

### 2. Registrarse / Iniciar sesión
- Si **ya tiene una cuenta**, haga clic en **"Iniciar sesión"** en la esquina superior derecha e inicie sesión.
- Si es **nuevo**, haga clic en **"Unirse a TMDB"** y complete el formulario de registro (nombre de usuario, correo electrónico, contraseña).

Después de registrarse, confirme su dirección de correo electrónico a través del enlace que recibirá en su bandeja de entrada.

### 3. Acceder a la sección API
Una vez que haya iniciado sesión:
- Haga clic en su **avatar** (icono de perfil) en la esquina superior derecha.

- En el menú desplegable, seleccione **"Configuración"**.

- En la barra lateral izquierda de la página de Configuración, haga clic en **"API"**.

### 4. Solicitar una clave API
Verá una página con dos opciones:
- **Desarrollador**: para proyectos personales/no comerciales (gratuito, con límite de uso).
- **Comercial** – para aplicaciones de producción/comerciales (requiere aprobación adicional).

**Para casi todos los proyectos de GitHub de código abierto o personales, seleccione *Desarrollador*.**
Haga clic en el botón **"Solicitar una clave API"** en la sección Desarrollador.

### 5. Complete el formulario de solicitud de clave API
Aparecerá un formulario solicitando información básica sobre su aplicación:

| Campo | Descripción |
|-------|-------------|
| **Nombre de la aplicación** | Elija un nombre que identifique su proyecto (por ejemplo, "MyMovieWiki"). |

| **URL de la aplicación** | Si tiene un sitio web o repositorio público, puede ingresarlo. Para proyectos locales/privados, puede poner `http://localhost` o la URL de su repositorio de GitHub. |
| **Descripción de la aplicación** | Explique brevemente qué hace su proyecto y que necesita la clave API para fines no comerciales/educativos. |

> **Descripción de ejemplo:**
> *"Esta es una herramienta de código abierto para recomendaciones de películas. La clave API se utilizará únicamente para desarrollo y aprendizaje. Prohibido su uso comercial."*

Acepta los **Términos de uso** (léelos si lo deseas) y haz clic en **"Enviar"**.

### 6. Copia tu clave API
Tras enviar el formulario, serás redirigido a tu página de **Resumen de la API**.

Deberías ver tu nueva clave API:

- **Clave API (autenticación v3)**: una cadena alfanumérica larga.

- **Token de acceso de lectura de la API (autenticación v4)**: opcional, pero puedes ignorarlo si usas la versión 3.

Haz clic en el botón **"Copiar"** junto a la clave API para copiarla al portapapeles.

### 7. Guarda tu clave API de forma segura
⚠️ **Importante:** Nunca subas tu clave API directamente a tu repositorio de GitHub, especialmente si es público. En su lugar, utilice variables de entorno o un archivo de configuración excluido del control de versiones (por ejemplo, `.env` añadido a `.gitignore`).

Ejemplo de archivo `.env`:

## Notas adicionales

- **Límites de velocidad:** La clave gratuita para desarrolladores permite aproximadamente **50 solicitudes por segundo** (puede variar). Para la mayoría de los proyectos pequeños, esto es más que suficiente.

- **Regeneración de clave:** Si su clave se ve comprometida, puede volver a la página de Configuración de la API y hacer clic en **"Regenerar"**.

- **¿Necesita ayuda?** TMDB ofrece [documentación oficial](https://developers.themoviedb.org/3/getting-started/introduction) y un [foro de soporte](https://www.themoviedb.org/talk).

## Solución de problemas

| Problema | Solución |
|-------|----------|
| No veo la opción de menú "API" | Asegúrate de haber iniciado sesión y de estar en la página de **Configuración**. Si aún no aparece, espera unos minutos después de recibir la confirmación por correo electrónico. |
| Mi solicitud fue rechazada | Revisa la descripción de tu aplicación: TMDB puede rechazar claves que parezcan spam o que se utilicen con fines comerciales sin autorización. Escribe una descripción clara y honesta. |
| La clave API no funciona | Comprueba que hayas copiado la cadena **Clave API (autenticación v3)** exactamente. Verifica también que estés utilizando el punto final correcto y que no hayas superado los límites de solicitudes. |

---

## Agregar la clave API de TMDB

Tras obtener la clave API, debes agregarla a la aplicación subdx:

```bash
sdx-dl -c imdb <tu_clave_API>
```

> Si usas la aplicación portable:
> ```bash
> subdx-dl -c imdb <tu_clave_API>
> ```

Ahora ya tienes una clave API de TMDB integrada en la aplicación subdx. ¡Felices búsquedas! 🎬


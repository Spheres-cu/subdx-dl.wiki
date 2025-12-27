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

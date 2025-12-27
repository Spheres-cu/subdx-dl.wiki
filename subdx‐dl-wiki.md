Welcome to the subdx-dl wiki!

# Configure the bypass

## Configure bypass methods

### 1. Semi-automatic bypass

- Firts you must configure a chromium browser of obtain credentials

```bash
sdx-dl --conf-bypass
```

- You will prompt for the browser executable path:

```bash
Please enter the browser path
Ex. Windows: C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe
    Linux: /usr/bin/google-chrome:
```

> If you don't enter the browser executable path you will receive a an error message.

- Second you must run the bypass and wait until the message: _Bypass successful!_

```bash
sdx-dl --bypass
```

- And it's all now you can perform a normal searches.

### 2. Manual bypass

- You must enter to subdivx site and then open the developer option (DevTools) in your browser then copy the cookies and user agent of the current browser.

- Copy the cf_clearance and sdx cookies values.
- Copy the user agent of the browser.

#### Manual cookies
<img width="528" height="222" alt="manual_cookies_en" src="https://github.com/user-attachments/assets/fd53c101-3a5c-4e08-840b-f718908c657f" />


#### Manual user agent
<img width="872" height="136" alt="manual_user_agent_en" src="https://github.com/user-attachments/assets/78b41fc0-e00a-40b4-99c9-5ac2b2f7623e" />


- Then pass the cookies and user agent with this command:


```bash
sdx-dl --bypass manual
```

- You can force the bypass (normal or manual method) using this command:

```bash
sdx-dl --bypass manual force 
```

OR

```bash
sdx-dl --bypass force
```

### 3. Using the SubX API

- You can use the SubX API creating an API key and pass it to subdx-dl config, the key can be obtained from the site: [SubX site](https://subx-api.duckdns.org/)

```bash
sdx-dl -c SubX the.key.API
```

- Just in above command replace _the.key.API_ with the key provided from SubX.

> If you don't pass a API key you will get a warning and the bypass method don't will work.

> After pass the SubX config command with the API key every search will be do with this method, to revert it pass the command:

```bash
sdx-dl -r SubX
```

### 4. Automatic bypass

- Since version [2.0.7](https://github.com/Spheres-cu/subdx-dl/releases/tag/2.0.7) the app can execute automatic bypass when the credentials expired

- That's all about bypass methods.

# Completions files

- You can activate the commands completions in the console for bash (Linux) or cmd (Windows) using the following completions files:

- For bash (Linux): [sdx-dl.bash-completion](https://raw.githubusercontent.com/Spheres-cu/subdx-dl/refs/heads/main/.resources/sdx-dl.bash-completion?raw=true)

> In Linux just put sdx-dl.bash-completion in somewhere and add as source in .bashrc or .profile

- For cmd (Windows) using [clink](https://github.com/chrisant996/clink) : [subdx-dl.lua](https://raw.githubusercontent.com/Spheres-cu/subdx-dl/refs/heads/main/.resources/subdx-dl.lua?raw=true)

> In Windows with clink installed just put subdx-dl.lua into %LOCALAPPDATA%\clink

> You can find this files inside the .resources folder in the project.



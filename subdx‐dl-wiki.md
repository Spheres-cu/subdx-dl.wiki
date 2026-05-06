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

# TMDB API key

This guide will walk you through the steps required to obtain an API key from [The Movie Database (TMDB)](https://www.themoviedb.org/).  
A TMDB API key is necessary for the app (subdx) to get IMDb searches for movies and TV show.

## Prerequisites

- A valid email address
- (Optional) A TMDB account – you will create one during the process if you don't have it

## Step-by-Step Instructions

### 1. Go to the TMDB Website
Open your browser and navigate to [https://www.themoviedb.org/](https://www.themoviedb.org/).

### 2. Sign Up / Log In
- If you **already have an account**, click **"Login"** in the upper‑right corner and sign in.
- If you are **new**, click **"Join TMDB"** and complete the registration form (username, email, password).\
  After registering, confirm your email address via the link sent to your inbox.

### 3. Navigate to the API Section
Once logged in:
- Click on your **avatar** (profile icon) in the upper‑right corner.
- From the dropdown menu, select **"Settings"**.
- In the left sidebar of the Settings page, click **"API"**.

### 4. Request an API Key
You will see a page with two options:
- **Developer** – for personal / non‑commercial projects (free, rate‑limited).
- **Commercial** – for production / commercial applications (requires additional approval).

**For almost all open source or hobby GitHub projects, choose *Developer*.**  
Click the **"Request an API Key"** button under the Developer section.

### 5. Fill Out the API Key Request Form
A form will appear asking for basic information about your application:

| Field | Description |
|-------|-------------|
| **Application Name** | Choose a name that identifies your project (e.g., "MyMovieWiki"). |
| **Application URL** | If you have a public website or repository, you can enter it. For local/private projects, you can put `http://localhost` or your GitHub repo URL. |
| **Application Description** | Briefly explain what your project does and that you need the API key for non‑commercial / educational purposes. |

> **Example description:**  
> *"This is an open‑source movie recommendation tool. The API key will only be used for development and learning. No commercial use."*

Agree to the **Terms of Use** (read them if you wish) and click **"Submit"**.

### 6. Copy Your API Key
After submitting the form, you will be redirected to your **API Overview** page.  
You should see your new API key listed:

- **API Key (v3 auth)** – a long alphanumeric string.  
- **API Read Access Token (v4 auth)** – optional, but you can ignore this if you are using v3.

Click the **"Copy"** button next to the API Key to copy it to your clipboard.

### 7. Store Your API Key Securely
⚠️ **Important:** Never commit your API key directly into your GitHub repository, especially if it is public.  
Instead, use environment variables or a configuration file that is excluded from version control (e.g., `.env` added to `.gitignore`).

Example `.env` file:

## Additional Notes

- **Rate limits:** The free Developer key allows approximately **50 requests per second** (may vary). For most small‑scale projects this is more than enough.
- **Key regeneration:** If your key is compromised, you can go back to the API Settings page and click **"Regenerate"**.
- **Need help?** TMDB offers [official documentation](https://developers.themoviedb.org/3/getting-started/introduction) and a [support forum](https://www.themoviedb.org/talk).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| I don’t see the "API" menu option | Make sure you are logged in and on the **Settings** page. If still missing, wait a few minutes after email confirmation. |
| My request was rejected | Review your application description – TMDB may reject keys that look like spam or for commercial use without approval. Write a clear, honest description. |
| The API key doesn’t work | Check that you copied the **API Key (v3 auth)** string exactly. Also verify you are using the correct endpoint and haven’t exceeded rate limits. |

---

## Adding TMDB API key

After obtain an API key you must add it to subdx app:

```bash
sdx-dl -c imdb <your_API_key>
```

> If you are using the portable app:
> ```bash
> subdx-dl -c imdb <your_API_key>
> ```
 
Now you have an integrate TMDB API key in to the subdx app. Happy searches! 🎬



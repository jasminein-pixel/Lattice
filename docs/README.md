[[Lattice]]

### Initialization

```bash
npm create vite@latest frontend  -- --template react
```

creates a react based project and also vite, (Vite converts react and .jsx to vanilla js ) + the name is frontend for the folder

```bash
npm install --save-dev electron concurrently wait-on cross-env
```

Install the following as development dependencies:

- **electron**: runs your app as a desktop window (bundles Chromium + Node.js).
- **concurrently**: runs Vite and Electron at the same time in one terminal.
- **wait-on**: makes Electron wait until Vite's dev server is ready before opening.
- **cross-env**: sets environment variables across Windows/macOS/Linux. Not needed yet, so you can skip it.
### Current Project Structure (16th Dec 2026)

~~~
D:\Lattice
├── backend  //python backend files
├── docs   //all markdowns and documentation
└── frontend   //also run 'npm run dev' here + use this gitignore for frontend
	├── electron
    ├── node_modules
    ├── public
    └── src
        └── assets
~~~

### Expected Project Structure

~~~ 

to be determined

~~~

### Allowed CloudFlared access for simple Tunneling

vite.config.js

```JS
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
  base: './',
  server: {
    allowedHosts: ['.trycloudflare.com'],
  },
})
```


For Tunneling use Command:

```bash
cloudflared tunnel --url linkToLocalHost
```

### Explanation for frontend/electron/main.cjs

| Code | What it does |
|---|---|
| `require('electron')` | Loads `app` (controls the program) and `BrowserWindow` (makes windows) |
| `createWindow()` | Defines how to build a 1200×800 window |
| `contextIsolation: true` | Keeps the page's code separate from Electron's preload code |
| `nodeIntegration: false` | Stops the page from using Node, e.g. to read your files |
| `win.loadURL(...)` | Shows the page served by Vite on port 5173 |
| `app.whenReady()` | Waits for Electron to start, then creates the window |
| `app.on('activate')` | On macOS, reopens a window when you click the dock icon |
| `app.on('window-all-closed')` | Quits when all windows close, except on macOS |

```JS
nodeIntegration: false
```
this line blocks the frontend code from accesing the files and system, like a website cannot access your files and n shi cause it runs on a safe isolated sandbox but node can have system access and this line blocks that.
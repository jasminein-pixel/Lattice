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
### Current Project Structure (15th Dec 2026)

~~~
D:\Lattice
├── backend  //python backend files
├── docs   //all markdowns and documentation
└── frontend   //also run 'npm run dev' here + use this gitignore for frontend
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


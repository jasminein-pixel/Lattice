# Lattice
## Setup
 
Install [Git](https://git-scm.com) and [Node.js LTS](https://nodejs.org) first. Then:
 
    git clone https://github.com/jasminein-pixel/Lattice
    cd Lattice/frontend
    npm install
    npm run electron:dev
 
The first run may take a few minutes while Electron downloads.
Press Ctrl+C to stop. To run in a browser instead, use `npm run dev`
and open http://localhost:5173.
 
Already cloned it? From the top `Lattice` folder:
 
    git switch main
    git pull
    cd frontend
    npm install

## Sharing with a Cloudflare Tunnel (optional)
 
This gives the app running on your computer a temporary public link.
 
1. Install cloudflared once.
   - Mac (with Homebrew): `brew install cloudflared`
   - Windows: `winget install --id Cloudflare.cloudflared`
2. Check that `frontend/vite.config.js` has this inside `defineConfig`:
 
       server: {
         allowedHosts: ['.trycloudflare.com'],
       },
 
3. Start the app: `npm run electron:dev` or `npm run dev` (only one).
4. In a second terminal: `cloudflared tunnel --url http://localhost:5173`
5. Open the `.trycloudflare.com` link it prints.
 
The link changes each time and works only while both terminals are running.
Anyone with the link can access your dev server, so don't share private data.
 
## Troubleshooting
 
- **Port 5173 is already in use:** stop the other running copy with Ctrl+C.
- **Missing script "electron:dev":** make sure you're in the `frontend` folder
  and have pulled the latest `main`.

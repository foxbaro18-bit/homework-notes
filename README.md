# myproxy (Ultraviolet + Wisp + Epoxy)

Run locally:   npm install && npm start   -> http://localhost:8080

Deploy (gives you the public link):
1. Put this folder in a GitHub repo (do NOT upload node_modules).
2. Render.com -> New -> Web Service -> pick the repo.
   Build command: npm install     Start command: npm start
3. Render gives you https://yourname.onrender.com . That is your link.
   (Free tier sleeps when idle, first load can take ~30-60 s.)
Other hosts that work: Railway, Fly.io, Koyeb, any VPS. Static hosts (GitHub Pages, Netlify, Vercel) do NOT work.

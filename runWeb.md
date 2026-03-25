Start the JokeDump web app located at C:/Users/billy.mullen/Desktop/joke-site.

Steps:
1. Check if the backend (port 3001) and frontend (port 5175 or 5173) are already running using curl
2. If the backend is NOT running: kill any stale process on port 3001 with netstat + taskkill, then start `node server.js` from C:/Users/billy.mullen/Desktop/joke-site in the background
3. If the frontend is NOT running: start `npm run dev -- --open` from C:/Users/billy.mullen/Desktop/joke-site/client in the background
4. Wait a few seconds, then confirm both are up and report their URLs to the user

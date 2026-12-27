Pinboard (installable, works offline)

1. Upload all files in this folder to any HTTPS static host, keeping them together
   (Netlify Drop, GitHub Pages, Cloudflare Pages, or your own site).
2. Open the page once while online. It caches itself.
3. After that it loads and works with no connection. In Chrome/Edge use
   Install app; on iPhone use Share > Add to Home Screen.

Boards are saved in the browser on each device. Use Export/Import to move them.
To ship an update, change CACHE name 'pinboard-v1' in sw.js to 'pinboard-v2'.

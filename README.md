# badiani1932.com → www.badiani1932.com

Rimando dell'indirizzo **senza www** (10/12/2026). Il sito vero è su Cloudflare Pages, solo con il www.
Prima l'indirizzo senza www passava dall'inoltro di GoDaddy, che portava solo la home e dava «Not Found» per ogni
pagina interna (per esempio un link in una mail scritto senza www).

Qui GitHub Pages risponde a `badiani1932.com` (file `CNAME`) e ogni indirizzo, home compresa (`index.html`) e qualunque
pagina interna (`404.html`), porta alla stessa pagina su `https://www.badiani1932.com`, con percorso, parametri e ancora.

DNS (GoDaddy, a cura di Leo): record A di `@` verso GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153) al posto dell'inoltro di GoDaddy. Il `www`, la posta e i sottodomini non cambiano.

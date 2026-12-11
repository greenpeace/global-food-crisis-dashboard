Greenpeace food prices dashboard: Planet 4 embed package

1. Host this folder (index.html + assets/) on any HTTPS web server or static host.
   The page is self-contained: no external scripts, fonts or trackers.
2. In the Planet 4 page editor, add a Custom HTML block and paste embed-snippet.html,
   replacing DASHBOARD_URL with the hosted address (keep ?embed=1 on the end).
3. The script in the snippet resizes the iframe to fit its content and handles the
   section links. If the site strips scripts from Custom HTML, the iframe still
   works at a fixed height of 3200px (raise it for mobile if needed).

Fonts: headings use Greenpeace Sans if installed on the viewer's computer, otherwise
Barlow Condensed. To use Greenpeace Sans for everyone, add its woff2 file to assets/
and add it as the first url() in the "GP Display" @font-face rule in index.html.

Data: Greenpeace International, Food Price Inflation Report (embargoed to 15 December 2026).

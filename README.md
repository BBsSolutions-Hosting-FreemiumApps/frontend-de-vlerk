# frontend-de-vlerk

Boekingspagina van De Vlerk (rij- en vaartocht Nijmegen) zonder
beheer-gedeelte: alleen Boeken en Mijn boeking.

- Live: https://frontend-de-vlerk.bbss.pro (Cloudflare Pages, noindex)
- Boekingen, beschikbaarheid en annuleren lopen via de bestaande API
  op https://devlerk02.bbss.pro (`CONFIG.apiBase` in `index.html`):
  database en Google Agenda-koppeling blijven daar draaien.
- Beheer-demo staat apart in
  [backend-de-vlerk](https://github.com/BBsSolutions-Hosting-FreemiumApps/backend-de-vlerk).
- Eén `index.html`, geen buildstap. Zie `STATUS.md`.

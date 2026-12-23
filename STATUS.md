# STATUS — frontend-de-vlerk

Overdrachtspunt tussen sessies. Werk dit bestand bij na elke ronde.

## Stand van zaken (23 december 2026)

- Afgesplitst van `boekton-de-vlerk-front-back-end` op aanwijzing van
  Ben: alleen Boeken + Mijn boeking, geen beheer-tab of beheer-code,
  geen demo-boekingen in de code.
- Live: https://frontend-de-vlerk.bbss.pro (Cloudflare Pages-project
  `frontend-de-vlerk`, noindex). Repo:
  `BBsSolutions-Hosting-FreemiumApps/frontend-de-vlerk`.
- API (boekingen, beschikbaarheid, opzoeken, annuleren) draait op
  https://devlerk02.bbss.pro; `CONFIG.apiBase` wijst daarheen en de
  Worker daar staat CORS toe voor dit domein. Database, agenda-secret
  en service-account blijven in dat project.
- Product: do t/m zo 12:00–17:00, blokken 1–2 uur à € 125/uur,
  max. 4 passagiers, vertrek Spiegelwaal, Turennesingel, Nijmegen;
  14 feb 2027 alleen 12:00–13:00 boekbaar. Ton moet dagen/blokken/
  vertrek nog bevestigen.
- Beheer-demo: https://backend-de-vlerk.bbss.pro (aparte repo).

## Open

- Bevestigingsmails (fase 2c) en echte data/contactgegevens van Ton.
- Als de API ooit verhuist: `CONFIG.apiBase` aanpassen en CORS op de
  nieuwe Worker zetten.

## Werkwijze

- Code: eerst auditronde (alleen rapport), fixronde pas na expliciete
  goedkeuring van Ben. Eén builder per ronde.
- Commitberichten in het Nederlands. Niet pushen/deployen zonder
  expliciete toestemming.

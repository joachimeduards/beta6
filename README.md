# StoreShare – Static Demo

Detta repo är klart för **GitHub Pages**.

## Publicera

1. Skapa ett nytt repository på GitHub (t.ex. `storeshare-demo`).
2. Ladda upp **hela mappen** i detta paket (inkl. `assets/`, `style.css`, alla `.html`).
3. Gå till **Settings → Pages**.
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` (root) → **Save**
4. Öppna din sida på `https://<ditt-användarnamn>.github.io/<repo-namn>/`.

## Om vägar (paths)

Alla resurser (bilder, loggor) pekar med **relativa sökvägar** (`./assets/...`), så det fungerar i valfritt repo-namn.

## Lokalt test

Dubbelklicka `index.html` och klicka runt. All data sparas i `localStorage` (ingen backend).

## Funktioner
- Inloggning/Skapa konto (demo, lagras i localStorage).
- Hyr ut: lägg upp förråd (sparas med ownerEmail).
- Profil: visar **Du hyr** och **Du hyr ut** per inloggad e‑post.
- Ta bort annons på profilsidan (endast dina egna).
- Flytande navigationsbar + spacer så den inte täcker innehåll (mobile/desktop).

Lycka till!

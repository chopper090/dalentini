# CLAUDE.md — DaLentini

**Scopo.** Identità visiva dell'home restaurant **DaLentini** (Messina). Separata dal generatore
di menu: il tool generico vive nel repo `carta`, dove DaLentini è **un cliente** (`?client=dalentini`).

**Stack.** HTML single-file vanilla (niente framework, niente build). PWA (sw + manifest + `.nojekyll`).
Palette **crema/oro/inchiostro**, **niente tema scuro** (cfr. `DESIGN_PROFILE.md` §6 nel workspace).
Font: Pinyon/Palace Script (display), Cormorant Garamond (serif), Poppins (body), JetBrains Mono (micro).

**Mappa file.**
- `index.html` — landing brand (hero "Otto coperti", card → Brand Guidelines + link a Carta).
- `Brand Guidelines.html` — documento d'identità completo (scroll editoriale, ~1400 righe).
- `uploads/` — master prompt di design (interno).
- `sw.js` / `manifest.webmanifest` / icone — PWA (`dalentini-vX.Y.Z`).

**Dove stanno i dati.** Solo `localStorage` `ui.theme` (toggle del tema della landing). Nessun backend.

**Come si edita.** Linee guida → `Brand Guidelines.html`. La landing rimanda a Carta per il menu:
il link del generatore è `https://chopper090.github.io/carta/?client=dalentini` (NON un generatore
locale: nessuna copia del motore qui).

**Gotcha — dominio.** Questa app è **brand interno**, marcata `noindex` (non deve competere nei
motori col dominio pubblico). Il sito pubblico (`WEBSITE/` → repo `DaLentini_WEB`) va su un
**dominio proprio** e resta **separato**: non pubblicarlo su `chopper090.github.io/dalentini/`.
Andando live col dominio: imposta il CNAME **solo** sul repo `DaLentini_WEB`, **mai** sul repo
utente `chopper090.github.io` (sposterebbe TUTTE le project pages sotto quel dominio).

**Deploy.** GitHub Pages (`chopper090.github.io/dalentini/`). Versionare con
`_scripts\Publish-Project.ps1`.

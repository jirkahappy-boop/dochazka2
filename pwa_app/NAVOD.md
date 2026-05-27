# Docházka & Zakázky — PWA

## Jak nainstalovat na Android (zdarma, bez Play Store)

### Krok 1 — Nahraj soubory na GitHub Pages (zdarma)

1. Jdi na https://github.com a vytvoř si účet (zdarma)
2. Klikni na "+" → "New repository"
3. Název: `dochazka` (malými písmeny)
4. Zaškrtni "Public" a "Add README"
5. Klikni "Create repository"
6. Klikni "Add file" → "Upload files"
7. Nahrej všechny 4 soubory: `index.html`, `manifest.json`, `sw.js`
8. Klikni "Commit changes"
9. Jdi do Settings → Pages → Source: "main branch" → Save
10. Za cca 1 minutu bude appka na: `https://TVOJE-JMENO.github.io/dochazka`

### Krok 2 — Instalace na telefon

1. Na Androidu otevři Chrome
2. Jdi na adresu `https://TVOJE-JMENO.github.io/dochazka`
3. Klepni na ⋮ (tři tečky vpravo nahoře)
4. Zvol **"Přidat na plochu"** nebo **"Nainstalovat aplikaci"**
5. Potvrď — na ploše se objeví ikona 📋

### Hotovo!
Appka funguje offline, data se ukládají v telefonu.
Export vytvoří Excel ve formátu Soupisu provedených prací.

## Soubory
- `index.html` — hlavní aplikace
- `manifest.json` — konfigurace PWA
- `sw.js` — service worker (offline podpora)

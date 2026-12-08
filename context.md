# Kontext relace (stav k 2026-12-07)

Shrnutí všeho, co mám v kontextu k projektu. Neobsahuje doslovný systémový prompt ani seznamy nástrojů, jen pracovní kontext.

## Projekt
- Složka: `C:\Users\Student\Desktop\CLVC - landing page` (není git repozitář, Windows 11, PowerShell 5.1).
- Cíl: české vstupní stránky pro kampaně na školení ICT Pro (skoleni-ict.cz). Pravidla jsou v `instrukce.md`, `CLAUDE.md` je importuje (`@instrukce.md`).
- Scratchpad (dočasné soubory): `C:\Users\Student\AppData\Local\Temp\claude\s\648857813001\scratchpad`

## Soubory v projektu
- `index.html`: vzorová stránka kurzu CLVC. Navíc obsahuje sekci Obchodní podmínky a její CSS.
- `clprg1.html`: stránka kurzu CLPRG1 (Claude Code – autonomní agentní vývoj & MCP integrace), taky s obchodními podmínkami.
- `obchodni-podminky.snippet.html`: znovupoužitelná povinná sekce VOP (sbalený `<details>`, 11 kapitol, odkazy na kapitoly skoleni-ict.cz/kurzy_plat_podminky.aspx#…).
- `instrukce.md`: pravidla projektu (výstup, postup, struktura 12 bodů, vizuální identita, měření, technické poznámky).
- `CLAUDE.md`: nadpis, odkaz na `instrukce.md` a řádek `@instrukce.md`.
- `AGENTS.md`, `GEMINI.md`: nadpis a odkaz na `instrukce.md`.

## Průběh práce (požadavky uživatele)
1. Landing page pro kurz CLPRG1 z URL https://www.skoleni-ict.cz/kurz/Claude-Code-autonomni-agentni-vyvoj-MCP-integrace-CLPRG1.aspx. Hotovo (`clprg1.html`).
2. Obsah CLAUDE.md přesunout do `instrukce.md` a na ten odkazovat z CLAUDE.md, AGENTS.md a GEMINI.md. Hotovo.
3. „Potřebuji mít na intex.html vždy i tento text“ + plné znění obchodních podmínek. Vzato jako `index.html` a „vždy“ jako každá stránka. Hotovo: VOP v `index.html` i `clprg1.html`, vzor ve snippetu, pravidlo jako bod 11 v `instrukce.md` (patička je bod 12). Text je doslovný včetně původních překlepů („navšívit“, „není nepřínosné“).
4. Poslední zpráva: vypsat do `context.md` vše, co mám v kontextu (tento soubor).

## Klíčové údaje o stránce CLPRG1
- Eyebrow: „Kurz CLPRG1 · 2 dny · Praha, hybridně“.
- H1: „Dostaňte Claude Code do týmového vývoje. Od zadání po pull request.“
- Cena: 15 800 Kč bez DPH / 19 118 Kč s DPH.
- Osnova: 21 bloků, první otevřený.
- Termíny (všechny Praha, hybridně): 18.–19. 2. 2027 (T=45278, garantovaný), 13.–14. 5. 2027 (T=45722), 5.–6. 8. 2027 (T=49214).
- Objednávka: `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=CLPRG1&T=<id>`; na míru: `https://www.skoleni-ict.cz/Objednavka_kurzu_na_miru.aspx?K=CLPRG1`.
- Lektoři: Martin Nuc, Jan Polišenský, Jiří Sviták.
- Kontakt: Klára Homolková, +420 775 864 951, klara.homolkova@ictpro.cz.
- Reference účastníků ze stránky kurzu záměrně nejsou použity.
- Údaje jsou ze dne tvorby stránky; před kampaní je nutné ověřit cenu a termíny.

## Technické zásady
- Jeden samostatný HTML soubor (lang cs), inline CSS/JS, inline SVG logo, písma vag-black/bold/light jako base64 woff2.
- Barvy: hnědá `#381a0c`, žlutá `#ecac00` (hover `#cd9600`), pozadí `#f4f3f2`, krémová `#fff4db`, okraje `#eceded`.
- Seříznuté rohy přes `clip-path`, `border-radius:2px`, žlutý proužek pod hlavičkou a u karet.
- Každý odkaz na objednávku/kurz má `data-order`; skript předává utm_*, gclid, fbclid. Bez GA4, Meta Pixelu a cookie lišty, pokud nejsou výslovně zadány.
- Odkazy ve VOP míří na skoleni-ict.cz a nemají `data-order`.
- PowerShell: pozor na `"$promenna:text"`, `&&` není k dispozici.
- Ověřování: v prohlížeči `document.fonts` = `loaded`, mobil i desktop, po testu vrátit viewport na `desktop`.

## Neověřeno / otevřené
- `clprg1.html` jsem po přidání VOP vizuálně znovu neotevřela (kód je stejný jako v `index.html`, kde ověřeno).
- Žádný další úkol nečeká.

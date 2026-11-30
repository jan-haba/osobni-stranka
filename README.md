# Osobní stránka

Responzivní osobní webová stránka zaměřená na přístupnost (WCAG) a přizpůsobení uživatelským předvolbám pomocí moderního CSS a sémantického HTML.

> Živý web (GitHub Pages): doplňte URL po publikaci v *Settings -> Pages* (např. `https://<uzivatel>.github.io/<repozitar>/`).

## Použité technologie a design systém

* **Struktura a styly:** sémantické HTML, CSS proměnné (`:root`) pro správu barev a témat, CSS Grid a Flexbox pro rozvržení.
* **Responzivní přístup (mobile-first):** základní styly jsou navrženy pro nejmenší obrazovky a rozšiřují se pomocí `@media (min-width: ...)` se zlomy v jednotkách `em` (`40em`, `60em`, `80em`).
* **Přístupnost a preference uživatele:** podpora klávesnicové navigace (`:focus-visible`, `.skip-link`), dostatečná velikost klikacích cílů a reakce na systémová nastavení.
* **Správa verzí:** každá funkce či úprava vzniká ve vlastní větvi z `main`, je popsána v Pull Requestu na GitHubu a po sloučení je lokální větev uklizena.

## Media rules

| Media pravidlo | Co se mění a proč |
| --- | --- |
| `@media (min-width: ...)` (`40em`, `60em`, `80em`) | Rozvržení stránky, navigace i mřížka karet se přizpůsobují šířce okna od mobilu po široký monitor, aby web zůstal čitelný bez vodorovného posuvníku. |
| `@media (prefers-color-scheme: dark)` | Barevné proměnné a schéma se přepnou do tmavých tónů, aby se snížilo oslnění a zlepšilo pohodlí při práci v tmavém prostředí. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast barev na úroveň WCAG AAA, přidává výraznější ohraničení, podtrhuje odkazy a ruší pozadí za textem pro maximální čitelnost. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná plynulé rolování, přechody a posuny prvků, aby se zabránilo nevolnosti nebo rušivému pohybu u citlivých uživatelů. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledná pozadí a rozmazání plnými barvami, aby text a prvky zůstaly dobře čitelné bez průhlednosti. |
| `@media (forced-colors: active)` | Nastavuje okraje, odkazy a fokus pomocí systémových barev (`ButtonBorder`, `LinkText`, `Highlight`), aby prvky zůstaly viditelné ve vysokém kontrastu Windows. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje tmavý režim s nejvyšším kontrastem, aby stránka zůstala ostře čitelná i při současném zapnutí obou systémových předvoleb. |

## Přístupnost

Podrobné výsledky měření (Lighthouse, WAVE, test klávesnicí), testování `@media` pravidel a posouzení kritérií WCAG 2.2 úrovně A a AA jsou uvedeny v souboru `accessibility.md`.
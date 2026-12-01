# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 1 Contrast Error | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Funkční, nižší kontrast u skip linku | Všechny prvky dosažitelné přes Tab/Shift+Tab, fokus vždy jasně viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nízký kontrast odkazu „Přejít na obsah“ (`.skip-link`) na tmavém pozadí | WAVE (Contrast Errors) | `7541e9f` | 1.4.3 |
| Nedostatečná klikací výška a styl tlačítka „Přejít na obsah“ (`.skip-link`) | Ruční kontrola ovládání a velikosti cíle | `7541e9f` | 2.5.8 |
| Testování a sjednocování barvy odkazů (`--link`) při sloučení větví | Git merge / kontrola kontrastu v CSS | `7cecda8` | 1.4.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavého schématu včetně posuvníků, kontrast textu zůstal dostatečný | Ano |
| prefers-contrast: more | Zvýšil se kontrast textu na úroveň AAA, zvýraznily se okraje, odkazy jsou podtržené a zmizely přechody za textem | Ano |
| prefers-reduced-motion: reduce | Vypnuly se animace karet, přechody i plynulé rolování (`scroll-behavior: auto`) | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet a rozostření (`backdrop-filter`) se nahradily plnou barvou | Ano |
| forced-colors: active | Okraje karet, tlačítek i viditelný fokus zůstaly čitelné pomocí `border`, `outline` a systémových barev | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obsahové obrázky mají výstižný atribut `alt`, dekorativní prvky mají `alt=""`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvukový ani video záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické prvky (`header`, `nav`, `main`, `section`, `footer`), správná hierarchie nadpisů `h1`–`h3` a tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu a logickému pořadí čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Instrukce a navigace se neodkazují jen na barvu, tvar nebo polohu prvku. |
| 1.3.4 | Orientation | AA | Splněno | Stránka není uzamčena na jednu orientaci a funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným nositelem informace; odkazy jsou odlišeny i podtržením a kontextem. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Veškerý text i tlačítko `.skip-link` splňují minimální kontrast 4,5:1 (ověřeno ve WAVE a DevTools). |
| 1.4.4 | Resize Text | AA | Splněno | Písmo a mezery jsou v relativních jednotkách (`rem`), při přiblížení na 200 % nic nezmizí ani se nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Text je zapsán přímo v HTML, nikoli jako obrázek textu. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % (šířka 320 px) se obsah zalomí bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet, indikátory fokusu a interaktivní prvky mají kontrast alespoň 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvýšení `line-height`, `letter-spacing` a `word-spacing` v DevTools se text neořezává ani nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší nebo zaostření nezobrazuje žádný dodatečný překryvný obsah (tooltipy/popover). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celou stránku lze ovládat pouze klávesnicí (`Tab`, `Shift+Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení klávesnicí fokus nikde neuvízne a lze se vrátit zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky se pohybující nebo aktualizující obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční tlačítko/odkaz „Přejít na obsah“ (`.skip-link`). |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný element `<title>` odpovídající jejímu obsahu. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu při stisknutí `Tab` odpovídá přirozenému pořadí prvků v dokumentu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný text, který dává smysl i mimo kontext. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou osobní prezentaci, nikoli sadu více webových stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny nadpisy sekcí a záhlaví tabulky jasně popisují obsah pod nimi. |
| 2.4.7 | Focus Visible | AA | Splněno | Všechny interaktivní prvky mají výrazný viditelný fokus přes `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádný pevně ukotvený prvek nezakrývá aktuálně zaostřený prvek při posouvání klávesnicí. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani složitá gesta ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy a tlačítka se aktivují standardně až při uvolnění tlačítka myši (`click`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů a ovládacích prvků odpovídá jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádná funkce stránky se neovládá pohybem nebo nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky vyžadující přetahování (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Interaktivní prvky včetně `.skip-link` mají výšku alespoň `2.5rem` (40 px) a splňují minimální velikost cíle. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Element `<html>` má nastavený atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Text stránky je v češtině; případné cizojazyčné pasáže mají odpovídající atribut `lang` (nebo se na stránce nevyskytují). |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádného prvku nevyvolá neočekávanou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou vstupní ovládací prvky měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jednu stránku, navigace zůstává konzistentní. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí (odkazy, tlačítka, karty projektů) jsou konzistentně pojmenovány i nastylovány. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka je jednostránková a neobsahuje opakující se mechanismy nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává právní ani finanční transakce ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokový formulář. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity standardní sémantické HTML prvky (`<a>`, `<nav>`, `<table>`) se správným názvem a rolí pro čtečky obrazovky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy bez změny fokusu. |
# Prompt: Generátor šablony pro křížkový steh

Vytvoř jednostránkovou webovou aplikaci (HTML + CSS + JavaScript v jednom souboru), která z nahraného obrázku vytvoří šablonu pro křížkový steh. Vše musí běžet přímo v prohlížeči, bez serveru a bez odesílání obrázku kamkoli.

## 1. Nahrání obrázku
- Nahrání přetažením (drag & drop) nebo tlačítkem „Vybrat obrázek“ (JPG, PNG, WEBP).
- Náhled původního obrázku.
- Možnost oříznout obrázek (výběr oblasti myší) a zamknout poměr stran.
- Volitelně: úprava jasu, kontrastu a sytosti před převodem.

## 2. Paleta barev
- Přepínač počtu barev: 10 / 20 / 50 / 100.
- Barvy se z obrázku vyberou kvantizací (k-means nebo median cut) a vzdálenost barev se měří v prostoru CIELAB, aby výsledek odpovídal lidskému vnímání.
- Každá barva se přiřadí k nejbližší barvě vyšívací příze DMC (přilož tabulku DMC barev s čísly, názvy a RGB hodnotami). Uživatel si může vybrat, jestli chce paletu jen z DMC, nebo volné barvy.
- Volba „Ditherování“ (zapnuto/vypnuto, Floyd–Steinberg) pro plynulejší přechody.
- Možnost ručně sloučit dvě podobné barvy nebo vyměnit barvu za jinou DMC barvu.
- Automaticky odstranit „osamocené“ stehy (jednotlivé body jiné barvy), volitelně.

## 3. Velikost výsledné výšivky
- Předvolby počtu křížků na šířku: 40, 60, 80, 100, 150, 200 a 250 + vlastní hodnota. Výška se dopočítá podle poměru stran.
- Výběr hustoty látky Aida: 11, 14, 16, 18 ct (křížků na palec).
- Aplikace zobrazí výslednou fyzickou velikost v cm podle vzorce: počet křížků ÷ ct × 2,54 (např. 100 křížků na Aidě 14 = 18,1 cm).
- Zobraz i doporučenou velikost látky s okrajem 5 cm na každé straně.
- Přehledná tabulka všech kombinací (velikost × hustota látky) se zvýrazněním aktuální volby.

## 4. Zobrazení šablony
- Tři režimy zobrazení: barevné čtverečky / symboly / barvy + symboly.
- Každá barva má jedinečný, dobře čitelný symbol (●, ▲, ■, ✕, ♦, ★, písmena, číslice…).
- Mřížka s tenkými čarami a silnější čarou každých 10 křížků, číslování řádků a sloupců, vyznačený střed vzoru (šipky po okrajích).
- Zoom a posouvání myší i na mobilu.
- Porovnání originálu a šablony vedle sebe.

## 5. Legenda a materiál
- Tabulka: symbol, barva, číslo DMC, název, počet křížků, odhad spotřeby (počet přadének; počítej cca 1 přadénko na 1 600 křížků na Aidě 14 při 2 vláknech a uprav podle ct).
- Celkový počet křížků a odhad času vyšívání.

## 6. Export
- Export do PDF k tisku: titulní strana s náhledem, legenda, vzor rozdělený na stránky A4 s překryvem a číslováním stránek.
- Export do PNG (barevný i černobílý se symboly).
- Uložení a načtení projektu (JSON).

## 7. Vzhled
- Čisté, moderní a přehledné rozhraní v češtině, ovládací panel vlevo a náhled vpravo, na mobilu pod sebou.
- Při změně nastavení se náhled hned aktualizuje (u velkých vzorů zobraz ukazatel průběhu).

# Křížkový steh – generátor šablon

Jednostránková webová aplikace (`index.html`), která z obrázku vytvoří šablonu pro křížkový steh. Vše běží přímo v prohlížeči, bez serveru; obrázek se nikam neodesílá. Stačí otevřít `index.html` v prohlížeči.

## Funkce

- **Obrázek:** nahrání tlačítkem nebo přetažením (JPG, PNG, WEBP), náhled, ořez se zámkem poměru stran, úprava jasu, kontrastu a sytosti.
- **Odstranění pozadí:** automatická detekce podle barev u okrajů, kouzelná hůlka a štětec (odstranit / vrátit), krok zpět, ořez na objekt. Průhledné PNG se rozpozná samo. Pozadí se ve vzoru nevyšívá.
- **Paleta:** 10 / 20 / 50 / 100 / 500 barev, k-means v prostoru CIELAB, přiřazení k přízím DMC podle CIEDE2000 (nebo volné barvy), ditherování Floyd–Steinberg, odstranění osamocených stehů, ruční sloučení a výměna barev.
- **Velikost:** 40–250 křížků na šířku nebo vlastní hodnota, látka Aida 11 / 14 / 16 / 18 ct, výpočet velikosti v cm, doporučená látka s okrajem 5 cm, tabulka všech kombinací.
- **Zobrazení:** barvy / symboly / barvy + symboly, mřížka se silnější čarou po 10, číslování, vyznačený střed, zoom a posun myší i dotykem, porovnání s originálem.
- **Legenda:** symbol, číslo a název DMC, počet křížků, odhad přadének (1 přadénko ≈ 1 600 křížků na Aidě 14 při 2 vláknech), celkový čas.
- **Export:** PDF A4 (titulní strana, legenda, vzor po stránkách s překryvem), PNG barevný i černobílý se symboly, uložení a načtení projektu (JSON).

Hodnoty RGB v tabulce DMC (asi 430 odstínů) jsou orientační; před nákupem barvy ověřte podle vzorníku.

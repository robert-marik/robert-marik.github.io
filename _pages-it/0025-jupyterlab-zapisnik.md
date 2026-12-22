---
title: Ovládání zápisníku v JupyterLabu
author: Robert Mařík
date: 2026-12-13
layout: post
permalink: jupyterlab-zapisnik
lightbox: true
---

<style>
kbd {display:inline-block; min-width:1.4em; padding:1px 6px; border:1px solid #999; border-bottom-width:2px;
     border-radius:4px; background:#f7f7f7; font:0.9em/1.3 monospace; text-align:center; white-space:nowrap;}
.markdown-section table {display:table; width:100%;}
.markdown-section table td:first-child {white-space:nowrap; width:1%;}
.pozor {border-left:5px solid #e8790a; background:#fdf3e7; padding:10px 16px; margin:16px 0;}
.pozor p {margin:6px 0;}
.markdown-section a[data-lightbox] img {max-width:100%; border:1px solid #ddd; margin:6px 0;}
@media (max-width: 700px) {
  .markdown-section table {display:block; overflow-x:auto;}
  .markdown-section table td:first-child {white-space:normal;}
}
</style>

Stručný přehled ovládání zápisníku (notebooku) v JupyterLabu, jak ho používáme na serveru
[jupyter.mendelu.cz](https://jupyter.mendelu.cz). Zkratky platí pro JupyterLab 4. Na Macu místo
<kbd>Ctrl</kbd> použijte <kbd>Cmd</kbd>.

Všechno ze stránky je předvedené i ve videu (12 minut, kapitoly jsou v popisu na YouTube):

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/6B6TAgC7q0Y" title="Ovládání zápisníku v JupyterLabu" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/6B6TAgC7q0Y>

Zápisník se skládá z **buněk**. Buňka s kódem se spustí a pod ní se objeví výsledek. Buňka typu
**Markdown** obsahuje text, nadpisy a vzorce v LaTeXu.

{% include lightbox.html file="jupyterlab_okno.png" %}

V liště zápisníku jsou nejčastější příkazy jako ikony:

{% include lightbox.html file="jupyterlab_lista.png" %}

1 uložit · 2 nová buňka pod vybranou · 3 vyjmout · 4 kopírovat · 5 vložit buňku · 6 spustit buňku a přejít na další ·
7 přerušit výpočet · 8 restartovat kernel · 9 restartovat kernel a spustit celý zápisník · 10 typ buňky (Code, Markdown)

# Dva režimy

Všechno ostatní stojí na tom, že zápisník má dva režimy. Stejná klávesa dělá v každém z nich něco jiného.

{% include lightbox.html file="jupyterlab_rezimy.png" %}

| Režim | Jak ho poznáte | Jak se do něj dostanete |
|---|---|---|
| **příkazový** | modrý pruh vlevo od buňky, v buňce nebliká kurzor; klávesy ovládají celé buňky | <kbd>Esc</kbd> nebo klik vlevo vedle buňky |
| **editační** | v buňce bliká kurzor, píše se do ní text | <kbd>Enter</kbd> nebo klik do textu buňky |

V příkazovém režimu se mezi buňkami pohybujete šipkami <kbd>↑</kbd> <kbd>↓</kbd>.

# Spuštění buňky

{% include lightbox.html file="jupyterlab_spusteni.png" %}

| Klávesy | Co udělají |
|---|---|
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | spustí buňku a přejde na další (nejčastější) |
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | spustí buňku a zůstane na ní |
| <kbd>Alt</kbd>+<kbd>Enter</kbd> | spustí buňku a vloží pod ni novou |
| ▶ v liště zápisníku | totéž co <kbd>Shift</kbd>+<kbd>Enter</kbd> |

Číslo v hranatých závorkách vlevo, například `[3]`, říká, kolikátá v pořadí buňka běžela.
Hvězdička `[*]` znamená, že buňka právě počítá nebo čeká ve frontě.

# Práce s buňkami (příkazový režim)

Písmena si snadno zapamatujete podle angličtiny.

| Klávesy | Co udělají | Pomůcka |
|---|---|---|
| <kbd>A</kbd> | nová buňka **nad** vybranou | **a**bove |
| <kbd>B</kbd> | nová buňka **pod** vybranou | **b**elow |
| <kbd>D</kbd>, <kbd>D</kbd> | smaže buňku (dvakrát D) | **d**elete |
| <kbd>Z</kbd> | vrátí poslední operaci s buňkami, třeba smazání | jako <kbd>Ctrl</kbd>+<kbd>Z</kbd> |
| <kbd>Shift</kbd>+<kbd>Z</kbd> | operaci zopakuje | |
| <kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> | kopírovat / vyjmout / vložit buňku pod vybranou | jako <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> |
| <kbd>M</kbd> | změní buňku na text | **M**arkdown |
| <kbd>Y</kbd> | změní buňku na kód | |
| <kbd>Shift</kbd>+<kbd>↑</kbd> / <kbd>↓</kbd> | přidá k výběru sousední buňku | |
| <kbd>Shift</kbd>+<kbd>M</kbd> | sloučí vybrané buňky do jedné | **m**erge |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd> / <kbd>↓</kbd> | posune buňku nahoru / dolů | |
| <kbd>O</kbd> | sbalí nebo rozbalí výstup buňky | **o**utput |
| <kbd>Shift</kbd>+<kbd>L</kbd> | zapne nebo vypne čísla řádků | **l**ines |
| <kbd>I</kbd>, <kbd>I</kbd> | přeruší výpočet | **i**nterrupt |
| <kbd>0</kbd>, <kbd>0</kbd> | restartuje kernel (zapomene všechny proměnné) | |

Vložit buňku **nad** vybranou jde jen z menu: Edit → Paste Cell Above. Stejné operace najdete i v menu Edit a
jako ikony v liště zápisníku (nůžky, kopírovat, vložit).

Když v buňce typu kód napíšete obyčejný text a spustíte ho, Python ohlásí `SyntaxError`. Stačí v příkazovém
režimu stisknout <kbd>M</kbd> a buňku spustit znovu.

# Psaní kódu (editační režim)

{% include lightbox.html file="jupyterlab_doplnovani.png" %}

| Klávesy | Co udělají |
|---|---|
| <kbd>Tab</kbd> za začátkem jména | nabídne celé jméno proměnné nebo funkce, šipkami vyberete, <kbd>Enter</kbd> vloží |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> za jménem funkce nebo za závorkou | ukáže nápovědu k funkci (argumenty, popis) |
| <kbd>Tab</kbd> na začátku řádku | odsadí řádek doprava |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> na začátku řádku | odsadí řádek doleva |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> s vybranými řádky | odsadí celý blok najednou |
| <kbd>Ctrl</kbd>+<kbd>]</kbd> / <kbd>Ctrl</kbd>+<kbd>[</kbd> | odsadí řádek doprava / doleva, ať je kurzor kdekoli |
| <kbd>Ctrl</kbd>+<kbd>/</kbd> | zapoznámkuje řádek (nebo vybrané řádky), podruhé poznámku zruší |
| <kbd>Ctrl</kbd>+<kbd>D</kbd> | smaže celý řádek |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> | zpět / znovu (změny textu v buňce) |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> | kopírovat / vyjmout / vložit text |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>-</kbd> | rozdělí buňku na dvě v místě kurzoru |

Po dvojtečce (`for`, `if`, `def`) editor další řádek odsadí sám. V Pythonu o tom, co patří do cyklu nebo
funkce, rozhoduje právě odsazení. Když řádek posunete doleva, z cyklu vypadne.

<div class="pozor" markdown="1">
**Dlouhá jména nejsou problém.** Pojmenujte proměnné srozumitelně (`kapacita_prostredi`, ne `k2`) a pište
je přes <kbd>Tab</kbd>. Ušetříte psaní a hlavně překlepy.
</div>

# Sbalení a rozbalení

{% include lightbox.html file="jupyterlab_sbaleni.png" %}

* **Modrý pruh** vlevo od kódu nebo od výstupu: klik ho sbalí, další klik rozbalí. Hodí se pro dlouhé výpisy.
* **Šipka u nadpisu** v buňce Markdown sbalí celou kapitolu až po další nadpis stejné úrovně.
* Všechny výstupy najednou: View → Collapse All Outputs, zpět View → Expand All Outputs.

# Hledání, ukládání a další zkratky

| Klávesy / menu | Co udělají |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | hledá v celém zápisníku |
| <kbd>Ctrl</kbd>+<kbd>H</kbd> | najít a nahradit v celém zápisníku (Replace All nahradí vše) |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | uloží zápisník (JupyterLab ukládá i sám po chvílích) |
| Edit → Clear Outputs of All Cells | smaže výstupy všech buněk (třeba před odevzdáním) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> | seznam všech klávesových zkratek |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | paleta příkazů: napište část názvu příkazu a vyberte ho |

# Soubory a server

{% include lightbox.html file="jupyterlab_soubory.png" %}

* **Přejmenování, kopie, stažení:** pravé tlačítko myši na soubor v prohlížeči souborů vlevo → Rename,
  Duplicate, Download. Otevřený zápisník stáhnete i přes File → Download. Přejmenovat ho jde také klikem
  pravým tlačítkem na kartu zápisníku.
* **Nový zápisník:** tlačítko **+** nad prohlížečem souborů otevře Launcher, v něm Notebook → Python 3.
  Zápisník se vytvoří ve složce, která je zrovna otevřená v prohlížeči souborů.
* **Server nereaguje nebo došla paměť:** File → Hub Control Panel → Stop My Server a potom Start My Server.
  Víc na stránce [Dochází paměť na serveru](../tljh-pamet).

# Pozor na pořadí spouštění

<div class="pozor" markdown="1">
Kernel (běžící Python) si pamatuje, **v jakém pořadí buňky běžely**, ne jak jsou seřazené v zápisníku.
Když buňka níže přepíše proměnnou a pak spustíte znovu buňku výše, počítá se s novou hodnotou.

Příklad: v parametrech je `K = 100`, ale cyklus `for K in [50, 100, 150]:` v buňce s grafem nechá v paměti
`K = 150`. Spustíte-li potom znovu jen výpis řešení, ukáže výsledky pro 150, i když v parametrech je 100.

**Řešení:** ⏩ v liště zápisníku (Kernel → Restart Kernel and Run All Cells) restartuje kernel a spustí celý
zápisník odshora dolů. Když si nejste jistí výsledky, udělejte to. Před odevzdáním vždy.
</div>

**Výpočet trvá moc dlouho?** Čtvereček ■ v liště nebo v příkazovém režimu <kbd>I</kbd>, <kbd>I</kbd> ho přeruší
(`KeyboardInterrupt`). Ostatní proměnné v paměti zůstanou.

# Jaké hodnoty mají proměnné

**MENDELU → Přehled proměnných** otevře vpravo panel se vším, co má kernel zrovna v paměti, v Pythonu i v R:

* u čísel, krátkých textů a logických hodnot ukáže přímo **hodnotu**,
* u tabulek, polí a seznamů typ a **rozměr** (třeba `DataFrame 120 × 4`), obsah vypíšete v buňce, například `data.head()`,
* u každé proměnné, kolik zabírá **paměti**. Klik na záhlaví Paměť seřadí největší nahoru.

Panel se obnoví po každém doběhnutí buňky a jde filtrovat podle názvu nebo typu. Hodí se, když výsledek nevychází:
hned uvidíte, že v `K` zůstalo 150 místo 100. V Chatbooku přehled není.

# Tahák

| Klávesy | Co udělají |
|---|---|
| <kbd>Esc</kbd> · <kbd>Enter</kbd> | příkazový / editační režim |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> · <kbd>Ctrl</kbd>+<kbd>Enter</kbd> · <kbd>Alt</kbd>+<kbd>Enter</kbd> | spustit a jít dál / zůstat / vložit novou |
| <kbd>A</kbd> · <kbd>B</kbd> | nová buňka nad (above) / pod (below) |
| <kbd>D</kbd>, <kbd>D</kbd> · <kbd>Z</kbd> | smazat buňku / vrátit |
| <kbd>C</kbd> · <kbd>X</kbd> · <kbd>V</kbd> | kopírovat / vyjmout / vložit buňku |
| <kbd>M</kbd> · <kbd>Y</kbd> | Markdown / kód |
| <kbd>Tab</kbd> · <kbd>Shift</kbd>+<kbd>Tab</kbd> | doplnit jméno, odsadit / nápověda, odsadit zpět |
| <kbd>Ctrl</kbd>+<kbd>/</kbd> | poznámka |
| ⏩ | restart a spuštění celého zápisníku |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> | všechny zkratky |

# Další informace

* [Nápověda k serveru jupyter.mendelu.cz](../tljh-napoveda): videa o práci v Jupyteru, AI asistentovi
  a odevzdávání úloh.
* [Odevzdávání prací a hodnocení](../jupyterlab-odevzdavani): odevzdání zápisníku učiteli, komentáře,
  vrácení a uznání.
* [Dochází paměť na serveru](../tljh-pamet): co dělat, když spadne kernel nebo se zápisník nespustí.

> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

---
title: Python
author: Robert Mařík
date: 2000-02-15
layout: post
permalink: python
---

<div style="float:right; width:600px; max-width:50%; clear:both; padding:10px;">
<img src="/images/posts/python.png" style="max-width:100%;" >
</div>

Tato stránka je určena pro začátečníky v Pythonu. Používá se například v
předmětu Úvod do systémové biologie.

#### Proč Python?

Python je někdy považován za programovací jazyk pro neprogramátory.
Jedná se o jeden z nejvhodnějších nástrojů na analýzu dat, simulace,
výpočty a vizualizace. Jaké jsou jeho důležité vlastnosti?

-   **Výpočet je zapsaný v kódu.** Autor zapíše postup jako sadu příkazů
    a spustí výpočet. Výhodou oproti klikání v programech s grafickým
    rozhraním je transparentnost: i zpětně je jasné, co se ve kterém
    okamžiku počítalo. Úlohu je možné zopakovat s jinými daty nebo ji
    spouštět automatizovaně v cyklu nad různými sadami vstupních dat.
    Zápisník [Jupyter](/jupyterlab-zapisnik) navíc spojí kód, výsledky,
    grafy a komentáře do jednoho dokumentu. Nevýhodou je delší zaškolení
    v porovnání s programy s grafickým uživatelským prostředím. Pro
    vážnou práci však tuto nevýhodu přebíjejí pozitivní faktory.
-   **Je standardem pro práci s daty a umělou inteligenci.** V Pythonu
    se analyzují data, programují simulace, trénují modely strojového
    učení (scikit-learn, PyTorch) a propojují aplikace s jazykovými
    modely. Investice do učení se jazyka Python se proto vyplatí i mimo
    konkrétní předmět.
-   **Je široce rozšířený, pomoc je snadno dostupná.** Python je jeden
    z nejpoužívanějších programovacích jazyků na světě. Pokud máte v
    Pythonu s něčím problém, pravděpodobně jej už řešil někdo jiný a
    řešení je dohledatelné v diskusních fórech na internetu. Například
    [dotaz na spojování
    seznamů](https://stackoverflow.com/questions/1720421/how-do-i-concatenate-two-lists-in-python).
    Je i řada blogových zápisků věnovaných různým problematikám,
    například [A Guide to Time Series Forecasting in
    Python](https://builtin.com/data-science/time-series-forecasting-python).
    Díky rozšířenosti jazyka umí kód v Pythonu dobře napsat, vysvětlit
    i opravit [AI asistenti](/tljh-ai). Jejich výstupu je však nutné
    rozumět a kontrolovat jej, viz poslední bod.
-   **Je zdarma a open source.** Nemusíte kupovat licenci a svůj kód
    můžete sdílet s kýmkoliv, kdo jej může hned spustit. Bez instalace
    je možné pracovat v cloudu, viz [níže](#práce-v-pythonu).
-   **Je čitelný.** Většina programových konstrukcí je blízká
    přirozenému jazyku a povinné odsazování bloků vede k přehlednému
    kódu.
-   **Má knihovny téměř na vše.** Nemusíte integrovat ručně, nemusíte
    ručně řešit diferenciální rovnice. Vše důležité a používané je k
    dispozici ve formě knihoven, které se instalují jedním příkazem
    (NumPy, SciPy, pandas, matplotlib, SymPy, scikit-learn, \...).
    Programátor v podstatě skládá skládačku z modulů a funkcí, které
    připravili experti. Je zvykem si funkce knihoven osahat na
    jednoduchých úlohách, kdy výstup je možné potvrdit i ručním výpočtem
    a ujistit se, že kód počítá to, co opravdu chceme. Proto nějaké
    drobné počítání je součástí práce výpočtáře, většinou se však jedná
    o jednoduché úlohy. Totéž platí pro kód od AI asistentů.

Python ale není nejlepší volbou pro všechno:

-   Čistý Python je pomalý. Rychlost dodávají knihovny napsané v C
    (NumPy, SciPy) nebo překladače jako [Numba](https://numba.pydata.org/).
    Výpočty je proto vhodné psát pomocí operací knihoven, ne
    pomocí cyklů v Pythonu.
-   Správa verzí Pythonu a balíčků umí potrápit. Pomůže správce projektů
    [uv](/navody/uv).
-   Pro klasickou statistiku a bioinformatiku je často pohodlnější
    [R](https://www.r-project.org/), pro náročné numerické simulace
    [Julia](https://julialang.org/). Na jednoduché tabulky stačí
    tabulkový procesor.

#### Práce v Pythonu

Python je interpretovaný jazyk. Výsledkem je skript (sada instrukcí),
nikoliv samostatně spustitelný program. Proto je potřeba s ním pracovat
v nějakém vývojovém prostředí pro pořizování, spouštění a ladění
programového kódu.

Jsou dvě základní varianty. Buď výpočty běží v cloudu a Váš počítač
jenom zprostředkovává komunikaci přes Internet, nebo výpočty běží na
vašem lokálním PC.

-   V cloudu. Nemusíte nic instalovat. Jste však závislí na výpočetním
    výkonu, který poskytovatel služby nechává uživatelům těchto služeb.
    Pokud pracujete anonymně a nemáte v cloudu úložiště, musíte práci
    stáhnout na lokální PC (a optimálně stahovat i během práce)
    -   [JupyterHub na MENDELU](https://jupyter.mendelu.cz) bude
        pracovní prostředí pro studenty předmětu [Dynamické modely
        populací](/pages/dmp). Viz [nápověda k serveru](/tljh-napoveda)
        a [ovládání zápisníku](/jupyterlab-zapisnik).
    -   [Google Colab](https://colab.research.google.com) umožňuje
        pracovat s Pythonem v prostředí zápisníku Jupyter. Vyžaduje
        registraci u Googlu. Data se ukládají na Google Drive a je možné
        je sdílet buď na Drive nebo na
        [GitHubu](https://gist.github.com/robert-marik/7eb864d3bc5d995772164baf13299e79).
        Pro běžnou práci nezahrnující mnohahodinové simulace je
        dostačující. Je možné ukládat různé verze dokumentu a v případě
        potřeby se k nim vracet.
    -   [Try Jupyter](https://jupyter.org/try) je stránka, na které si
        můžete spustit vlastní Jupyter notebook pro práci v Pythonu (a
        mnohem více) bez jakékoliv aktivace účtu. Po ukončení práce si
        stáhněte soubor na lokální PC.
    -   [7 ways to run Jupyter Notebook
        online](https://mljar.com/blog/jupyter-notebook-online/),
        Aleksandra Płońska a Piotr Płoński
-   Na lokálním PC. Musíte si vše nainstalovat na svůj počítač, ale
    nejste závislí na výkonu poskytnutého zprostředkovatelem služby ani
    na Internetovém připojení.
    -   [Miniforge](https://conda-forge.org/download/) nainstaluje
        Python a správce balíčků conda (mamba) s balíčky z komunitního
        kanálu conda-forge. Další knihovny, Jupyter nebo Spyder se
        doinstalují podle potřeby. Postup pro JupyterLab s R a AI
        asistentem je v návodu [Jupyter na vlastním počítači](/jupyter-doma).
    -   [uv](/navody/uv) je rychlý správce Pythonu, balíčků a projektů.
        Hodí se, pokud chcete mít pro každý projekt vlastní prostředí.
    -   [Instalace
        Pythonu](https://naucse.python.cz/lessons/beginners/install/)
        z oficiálních zdrojů. Měli byste si také nainstalovat nějaký
        editor usnadňující práci nebo nějaké IDE (VS Code, Spyder,
        JupyterLab, \...).
    -   [Anaconda](https://www.anaconda.com/download) obsahuje
        najednou Python, Jupyter, editor Spyder a stovky knihoven.
        Pozor, od roku 2024 vyžadují
        licenční podmínky pro organizace nad 200 zaměstnanců placenou
        licenci, a to i pro univerzity mimo výuku. Pro vlastní počítač
        proto spíše použijte Miniforge nebo uv.

#### Návody pro Python

##### Návody pro Python jako programovací jazyk

Kdo má zkušenosti s programováním, stačí mu seznámit se se základní
syntaxí a případné věci si dohledat za pochodu nebo okoukat na
příkladech. Pro ostatní jsou plnohodnotné kurzy.

-   [The Python Tutorial](https://docs.python.org/3/tutorial/),
    oficiální úvod do jazyka
-   [Python Tutorial na w3schools](https://www.w3schools.com/python/),
    stručný kurz s příklady, které lze rovnou spouštět v prohlížeči
-   [Nauč se Python!](https://naucse.python.cz/course/pyladies/), kurz v
    češtině

##### Návody pro knihovny používané v Pythonu

-   [Knihovna NumPy](https://numpy.org/), práce s daty, numerická
    matematika
-   [Knihovna SciPy](https://scipy.org/), některé další algoritmy
    numerické matematiky
-   [Knihovna matplotlib](https://matplotlib.org/), grafy a grafický
    výstup dat
-   [Knihovna pandas](https://pandas.pydata.org/), analýza dat, práce s
    daty v tabulkách, vizualizace dat

##### Návody pro Jupyter

Návody pro Jupyter (prostředí oblíbené pro psaní a spouštění příkazů
Pythonu) nejsou v podstatě potřeba. Stačí pár klávesových zkratek
(seznam dostupný přes menu v položce Help) a vše je intuitivní. Pokud by
se však někdo chtěl rozkoukat\...

-   [Ovládání zápisníku v JupyterLabu](/jupyterlab-zapisnik), režimy,
    buňky, klávesové zkratky a tahák
-   [Jupyter Notebook: An
    Introduction](https://realpython.com/jupyter-notebook-introduction/)
-   [Quick introduction to Jupyter
    Notebook](https://www.youtube.com/watch?v=jZ952vChhuI) - videoukázka
-   [Get started with Google Colaboratory (Coding
    TensorFlow)](https://www.youtube.com/watch?v=inN8seMm7UI) -
    videoukázka práce v Colab, Google variantě Jupyteru

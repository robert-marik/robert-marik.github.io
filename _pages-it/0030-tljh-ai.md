---
title: The Littlest JupyterHub s AI
author: Robert Mařík
date: 2026-12-16
layout: post
permalink: tljh-ai
---

Toto je doplněk ke stránce [The Littlest JupyterHub](../tljh): jak na serveru TLJH
zprovoznit a používat AI asistenta.

Na serveru je nainstalováno rozšíření
[Notebook Intelligence](https://github.com/plmbr/notebook-intelligence) (NBI).
Přidává do JupyterLabu tři věci:

* **chat** v levém panelu, kde se můžete ptát na kód, nechat si ho vysvětlit
  nebo opravit,
* **AI pomocníka přímo v zápisníku**: do buňky napíšete česky, co chcete, a AI
  vám do ní vygeneruje kód v Pythonu nebo R,
* **Chatbook**, zápisník, ve kterém se všechno řídí přirozeným jazykem. Píšete
  jen pokyny typu „načti data“, „vykresli graf“, AI k nim vytvoří a spustí kód.
  Nakonec si celý postup necháte převést na obyčejný zápisník v Pythonu nebo R.

Ukázka práce s Notebook Intelligence je v [krátkém videu](https://youtu.be/4JV8jkmK5J0).
Na vlastní počítač si Notebook Intelligence nainstalujete podle návodu [Jupyter na vlastním počítači](../jupyter-doma#nbi).

Jako jazykový model se používá Gemini od Googlu, který má pro běžné používání
bezplatnou úroveň (*free tier*). Model je na serveru přednastavený, každý
uživatel si jen vytvoří vlastní API klíč a vloží ho přes menu *MENDELU → Klíč
Gemini…*

Stejný klíč používá i **recenze zápisníku před odevzdáním** (MENDELU → Recenze
notebooku…), viz [Odevzdávání prací a hodnocení](../jupyterlab-odevzdavani#recenze).
Čerpá stejný denní limit. Při přetížení nebo vyčerpaném limitu jednoho modelu
vyberte v dialogu recenze jiný model.

## Obsah

**Co potřebujete?**

* Nastavit AI poprvé → [Získání API klíče](#klic) a [vložení klíče](#vlozeni-klice)
* Zeptat se na kód nebo chybu → [Chat](#chat)
* Prozkoumat data bez psaní kódu → [Chatbook](#chatbook)
* Nechat si napsat kód do buňky → [AI pomocník v zápisníku](#zapisnik)
* Nechat si práci zrecenzovat před odevzdáním → [Recenze](../jupyterlab-odevzdavani#recenze)
* AI neodpovídá nebo buňka visí → [Když AI neodpovídá](#problemy)
* Hláška *You have reached a rate limit* → [Vyčerpaný limit](#rate-limit)
* Změnit model → [Změna modelu](#zmena-modelu)
* Nemám soukromý účet Google → [Jiný poskytovatel](#jiny-poskytovatel)
* Chci AI použít ve výuce → [Výuka a licenční podmínky](#vyuka)
* Spravuji server → [Admin](#admin)

**Celý obsah**

* [User](#user)
  1. [Získání API klíče v Google AI Studiu](#klic)
  2. [Vložení klíče v JupyterLabu](#vlozeni-klice)
  3. [Chat](#chat) ([režimy Ask a Agent](#rezimy))
  4. [Chatbook: analýza dat přirozeným jazykem](#chatbook) ([tipy a triky](#tipy))
  5. [AI pomocník v obyčejném zápisníku](#zapisnik)
  6. [Když AI neodpovídá](#problemy) ([rate limit](#rate-limit), [změna modelu](#zmena-modelu), [aktuální názvy modelů](#nazvy-modelu))
  7. [Jiný poskytovatel místo Gemini](#jiny-poskytovatel)
  8. [Výuka a licenční podmínky](#vyuka)
* [Admin](#admin)

## User

Na obrázcích je červeně zarámováno, kam se má kliknout, co vyplnit nebo čeho
si všimnout. Nejdřív si zkopírujete svůj API klíč z Google AI Studia a vložíte
ho v JupyterLabu přes menu *MENDELU*. To stačí udělat jednou. Výhodou oproti
klasickému ChatGPT je, že asistent běží přímo na serveru a vidí váš zápisník
a soubory, takže se dá ptát na konkrétní kód nebo data a kód se rovnou spouští.

Pro přihlášení ke službám Google použijte svůj **soukromý účet Google**
(např. `@gmail.com`). Univerzitní účty bezplatnou úroveň nemají. Klíč z nich
sice vytvoříte, ale každý dotaz skončí hláškou o vyčerpaném limitu (*You have
reached a rate limit*) a Google vás vyzve k nastavení placení. Pokud soukromý
účet Google použít nechcete, můžete použít jiného poskytovatele (viz část 7).

### 1. Získání API klíče v Google AI Studiu {#klic}

Celý postup od vytvoření klíče po první dotaz ukazuje dvouminutové video:

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/bo04HlKJHVo" title="Vložení klíče Gemini" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/bo04HlKJHVo>

1. Otevřete stránku s klíči <https://aistudio.google.com/api-keys> a přihlaste
   se svým soukromým účtem Google. Vede na ni i odkaz v dialogu *MENDELU → Klíč
   Gemini…*
2. Vpravo nahoře klikněte na *Create API key*. Pokud už nějaké klíče máte,
   uvidíte je v tabulce.

   ![](../images/TLJH/api_keys.png)

3. Klíč pojmenujte (např. `Jupyterhub`), ponechte projekt *Default Gemini
   Project* a potvrďte tlačítkem *Create key*.

   ![](../images/TLJH/create_key.png)

4. Nový klíč se objeví v tabulce. Zkopírujte ho do schránky ikonou kopírování
   v jeho řádku.

Placení (*Set up billing*) není potřeba, bezplatná úroveň stačí. Má ale omezený
počet dotazů za minutu a za den.

**Klíč je osobní heslo.** Nikomu ho nedávejte a nevkládejte ho do zápisníků ani
do sdílených souborů. Pokud unikne, v AI Studiu ho smažte (tři tečky v řádku
klíče) a vytvořte nový.

### 2. Vložení klíče v JupyterLabu {#vlozeni-klice}

1. V horním menu JupyterLabu zvolte *MENDELU → Klíč Gemini…*

   ![](../images/TLJH/klic_menu.png)

2. Do pole v kroku 3 vložte zkopírovaný klíč (místo znaků uvidíte tečky)
   a klikněte na *Ověřit a uložit*. Pokud klíč ještě nemáte, odkaz v prvním
   kroku otevře stránku Google AI Studia, kde ho vytvoříte (viz část 1).

   ![](../images/TLJH/klic_dialog.png)

3. Server klíč vyzkouší. Když funguje, objeví se zpráva *Klíč funguje a je
   uložený*. Když ne, dialog zůstane otevřený a červeně napíše, co je špatně.

Tím je hotovo. Klíč se zadává jen jednou a platí pro chat, Chatbook, pomocníka
v zápisníku i recenze. Poskytovatel, model (`gemini-3.1-flash-lite`) a adresa
jsou přednastavené. Stejným postupem klíč později vyměníte za nový. Když
spustíte recenzi a klíč ještě nemáte, dialog se otevře sám.

Klíč se uloží jako prostý text do souboru `~/.jupyter/nbi/config.json` ve vašem
domovském adresáři. Soubor nemažte, nikomu ho neposílejte a nekopírujte ho do
sdílených složek.

### 3. Chat {#chat}

Chat je v levém panelu *Notebook Intelligence*, otevřete ho ikonou
s hvězdičkami úplně dole. Dotaz napište do pole *Ask Notebook Intelligence…* a odešlete klávesou `Enter` nebo
modrou šipkou. Asistent vidí otevřený zápisník, takže se můžete ptát třeba
„Co dělá druhá buňka?“ nebo „Proč mi to hlásí chybu?“. Příkazem `/clear`
začnete novou konverzaci.

Pod výstupem každé spuštěné buňky se po najetí myší objeví tlačítka *Explain*
(vysvětli výstup) a *Ask* (zeptej se na výstup). U buňky, která skončila
chybou, je navíc *Troubleshoot*. Výstup se tím pošle do chatu a AI ho vysvětlí
nebo navrhne opravu.

#### Režimy Ask a Agent {#rezimy}

Vedle pole pro dotaz je rozbalovací nabídka s režimem chatu. Liší se tím, zda
AI jen radí, nebo sama mění zápisník.

* **Ask** (výchozí) je poradce. AI vidí otevřený zápisník, ale nic v něm
  nemění. Odpoví textem a kódem v chatu a kód si do buňky vložíte sami. Na
  jeden dotaz připadá jeden požadavek na model, takže šetří limit bezplatné
  úrovně. Hodí se na vysvětlení kódu, chyby nebo pojmu.
* **Agent** pracuje samostatně. Umí přidávat buňky (i Markdown), upravovat
  a spouštět zápisníky, číst a měnit soubory a spouštět příkazy v terminálu.
  Pokyn typu „načti data, vykresli graf a okomentuj ho“ si rozloží na kroky,
  buňky sám spustí, podívá se na výstup a případně opraví chybu. Každý krok
  je ale další dotaz na model, takže se rychleji vyčerpá limit za minutu
  (chyba `429`).

Na běžnou práci doporučuji režim *Ask*: víte, co se v zápisníku děje, a
šetříte limit. *Agent* se hodí, když chcete rychle sestavit celý zápisník.
Jeho práci ale vždy zkontrolujte.

### 4. Chatbook: analýza dat přirozeným jazykem {#chatbook}

Chatbook je zápisník, do jehož buněk nepíšete kód, ale pokyny v přirozeném
jazyce. AI k nim vygeneruje kód, spustí ho a pod buňku vypíše výsledek. Hodí se
na rychlé prozkoumání dat, i když programovací jazyk zatím moc neznáte.
Ukázka pracuje se souborem `rys.xls` s počty rysů a zajíců v letech 1900–1920.
Chatbook přepnutý na R při práci ukazuje video [Chatbook v R](https://youtu.be/9GtwAqwkQFY).

1. Nahrajte datový soubor do složky a v Launcheru (modré tlačítko `+`)
   klikněte v části *Notebook* na dlaždici *Chatbook*.

   ![](../images/TLJH/nbi_launcher.png)

2. Do buněk pište pokyny a spouštějte je jako obvykle (`Shift+Enter`).
   Všimněte si štítku *NL* (*natural language*) vpravo u buňky: buňka obsahuje
   pokyn, ne kód. Vpravo nahoře je místo jména jazyka napsáno *Chatbook*.
   Pod pokynem se rovnou objeví výsledek. Při prvním použití knihovny si
   Chatbook může sám doinstalovat chybějící balík. Růžově podbarvené varování
   (*Warning*) není chyba, výpočet proběhl.

   ![](../images/TLJH/chatbook_python.png)

3. Kód se standardně generuje v Pythonu. Pokud chcete pracovat v R, otevřete
   nastavení (ozubené kolo v panelu Notebook Intelligence), záložku *Chatbook*,
   a v poli *Execution kernel* vyberte *R*. Pak restartujte kernel otevřeného
   Chatbooku (*Kernel → Restart Kernel*). Ve stejné záložce je volba
   *Always confirm*: AI vám vygenerovaný kód před spuštěním vždy ukáže. Tuto
   volbu doporučuji ponechat.

   ![](../images/TLJH/nbi_chatbook_nastaveni.png)

4. Napište pokyn, například „Načti data ze souboru rys.xls a vypiš základní
   informace o těchto datech.“, a spusťte buňku.

   ![](../images/TLJH/chatbook_dotaz.png)

5. AI pod pokynem zobrazí navržený kód (zde v R) a čeká na potvrzení.
   Prohlédněte si ho a klikněte na *Run*. Tlačítkem *Don't run* návrh
   zahodíte a pokyn můžete přeformulovat.

   ![](../images/TLJH/chatbook_potvrzeni.png)

6. Pod buňkou se objeví výsledek: struktura dat a základní statistiky.
   Tlačítky *Explain* a *Ask* vpravo nad výstupem si ho můžete nechat
   vysvětlit v chatu.

   ![](../images/TLJH/chatbook_vystup.png)

7. Pokračujte dalšími pokyny. Chatbook si pamatuje, co se stalo v předchozích
   buňkách, takže stačí napsat „Vykresli data. Na vodorovné ose budou roky
   (sloupec Year). Každá z populací bude mít samostatný graf.“

   ![](../images/TLJH/chatbook_graf.png)

8. Výsledek můžete postupně upravovat dalšími pokyny, například „Udělej graf
   širší.“

   ![](../images/TLJH/chatbook_upravit.png)

9. Kód, který AI k pokynu vytvořila, je normálně skrytý. Zobrazíte ho příkazem
   *Show generated code* (paleta příkazů `Ctrl+Shift+C`, napište „generated“).

   ![](../images/TLJH/chatbook_kod.png)

10. Buňku přepnete mezi pokynem a kódem kliknutím na její štítek *NL* nebo
    zkratkou `Ctrl+J`. Celý zápisník přepnete tlačítkem se dvěma šipkami
    v nástrojové liště nebo zkratkou `Ctrl+Shift+J`. Z pokynů se stanou buňky
    s kódem (štítek *Cd*), které můžete dál ručně upravovat. Tlačítko vedle
    (*Export as code notebook*) uloží vedle Chatbooku obyčejný zápisník
    v Pythonu nebo R, například `analyza.ipynb` → `analyza-python.ipynb`.
    Původní Chatbook zůstane beze změny. Tento zápisník pak můžete odevzdat
    nebo spouštět bez AI.

    ![](../images/TLJH/chatbook_prepnuti.png)

#### Tipy a triky {#tipy}

**Krátký kód bez zbytečností.** AI má sklon psát kód složitější, než je
potřeba: přidává funkce, kontroly a parametry, o které jste nežádali. Pomůže
připsat na konec pokynu „Buď KISS a YAGNI.“ (*Keep It Simple, Stupid* a *You
Aren't Gonna Need It*, tedy „dělej to jednoduše“ a „nepiš nic, co nebude
potřeba“). Výsledkem je krátký kód, který se dobře čte.

![](../images/TLJH/chatbook_kiss.png)

**Text místo kódu.** Chatbook vždy generuje kód, i když chcete jen komentář
nebo vysvětlení. Napište proto výslovně „Napiš mi v Markdownu…“. AI vytvoří
kód, který text vypíše jako Markdown (v Pythonu přes
`IPython.display.Markdown`, v R přes `IRdisplay::display_markdown`).

![](../images/TLJH/chatbook_markdown_kod.png)

Po spuštění se pod pokynem objeví naformátovaný text včetně nadpisů, odrážek
a vzorců.

![](../images/TLJH/chatbook_markdown.png)

### 5. AI pomocník v obyčejném zápisníku {#zapisnik}

AI můžete používat i v běžném zápisníku v Pythonu nebo R. Kód tam píšete vy
a AI vám pomůže s jednotlivými buňkami.

1. Otevřete nebo vytvořte zápisník (zde v R, viz vpravo nahoře). Klikněte do
   buňky a v jejím nástrojovém panelu klikněte na ikonu s hvězdičkami, nebo
   stiskněte `Ctrl+G`.

   ![](../images/TLJH/nbi_zapisnik.png)

2. Objeví se pole s barevným okrajem. Napište do něj, co má kód dělat, a
   odešlete klávesou `Enter`. Pokud AI ukáže návrh jen jako náhled, přijmete
   ho klávesami `Ctrl+Enter`. Klávesou `Esc` pole zavřete a buňka zůstane beze
   změny.

   ![](../images/TLJH/nbi_generuj.png)

3. V buňce je teď kód místo zadání. Zkontrolujte ho a spusťte jako obvykle
   (`Shift+Enter`). Kód můžete samozřejmě dál ručně upravit.

   ![](../images/TLJH/nbi_generovano.png)

4. Stejně postupujte v dalších buňkách. Na obrázku už proběhla buňka se
   zadáním „Napiš základní informace o datech.“, nahoře je vidět její výstup.
   AI zná proměnné z předchozích buněk (tady tabulku `data`), takže stačí
   napsat „Vykresli data jako časovou řadu. Oba grafy v jednom obrázku.“

   ![](../images/TLJH/nbi_generuj2.png)

5. Výsledkem je obyčejná buňka s kódem a jejím výstupem. Pokud výstupu nebo
   chybě nerozumíte, použijte tlačítka *Explain* a *Ask* nad výstupem.

   ![](../images/TLJH/nbi_graf.png)

Navržený kód vždy zkontrolujte. Každý dotaz čerpá denní limit bezplatné úrovně.

### 6. Když AI neodpovídá {#problemy}

Model Gemini běží na serverech Googlu a ty jsou občas přetížené. Nejde o
chybu našeho serveru ani vašeho klíče. Google v takové chvíli odmítá dotazy
s chybou `503`.

#### Jak se to projevuje

* **V chatu** se místo odpovědi objeví chyba `503` s textem *This model is
  currently experiencing high demand*.
* **V Chatbooku** buňka zůstane ve stavu `[*]`, dialog s navrženým kódem
  nepřijde a vpravo dole je u kernelu stav `Unknown`. Takhle to může vydržet
  až 10 minut, protože server dotaz na pozadí sám opakuje. Pak se v buňce
  objeví chyba `generate failed ... 500 {"error": "Chatbook code generation
  failed"}`. To je jen obecná hláška, skutečnou příčinou bývá právě přetížení
  Gemini.

Ne každé čekání je ale chyba AI:

| co vidíte | co to znamená |
|---|---|
| kernel *Busy* a dialog s kódem už proběhl | AI odpověděla, počítá se váš kód (dlouhý výpočet) |
| kernel *Idle* a nic se neděje | dialog *Review generated code* čeká na *Run* (může být odscrollovaný) |
| *Disconnected* nebo *Server connection error* | problém s Jupyter serverem, ne s AI |

#### Co dělat

1. Nečekejte 10 minut. Pokud po minutě nic nepřišlo, zastavte výpočet
   tlačítkem ■ (*Interrupt*) a buňku nebo dotaz spusťte znovu.
2. Pokud chyba trvá, počkejte chvíli a zkuste to znovu. Přetížení bývá
   krátkodobé. Největší nápor je během pracovní doby v Severní Americe, tedy
   zhruba od 15:00 do 2:00 našeho času. Dopoledne bývá klid, a proto
   náročnější práci s AI (režim *Agent*, delší Chatbook) plánujte raději na
   dopoledne.
3. Pokud přetížení trvá déle, přepněte na jiný model (viz dále).

Další chyby:

* *API key not valid* (chyby `401`, `403`): vložte klíč znovu
  přes *MENDELU → Klíč Gemini…* Dialog ho rovnou ověří.
* `429`, *RESOURCE_EXHAUSTED* nebo *You have reached a rate limit. Set up
  billing to increase your limits and unblock your work*: vyčerpali jste limit
  bezplatné úrovně (viz následující odstavec).
* `404`: model s tímto názvem neexistuje. Zkontrolujte, že je název modelu
  napsaný přesně (viz dále).

#### Hláška „You have reached a rate limit“ {#rate-limit}

Bezplatná úroveň má omezený počet dotazů za minutu a za den. Tato hláška (a
chyba `429`) znamená, že jste limit vyčerpali. Nejde o chybu, klíč je dál
v pořádku. **Billing nenastavujte**, propojili byste projekt s platební
kartou a za dotazy byste platili. Pro práci ve výuce bezplatná úroveň stačí.

Pokud hláška přijde hned při prvním dotazu, nejspíš máte klíč z univerzitního
účtu. Ten bezplatnou úroveň nemá. Vytvořte si klíč pod soukromým účtem Google
(viz část 1) a vložte ho přes *MENDELU → Klíč Gemini…*

* Pokud jste narazili na limit za minutu (typicky v režimu *Agent*, který
  posílá mnoho dotazů rychle za sebou), stačí chvíli počkat a dotaz zopakovat.
  Pak přepněte do režimu *Ask*, který posílá jen jeden dotaz na každou otázku.
* Pokud jste vyčerpali denní limit, obnoví se o půlnoci tichomořského času,
  tedy v 9:00 ráno našeho času.
* Mezitím můžete zkusit přepnout na jiný model (viz dále). Limity se liší
  podle modelu, takže na jiném modelu můžete mít limit ještě volný.
* Kolik z limitů jste vyčerpali, uvidíte na
  <https://aistudio.google.com/rate-limit>. Limity se počítají pro celý
  projekt v AI Studiu, ne pro jednotlivý klíč, takže založení dalšího klíče ve
  stejném projektu nepomůže.

#### Změna modelu {#zmena-modelu}

1. V levém svislém panelu klikněte na ikonu s hvězdičkami (úplně dole), pak
   v záhlaví panelu *Notebook Intelligence* na ozubené kolo. Otevře se záložka
   *NBI Settings*, zůstaňte v části *General*.
2. V části *Chat model* přepište v poli *Model* název modelu, například
   `gemini-3.1-flash-lite` na `gemini-3.5-flash-lite`. Změna platí hned,
   tlačítko pro uložení tu není. Pole *Provider*, *API key* a *Base URL*
   neměňte.
3. Nahoře u *Chat model provider* by mělo svítit zelené *OK* s názvem nového
   modelu.

Název se píše přesně, malými písmeny a bez předpony (ne `gemini/...` ani
`models/...`). Nový model se použije v chatu, v Chatbooku i v AI pomocníkovi
v zápisníku.

Vaše volba se uloží do `~/.jupyter/nbi/config.json` a má přednost před
výchozím nastavením serveru. Až přetížení odezní, můžete se vrátit
k výchozímu `gemini-3.1-flash-lite`.

#### Z jakých modelů vybírat

Stav k prosinci 2026:

| model | poznámka |
|---|---|
| `gemini-3.1-flash-lite` | výchozí, ověřeno, funguje |
| `gemini-3.5-flash-lite` | novější, funguje, občas bývá přetížený (`503`) |

Modely s *flash-lite* v názvu jsou rychlé a na bezplatné úrovni mají
nejvyšší limity, pro práci v zápisníku stačí. Modely jen s *flash* (např.
`gemini-3.6-flash`) jsou schopnější, ale mají přísnější limity a s naším
serverem nejsou vyzkoušené. Modely s *preview* v názvu Google po čase ruší
bez náhrady, proto volte raději modely bez této přípony.

#### Kde najít aktuální názvy {#nazvy-modelu}

Google modely průběžně přidává a staré vypíná. Pokud tento návod zastará,
aktuální stav najdete zde:

* <https://aistudio.google.com/docs/models>: seznam modelů. Přesný název pro
  pole *Model* je u každého modelu uvedený jako *Model code*. Hledejte modely
  označené *Stable*, ne *Preview* nebo *Deprecated*.
* <https://aistudio.google.com/rate-limit>: limity bezplatné úrovně pro
  jednotlivé modely u vašeho klíče a kolik z nich jste už vyčerpali (po
  přihlášení stejným účtem, se kterým jste vytvořili klíč).
* <https://aistudio.google.com>: v Google AI Studiu si můžete model vybrat
  a rovnou vyzkoušet, jestli odpovídá, než ho nastavíte v Jupyteru.

### 7. Jiný poskytovatel místo Gemini {#jiny-poskytovatel}

Notebook Intelligence nemusí používat jen Gemini. Poskytovatel *OpenAI
Compatible* funguje s každou službou, která nabízí rozhraní kompatibilní
s OpenAI. Jiného poskytovatele využijete, pokud nemáte soukromý účet Google,
vyčerpali jste limit nebo je Gemini dlouho přetížená.

1. Zaregistrujte se u vybrané služby (viz tabulka) a vytvořte si API klíč.
2. V *NBI Settings → General → Chat model* nechte *Provider* na *OpenAI
   Compatible* a přepište tři pole: *API key*, *Model* a *Base URL*. Menu
   *MENDELU → Klíč Gemini…* je jen pro Gemini.

   ![](../images/TLJH/nbi_klic.png)

3. Nahoře by mělo u *Chat model provider* a *Model list* svítit zelené *OK*.

Bezplatné služby (stav k prosinci 2026):

| služba | Base URL | Model (příklad) | podmínky |
|---|---|---|---|
| [e-INFRA CZ](https://docs.cerit.io/en/docs/ai-as-a-service/ai-api) | `https://llm.ai.e-infra.cz/v1` | `qwen3.8-27b`, `gpt-oss-120b` | zdarma, účet si mohou zřídit všichni studenti a akademici českých vysokých škol, jen pro výzkum a závěrečné práce |
| [Groq](https://console.groq.com/docs/rate-limits) | `https://api.groq.com/openai/v1` | `openai/gpt-oss-120b` | bezplatný plán, 30 dotazů za minutu a 1000 za den |
| [OpenRouter](https://openrouter.ai/docs/faq) | `https://openrouter.ai/api/v1` | `openrouter/free` nebo model s příponou `:free` | 50 dotazů za den zdarma |

* **e-INFRA CZ** je česká akademická infrastruktura a modely běží na jejích
  serverech v ČR. Potřebujete [účet
  MetaCentrum](https://www.metacentrum.cz/cs/VO/index.html). Nárok na něj
  mají zaměstnanci a studenti českých vysokých škol, ale účet nevzniká
  automaticky, je potřeba o něj zažádat. Klíč vytvoříte
  na <https://chat.ai.e-infra.cz> v *Nastavení → Účet → API klíče*. Služba je
  určená pro výzkum a závěrečné práce, **ne pro výuku**. Najednou zpracuje
  nejvýš 4 dotazy. Neposílejte do ní osobní ani citlivá data. Aktuální názvy
  modelů jsou na stránce [LLM
  models](https://docs.cerit.io/en/docs/ai-as-a-service/llm-models).
* **Groq** vytvoří klíč na <https://console.groq.com/keys>. Limity
  jednotlivých modelů jsou na stránce [Rate
  limits](https://console.groq.com/docs/rate-limits).
* **OpenRouter** zprostředkuje modely mnoha firem. Zdarma jsou ty s příponou
  `:free`, jejich seznam je na <https://openrouter.ai/models?max_price=0>.
  Model `openrouter/free` vybere některý bezplatný model sám.

**GitHub Copilot** funguje jinak než služby v tabulce. Nepoužívá API klíč,
ale přihlášení účtem GitHub. V *NBI Settings → General → Chat model*
zvolte *Provider* *GitHub Copilot* a přihlaste se podle pokynů: na stránce
GitHubu zadáte kód, který vám Notebook Intelligence zobrazí. Ověření studenti
a učitelé mají Copilot zdarma přes [GitHub
Education](https://education.github.com), ostatní mohou použít omezený plán
Copilot Free. Podmínky pro výuku jsou v části [Výuka a licenční
podmínky](#vyuka).

Bezplatné modely jiných služeb nejsou s naším serverem vyzkoušené. Chat
v režimu *Ask* by měl fungovat. Režim *Agent* a Chatbook ale potřebují, aby
model uměl volat nástroje, a to slabší modely nemusí zvládat.

Do *NBI Settings* se vejde jen jeden klíč najednou. Ostatní klíče si uložte
bezpečně mimo zápisníky. Návrat ke Gemini: vložte klíč z Google AI Studia přes
*MENDELU → Klíč Gemini…*, model i adresa se nastaví samy.

### 8. Výuka a licenční podmínky {#vyuka}

Bezplatné služby mají v podmínkách omezení, která se týkají i výuky. Stav
k prosinci 2026 (nejde o právní stanovisko, podmínky se mění):

| služba | výuka | trénuje na dotazech | věk |
|---|---|---|---|
| Groq | výslovně nezakázaná | ne, smlouva to zakazuje | 18+ |
| GitHub Copilot (bez API klíče, přihlášení účtem GitHub) | výslovně nezakázaná | ano, pokud to student nevypne | 13+ |
| Gemini (zdarma) | sporné, viz níže | v EU ne | 18+ |
| OpenRouter (`:free`) | výslovně nezakázaná | u části modelů ano | 18+ |
| e-INFRA CZ | **zakázaná** | ne | – |

* **Groq** vychází pro výuku nejlépe. Podle [smlouvy](https://console.groq.com/docs/legal/services-agreement)
  nesmí vstupy ani výstupy používat k trénování modelů, a to ani v bezplatném
  plánu. Pro EU je k dispozici smlouva o zpracování dat. Data se ale ukládají
  v USA a služba je podle smlouvy „not for consumer use“.
* **Gemini zdarma**: [podmínky](https://ai.google.dev/gemini-api/terms)
  říkají, že aplikace zpřístupněné uživatelům v EU smí používat jen placené
  služby, a API je určené pro profesní použití, ne pro spotřebitele. Zda to
  dopadá na studenta s vlastním klíčem na našem serveru, není jednoznačné.
* **GitHub Copilot** nepoužívá API klíč, student se v Notebook Intelligence
  přihlásí účtem GitHub. Ověření studenti a učitelé mají přes
  [GitHub Education](https://education.github.com) Copilot zdarma. Na
  interakcích Copilot trénuje, dokud to student nevypne v *Settings →
  Privacy* na GitHubu.
* **OpenRouter**: bezplatné modely mohou běžet u poskytovatelů, kteří na
  dotazech trénují. Při použití vypněte trénování v nastavení soukromí účtu.
* **e-INFRA CZ** je podle [pravidel](https://docs.cerit.io/en/docs/ai-as-a-service/introduction)
  určená pro výzkum, ne pro výuku. Závěrečné práce se počítají jako výzkum.
  S dotazem na jiné použití se lze obrátit na <k8s@cerit-sc.cz>.

## Admin {#admin}

### Instalace Notebook Intelligence

```bash
sudo -E pip install notebook-intelligence
```

Společné výchozí nastavení pro všechny uživatele (poskytovatel *OpenAI
Compatible*, model `gemini-3.1-flash-lite`, *Base URL*
`https://generativelanguage.googleapis.com/v1beta/openai/`) je v souboru
`/opt/tljh/user/share/jupyter/nbi/config.json`. Co si uživatel změní v *NBI
Settings*, uloží se jako jeho vlastní nastavení nad tím společným.

TODO: doplnit obsah souboru `config.json`.

Uživatelé pak musí restartovat svůj server (*File → Hub Control Panel → Stop My
Server* a znovu spustit). API klíč si každý vloží sám přes *MENDELU → Klíč Gemini…*
(rozšíření nbcheck, bez něj v *NBI Settings*), uloží se do `~/.jupyter/nbi/config.json` v jeho domovském adresáři, takže na serveru se
žádný společný klíč neukládá.

Chatbook umí spouštět vygenerovaný kód automaticky. Volbu *Auto-run* lze
uživatelům zakázat proměnnou prostředí
`NBI_CHATBOOK_MAX_EXECUTION_MODE=always-confirm`.


> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

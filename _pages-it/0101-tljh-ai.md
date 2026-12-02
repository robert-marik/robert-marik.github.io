---
title: The Littlest JupyterHub s AI
author: Robert Mařík
date: 2026-12-01
layout: post
permalink: tljh-ai
---

Toto je doplněk ke stránce [The Littlest JupyterHub](../tljh): jak na serveru TLJH
zprovoznit a používat AI asistenta.

Na serveru je nainstalováno rozšíření [Jupyter AI](https://jupyter-ai.readthedocs.io/).
Přidává do JupyterLabu chatovacího asistenta Jupyternauta. Ten umí odpovídat na dotazy,
vysvětlovat a opravovat kód nebo vygenerovat celý zápisník. Asistent potřebuje
jazykový model. Nejjednodušší je použít Gemini od Googlu, který má pro běžné
používání bezplatnou úroveň (*free tier*). Každý uživatel si k tomu vytvoří
vlastní API klíč.

## User

Na obrázcích je červeně zarámováno, kam se má kliknout nebo co vyplnit. V zásadě si musíte jen zkopírovat svůj API klíč z Google AI Studia a vložit ho do Jupyternauta. Pak už můžete psát dotazy do chatu nebo přímo do zápisníku. Výhodou oproti klasickému chatGPT je, že asistent běží přímo na serveru a má přístup k zápisníku a souborům, takže se dá ptát na konkrétní kód nebo data.

Pro přihlášení ke službám Google můžete použít svůj běžný účet Google nebo univerzitní email.

### 1. Získání API klíče v Google AI Studiu

1. Přihlaste se svým Google účtem na <https://aistudio.google.com>.
2. Vlevo dole klikněte na ikonu klíče (případně *Dashboard → API Keys*).

   ![](../images/TLJH/ai_studio.png)

3. Na stránce *API Keys* klikněte vpravo nahoře na *Create API key*. Pokud už
   nějaké klíče máte, uvidíte je v tabulce.

   ![](../images/TLJH/api_keys.png)

4. Klíč pojmenujte (např. `Jupyterhub`), ponechte projekt *Default Gemini
   Project* a potvrďte tlačítkem *Create key*.

   ![](../images/TLJH/create_key.png)

5. Nový klíč se objeví v tabulce. Zkopírujte ho do schránky ikonou kopírování
   v jeho řádku.

Placení (*Set up billing*) není potřeba, bezplatná úroveň stačí. Má ale omezený
počet dotazů za minutu a za den.

**Klíč je osobní heslo.** Nikomu ho nedávejte a nevkládejte ho do zápisníků ani
do sdílených souborů. Pokud unikne, v AI Studiu ho smažte (tři tečky v řádku
klíče) a vytvořte nový.

### 2. Vložení klíče do JupyterLabu

1. V levém panelu JupyterLabu klikněte na ikonu chatu (dvě bubliny). Otevře se
   Jupyternaut.

   ![](../images/TLJH/jupyternaut.png)

2. Klikněte na ozubené kolo v horní části panelu.
3. V části *Language model* vyberte jako *Completion model* některý model
   Gemini, např. `Gemini :: gemini-2.5-flash`.
4. Objeví se pole pro `GOOGLE_API_KEY`. Vložte do něj zkopírovaný klíč.
5. Uložte tlačítkem *Save Changes* a šipkou vlevo nahoře se vraťte do chatu.

   ![](../images/TLJH/jupyternaut_settings.png)

Nastavení se uloží do vašeho profilu, takže ho stačí udělat jednou.

### 3. Použití

Dotaz napište do pole *Ask Jupyternaut* dole v panelu. Užitečné příkazy:

* `/fix`: opraví buňku s chybou, kterou máte vybranou v zápisníku,
* `/generate <popis>`: vygeneruje nový zápisník podle textového zadání,
* `/learn <soubor nebo adresář>` a `/ask <dotaz>`: naučí asistenta vaše soubory
  a pak se na ně můžete ptát (vyžaduje embedding model, s Gemini nemusí být
  dostupné),
* `@file:<cesta>`: přiloží k dotazu obsah souboru,
* `/help`: nápověda, `/clear`: vymaže chat.

### 4. Inline doplňování kódu

Jupyternaut umí při psaní v buňce navrhovat, jak kód pokračuje. Návrh se zobrazí
šedě kurzívou přímo v buňce a stačí ho přijmout klávesou. Funguje v Pythonu i v R.

**Nastavení (stačí jednou):**

1. Otevřete nastavení Jupyternauta (ozubené kolo v panelu chatu, viz bod 2).
   V části *Inline completions model* vyberte model, např.
   `Gemini :: gemini-2.5-flash`, a uložte tlačítkem *Save Changes*. Použije se
   stejný `GOOGLE_API_KEY` jako pro chat.

   ![](../images/TLJH/inline_nastaveni.png)

2. Dole na stránce ve stavovém řádku klikněte na oranžovou ikonu Jupyternauta
   a zaškrtněte *Enable completions by Jupyternaut*.

   ![](../images/TLJH/inline_zapnuti.png)

**Ovládání.** Při psaní se po chvíli objeví šedý návrh. Klávesou `Tab` ho
přijmete, `Alt+[` a `Alt+]` přepínají mezi více návrhy (pokud jich je víc).
Pokud budete psát dál, návrh se zahodí nebo upraví.

![](../images/TLJH/inline_python_navrh.png)

Po přijetí návrhu a spuštění buňky dostanete výsledek:

![](../images/TLJH/inline_python_vysledek.png)

**Tip: napište komentář.** Do prázdné buňky napište komentář, co chcete udělat
(např. `# Vykresleni funkce sinus`), a inline doplňování ukáže návrh, jak kód
dokončit. Čím konkrétnější komentář, tím lepší návrh. Obecný komentář
`# Vykresleni dat` dá v R jen obecnou šablonu s vymyšlenými sloupci `x_col`
a `y_col`:

![](../images/TLJH/inline_r_navrh.png)

Pokud v komentáři uvedete názvy proměnných a sloupců (které jste si předtím
vypsali např. příkazem `names(data)`), dostanete rovnou funkční kód:

![](../images/TLJH/inline_r_vysledek.png)

Navržený kód vždy zkontrolujte. Každý návrh je dotaz na API a čerpá denní limit
bezplatné úrovně. Pokud vás doplňování ruší, stejným menu ve stavovém řádku ho
vypnete.

### 5. Magie `%%ai` v zápisníku

AI je možné volat i přímo ze zápisníku pomocí magie `%%ai`
(viz [dokumentace](https://jupyter-ai.readthedocs.io/en/latest/users/index.html#the-ai-and-ai-magic-commands)).
Potřebujete k tomu dvě věci: načtené rozšíření a API klíč.

**Načtení rozšíření.** Spusťte v *samostatné* buňce:

```
%load_ext jupyter_ai_magics
```

Nespojujte to do jedné buňky s `%%ai`. Jinak dostanete chybu
`UsageError: Cell magic %%ai not found`. Po každém restartu kernelu je potřeba
rozšíření načíst znovu (nebo použijte automatické načítání, viz možnost c níže).

**API klíč.** Magie nečte klíč z nastavení Jupyternauta. Bere ho z proměnné
prostředí `GOOGLE_API_KEY` v běžícím kernelu. Nastavit ji můžete několika
způsoby:

* **a) Zadat klíč při spuštění.** Klíč se nikam neuloží, po restartu kernelu ho
  zadáte znovu.

  ```python
  import os, getpass
  os.environ["GOOGLE_API_KEY"] = getpass.getpass("Gemini API klíč: ")
  ```

* **b) Načíst klíč ze souboru.** Uložte klíč do souboru `~/.gemini_key`
  v domovském adresáři a v terminálu mu nastavte práva jen pro sebe
  (`chmod 600 ~/.gemini_key`). V zápisníku ho pak načtete takto:

  ```python
  import os
  os.environ["GOOGLE_API_KEY"] = open(os.path.expanduser("~/.gemini_key")).read().strip()
  ```

* **c) Automaticky při startu každého kernelu (doporučeno).** Uložte klíč do
  souboru jako v bodě b) a vytvořte soubor
  `~/.ipython/profile_default/startup/00-gemini.py` s tímto obsahem:

  ```python
  import os
  _klic = os.path.expanduser("~/.gemini_key")
  if os.path.exists(_klic):
      os.environ["GOOGLE_API_KEY"] = open(_klic).read().strip()
  get_ipython().run_line_magic("load_ext", "jupyter_ai_magics")
  ```

  Po restartu kernelu je klíč nastavený a rozšíření načtené. V zápisníku pak
  můžete rovnou psát `%%ai`.

* **d) Buňkou `%env GOOGLE_API_KEY=...`.** Funguje, ale klíč zůstane uložený
  v zápisníku. Pokud to použijete, buňku po spuštění smažte a zápisník
  s klíčem nikomu neposílejte.

Nefunguje `export GOOGLE_API_KEY=...` v `~/.bashrc`. Jupyter server spouští hub,
ne přihlašovací shell, takže kernel tuto proměnnou nevidí.

**Použití.** Pak už stačí:

```
%%ai gemini:gemini-2.5-flash
Vysvětli, co dělá funkce numpy.linspace.
```

Seznam dostupných modelů Gemini vypíše `%ai list gemini`.

## Admin

### Instalace Jupyter AI

AI asistenta Jupyternauta zprovozníte instalací rozšíření
a poskytovatele pro Gemini.

```
sudo -E pip install jupyter-ai langchain-google-genai
```

Uživatelé pak musí restartovat svůj server (*File → Hub Control Panel → Stop My
Server* a znovu spustit). API klíč si každý vloží sám v nastavení Jupyternauta,
takže na serveru se žádný klíč neukládá.


> **⚠️ Poznámka:** Tento dokument byl vygenerován umělou inteligencí. Příkazy a postupy byly následně zkontrolovány a ověřeny. 

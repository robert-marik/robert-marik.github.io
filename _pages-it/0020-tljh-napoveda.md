---
title: Nápověda k serveru jupyter.mendelu.cz
author: Robert Mařík
date: 2026-12-16
layout: post
permalink: tljh-napoveda
---

Krátká videa ukazují, jak na serveru
[jupyter.mendelu.cz](https://jupyter.mendelu.cz) pracovat se zápisníky v Pythonu a v R,
s AI asistentem a jak odevzdávat domácí úlohy.

Co server nabízí:

* **Python a R v prohlížeči**: zápisníky v JupyterLabu bez instalace, stačí se přihlásit.
* **AI asistent a Chatbook**: pomoc s kódem, zadání česky a kód napíše AI.
* **Odevzdávání domácích úloh**: AI recenze před odevzdáním, komentáře učitele, vrácení k opravě a uznání.
* **Verze zápisníku**: uložení rozpracovaného stavu, porovnání s aktuálním a návrat zpět
  (viz [níže](#verze-zápisníku)).
* **Sdílení**: zveřejnění zápisníku jako webové stránky nebo jako GitHub gist
  (viz [níže](#sdílení-a-gist)).

## Práce v Jupyteru

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/hlnTEanA5ro" title="Práce v Jupyteru" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/hlnTEanA5ro>

## Ovládání zápisníku

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/6B6TAgC7q0Y" title="Ovládání zápisníku v JupyterLabu" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/6B6TAgC7q0Y>.
Klávesové zkratky a tahák jsou na stránce [Ovládání zápisníku v JupyterLabu](../jupyterlab-zapisnik).

## AI asistent

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/4JV8jkmK5J0" title="AI asistent v Jupyteru" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/4JV8jkmK5J0>.
Jak si AI asistenta zprovoznit, je v [podrobném návodu](../tljh-ai).

## Klíč Gemini pro AI asistenta

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/bo04HlKJHVo" title="Vložení klíče Gemini" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/bo04HlKJHVo>.
Kde klíč vytvořit, jak ho vložit přes MENDELU → Klíč Gemini… a první dotaz na AI.
Postup se snímky je v [návodu k AI asistentovi](../tljh-ai#klic).

## Základní statistika v R

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/kNmIec20rdk" title="Základní statistika v R" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/kNmIec20rdk>.
Zápisník v R s daty o stromech: načtení CSV, souhrnné statistiky, krabicový graf,
analýza rozptylu s Tukeyho testem, lineární regrese a předpověď. Na konci odhlášení,
které uvolní paměť serveru.

## Chatbook v R

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/9GtwAqwkQFY" title="Chatbook v R" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/9GtwAqwkQFY>.
Stejná data o stromech, ale zadání píšeme česky a kód v R napíše AI: Chatbook přepneme
v nastavení na R, kód před spuštěním zkontrolujeme a spustíme. Více o Chatbooku je
v [návodu k AI asistentovi](../tljh-ai#chatbook).

## Odevzdávání domácích úloh

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/bLLGa6TPAFc" title="Odevzdávání domácích úloh" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/bLLGa6TPAFc>.
Postup pro studenty i učitele se snímky je na stránce [Odevzdávání prací a hodnocení](../jupyterlab-odevzdavani).

## Verze zápisníku

JupyterLab sám drží jen jeden kontrolní bod, který každé uložení (Ctrl+S) přepíše. Před větší změnou
si proto můžete uložit verzi a později se k ní vrátit.

* Verzování se zapíná pro každý zápisník zvlášť: **MENDELU → Verzovat tento zápisník**. Teprve pak se
  objeví další dvě položky. Vypnutím se uložené verze nesmažou, jen se skryjí.
* **MENDELU → Uložit verzi…** uloží aktuální stav i s neuloženými změnami, s nepovinným popisem.
* **MENDELU → Verze zápisníku…** ukáže seznam verzí od nejnovější:
  * **Zobrazit**: verze jen pro čtení, bez spuštění kódu.
  * **Porovnat s aktuálním**: rozdíly buňku po buňce, v kódu i ve výstupech.
  * **Obnovit…**: současný stav se nejdřív sám uloží jako verze „před obnovením“, obnovení jde tedy vrátit.
  * **Smazat**.
* Nejvýš **10 verzí** na zápisník, uložení další smaže nejstarší (server na to předem upozorní).
* Verze se ukládají do skryté složky `.verze` ve vašich souborech, přejmenováním nebo přesunem zápisníku
  se neztratí. Zápisníky ve složce `odevzdani` se neverzují, odevzdané verze uchovává archiv odevzdávání.

Jde o jednoduchou pojistku. Kdo potřebuje výkonnější správu verzí (neomezenou historii, větve, spolupráci
více lidí), ať použije [Jupytext](https://jupytext.readthedocs.io) a [git](https://git-scm.com):
Jupytext uloží zápisník i jako čitelný textový soubor (`.py`, `.R`, `.md`), jehož změny git přehledně
porovnává.

## Složky odevzdani a sdilene

Ve vašich souborech se mohou objevit dvě složky, které jste nezakládali. Každá slouží k něčemu jinému.

* **`odevzdani`**: pracovní kopie odevzdaných a vrácených zápisníků. Odevzdané verze jsou v archivu na serveru,
  kopie jsou jen pro vás. Složku můžete smazat, odevzdání se tím nezmění; ztratí se jen rozpracované a ještě
  neodevzdané opravy. Podrobnosti na stránce [Odevzdávání prací a hodnocení](../jupyterlab-odevzdavani#slozka-odevzdani).
* **`sdilene`**: vaše sdílené zápisníky (MENDELU → Sdílet…). Nejsou to kopie: složka vede přímo na místo, odkud
  se zápisníky zobrazují na webu. Úprava souboru v ní hned změní sdílenou stránku a smazání podsložky zruší
  sdílení (odkaz přestane fungovat). Složku založí server sám při každém spuštění. Kdyby chyběla a Sdílet…
  hlásil chybu, zastavte a znovu spusťte server (File → Hub Control Panel → Stop My Server, Start My Server).

## Sdílení a gist

Zápisník můžete ukázat i lidem bez účtu na serveru, a to dvěma způsoby:

* **MENDELU → Sdílet…** uloží kopii zápisníku a dá vám odkaz (i QR kód). Kdokoli s odkazem uvidí zápisník
  jako webovou stránku, může si ho stáhnout a přihlášený uživatel si ho jedním kliknutím zkopíruje do svého
  Jupyteru. Po úpravách stačí znovu Sdílet… a odkaz zůstane stejný. Zápisník lze zařadit i do veřejného seznamu
  zveřejněných zápisníků. Přehled a rušení sdílení najdete v **MENDELU → Moje sdílené notebooky**.
* **MENDELU → Zveřejnit jako gist…** uloží zápisník na GitHub. [Gist](https://gist.github.com) je malý
  repozitář na GitHubu pro jeden nebo několik souborů: má vlastní odkaz, GitHub zápisník zobrazí i s grafy
  a pamatuje si všechny jeho dřívější verze. Gist může být veřejný, nebo tajný (uvidí ho jen ten, komu pošlete
  odkaz). Opakované zveřejnění aktualizuje tentýž gist. Potřebujete účet na GitHubu a jednou zadat token
  (**MENDELU → GitHub token…**, s oprávněním `gist`).

Proč gist, když existuje Sdílet…? Sdílení na serveru trvá, jen dokud máte účet na serveru. Gist patří vám,
zůstane po skončení studia, dá se otevřít v Google Colabu nebo poslat kolegům a hodí se jako ukázka vaší práce.
GitHub je navíc osvědčený a běžně používaný způsob sdílení kódu ve vědeckém i programátorském světě.

## Další informace

* [Menu MENDELU pro JupyterLab](../jupyterlab-mendelu): přehled všeho, co rozšíření umí.
* [Ovládání zápisníku v JupyterLabu](../jupyterlab-zapisnik): režimy, buňky, klávesové
  zkratky a tahák.
* [Odevzdávání prací a hodnocení](../jupyterlab-odevzdavani): recenze před odevzdáním, odevzdání,
  komentáře učitele, vrácení a uznání, správa tříd a pravidla recenze.
* [AI asistent na serveru](../tljh-ai): zprovoznění, API klíč, použití.
* [Jupyter na vlastním počítači](../jupyter-doma): JupyterLab, R a AI asistent doma, nezávisle na serveru.
* [Dochází paměť na serveru](../tljh-pamet): co dělat, když spadne kernel nebo
  se zápisník nespustí.

> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

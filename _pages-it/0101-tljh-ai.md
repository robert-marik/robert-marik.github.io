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
vysvětlovat a opravovat kód a vložit vygenerovaný kód přímo do zápisníku. Jako
jazykový model se používá Gemini od Googlu, který má pro běžné používání
bezplatnou úroveň (*free tier*). Model je na serveru přednastavený, každý
uživatel si jen vytvoří a vloží vlastní API klíč.

## User

Na obrázcích je červeně zarámováno, kam se má kliknout nebo co vyplnit. V zásadě si musíte jen zkopírovat svůj API klíč z Google AI Studia a vložit ho do nastavení Jupyternauta. Pak už můžete psát dotazy do chatu. Výhodou oproti klasickému chatGPT je, že asistent běží přímo na serveru a má přístup k zápisníku a souborům, takže se dá ptát na konkrétní kód nebo data.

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

1. V levém panelu JupyterLabu klikněte na ikonu chatu (dvě bubliny, úplně dole).
   Otevře se panel chatu. Klikněte na *New chat*.

   ![](../images/TLJH/chat_novy.png)

2. Otevře se nový chat. Dole pod polem pro zprávu klikněte na modré ozubené kolo
   vedle jména *Jupyternaut*.

   ![](../images/TLJH/chat_prazdny.png)

3. V pravé části se otevře záložka *Jupyternaut settings*. Sjeďte dolů do části
   *Secrets and API keys* a klikněte na *Add secret*.

   ![](../images/TLJH/secrets.png)

4. Do pole *Secret name* napište `GEMINI_API_KEY`, do pole *Secret value* vložte
   zkopírovaný klíč a potvrďte zelenou fajfkou.

   ![](../images/TLJH/secret_pridat.png)

5. Objeví se hláška *Secret added successfully* a klíč `GEMINI_API_KEY` v seznamu.
   Ikonou tužky ho můžete později změnit, ikonou koše smazat.

   ![](../images/TLJH/secret_ulozen.png)

Záložku s nastavením pak můžete zavřít. Model vybírat nemusíte, je přednastavený.
Nastavení stačí udělat jednou.

Klíč se uloží do souboru `.env` ve vašem domovském adresáři. Soubor nemažte,
nikomu ho neposílejte a nekopírujte ho do sdílených složek.

### 3. Použití

1. Otevřete nebo vytvořte zápisník. Chat zůstane v levém panelu vedle něj.

   ![](../images/TLJH/chat_zapisnik.png)

2. Dotaz napište do pole *Type a chat message…* a odešlete klávesou `Enter`
   nebo modrou šipkou. Znakem `@` můžete někoho zmínit, sponkou přiložit
   k dotazu soubor.

   ![](../images/TLJH/chat_dotaz.png)

3. Jupyternaut odpoví v chatu. Pod každým blokem kódu jsou tlačítka: vložit kód
   jako novou buňku nad nebo pod aktivní buňku, nahradit obsah aktivní buňky
   (*Replace selection (active cell)*) a zkopírovat do schránky.

   ![](../images/TLJH/chat_odpoved.png)

4. Klikněte do buňky v zápisníku, kam chcete kód vložit, a použijte tlačítko
   *Replace selection (active cell)*. Kód se objeví v buňce.

   ![](../images/TLJH/chat_vlozit.png)

5. Buňku spusťte jako obvykle (`Shift+Enter`).

   ![](../images/TLJH/chat_vysledek.png)

Navržený kód vždy zkontrolujte. Každý dotaz čerpá denní limit bezplatné úrovně.

### 4. Když AI neodpovídá

Pokud místo odpovědi dostanete chybu s kódem `503` a textem *This model is
currently experiencing high demand*, nejde o chybu serveru ani vašeho klíče.
Model Gemini je u Googlu momentálně přetížený. Počkejte chvíli a dotaz pošlete
znovu.

![](../images/TLJH/chat_chyba503.png)

Pokud chyba zmiňuje neplatný klíč (*API key not valid*), zkontrolujte v nastavení
Jupyternauta, že je klíč vložený celý a pod názvem přesně `GEMINI_API_KEY`.
Při překročení limitu bezplatné úrovně (chyba `429`) je potřeba počkat do dalšího
dne.

## Admin

### Instalace Jupyter AI

TODO: doplnit příkaz pro instalaci Jupyter AI v3 a přednastavení modelu Gemini.

Uživatelé pak musí restartovat svůj server (*File → Hub Control Panel → Stop My
Server* a znovu spustit). API klíč si každý vloží sám v nastavení Jupyternauta
(*Secrets and API keys*), uloží se do souboru `.env` v jeho domovském adresáři,
takže na serveru se žádný společný klíč neukládá.


> **⚠️ Poznámka:** Tento dokument byl vygenerován umělou inteligencí. Příkazy a postupy byly následně zkontrolovány a ověřeny. 

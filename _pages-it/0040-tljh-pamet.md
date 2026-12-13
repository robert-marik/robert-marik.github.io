---
title: Dochází paměť na serveru TLJH
author: Robert Mařík
date: 2026-12-02
layout: post
permalink: tljh-pamet
---

Toto je doplněk ke stránce [The Littlest JupyterHub](../tljh): co dělat, když
na serveru dochází paměť.

Každý uživatel má na serveru omezenou paměť (například 700 MB). Každý otevřený
zápisník má svůj **kernel**, tj. běžící Python, který drží v paměti všechny
proměnné, tabulky a obrázky. Kernel běží dál, i když záložku se zápisníkem
zavřete. Pokud máte otevřeno nebo spuštěno hodně zápisníků, paměť dojde,
kernel spadne nebo se nový zápisník nespustí. Řešením je zavřít nepotřebné
zápisníky a vypnout jejich kernely.

Na obrázcích je červeně zarámováno, čeho si všímat a kam kliknout.

## 1. Jak poznat, že dochází paměť

* Ve stavovém řádku dole je údaj `Mem` (využitá / dostupná paměť). Když se blíží
  limitu, zčervená.
* Vlevo dole je počet běžících kernelů (zde 11).
* Nahoře je spousta otevřených záložek se zápisníky.
* V prohlížeči souborů mají běžící zápisníky vlevo od názvu malou tečku.

Klikněte vlevo na ikonu čtverečku v kroužku (*Running Terminals and Kernels*).

![](../images/TLJH/pamet_1_stav.png)

## 2. Zavření záložek

Otevře se panel s otevřenými záložkami (*Open Tabs*) a běžícími kernely
(*Kernels*). Tlačítkem *Close All* zavřete všechny záložky. Neuložené změny
JupyterLab nabídne uložit. Pokud chcete některé záložky ponechat, zavřete
nepotřebné jednotlivě křížkem na záložce.

![](../images/TLJH/pamet_2_running.png)

## 3. Kernely běží dál

Po zavření záložek zůstala otevřená jen jedna, ale všechny kernely stále běží
a paměť se neuvolnila (`Mem` je pořád stejné). Jednotlivý kernel můžete vypnout
křížkem, který se objeví po najetí myší na jeho řádek.

![](../images/TLJH/pamet_3_zavreno.png)

## 4. Vypnutí nepoužívaných kernelů

Rychlejší je vypnout všechny kernely najednou, které nepatří k žádné otevřené
záložce. Klikněte na ikonu koštěte (*Shut Down Unused Kernels*) v řádku
*Kernels*.

![](../images/TLJH/pamet_4_unused.png)

Potvrďte tlačítkem *Shut Down Unused*.

![](../images/TLJH/pamet_5_dialog.png)

## 5. Výsledek

Běží už jen jeden kernel (pro otevřený zápisník) a využitá paměť klesla
z 616 MB na 257 MB.

![](../images/TLJH/pamet_6_vysledek.png)

## Tipy

* Když zápisník dokončíte, vypněte jeho kernel rovnou: *Kernel → Shut Down
  Kernel*, a až potom zavřete záložku.
* Vypnutím kernelu se ztratí všechny proměnné. Zápisník (kód i výstupy) zůstane
  uložený, ale před další prací v něm musíte znovu spustit buňky.
* Tlačítko *Shut Down All* vypne všechny kernely, i ten v otevřeném zápisníku.

> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

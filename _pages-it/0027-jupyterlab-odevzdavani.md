---
title: Odevzdávání prací a hodnocení v JupyterLabu
author: Robert Mařík
date: 2026-12-13
layout: post
permalink: jupyterlab-odevzdavani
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

Na serveru [jupyter.mendelu.cz](https://jupyter.mendelu.cz) se seminární práce (zápisníky) odevzdávají
přímo v JupyterLabu, bez posílání souborů e-mailem. Student práci odevzdá, učitel do ní vloží komentáře
a vrátí ji k přepracování, nebo ji uzná. Všechno je v menu **MENDELU**. Odevzdat jde zápisník v Pythonu, v R
i Chatbook.

Celý postup včetně recenze od AI je ve videu (5 minut, kapitoly jsou v popisu na YouTube):

<iframe style="width:100%; aspect-ratio:16/9" src="https://www.youtube-nocookie.com/embed/bLLGa6TPAFc" title="Odevzdávání domácích úloh" frameborder="0" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>

Video na YouTube: <https://youtu.be/bLLGa6TPAFc>

# Jak to funguje

1. **Student odevzdá** zápisník k úkolu (MENDELU → Odevzdat…). Předtím si ho může nechat
   [zrecenzovat](#recenze) jazykovým modelem podle pravidel úkolu.
2. **Učitel ho ohodnotí**: do zápisníku vloží komentáře a práci **vrátí k přepracování**, nebo ji **uzná**.
3. Vrácenou práci student opraví a odevzdá znovu. Kolečko se opakuje, dokud učitel práci neuzná.

Každá odevzdaná i vrácená verze se archivuje, nic se nepřepisuje. Po každém kroku přijde e-mail: učiteli
o odevzdání, studentovi potvrzení a potom zpráva o vrácení nebo uznání.

**Odevzdaná práce se už nedá změnit.** Odevzdaná verze se uloží do archivu na serveru, kam student nemá
přístup. Dokud ji učitel nevyřídí, nejde odevzdat znovu, a úpravy zápisníku ve vlastních souborech (ani
v kopiích ve složce `odevzdani`) odevzdanou verzi nezmění. Učitel tak hodnotí přesně to, co student odevzdal.

| Stav u studenta | Stav u učitele | Co to znamená |
|---|---|---|
| *neodevzdáno* | – | zatím nic neodevzdáno |
| *čeká na učitele* | *k hodnocení* | odevzdáno, na tahu je učitel |
| *k přepracování* | *u studenta* | vráceno s komentáři, na tahu je student |
| *splněno* | *splněno* | uznáno, další odevzdání už nejde |

**Termín** nic neblokuje. Odevzdat jde i po něm, učitel jen v přehledu uvidí, že práce přišla *pozdě*.

# Student

## Recenze před odevzdáním {#recenze}

Před odevzdáním si můžete nechat zápisník zrecenzovat jazykovým modelem: **MENDELU → Recenze notebooku…**
(nebo pravým tlačítkem myši v zápisníku). Recenze najde formální, jazykové a metodické nedostatky, třeba
chybějící metadata, nevysvětlený parametr, neokomentovaný graf nebo kód, který neodpovídá rovnici v textu.
Nic se při ní neodevzdává a učitel ji nevidí.

{% include lightbox.html file="odevzdani_recenze-dialog.png" %}

* **Pravidla**: *Obecná pravidla*, nebo úkol, ke kterému učitel napsal vlastní pravidla. Ta se přidají
  k obecným a říkají, co přesně se u úkolu hodnotí. Předvybraný je úkol, ke kterému zápisník patří, jinak
  úkol s nejbližším termínem. Podle zápisníku se samy přidají pravidla pro jeho jazyk (Python, R)
  a pro Chatbook. Tlačítko **Zobrazit pravidla** ukáže, podle čeho se bude recenzovat.
* **Model**: předvybraný je výchozí model, který nastavil správce serveru. Když je přetížený (chyba `503`)
  nebo jste vyčerpali jeho denní limit (`429`), vyberte jiný model ze seznamu, třeba jinou verzi Flash nebo
  Flash-Lite. Vybraný model se zapamatuje.
* Výsledek se ukáže v panelu vedle zápisníku: kontrolní body, nalezené nedostatky (*nepropustná chyba* je
  potřeba opravit, *doporučení* je námět) a shrnutí. Po opravách stačí v panelu kliknout na **Recenzovat
  znovu**, recenzuje se aktuální stav zápisníku i s neuloženými změnami.
* Recenze běží na **váš Gemini klíč** z AI asistenta a čerpá jeho denní limit, viz
  [AI asistent na serveru](../tljh-ai). Bez klíče nefunguje, vložíte ho přes
  [MENDELU → Klíč Gemini…](../tljh-ai#vlozeni-klice)
* Recenzi dělá jazykový model a **může se mýlit**: něco přehlédne, nebo vytkne něco, co v pořádku je.
  Hodnotí učitel, ne recenze.

{% include lightbox.html file="odevzdani_recenze.png" %}

V dialogu **Odevzdat…** je také tlačítko **Nejdřív recenzovat**: spustí recenzi podle pravidel vybraného úkolu.

## Odevzdání

Otevřete zápisník a zvolte **MENDELU → Odevzdat…**. V nabídce vyberte úkol (u něj je termín a stav),
případně připište poznámku pro učitele a potvrďte **Odevzdat**.

{% include lightbox.html file="odevzdani_odevzdat.png" %}

* Odevzdá se aktuální stav zápisníku, **i s neuloženými změnami**.
* **Chatbook** odevzdejte přepnutý na prompty. Když je tlačítkem ⇆ přepnutý na kód, odevzdání nepůjde:
  přepněte ho ⇆ zpět a odevzdejte znovu. Učitel hodnotí vaše prompty, kód, který běžel, vidí i tak.
* Úkoly vám zadal učitel. Když v nabídce žádný není, nejste zapsaní ve třídě: napište vyučujícímu.
* **Spletli jste se?** Odevzdanou práci už nejde vyměnit ani opravit, ani přes soubory. Napište učiteli,
  vrátí vám ji k přepracování a pak odevzdáte opravenou verzi. Úkol, který čeká na učitele, v nabídce
  Odevzdat není.

<div class="pozor" markdown="1">
**Před odevzdáním** spusťte celý zápisník odshora: ⏩ v liště zápisníku (Kernel → Restart Kernel and Run All
Cells). Učitel uvidí výsledky tak, jak jsou v zápisníku uložené. Proč na tom záleží, je na stránce
[Ovládání zápisníku](../jupyterlab-zapisnik).

Zkontrolujte, co odevzdáváte: opravit to později bez učitele nejde. Pomoct může
[recenze](#recenze) podle pravidel úkolu.
</div>

## Přehled a vrácená práce

**MENDELU → Odevzdání** ukáže vaše úkoly se stavem a termínem. Vrácená práce má stav *k přepracování*
a tlačítko **Otevřít s komentáři**: otevře se kopie zápisníku, ve které jsou komentáře učitele ve žlutých
rámečcích pod buňkami, kterých se týkají.

{% include lightbox.html file="odevzdani_prehled-student.png" %}

Komentáře učitele jsou zamčené, upravit ani smazat je nejde. Opravte zápisník a znovu zvolte
**MENDELU → Odevzdat…**: třída a úkol už jsou předvybrané.

<div class="pozor" markdown="1">
**Opravujte vrácenou verzi** (Otevřít s komentáři), ne svůj původní soubor. Komentáře učitele tak zůstanou
u oprav a učitel snadno uvidí, co jste změnili. Když odevzdáváte jiný soubor, JupyterLab vás upozorní
a nabídne **Otevřít vrácenou**.
</div>

## Verze a komentáře

Tlačítko **Verze a komentáře** ukáže všechny verze úkolu s celkovými komentáři učitele:

{% include lightbox.html file="odevzdani_verze.png" %}

| Tlačítko | Co udělá |
|---|---|
| **Otevřít** | kopie poslední verze k úpravám (jen když je úkol vrácený k přepracování) |
| **Zobrazit** | kterákoli verze, jen pro čtení (čeká-li úkol na učitele, i ta poslední) |
| **Porovnat s předchozí** | v nové záložce ukáže, co se mezi verzemi změnilo (buňky i výstupy) |

Kopie se ukládají do složky `odevzdani` ve vašich souborech. Jejich úpravy odevzdanou verzi nezmění, učitel
ji vidí z archivu. Opravenou kopii je potřeba odevzdat. Více v části [Složka odevzdani](#slozka-odevzdani).

# Učitel

Položky pro učitele uvidíte v menu MENDELU, jakmile jste učitelem některé třídy (po obnovení stránky).

## Přehled odevzdání

**MENDELU → Odevzdání**: nahoře je fronta **Čeká na hodnocení**, od nejstaršího odevzdání. Pod ní je pro
každou třídu tabulka studenti × úkoly se stavem. Čas a číslo verze se ukážou po najetí myší na stav,
klik na buňku ukáže všechny verze.

{% include lightbox.html file="odevzdani_prehled-ucitel.png" %}

| Tlačítko | Co udělá |
|---|---|
| **Hodnotit** | otevře odevzdaný zápisník k hodnocení |
| **Verze** | historie odevzdání a komentářů |
| **Uznat bez komentářů** | uzná práci rovnou, bez otevírání (můžete připsat celkový komentář) |
| **Stáhnout CSV** | stav a datum ke každému úkolu, otevře se přímo v Excelu |
| **Upravit třídu** | úkoly, termíny a seznam studentů (níže) |

⚠ u jména studenta znamená, že nemá účet nebo e-mail. Podrobnosti ukáže bublina po najetí myší.

## Hodnocení

Po **Hodnotit** se otevře kopie zápisníku. V liště je jméno studenta, úkol a verze a tlačítka
**💬 Komentář**, **↩ Vrátit…** a **✓ Uznat…** (totéž je v menu MENDELU).

{% include lightbox.html file="odevzdani_hodnoceni.png" %}

1. Klikněte na buňku, pod kterou má být komentář, a stiskněte **💬 Komentář**. Vznikne žlutá buňka
   s vaším jménem. Napište text a dejte <kbd>Shift</kbd>+<kbd>Enter</kbd>.
2. Takto okomentujte všechno potřebné. Buňky studenta jsou zamčené: spustit je jde, upravit ani smazat ne.
3. Stiskněte **↩ Vrátit…** (k přepracování), nebo **✓ Uznat…** (splněno) a napište celkový komentář.
   Přijde studentovi e-mailem.

{% include lightbox.html file="odevzdani_vratit.png" %}

Zápisník s komentáři se uloží jako nová verze a vaše kopie se zavře. Hláška nabídne **Hodnotit další**:
přednostně stejný úkol u dalšího studenta, jinak nejstarší čekající práci.

Hodnotíte verzi z archivu na serveru. Student ji od odevzdání nemůže změnit ani nahradit, dokud mu ji
nevrátíte. Když mu ji vrátíte, upravuje už novou verzi s vašimi komentáři.

<div class="pozor" markdown="1">
**Komentář vkládejte jen tlačítkem 💬 Komentář** (nebo MENDELU → Vložit komentář učitele). Ručně přidaná
markdown buňka komentář není: není žlutá a student ji může změnit.

**Chatbook v kopii k hodnocení nespouštějte.** Buňky s promptem by se znovu ptaly AI, kód i výsledek se
mohou lišit od studentových a s vrácením by se uložily. Kód, který u studenta běžel, ukáže
**Porovnat s předchozí** nebo paleta příkazů (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>) → Show generated code.
Když si Chatbook přepnete ⇆ na kód, před **Vrátit…** nebo **Uznat…** ho přepněte zpět na prompty, jinak to
JupyterLab nedovolí (student by místo svých promptů dostal kód).
</div>

**Další situace:**

* **Uznaný úkol znovu otevřít:** ve verzích úkolu **Vrátit znovu k přepracování…**. Student dostane
  poslední verzi zpět, s komentářem e-mailem.
* **Více učitelů ve třídě:** práci vyřídí kterýkoli z nich, ale jen jednou. Když ji mezitím vyřídil
  kolega, dozvíte se to.
* **Student chce opravit odevzdanou práci:** vraťte mu ji (↩ Vrátit…, komentář nepovinný), pak může
  odevzdat znovu.
* **Hodnotíte starou kopii:** kolega práci mezitím vrátil a student odevzdal novou verzi. Vrácení i uznání
  se odmítne, novou verzi otevřete z přehledu.

## Správa tříd

**MENDELU → Správa tříd** (nebo **Upravit třídu** v přehledu). Třídu založí a učitele určí správce serveru,
učitel třídy pak sám mění název, úkoly a studenty. Změny platí hned.

{% include lightbox.html file="odevzdani_trida.png" %}

* **Úkoly**: název, nepovinný termín (datum, případně čas), odkaz na zadání, který student uvidí u úkolu,
  a **pravidla recenze** (viz níže). Pořadí úkolů je pořadí sloupců v přehledu.
* **Studenti**: jména účtů nebo e-maily, jakkoli oddělené. Stačí vložit export ze studijní agendy UIS.
  Po uložení editor vypíše, kdo ještě nemá účet nebo e-mail.
* **E-maily**: bez zaškrtnutí nechodí učitelům e-mail o každém odevzdání, stačí fronta v přehledu.
* Úkol, který už má odevzdání, nejde přejmenovat. Odebrat ho jde: zmizí z přehledů, archiv zůstane.

## Pravidla recenze {#pravidla-recenze}

Podle pravidel jazykový model [recenzuje](#recenze) zápisníky studentů. Obecná pravidla (jazyk, metadata,
matematický zápis, okomentované grafy, závěr) a pravidla pro jazyk kódu a Chatbook platí vždy a spravuje je
správce serveru. Učitel k nim pro svůj úkol přidá vlastní, třeba co musí obsahovat úvod nebo jaký model se
má v kódu řešit.

1. **MENDELU → Správa tříd**, pod seznamem tříd sekce **Pravidla recenze** → **Nová pravidla**. Vyplňte
   jméno (malá písmena bez diakritiky, číslice, `-`, např. `dmp-projekt`) a text a uložte.
2. U třídy **Upravit** a v tabulce úkolů ve sloupci **Pravidla recenze** vyberte pravidla. Výchozí je
   *jen obecná*. Uložit.

{% include lightbox.html file="odevzdani_pravidla.png" %}

Od té chvíle studenti třídy uvidí úkol v nabídce Recenze notebooku… (dokud ho mohou odevzdat). Jedna
pravidla můžete použít u více úkolů a tříd, třeba i v dalším roce.

* **Text** je Markdown, pokyny pro jazykový model. Body, které má recenze u každé práce vyhodnotit, pište
  pod nadpis `## Kontrolní body` jako seznam, např. `a) **Úvod a definice modelu:** …`. Co je
  *nepropustná chyba*, napište výslovně. Obecná pravidla neopakujte, přidávají se sama.
* Pravidla úkolu obecná pravidla doplňují; když si odporují, platí pravidla úkolu (třeba práce v angličtině).
* **Upravovat** pravidla smějí jejich **autoři** (zakladatel a ti, které připíše do pole Autoři) a správce
  serveru. Ostatní učitelé je jen zobrazí a mohou je vybrat u svého úkolu. Předchozí verze se archivují.
* Správce serveru tu navíc nastavuje **výchozí model recenze** pro všechny.
* Jak bude recenze vypadat, vyzkoušíte sami: jako učitel třídy vidíte v Recenze notebooku… všechny úkoly
  svých tříd.

<div class="pozor" markdown="1">
**Pravidla vidí i studenti** (Zobrazit pravidla). Nepište do nich řešení ani nic, co mají studenti
vymyslet sami.
</div>

# Složka odevzdani {#slozka-odevzdani}

Složka `odevzdani` ve vašich souborech obsahuje jen **pracovní kopie**: vznikne sama, když poprvé otevřete
kopii (Otevřít, Zobrazit, Porovnat s předchozí, Hodnotit), a uvnitř je podle třídy a úkolu. Odevzdané verze
jsou v archivu na serveru, kam se ze svých souborů nedostanete. V domovské složce kopie leží proto, že JupyterLab
umí otevřít a upravit jen vaše soubory.

* Mít ji **nemusíte**. Složku i jednotlivé kopie můžete kdykoli smazat, odevzdání ani archiv se tím nezmění.
  Při dalším Otevřít se kopie stáhne z archivu znovu.
* Ztratí se jen rozpracovaná práce, která ještě nebyla odeslaná: u učitele komentáře v kopii, kterou ještě
  nevrátil, u studenta opravy ve vrácené kopii, kterou ještě neodevzdal.
* Úpravy kopií se učitele ani studenta nijak netýkají, dokud kopii neodevzdáte (student) nebo nevrátíte či
  neuznáte (učitel).

# Tahák

| Kdo | Menu / tlačítko | Co udělá |
|---|---|---|
| student | MENDELU → Recenze notebooku… | recenze jazykovým modelem podle pravidel úkolu |
| student | MENDELU → Odevzdat… | odevzdá otevřený zápisník k vybranému úkolu |
| student | MENDELU → Odevzdání | úkoly se stavem, vrácené nahoře |
| student | Otevřít s komentáři | vrácená verze k opravě |
| oba | Verze a komentáře | všechny verze, Zobrazit, Porovnat s předchozí |
| učitel | MENDELU → Odevzdání | fronta Čeká na hodnocení a tabulka třídy |
| učitel | Hodnotit | otevře práci k hodnocení |
| učitel | 💬 Komentář | žlutý komentář pod vybranou buňku |
| učitel | ↩ Vrátit… · ✓ Uznat… | vrátí k přepracování / uzná, s celkovým komentářem |
| učitel | MENDELU → Správa tříd | úkoly, termíny, studenti, pravidla recenze |

# Další informace

* [Nápověda k serveru jupyter.mendelu.cz](../tljh-napoveda): videa o práci v Jupyteru, AI asistentovi
  a odevzdávání úloh.
* [Ovládání zápisníku v JupyterLabu](../jupyterlab-zapisnik): režimy, buňky, klávesové zkratky a tahák.
* Založení třídy nebo potíže s odevzdáváním: <marik@mendelu.cz>.

> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

---
title: Jupyter na vlastním počítači
author: Robert Mařík
date: 2026-12-18
layout: post
permalink: jupyter-doma
---

> **⚠️ Upozornění:** Tento dokument byl vygenerován umělou inteligencí a může obsahovat chyby.
{: .block-danger }

Jak si na vlastním počítači (Windows, macOS, Linux) připravit stejné prostředí jako na
serveru [jupyter.mendelu.cz](https://jupyter.mendelu.cz): JupyterLab, Python, R
a AI asistenta Notebook Intelligence. Hodí se, když chcete pracovat bez internetu, potřebujete
víc výkonu nebo paměti, než dá sdílený server, nebo nechcete na serveru záviset.

Co doma nebude: menu **MENDELU** (recenze zápisníku, odevzdávání, sdílení odkazem, gist).
To patří k serveru. Zápisník ze serveru si stáhnete pravým tlačítkem v prohlížeči souborů
(*Download*), na server ho nahrajete tlačítkem *Upload* (šipka nahoru nad seznamem souborů).

Vše se instaluje z [Miniforge](https://conda-forge.org/download/): Python, R i balíčky jako
hotové programy pro váš systém, bez kompilace, na všech systémech stejnými příkazy.

## 1. Instalace Miniforge

Stáhněte instalátor pro svůj systém z <https://conda-forge.org/download/>.

* **Windows:** spusťte stažený `.exe`, volby nechte výchozí (instalace jen pro vás).
  Příkazy níže pište do programu **Miniforge Prompt** z nabídky Start.
* **macOS a Linux:** v terminálu

  ```bash
  bash Miniforge3-$(uname)-$(uname -m).sh
  ```

  Na otázku, zda inicializovat shell, odpovězte `yes`, a terminál zavřete a otevřete znovu.

## 2. JupyterLab a Python

Vytvořte prostředí `jupyter` s JupyterLabem a balíčky, které jsou na serveru:

```bash
mamba create -n jupyter -c conda-forge python=3.12 jupyterlab ipywidgets numpy scipy pandas matplotlib plotly openpyxl python-calamine xlrd
```

Prostředí zapněte a spusťte JupyterLab:

```bash
mamba activate jupyter
jupyter lab
```

JupyterLab se otevře v prohlížeči. Běží, dokud je otevřené okno terminálu; ukončíte ho
v JupyterLabu *File → Shut Down* nebo v terminálu klávesami Ctrl+C.

## 3. Podpora R

Do stejného prostředí doinstalujte R, kernel pro Jupyter a balíčky používané ve výuce:

```bash
mamba activate jupyter
mamba install -c conda-forge r-base r-irkernel r-tidyverse r-readxl r-desolve
```

Kernel R se zaregistruje sám. Ověření:

```bash
jupyter kernelspec list
```

Ve výpisu je `python3` i `ir`. Po novém spuštění `jupyter lab` je v Launcheru dlaždice **R**.

## 4. AI asistent Notebook Intelligence {#nbi}

```bash
mamba activate jupyter
pip install notebook-intelligence
```

Na serveru je model přednastavený, doma ho nastavíte sami. Po spuštění `jupyter lab`
otevřete panel *Notebook Intelligence* (ikona s hvězdičkami vlevo dole), ozubené kolo,
*NBI Settings → General → Chat model*, a vyplňte:

| pole | hodnota |
|---|---|
| Provider | OpenAI Compatible |
| Model | `gemini-3.1-flash-lite` |
| Base URL | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| API key | váš klíč z Google AI Studia |

Klíč můžete použít stejný jako na serveru. Jak ho získat a jak pracovat s chatem
a Chatbookem, je v [návodu k AI asistentovi](../tljh-ai#klic). Platí i oddíly
[změna modelu](../tljh-ai#zmena-modelu) a [jiný poskytovatel](../tljh-ai#jiny-poskytovatel).
Chatbook v R se přepne v *NBI Settings → Chatbook → Execution kernel*.

## 5. Další balíčky

Vždy nejdřív `mamba activate jupyter`, jinak se balíček nainstaluje jinam a Jupyter ho neuvidí.

* **Python:**

  ```bash
  mamba install -c conda-forge seaborn statsmodels
  ```

  Balíček, který na conda-forge není, nainstalujte `pip install <balíček>`.

* **R:** jméno balíčku malými písmeny s předponou `r-`:

  ```bash
  mamba install -c conda-forge r-ggpubr r-car
  ```

  Seznam je na <https://conda-forge.org/packages/>. Příkaz `install.packages()` přímo v R
  použijte, jen když balíček na conda-forge není; může vyžadovat překladač.

Po instalaci restartujte kernel (*Kernel → Restart Kernel*).

## 6. Každodenní práce

```bash
mamba activate jupyter
cd cesta/ke/slozce/s/projekty
jupyter lab
```

Na Windows v programu Miniforge Prompt, na macOS a Linuxu v terminálu. JupyterLab vidí jen
složku, ve které jste ho spustili, a její podsložky.

Aktualizace všech balíčků:

```bash
mamba update -n jupyter --all
pip install -U notebook-intelligence
```

Když se prostředí rozbije, smažte ho a vytvořte znovu (zápisníky zůstanou, jsou ve vašich složkách):

```bash
mamba env remove -n jupyter
```

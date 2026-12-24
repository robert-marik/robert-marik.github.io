---
title: Návody a taháky – rozcestník
author: Robert Mařík
date: 2026-11-20
layout: post
permalink: navody
---

Stručné praktické návody a taháky k nástrojům, které používám při práci
s počítačem, serverem a Pythonem. Každý návod je samostatný a dá se číst
jako referenční přehled příkazů s vysvětlením.

## Přehled návodů

* [Git](/navody/git) – základní příkazy, větve, diff, porovnání
  lokálního repozitáře se serverem, historie po merge a vracení změn.
* [SSH](/navody/ssh) – generování klíčů,
  konfigurace klienta, `ssh-agent`, zabezpečení serveru, omezení klíčů
  v `authorized_keys`, přenos souborů, tunely a řešení častých chyb.
* [fail2ban](/navody/fail2ban) – instalace, konfigurace jailů,
  kontrola funkčnosti, přehled zabanovaných adres a ladění filtrů.
* [uv](/navody/uv) – verze Pythonu,
  projekty, závislosti, lock soubor, skripty, nástroje, publikace balíčků,
  Docker a CI.
* [Docker](/navody/docker) – instalace, skupina `docker`, základní
  příkazy, Docker Compose a uvolňování místa na disku.
* [Python v Dockeru](/navody/docker-micromamba) – vývojové
  prostředí v kontejneru s kódem a daty na lokálním disku, napojení
  editoru a výkon na Linuxu.
* [Borg](/navody/borg) – zálohování s deduplikací: repozitář s heslem
  i bez hesla, obnova dat, záloha na server, promazávání a automatizace.
* [Restic](/navody/restic) – šifrované zálohování na S3 úložiště CESNET,
  disk i server: snapshoty, obnova dat, promazávání a automatizace.

## Poznámka ke vzniku

Návody vygenerovala umělá inteligence, zcela nebo s mým menším přispěním.
Příkazy a postupy byly následně zkontrolovány a ověřeny. Nástroje se vyvíjejí,
proto si příkazy před použitím na produkčním systému ověřte v dokumentaci nebo pomocí `--help` a `man`.

Související stránky: [Příkazy pro Linux](/bash), [Python](/python).

---
title: Restic
author: Robert Mařík
date: 2026-12-24
layout: post
permalink: navody/restic
---

> **⚠️ Upozornění:** Tento dokument byl vygenerován umělou inteligencí a může obsahovat chyby. Použití uvedených příkazů je na vlastní nebezpečí.
{: .block-danger }

Praktický přehled zálohování programem restic: založení repozitáře, hesla,
vytváření snapshotů, obnova dat, záloha na S3 úložiště CESNET, na server
a do cloudu, promazávání starých záloh a automatizace. Příkazy platí pro verzi 0.16 (Ubuntu 24.04
obsahuje 0.16.4) a novější. Co vyžaduje verzi 0.17 a vyšší, je v textu
označeno.

## 1. Základní pojmy

- **Repozitář** je úložiště, do kterého restic ukládá zálohy. Může být na
  lokálním disku, na USB disku, na serveru nebo v cloudu.
- **Snapshot** je jedna záloha, tedy stav souborů v daném okamžiku. Nemá
  název, ale ID (např. `b004386f`). Poslední snapshot se jmenuje `latest`.
- **Deduplikace:** data se dělí na kousky a každý se uloží jen jednou.
  Každý snapshot je úplná záloha, ale místo zabírají jen změny.

> **Restic šifruje vždy.** Režim bez šifrování neexistuje, lze jen
> (od verze 0.17) použít prázdné heslo.

### Restic, nebo Borg?

| | Restic | [Borg](/navody/borg) |
| --- | --- | --- |
| Kam zálohuje | disk, SFTP, S3 a další cloudy, přes rclone i Google Drive | disk, SSH |
| Co musí být na serveru | jen SFTP | nainstalovaný Borg |
| Více počítačů v jednom repozitáři | ano, je to běžné použití | nedoporučuje se |
| Šifrování | vždy | volitelné |
| Windows | ano | jen přes WSL |

## 2. Instalace

```bash
sudo apt install restic
restic version
```

Novější verzi stáhnete jako jediný spustitelný soubor ze stránky
[vydání na GitHubu](https://github.com/restic/restic/releases). Takto
nainstalovaný restic se dál aktualizuje příkazem `restic self-update`.

## 3. Rychlý start

```bash
restic init -r /mnt/zaloha/restic                  # jednou: založit repozitář (zeptá se na heslo)
restic -r /mnt/zaloha/restic backup ~/Dokumenty    # vytvořit snapshot
restic -r /mnt/zaloha/restic snapshots             # seznam snapshotů
restic -r /mnt/zaloha/restic restore latest --target ~/obnova   # obnovit do složky ~/obnova
```

## 4. Repozitář a heslo

```bash
restic init -r /mnt/zaloha/restic
```

Restic se dvakrát zeptá na heslo. Data se šifrují ještě před odesláním,
takže obsah nepřečte ani správce serveru. **Bez hesla data nikdo neobnoví,
ani vy.** Klíč je uložený v repozitáři a chráněný heslem, zvlášť se
nezálohuje.

### Kde restic vezme cestu a heslo

Aby se neptal při každém příkazu, nastavte proměnné prostředí:

```bash
export RESTIC_REPOSITORY=/mnt/zaloha/restic

# jen pro aktuální terminál, heslo se nezapíše do historie shellu
read -rs -p "Heslo: " RESTIC_PASSWORD && export RESTIC_PASSWORD

# nebo heslo ze souboru s právy 600 (pro skripty)
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/heslo"

# nebo heslo z jiného programu
export RESTIC_PASSWORD_COMMAND="secret-tool lookup sluzba restic"
```

Použijte jen jeden ze způsobů zadání hesla. **Další příklady předpokládají,
že je cesta i heslo nastavené**, proto v nich přepínač `-r` chybí.

### Více hesel a změna hesla

Repozitář může mít několik hesel, například jedno pro vás a jedno pro
automatické zálohy:

```bash
restic key list        # seznam klíčů, hvězdička označuje právě použitý
restic key add         # přidat další heslo
restic key passwd      # změnit právě používané heslo
restic key remove ID   # zrušit heslo podle ID
```

### Bez hesla (od verze 0.17)

```bash
restic init -r /mnt/zaloha/restic-bez-hesla --insecure-no-password
restic -r /mnt/zaloha/restic-bez-hesla --insecure-no-password backup ~/Dokumenty
```

Přepínač `--insecure-no-password` musí být u každého příkazu. Zálohy
přečte každý, kdo má přístup k repozitáři. Hodí se jen pro data, která
nejsou citlivá, nebo na disk zašifrovaný jiným způsobem (např. LUKS).

## 5. Vytvoření zálohy

```bash
restic backup ~/Dokumenty
```

Obvyklá podoba s více složkami a vynechanými soubory:

```bash
restic backup --tag rucne \
    --exclude-caches \
    --exclude '*.tmp' \
    --exclude 'node_modules' \
    --exclude "$HOME/.cache" \
    ~/Dokumenty ~/projekty
```

| Volba | Význam |
| --- | --- |
| `--tag nazev` | štítek, podle kterého lze snapshoty filtrovat |
| `--exclude 'vzor'` | vynechá soubory; vzor pište do uvozovek |
| `--exclude-file soubor` | vzory ze souboru, každý na samostatném řádku |
| `--exclude-caches` | vynechá složky označené souborem `CACHEDIR.TAG` |
| `--exclude-larger-than 1G` | vynechá velké soubory |
| `--one-file-system` | nepřechází na jiné připojené disky (důležité při záloze `/`) |
| `--compression` | `auto` (výchozí), `max` (menší, pomalejší), `off` |
| `--dry-run -vv` | jen ukáže, co by se zálohovalo |
| `--skip-if-unchanged` | nevytvoří snapshot, pokud se nic nezměnilo (od verze 0.17) |

> **Pozor:** Soubory běžící databáze se mohou během zálohy měnit. Nejdříve
> databázi exportujte (`pg_dump`, `mysqldump`) a zálohujte export.

## 6. Prohlížení záloh

```bash
restic snapshots                  # seznam snapshotů
restic snapshots --tag rucne      # jen s daným štítkem
restic ls latest                  # soubory v posledním snapshotu
restic find smlouva.pdf           # ve kterých snapshotech soubor je
restic diff b004386f 630da2ce     # co se mezi snapshoty změnilo
restic stats --mode raw-data      # skutečně obsazené místo
```

Samotné `restic stats` ukazuje velikost dat po obnovení, nikoli místo
obsazené v repozitáři.

## 7. Obnova dat

Restic obnovuje do složky zadané volbou `--target` a vytvoří v ní celou
původní cestu. Existující soubory **bez dotazu přepíše**, obnovujte proto
do prázdné složky a teprve pak soubory přesuňte na místo.

```bash
restic restore latest --target ~/obnova          # celý poslední snapshot
restic restore b004386f --target ~/obnova        # konkrétní snapshot
restic restore latest --target ~/obnova --include /home/jan/Dokumenty/smlouva.pdf   # jeden soubor
restic restore latest:/home/jan/Dokumenty --target ~/obnova    # obsah složky bez původní cesty
```

> **Pozor:** Cesta musí odpovídat výpisu `restic ls`. Při záloze zadané
> absolutní cestou (i přes `~`) obsahuje snapshot celou cestu
> `/home/jan/...`, při relativní cestě (`restic backup Dokumenty`) jen
> `/Dokumenty`.

Pokud do repozitáře zálohuje více počítačů nebo zálohujete různé složky,
může `latest` být něco jiného, než čekáte. Upřesněte ho volbou
`--host`, `--path` nebo `--tag`.

Od verze 0.17 lze obnovu vyzkoušet nanečisto pomocí `--dry-run -vv`
a přepisování omezit volbou `--overwrite never` nebo `--overwrite if-newer`.

Jeden soubor nebo složku lze vypsat i přímo na výstup. Složka se uloží jako
běžný tar, který otevře i ten, kdo restic nemá (výsledek **není
šifrovaný**):

```bash
restic dump latest /home/jan/Dokumenty/smlouva.pdf > smlouva.pdf
restic dump latest /home/jan/Dokumenty > dokumenty.tar
```

Pokud soubor teprve hledáte, připojte zálohy jako složku:

```bash
mkdir ~/zaloha-mnt
restic mount ~/zaloha-mnt       # běží, dokud ho neukončíte pomocí Ctrl+C
ls ~/zaloha-mnt/snapshots/latest    # v druhém terminálu
```

## 8. Záloha na S3 (CESNET), na server a do cloudu

### Úložiště S3 na CESNETu

CESNET provozuje pro akademickou obec objektové
[úložiště S3](https://docs.du.cesnet.cz/en/docs/object-storage-s3/s3-service).
Osobní prostor má standardně 2 TB a mohou si ho zřídit zaměstnanci
a studenti veřejných vysokých škol, Akademie věd a zaměstnanci dalších
organizací připojených k CESNETu. Restic s ním pracuje přímo, bez dalších
programů.

> **Přímý zápis, nebo přes rclone?** Pro S3 zvolte **přímý zápis `s3:`**.
> Nepotřebuje další program ani jeho konfiguraci a volby pro S3 se
> zadávají přímo v resticu. Rclone použijte pro služby, které restic sám
> neumí (Google Drive, OneDrive), nebo když potřebujete v jednom příkazu
> dvě S3 úložiště s různými klíči. Volba není definitivní: data jsou
> v obou případech stejná a k jednomu repozitáři lze přistupovat oběma
> způsoby.

#### Získání přístupu a klíčů

1. [Zaregistrujte se](https://einfra.cesnet.cz/allfed/registrar/?vo=VO_s3&group=s3_cl4)
   k osobnímu S3 účtu přihlášením přes svou instituci.
2. Počkejte na potvrzovací e-mail a pak ještě alespoň 30 minut.
3. Přihlaste se do [Gatekeeperu](https://gatekeeper.du.cesnet.cz)
   (dříve `access.du.cesnet.cz`) a u osobního účtu vytvořte nový klíč.
   Pro restic si založte samostatný, pojmenovaný třeba `restic-notebook`.
4. Uložte si **access key** i **secret key**. Secret key se zobrazí jen
   jednou, při ztrátě je nutné vytvořit nový pár.
5. Opište si adresu serveru (**S3 endpoint**), je uvedená nad seznamem
   klíčů. Má tvar `s3.clX.du.cesnet.cz`, kde `X` je číslo clusteru.

> **Pozor:** V příkladech níže nahraďte `clX` svým clusterem, například
> `cl4`.

#### Uložení klíčů

Klíče patří do souboru `~/.aws/credentials`, který používají i jiné
nástroje. Každé úložiště v něm má svůj profil:

```ini
[cesnet]
aws_access_key_id = ACCESS_KEY
aws_secret_access_key = SECRET_KEY
```

```bash
chmod 600 ~/.aws/credentials
export AWS_PROFILE=cesnet        # bez této proměnné se použije profil [default]
```

Druhou možností jsou proměnné `AWS_ACCESS_KEY_ID`
a `AWS_SECRET_ACCESS_KEY`. Mají před souborem přednost. Klíče k S3
a heslo repozitáře jsou dvě různé věci a potřebujete obojí.

#### Založení repozitáře a záloha

Adresa má tvar `s3:https://server/bucket/slozka`:

```bash
export RESTIC_REPOSITORY=s3:https://s3.clX.du.cesnet.cz/zalohy-restic/notebook
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/heslo"     # vytvoření souboru viz část 11

restic init                               # jednou
restic backup ~/Dokumenty
restic snapshots
restic restore latest --target ~/obnova
```

Pokud bucket `zalohy-restic` neexistuje, restic se ho při `init` pokusí
vytvořit. V názvu používejte jen malá písmena bez diakritiky, číslice
a pomlčky. Do jednoho bucketu lze uložit více repozitářů, každý do jiné
složky.

> **Podmínky služby:** Úložiště je určené pro vědu, výzkum a vývoj,
> ne pro citlivá a osobní data (pokud to nemáte s CESNETem smluvně
> ošetřené), a nehodí se k dlouhodobé archivaci. Členství je časově
> omezené a prodlužuje se podle výzvy v e-mailu. Po jeho skončení se data
> uchovávají alespoň šest měsíců. Nemějte tam proto jedinou zálohu
> a přečtěte si [provozní pravidla](https://du.cesnet.cz/cs/provozni_pravidla/start).

#### Užitečné volby

```bash
restic backup ~/Dokumenty --limit-upload 5000     # nejvýše 5000 KiB/s
restic backup ~/Dokumenty -o s3.connections=10    # více souběžných spojení (výchozí 5)
```

Volby `-o` se neukládají, zadávejte je u každého příkazu. Obsazené místo
ukáže `restic stats --mode raw-data`, čerpání kvóty
[accounting.du.cesnet.cz](https://accounting.du.cesnet.cz/).

#### Kopie místního repozitáře na S3

Místní repozitář pro rychlou obnovu a jeho kopie na S3 splní pravidlo 3-2-1:

```bash
S3=s3:https://s3.clX.du.cesnet.cz/zalohy-restic/kopie
restic init -r "$S3" --from-repo /mnt/zaloha/restic --copy-chunker-params   # jednou
restic copy -r "$S3" --from-repo /mnt/zaloha/restic                         # po každé záloze
```

Promazávat je nutné každý repozitář zvlášť, `copy` přenáší jen nové
snapshoty.

#### Prohlížení bucketu přes rclone

Do `~/.config/rclone/rclone.conf` přidejte:

```ini
[cesnet_s3]
type = s3
provider = Ceph
env_auth = true
endpoint = https://s3.clX.du.cesnet.cz
acl = private
```

Díky `env_auth` si rclone vezme klíče z `~/.aws/credentials` podle
proměnné `AWS_PROFILE`.

```bash
rclone lsd cesnet_s3:                                    # seznam bucketů
rclone size cesnet_s3:zalohy-restic/notebook             # obsazené místo
restic -r rclone:cesnet_s3:zalohy-restic/notebook snapshots    # restic přes rclone
```

Soubory repozitáře přes rclone neměňte ani nemažte, zálohy by se poškodily.

> **Pozor:** Má-li bucket zapnuté verzování, `restic prune` místo skutečně
> neuvolní, protože úložiště si staré verze ponechá. Verzování nelze po
> zapnutí zrušit, jen pozastavit.

### Jiná úložiště S3

Postup je stejný, liší se adresa a klíče. U Amazonu se uvádí region
v adrese:

```bash
restic init -r s3:s3.eu-central-1.amazonaws.com/muj-bucket/notebook
```

Vyžaduje-li server určitý region, přidejte `-o s3.region=nazev`. Archivní
třídy (Glacier) nepoužívejte, jejich podpora v resticu je jen
experimentální. U placených úložišť může být zpoplatněné i stahování,
tedy obnova dat a `restic check --read-data`.

### Server přes SFTP

Na serveru stačí SSH, restic tam být nemusí. Nastavte si přihlášení
klíčem, aby se SSH během zálohy neptalo na heslo. Fungují i aliasy
z `~/.ssh/config`, viz návod [SSH](/navody/ssh).

```bash
restic init -r sftp:uzivatel@server.example.com:zalohy/notebook
restic -r sftp:uzivatel@server.example.com:zalohy/notebook backup ~/Dokumenty
```

Cesta bez úvodního lomítka začíná v domovském adresáři na serveru,
s lomítkem je absolutní (`sftp:server:/srv/restic`).

### Další cloudová úložiště

| Úložiště | Zápis repozitáře |
| --- | --- |
| Cokoli, co umí [rclone](https://rclone.org/) (Google Drive, OneDrive…) | `rclone:nazev:slozka`, kde `nazev` je úložiště z `rclone config` |
| Vlastní [rest-server](https://github.com/restic/rest-server) | `rest:https://uzivatel:heslo@server.example.com/repo` |

> **Pozor:** Kdo ovládne zálohovaný počítač, může smazat i vzdálené zálohy.
> Bránit tomu lze serverem `rest-server` spuštěným s volbou
> `--append-only`, který mazání existujících záloh nedovolí.

### Druhá kopie repozitáře

```bash
restic init -r /mnt/usb/restic --from-repo /mnt/zaloha/restic --copy-chunker-params
restic copy -r /mnt/usb/restic --from-repo /mnt/zaloha/restic
```

První příkaz se spouští jednou, druhý zkopíruje snapshoty, které
v cíli chybí. Volba `--copy-chunker-params` zajistí, že deduplikace
funguje i mezi zkopírovanými a novými daty. Heslo zdroje lze zadat volbou
`--from-password-file`.

## 9. Promazávání starých záloh

```bash
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --dry-run
```

Příkaz ukáže, co by zůstalo: poslední snapshot z každého ze 7 dnů, 4 týdnů
a 6 měsíců. Pokud výpis odpovídá, nahraďte `--dry-run` volbou `--prune`.

```bash
restic forget b004386f      # smazat jeden snapshot
restic prune                # skutečně uvolnit místo na disku
```

> **Pozor:** Samotné `forget` místo na disku neuvolní. To udělá až
> `restic prune` nebo `forget --prune`.

Pravidla se uplatňují zvlášť pro každou kombinaci počítače a zálohovaných
cest. Pokud seznam složek změníte, vznikne nová skupina a zálohy ze staré
skupiny už zůstanou, dokud je nesmažete ručně. Seskupovat jen podle
počítače lze volbou `--group-by host`.

## 10. Kontrola záloh

```bash
restic check                          # kontrola struktury repozitáře
restic check --read-data-subset=10%   # navíc ověří náhodných 10 % dat
restic check --read-data              # ověří všechna data (pomalé)
```

Kontrola nenahradí zkoušku obnovy. Občas si několik souborů skutečně
obnovte a porovnejte je s originálem.

## 11. Automatická záloha

Heslo uložte do souboru, který přečtete jen vy:

```bash
mkdir -p ~/.config/restic ~/bin
(umask 077; read -rs -p "Heslo: " h && printf '%s' "$h" > ~/.config/restic/heslo)
```

Skript `~/bin/zaloha-restic.sh`:

```bash
#!/bin/bash
export RESTIC_REPOSITORY=s3:https://s3.clX.du.cesnet.cz/zalohy-restic/notebook
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/heslo"
export AWS_PROFILE=cesnet

restic backup --tag auto --exclude-caches \
    --exclude "$HOME/.cache" \
    "$HOME"
vysledek=$?

# 0 = v pořádku, 3 = některé soubory nešly přečíst, ostatní = chyba
if [ "$vysledek" -ne 0 ] && [ "$vysledek" -ne 3 ]; then
    echo "Záloha selhala, staré snapshoty se nemažou." >&2
    exit "$vysledek"
fi

restic forget --tag auto --host "$(hostname)" \
    --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune || exit 1
exit "$vysledek"
```

Skript zálohuje na S3 úložiště CESNET (viz část 8). Pro zálohu na disk
stačí do `RESTIC_REPOSITORY` zapsat cestu, například `/mnt/zaloha/restic`,
a řádek s `AWS_PROFILE` vynechat.

Díky štítku `auto` se promazávají jen automatické zálohy, ručně vytvořené
zůstanou. Skript udělejte spustitelným, vyzkoušejte ručně a zařaďte do
cronu (`crontab -e`), například denně ve 20:00:

```bash
chmod +x ~/bin/zaloha-restic.sh
~/bin/zaloha-restic.sh
```

```text
0 20 * * * $HOME/bin/zaloha-restic.sh >> $HOME/zaloha-restic.log 2>&1
```

> **Pozor:** Je-li repozitář uvnitř zálohované složky, vynechte ho pomocí
> `--exclude`. Heslo mějte uložené i mimo počítač, jinak při jeho ztrátě
> zálohu neotevřete.

## 12. Řešení častých chyb

| Chyba | Příčina a řešení |
| --- | --- |
| `repository is already locked` | Běží jiný restic, nebo zůstal zámek po pádu. Příkaz `restic unlock` odstraní jen zastaralé zámky. Volba `--retry-lock 10m` na uvolnění počká. |
| `wrong password or no key found` | Špatné heslo, nebo nastavená proměnná s heslem k jinému repozitáři. |
| `Is there a repository at the following location?` | Překlep v cestě, nepřipojený disk nebo chybějící `restic init`. |
| `The request signature we calculated does not match` | Špatný tajný klíč k S3. Novější restic pokus opakuje i několik minut, ukončíte ho pomocí Ctrl+C. |
| `config file already exists` | Repozitář už je založený, `init` se znovu nespouští. |
| `path ... not found` | Cesta ve snapshotu je jiná, ověřte ji pomocí `restic ls latest`. |
| `unknown flag` | Volba vyžaduje novější verzi, než je v distribuci. |

Od verze 0.17 rozlišuje restic chyby i návratovým kódem: 10 znamená, že
repozitář neexistuje, 11 zamčený repozitář a 12 špatné heslo.

## 13. Zásady bezpečného zálohování

1. **Pravidlo 3-2-1:** tři kopie dat, na dvou různých médiích, jedna
   mimo domov či pracoviště.
2. **Heslo** mějte uložené i mimo zálohovaný počítač.
3. **Trvale připojený disk** nechrání před ransomwarem ani přepětím.
   Mějte i zálohu, která je odpojená nebo na jiném místě.
4. **Zkoušejte obnovu.** Záloha, ze které jste nikdy nic neobnovili, je
   jen naděje.

## Další zdroje

* Oficiální dokumentace: <https://restic.readthedocs.io/>
* CESNET, dokumentace datových úložišť: <https://docs.du.cesnet.cz/>, podpora <support@cesnet.cz>
* Nápověda k příkazu: `restic <příkaz> --help`
* Související návody: [Borg](/navody/borg), [SSH](/navody/ssh)

> **⚠️ Poznámka:** Tento návod vygenerovala umělá inteligence, zcela nebo s mým menším přispěním. Příkazy a postupy byly následně zkontrolovány a ověřeny.

***

## Příkazy OS

1. **Vytvořit symbolický link na adresář nebo soubor** - `ln -s`
2. **Vypsat všechny běžící procesy uživatele user1** - `ps aux | grep user1`
3. **Zjistěte které síťové služby a porty využívá počítač** = `netstat -tulpn`, `ss -tulpn`
4. **Zastavte všechny běžící služby uživatele.** - `sudo systemctl stop user@$(id -u <username>).service`, pro zastavování jednotlivých služeb - `sudo systemctl stop služba`
5. **Restartujte nějakou službu každou např. hodinu** - využít `crontab`
6. **Vytvořit adresář a dát mu práva** - `chmod`, popřípadě `facl`
7. **Zjistit co se nachází ve složce za soubory a kdo ho může číst** - `ls -al`
8. **Příkaz na zapsání daného řetězce do souboru** - `echo "věta" > sobor`
9. **Změnit název počítače (hostname)** - `sudo nano /etc/hostname`
10. **Jakým příkazem zjistíme přetížení počítače.** - `ps`, `top`, `htop`, `btop`
11. **Jak nechat proces běžet i pro odhlášení** - `nohup`
12. **Zjistěte rozdělení disku** - `lsblk`, `df`
13. **Jak něco zapsat do systém logu** - `logger`
14. **Jak udělat soubor spuštitelný** - `chmod +x soubor`

---

## Instalace

1.
    * nainstalovat a setupnout ssh
    * zkontrolovat jestli běží a na jakém portu
    * udělat speciálního uživatele na ssh
    * nakopírovat soubory přes ssh (využít třeba `scp`)
    * zajistit bezheslové přihlášení pomocí klíčů - `ssh-keygen -t ed25519`, potom `ssh-copy-id username@remote_host`
    * spustit příkaz na vzdáleném počítači `ssh username@remote_host "příkaz"`

---

## Skripty

**1. Zjistěte pomocí skriptu jaké adresy jsou dostupné v síti.**

```bash
#!/bin/bash

# Kontrola, zda uživatel zadal argument
if [ -z "$1" ]; then
    echo "Použití: $0 <síťový_prefix>"
    echo "Příklad: $0 192.168.1"
    exit 1
fi

NETWORK=$1

# Za cyklem je & - urychluje to prý běh cyklu
for ip in {1..254}; do
    (
        ping -c 1 -W 1 "$NETWORK.$ip" > /dev/null 2>&1
        if [ $? -eq 0 ]; then
            echo " Hostitel $NETWORK.$ip je DOSTUPNÝ"
        fi

    ) &
done

# Počkáme na dokončení všech procesů na pozadí
wait
```

**2. Rozšířit skript, aby do logu zapsal datum a jestli byl daný pc ok**

```bash
#!/bin/bash

# Kontrola, zda uživatel zadal argument
if [ -z "$1" ]; then
    echo "Použití: $0 <síťový_prefix>"
    echo "Příklad: $0 192.168.1"
    exit 1
fi

NETWORK=$1

# Za cyklem je & - spouští pingy paralelně na pozadí
for ip in {1..254}; do
    (
        ping -c 1 -W 1 "$NETWORK.$ip" > /dev/null 2>&1
        if [ $? -eq 0 ]; then
            # Výstup ve formátu: RRRR-MM-DD HH:MM:SS ADRESA STATUS
            echo "$(date +'%Y-%m-%d %H:%M:%S') $NETWORK.$ip UP"
        fi
    ) &
done

# Počkáme na dokončení všech procesů na pozadí
wait
```

**3. Vytvořte skript, pro vypsání zátěže počítače podle daného parametru (př.: paměti)**

nevím co si mám pod slovem skript v tomto kontextu představit, protože i tohle je pravděpodobně overkill:

```bash
CPU:
grep 'cpu ' /proc/stat | awk '{usage=($2+$4)*100/($2+$4+$5)} END {printf "%.1f%%\n", usage}'

MEM:
free -h | awk '/^Mem:/ {print $3 " / " $2}'

DISK:
df -h / | awk 'NR==2 {print $5 " (" $3 " z " $2 ")"}'

LOAD:
cat /proc/loadavg | awk '{print $1, $2, $3}'
```

ai alternativa kompletního skriptu, kdyby se nekdo nudil:

```bash
#!/bin/bash

# Kontrola, zda uživatel zadal parametr
if [ -z "$1" ]; then
    echo "Chyba: Zadej parametr pro zjištění zátěže."
    echo "Dostupné parametry: mem, cpu, disk, load"
    echo "Příklad použití: $0 mem"
    exit 1
fi

PARAM=$1
CAS=$(date +'%Y-%m-%d %H:%M:%S')

case "$PARAM" in
    mem|pamet)
        # Zjištění využití RAM (Využito / Celkem)
        HODNOTA=$(free -h | awk '/^Mem:/ {print $3 " / " $2}')
        echo "$CAS RAM $HODNOTA"
        ;;
    cpu)
        # Výpočet aktuálního zatížení CPU v procentech čtením z /proc/stat
        HODNOTA=$(grep 'cpu ' /proc/stat | awk '{usage=($2+$4)*100/($2+$4+$5)} END {printf "%.1f%%", usage}')
        echo "$CAS CPU $HODNOTA"
        ;;
    disk)
        # Využití kořenového diskového oddílu (/) v procentech a GB
        HODNOTA=$(df -h / | awk 'NR==2 {print $5 " (" $3 " z " $2 ")"}')
        echo "$CAS DISK $HODNOTA"
        ;;
    load)
        # Průměrná zátěž systému (Load Average za 1, 5 a 15 minut)
        HODNOTA=$(cat /proc/loadavg | awk '{print $1, $2, $3}')
        echo "$CAS LOAD $HODNOTA"
        ;;
    *)
        # Ošetření neznámého parametru
        echo "Neznámý parametr: $PARAM"
        echo "Dostupné parametry: mem, cpu, disk, load"
        exit 1
        ;;
esac
```

---

## Otevřené otázky
*(není potřeba znát přesné znění příkazu, důležité je znát princip):*

1. **Jak něco zapíšu do systémového logu?** - příkaz `logger`
2. **Co musíme udělat, aby byl sobor spustitelný** - musíme změnit práva (`chmod +x`)
3. **Jak zajistím, aby se nějaký program/skript automaticky spouštěl např. co hodinu** - přidáme ho do cronu (`crontab -e`)
4. **K čemu je proměnná PATH** - Označuje cesty ze kterých může uživatel spouštět programy, jako by se v nich nacházel

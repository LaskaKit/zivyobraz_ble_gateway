# Zprovoznění na Linuxu (Raspberry Pi nebo PC)

[English](../en/linux.md) · **Česky** · [Návod pro ESPlan](esplan.md)

Brána stahuje váš obsah ze zivyobraz.eu a přes Bluetooth ho posílá na cenovky.
Do samotných cenovek nemusíte nic nahrávat.

## Co potřebujete

- **Raspberry Pi s Bluetooth** (3, 4, 5, Zero 2 W) nebo **PC s Bluetooth**. Musí být pořád zapnuté.
- **Raspberry Pi OS** (Bookworm nebo novější), **Debian 12** nebo novější, případně **Ubuntu 24.04** nebo novější
- Připojení k internetu
- **Podporovaná cenovka**: Picksmart / Gicisky, jejíž název v Bluetooth začíná na `NEMR`:

  | velikost | barvy |
  |---|---|
  | 2,13" | černá, bílá, červená, žlutá |
  | 2,13" TFT | černá, bílá |
  | 2,9" | černá, bílá, červená, žlutá |
  | 4,2" | černá, bílá, červená |
  | 7,5" | černá, bílá, červená |
  | 10,2" | černá, bílá, červená |

- Účet na [zivyobraz.eu](https://zivyobraz.eu/) (placená služba, viz její ceník)

## Krok 1: Nainstalujte bránu

Otevřete na Raspberry Pi nebo PC terminál. Přihlaste se jako běžný uživatel, ne jako root.
Každý blok zkopírujte, vložte do terminálu a stiskněte Enter.

1. Nainstalujte, co brána potřebuje:

   ```bash
   sudo apt update
   sudo apt install -y git python3-venv bluez
   ```

2. Stáhněte bránu:

   ```bash
   cd ~
   git clone https://github.com/LaskaKit/zivyobraz_ble_gateway.git
   ```

3. Připravte ji (na Raspberry Pi to trvá několik minut):

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   python3 -m venv .venv
   .venv/bin/pip install -r requirements.txt
   ```

✅ **Hotovo:** na konci vidíte `Successfully installed …`.

## Krok 2: Zkontrolujte Bluetooth

```bash
bluetoothctl show
```

✅ **Hotovo:** vidíte řádek `Powered: yes`.

Pokud vidíte `Powered: no`, zapněte Bluetooth a zkontrolujte to znovu:

```bash
sudo rfkill unblock bluetooth
bluetoothctl power on
```

## Krok 3: Vyzkoušejte ji

1. Spusťte bránu:

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   .venv/bin/python -m zivyobraz_ble_gateway
   ```

2. Zjistěte IP adresu tohoto počítače. Otevřete druhý terminál a spusťte:

   ```bash
   hostname -I
   ```

   První číslo je adresa, například `192.168.1.50`.

3. Na počítači nebo telefonu ve stejné síti otevřete `http://192.168.1.50:8080/`, ale se svou adresou.

   ![Stránka brány](../img/gateway-page.png)

4. Vraťte se do prvního terminálu a bránu ukončete klávesami **Ctrl+C**.

✅ **Hotovo:** viděli jste stránku **Živý obraz BLE Gateway**. Je v angličtině, všechna potřebná tlačítka v návodu překládáme.

## Krok 4: Ať se spouští sama

Brána teď poběží na pozadí a spustí se při každém startu počítače.

1. Vytvořte službu. Zkopírujte celý blok, vaše uživatelské jméno a složka se doplní samy:

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   sed -e "s|/home/pi/zivyobraz-ble-gateway|$HOME/zivyobraz_ble_gateway|" -e "s|^User=pi|User=$USER|" \
     zivyobraz-ble-gateway.service | sudo tee /etc/systemd/system/zivyobraz-ble-gateway.service
   ```

2. Zapněte ji:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now zivyobraz-ble-gateway
   ```

3. Zkontrolujte ji:

   ```bash
   systemctl is-active zivyobraz-ble-gateway
   ```

✅ **Hotovo:** vypíše se `active` a stránka z kroku 3 se znovu otevře. Terminál můžete zavřít.

## Krok 5: Přidejte cenovku

1. Položte cenovku blízko brány, nejvýše pár metrů od ní.
2. Na stránce brány najděte cenovku v části **In range, not added** (v dosahu, nepřidané).
   Může trvat minutu, než se objeví.
3. Klikněte na **Add** (přidat).
4. Počkejte, až se cenovka překreslí. Zobrazí registrační obrazovku s MAC adresou a PINem (stejné číslo jako **zivyobraz key**).
   Obvykle to trvá asi minutu.

   ![Cenovka s registrační obrazovkou](../img/tag-registration.jpg)

5. Přihlaste se na [zivyobraz.eu](https://zivyobraz.eu/) a zvolte **Přidat ePaper**.
6. Pokud vám web cenovku nabídne, klikněte na **Je můj, předvyplnit údaje**.
   Pokud ne, opište údaje z karty cenovky na stránce brány:

   | zivyobraz.eu | stránka brány |
   |---|---|
   | MAC adresa | adresa, například `FF:FF:12:34:56:78` |
   | API klíč | **zivyobraz key** (8 číslic) |
   | Rozlišení | velikost v px, například 400 × 300 |
   | Barevnost | **Colours** (barvy) |

   V obou případech zkontrolujte, že **API klíč** je stejný jako **zivyobraz key**.

7. Nastavte baterii. Otevřete **Výstrahy** a najděte **Napětí baterie**:

   - **Vypněte** volbu *Při poklesu napětí pod 3,4 V zobrazovat obrazovku s varováním*.
   - Do **Napětí od** zadejte `2.4` a do **Napětí do** zadejte `3.0`.
   - Pokud používáte **Upozornit e-mailem pokles pod**, zadejte `2.5`.

   > **Proč?** Tyto cenovky nemají 3,7V Li-Pol baterii jako většina displejů pro Živý obraz. Mají 3V lithiové
   > články (obvykle CR2450), které **nejdou nabíjet**, jen vyměnit. I nový článek má jen asi 3 V, takže by cenovka s nastavením
   > pro Li-Pol vypadala jako vybitá a místo vašeho obsahu by mohla ukazovat varování o baterii.

8. V části **Zdroj obsahu** vyberte, co má cenovka zobrazovat, a uložte.
9. Vraťte se na stránku brány a na kartě cenovky klikněte na **Refresh now** (obnovit hned).

✅ **Hotovo:** do jedné až dvou minut se na cenovce objeví váš obsah (u 10,2" až do pěti). Dál se už aktualizuje sama.

![Cenovka s vaším obsahem](../img/tag-done.jpg)

Další cenovku přidáte stejným postupem.

> **U funkční cenovky neklikejte na Remove (odebrat).** Po novém přidání dostane jiný klíč a ten
> byste museli změnit i na zivyobraz.eu.

## Dobré vědět

**Zálohujte si cenovky.** Zkopírujte si soubor `~/zivyobraz_ble_gateway/python/data/tags.json` na bezpečné místo.
Můžete ho nahrát i do brány na ESPlanu.

**Aktualizujte bránu.** Cenovky zůstanou.

```bash
cd ~/zivyobraz_ble_gateway
git pull
python/.venv/bin/pip install -r python/requirements.txt
sudo systemctl restart zivyobraz-ble-gateway
```

**Nechte bránu jen v domácí síti.** Stránka nemá heslo, proto ji nezpřístupňujte z internetu.

## Něco nefunguje?

| problém | co s tím |
|---|---|
| `No default controller available` | Počítač nemá Bluetooth, nebo je vypnuté. Připojte USB Bluetooth adaptér nebo Bluetooth zapněte a zopakujte krok 2. |
| `address already in use` | Brána už běží (krok 4), nebo port 8080 používá jiný program. Pokud jde o jiný program, přidejte ` --port 8081` na konec spouštěcího příkazu v kroku 3 i řádku `ExecStart` v souboru služby. Stránku pak otevírejte s `:8081`. |
| Služba není `active` | Důvod zjistíte příkazem `journalctl -u zivyobraz-ble-gateway -n 50` |
| Stránka se neotevře | Zkontrolujte IP adresu a `:8080` na konci. Druhé zařízení musí být ve stejné síti. |
| Stránka píše `Refused` | Otevřete ji přes IP adresu, ne přes název. |
| Cenovka není v seznamu | Dejte ji blíž a minutu počkejte. Zkontrolujte, že je podporovaná a nemá vybitou baterii. |
| U **Transfer** (přenos) je chyba | Dejte cenovku blíž. Brána to sama zkusí znovu, nebo klikněte na **Refresh now**. |
| Cenovka ukazuje varování o baterii nebo zivyobraz.eu hlásí vybitou baterii | Nastavte napětí pro 3V článek, viz krok 5, bod 7. Pokud stránka brány ukazuje méně než asi 2,5 V, vyměňte baterii. |
| Cenovka pořád ukazuje registrační obrazovku | Zkontrolujte MAC adresu a API klíč na zivyobraz.eu a klikněte na **Refresh now**. |

Pro každou cenovku používejte jen jednu bránu. Nepouštějte pro stejné cenovky ESPlan i Linux zároveň.

Pořád to nejde? [Napište nám na GitHub](https://github.com/LaskaKit/zivyobraz_ble_gateway/issues) a přiložte **Log** ze spodní části stránky brány.
**Nejdřív z něj smažte klíče zivyobraz key (osmimístná čísla)**, příspěvek si může přečíst kdokoli.

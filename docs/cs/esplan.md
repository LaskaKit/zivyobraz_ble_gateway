# Zprovoznění na LaskaKit ESPlan

[English](../en/esplan.md) · **Česky** · [Návod pro Linux](linux.md)

Brána stahuje váš obsah ze zivyobraz.eu a přes Bluetooth ho posílá na cenovky.
Do samotných cenovek nemusíte nic nahrávat.

## Co potřebujete

- **LaskaKit ESPlan s 16MB flash pamětí**. Prodává se i verze se 4 MB a **ta fungovat nebude**.
- **Datový USB-C kabel** (některé kabely umí jen nabíjet)
- **Síťový (ethernetový) kabel** a volný port na routeru. Brána nepoužívá Wi-Fi.
- Počítač s prohlížečem **Chrome** nebo **Edge**, jen pro instalaci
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

![ESPlan, USB-C kabel a síťový kabel](../img/esplan-parts.jpg)

## Krok 1: Stáhněte firmware

1. Otevřete [nejnovější vydání](https://github.com/LaskaKit/zivyobraz_ble_gateway/releases/latest).
2. V části **Assets** stáhněte soubor, který končí na **`-full.bin`** (ne `-ota.bin`).

![Soubor -full.bin na stránce vydání](../img/esplan-download.png)

## Krok 2: Nahrajte ho do ESPlanu

1. Připojte ESPlan k počítači USB-C kabelem.
2. V Chromu nebo Edgi otevřete <https://esp32flasher.chiptron.cz/>. Pokud stránka není česky, přepněte ji nahoře tlačítkem **CS**.
3. Klikněte na **Připojit desku**. Vyberte port ESPlanu (obvykle se jmenuje *USB Single Serial*) a potvrďte.

   ![Výběr portu](../img/esplan-flash-connect.png)

   > **Nepřipojilo se to napoprvé?** Stiskněte na ESPlanu tlačítko **RESET** a znovu klikněte na **Připojit desku**.
   > Pokud to nepomůže, odpojte USB-C kabel, znovu ho připojte a zkuste to ještě jednou.

4. Stránka ukáže, co našla. Zkontrolujte, že velikost flash je **16 MB**.
5. Přetáhněte stažený soubor `-full.bin` na **Přetáhněte sem .bin soubory**, nebo tam klikněte a vyberte ho.
6. Klikněte na **Nahrát firmware** a počkejte, až se objeví **Firmware nahrán**. Kabel zatím neodpojujte.

   ![Vybraný soubor a tlačítko Nahrát firmware](../img/esplan-flash-program.png)

7. Odpojte USB-C kabel.

✅ **Hotovo:** firmware je nahraný. Stránku pro nahrávání už nebudete potřebovat.

## Krok 3: Zapojte ho

1. Připojte ESPlan síťovým kabelem k routeru.
2. Napájejte ho z USB-C nabíječky na telefon. (S volitelným PoE modulem a PoE switchem stačí síťový kabel.)
3. Podívejte se na kontrolku na desce:

   | kontrolka | význam |
   |---|---|
   | 🟡 žlutá | spouští se |
   | 🔴 červená | bez sítě: zkontrolujte síťový kabel |
   | 🟢 zelená | běží |
   | 🔵 modrá | posílá obrázek na cenovku |

   ![Kontrolka na ESPlanu](../img/esplan-led.jpg)

✅ **Hotovo:** kontrolka svítí zeleně.

## Krok 4: Otevřete stránku brány

Na počítači nebo telefonu ve stejné síti otevřete **<http://zo-ble-gateway.local/>**.

Pokud se stránka neotevře, najděte v seznamu zařízení na routeru `zo-ble-gateway` a otevřete jeho
IP adresu, například `http://192.168.1.50/`.

![Stránka brány](../img/gateway-page.png)

✅ **Hotovo:** vidíte stránku **Živý obraz BLE Gateway**. Je v angličtině, všechna potřebná tlačítka v návodu překládáme.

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

**Zálohujte si cenovky.** Dole na stránce klikněte na **gateway settings** (nastavení brány) a pak na **Download tags.json**. Soubor si uschovejte.
Tlačítkem **Restore** (obnovit) na stejné stránce ho nahrajete zpět, i do nového ESPlanu.

**Aktualizujte firmware.** Otevřete **gateway settings** → **Firmware update** → **Check now** (zkontrolovat). Pokud je k dispozici nová verze, klikněte na **Install** (instalovat).
Brána se sama restartuje a cenovky zůstanou.

![Aktualizace firmwaru v nastavení brány](../img/esplan-update.png)

**Nechte bránu jen v domácí síti.** Stránka nemá heslo, proto ji nezpřístupňujte z internetu.

## Něco nefunguje?

| problém | co s tím |
|---|---|
| **Připojit desku** nenabízí žádný port | Zkuste jiný USB-C kabel (musí být datový) a jiný USB port. Pokud to nepomůže, nainstalujte ovladač pro USB čip **CH9102**. |
| Připojení nebo nahrávání selže | Stiskněte **RESET** a zkuste to znovu, nebo odpojte a znovu připojte USB-C kabel. Zavřete ostatní programy, které používají port (Arduino IDE, sériový monitor). Vedle **Připojit desku** zvolte nižší rychlost, například `115200 Bd`. Nástroj může radit podržet **BOOT**: ESPlan takové tlačítko nemá, tuto radu přeskočte. |
| Po instalaci nic nesvítí | Zkontrolujte, že soubor byl `-full.bin` a ESPlan má 16MB flash. Pak zopakujte krok 2. Na deskách v2.0 a starších kontrolka nefunguje: pokračujte krokem 4. |
| Kontrolka svítí pořád červeně | Zkontrolujte síťový kabel a zkuste jiný port na routeru. |
| Stránka se neotevře | Místo názvu použijte IP adresu. Počítač musí být ve stejné síti. |
| Cenovka není v seznamu | Dejte ji blíž a minutu počkejte. Zkontrolujte, že je podporovaná a nemá vybitou baterii. |
| U **Transfer** (přenos) je chyba | Dejte cenovku blíž. Brána to sama zkusí znovu, nebo klikněte na **Refresh now**. |
| Cenovka ukazuje varování o baterii nebo zivyobraz.eu hlásí vybitou baterii | Nastavte napětí pro 3V článek, viz krok 5, bod 7. Pokud stránka brány ukazuje méně než asi 2,5 V, vyměňte baterii. |
| Cenovka pořád ukazuje registrační obrazovku | Zkontrolujte MAC adresu a API klíč na zivyobraz.eu a klikněte na **Refresh now**. |
| Nahráváte firmware znovu přes USB | Cenovky zůstanou, pokud nepoužijete **Smazat celou flash**. I tak si předtím udělejte zálohu. |

Pro každou cenovku používejte jen jednu bránu. Nepouštějte pro stejné cenovky ESPlan i Linux zároveň.

Pořád to nejde? [Napište nám na GitHub](https://github.com/LaskaKit/zivyobraz_ble_gateway/issues) a přiložte **Log** ze spodní části stránky brány.
**Nejdřív z něj smažte klíče zivyobraz key (osmimístná čísla)**, příspěvek si může přečíst kdokoli.

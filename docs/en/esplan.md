# Setup on the LaskaKit ESPlan

**English** · [Česky](../cs/esplan.md) · [Linux guide](linux.md)

The gateway takes your content from zivyobraz.eu and sends it to the price tags over Bluetooth.
You don't have to install anything on the tags.

## What you need

- A **LaskaKit ESPlan with 16 MB flash**. It is also sold with 4 MB, and **that one won't work**.
- A **USB-C data cable** (some cables only charge)
- An **Ethernet cable** and a free port on your router. The gateway doesn't use Wi-Fi.
- A computer with **Chrome** or **Edge**, only for the installation
- A **supported tag**: a Picksmart / Gicisky price tag whose Bluetooth name starts with `NEMR`:

  | size | colours |
  |---|---|
  | 2.13" | black, white, red, yellow |
  | 2.13" TFT | black, white |
  | 2.9" | black, white, red, yellow |
  | 4.2" | black, white, red |
  | 7.5" | black, white, red |
  | 10.2" | black, white, red |

- An account on [zivyobraz.eu](https://zivyobraz.eu/) (a paid service, see its price list)

![ESPlan, USB-C cable and Ethernet cable](../img/esplan-parts.jpg)

## Step 1: Download the firmware

1. Open the [latest release](https://github.com/LaskaKit/zivyobraz_ble_gateway/releases/latest).
2. Under **Assets**, download the file that ends with **`-full.bin`** (not `-ota.bin`).

![The -full.bin file on the release page](../img/esplan-download.png)

## Step 2: Install it on the ESPlan

1. Connect the ESPlan to the computer with the USB-C cable.
2. In Chrome or Edge, open <https://esp32flasher.chiptron.cz/>. You can switch it to English with **EN** at the top.
3. Click **Connect board**. Choose the ESPlan's port (usually called *USB Single Serial*) and confirm.

   ![Choosing the port](../img/esplan-flash-connect.png)

   > **It didn't connect on the first try?** Press the **RESET** button on the ESPlan and click **Connect board** again.
   > If that doesn't help, unplug the USB-C cable, plug it back in and try again.

4. The page shows what it found. Check that the flash size is **16 MB**.
5. Drop the `-full.bin` file you downloaded onto **Drop your .bin files here**, or click there and choose it.
6. Click **Flash firmware** and wait until it says **Firmware flashed**. Don't unplug the cable meanwhile.

   ![The chosen file and the Flash firmware button](../img/esplan-flash-program.png)

7. Unplug the USB-C cable.

✅ **Done:** the firmware is installed. You won't need the flasher page again.

## Step 3: Plug it in

1. Connect the ESPlan to your router with the Ethernet cable.
2. Power it from a USB-C phone charger. (With the optional PoE module and a PoE switch, the Ethernet cable is enough.)
3. Look at the light on the board:

   | light | meaning |
   |---|---|
   | 🟡 yellow | starting |
   | 🔴 red | no network: check the Ethernet cable |
   | 🟢 green | running |
   | 🔵 blue | sending a picture to a tag |

   ![The status light on the ESPlan](../img/esplan-led.jpg)

✅ **Done:** the light is green.

## Step 4: Open the gateway page

On a computer or phone in the same network, open **<http://zo-ble-gateway.local/>**.

If it doesn't open, find the device `zo-ble-gateway` in your router's list of devices and open its
IP address, for example `http://192.168.1.50/`.

![The gateway page](../img/gateway-page.png)

✅ **Done:** you see the page **Živý obraz BLE Gateway**.

## Step 5: Add your tag

1. Put the tag close to the gateway, within a few metres.
2. On the gateway page, find the tag under **In range, not added**. It can take a minute to appear.
3. Click **Add**.
4. Wait until the tag redraws. It shows a registration screen with its MAC address and PIN (the same number as the **zivyobraz key**).
   This usually takes about a minute.

   ![Tag showing the registration screen](../img/tag-registration.jpg)

5. Sign in at [zivyobraz.eu](https://zivyobraz.eu/) and choose **Přidat ePaper** (Add ePaper).
6. If the site offers your tag, click **Je můj, předvyplnit údaje** (It's mine, prefill the details).
   If it doesn't, copy these from the tag's card on the gateway page:

   | zivyobraz.eu | gateway page |
   |---|---|
   | MAC adresa (MAC address) | the address, like `FF:FF:12:34:56:78` |
   | API klíč (API key) | **zivyobraz key** (8 digits) |
   | Rozlišení (resolution) | the size in px, like 400 × 300 |
   | Barevnost (colours) | **Colours** |

   Either way, check that **API klíč** is the same as the **zivyobraz key**.

7. Set the battery. Open **Výstrahy** (alerts) and find **Napětí baterie** (battery voltage):

   - **Turn off** *Při poklesu napětí pod 3,4 V zobrazovat obrazovku s varováním* (show a warning screen below 3.4 V).
   - Set **Napětí od** (voltage from) to `2.4` and **Napětí do** (voltage to) to `3.0`.
   - If you use **Upozornit e-mailem pokles pod** (e-mail me below), set it to `2.5`.

   > **Why?** These tags don't have a 3.7 V Li-Po battery like most Živý obraz displays. They use 3 V
   > lithium cells (usually CR2450), which **can't be recharged**, only replaced. Even a new one has only about 3 V, so with the
   > Li-Po settings the tag would look empty and could show a battery warning instead of your content.

8. Under **Zdroj obsahu** (content source), choose what the tag should show, and save.
9. Back on the gateway page, click **Refresh now** on the tag's card.

✅ **Done:** your content appears on the tag within a minute or two (the 10.2" can take five). From now on it updates by itself.

![Tag showing your content](../img/tag-done.jpg)

To add another tag, repeat these steps.

> **Don't click Remove on a tag that works.** If you add it again, it gets a new key, and you have to
> change the key on zivyobraz.eu too.

## Good to know

**Back up your tags.** At the bottom of the page click **gateway settings**, then **Download tags.json**. Keep the file.
**Restore** on the same page loads it back, also into a new ESPlan.

**Update the firmware.** Open **gateway settings** → **Firmware update** → **Check now**. If there is a new version, click **Install**.
The gateway restarts by itself and your tags stay.

![Firmware update in gateway settings](../img/esplan-update.png)

**Keep it on your home network.** The page has no password, so don't make it reachable from the internet.

## Something doesn't work?

| problem | what to do |
|---|---|
| **Connect board** shows no port | Try another USB-C cable (it must carry data) and another USB port. Still nothing: install the driver for the **CH9102** USB chip. |
| Connecting or flashing fails | Press **RESET** and try again, or unplug the USB-C cable and plug it back in. Close other programs that use the port (Arduino IDE, a serial monitor). Choose a lower speed next to **Connect board**, for example `115200 Bd`. The flasher may tell you to hold **BOOT**: the ESPlan has no such button, so skip that. |
| No light after the installation | Check that the file was `-full.bin` and the ESPlan has 16 MB flash. Then repeat step 2. Boards v2.0 and older have no working light: go on to step 4. |
| The light stays red | Check the Ethernet cable and try another port on the router. |
| The page doesn't open | Use the IP address instead of the name. The computer must be in the same network. |
| The tag isn't in the list | Move it closer and wait a minute. Check that it is a supported tag and its battery isn't flat. |
| **Transfer** shows an error | Move the tag closer. The gateway tries again by itself, or click **Refresh now**. |
| The tag shows a battery warning, or zivyobraz.eu says the battery is empty | Set the battery voltage for a 3 V cell, see step 5, point 7. If the gateway page shows less than about 2.5 V, replace the battery. |
| The tag still shows the registration screen | Check the MAC address and the API key on zivyobraz.eu, then click **Refresh now**. |
| You reinstall over USB | Your tags stay, unless you use **Erase entire flash**. Make a backup first anyway. |

Use only one gateway for each tag. Don't run the ESPlan and the Linux gateway for the same tags.

Still stuck? [Open an issue](https://github.com/LaskaKit/zivyobraz_ble_gateway/issues) and add the **Log** from the bottom of the gateway page.
**Delete the zivyobraz keys (8-digit numbers) from it first**: everyone can read the issue.

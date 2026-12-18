# Setup on Linux (Raspberry Pi or PC)

**English** · [Česky](../cs/linux.md) · [ESPlan guide](esplan.md)

The gateway takes your content from zivyobraz.eu and sends it to the price tags over Bluetooth.
You don't have to install anything on the tags.

## What you need

- A **Raspberry Pi with Bluetooth** (3, 4, 5, Zero 2 W) or a **PC with Bluetooth**. It must stay on all the time.
- **Raspberry Pi OS** (Bookworm or newer), **Debian 12** or newer, or **Ubuntu 24.04** or newer
- An internet connection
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

## Step 1: Install the gateway

Open a terminal on the Raspberry Pi or PC. Sign in as your normal user, not as root.
Copy each block, paste it into the terminal and press Enter.

1. Install what the gateway needs:

   ```bash
   sudo apt update
   sudo apt install -y git python3-venv bluez
   ```

2. Download the gateway:

   ```bash
   cd ~
   git clone https://github.com/LaskaKit/zivyobraz_ble_gateway.git
   ```

3. Prepare it (this takes a few minutes on a Raspberry Pi):

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   python3 -m venv .venv
   .venv/bin/pip install -r requirements.txt
   ```

✅ **Done:** the last lines say `Successfully installed …`.

## Step 2: Check Bluetooth

```bash
bluetoothctl show
```

✅ **Done:** you see the line `Powered: yes`.

If you see `Powered: no`, turn Bluetooth on and check again:

```bash
sudo rfkill unblock bluetooth
bluetoothctl power on
```

## Step 3: Try it

1. Start the gateway:

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   .venv/bin/python -m zivyobraz_ble_gateway
   ```

2. Find the IP address of this computer. Open a second terminal and run:

   ```bash
   hostname -I
   ```

   The first number is the address, for example `192.168.1.50`.

3. On a computer or phone in the same network, open `http://192.168.1.50:8080/`, with your own address.

   ![The gateway page](../img/gateway-page.png)

4. Go back to the first terminal and stop the gateway with **Ctrl+C**.

✅ **Done:** you saw the page **Živý obraz BLE Gateway**.

## Step 4: Let it start by itself

Now the gateway will run in the background and start whenever the computer starts.

1. Create the service. Copy the whole block, it fills in your user name and folder:

   ```bash
   cd ~/zivyobraz_ble_gateway/python
   sed -e "s|/home/pi/zivyobraz-ble-gateway|$HOME/zivyobraz_ble_gateway|" -e "s|^User=pi|User=$USER|" \
     zivyobraz-ble-gateway.service | sudo tee /etc/systemd/system/zivyobraz-ble-gateway.service
   ```

2. Turn it on:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now zivyobraz-ble-gateway
   ```

3. Check it:

   ```bash
   systemctl is-active zivyobraz-ble-gateway
   ```

✅ **Done:** it says `active`, and the page from step 3 opens again. You can close the terminal.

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

**Back up your tags.** Copy the file `~/zivyobraz_ble_gateway/python/data/tags.json` somewhere safe.
You can also load it into an ESPlan gateway.

**Update the gateway.** Your tags stay.

```bash
cd ~/zivyobraz_ble_gateway
git pull
python/.venv/bin/pip install -r python/requirements.txt
sudo systemctl restart zivyobraz-ble-gateway
```

**Keep it on your home network.** The page has no password, so don't make it reachable from the internet.

## Something doesn't work?

| problem | what to do |
|---|---|
| `No default controller available` | The computer has no Bluetooth, or it is off. Plug in a USB Bluetooth adapter or turn Bluetooth on, then repeat step 2. |
| `address already in use` | The gateway is already running (step 4), or another program uses port 8080. If it's another program, add ` --port 8081` to the end of the start command in step 3 and of the `ExecStart` line in the service file. Then open the page with `:8081`. |
| The service isn't `active` | See why: `journalctl -u zivyobraz-ble-gateway -n 50` |
| The page doesn't open | Check the IP address and the `:8080` at the end. The other device must be in the same network. |
| The page says `Refused` | Open it by the IP address, not by a name. |
| The tag isn't in the list | Move it closer and wait a minute. Check that it is a supported tag and its battery isn't flat. |
| **Transfer** shows an error | Move the tag closer. The gateway tries again by itself, or click **Refresh now**. |
| The tag shows a battery warning, or zivyobraz.eu says the battery is empty | Set the battery voltage for a 3 V cell, see step 5, point 7. If the gateway page shows less than about 2.5 V, replace the battery. |
| The tag still shows the registration screen | Check the MAC address and the API key on zivyobraz.eu, then click **Refresh now**. |

Use only one gateway for each tag. Don't run the ESPlan and the Linux gateway for the same tags.

Still stuck? [Open an issue](https://github.com/LaskaKit/zivyobraz_ble_gateway/issues) and add the **Log** from the bottom of the gateway page.
**Delete the zivyobraz keys (8-digit numbers) from it first**: everyone can read the issue.

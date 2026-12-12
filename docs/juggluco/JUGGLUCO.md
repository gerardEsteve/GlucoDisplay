# Using GlucoDisplay with Juggluco

[Juggluco](https://www.juggluco.nl/) is a free app that reads the sensor directly on a phone. GlucoDisplay can show its readings, either on that same phone or on a second phone, for example an old phone left on a shelf or in the hallway.

With two phones, the readings go from one to the other over your home Wi-Fi, without any account.

**What you need**

- **Phone A**: has Juggluco, connected to the sensor.
- **Phone B**: has GlucoDisplay. It can also be phone A itself.
- With two phones, both connected to **the same Wi-Fi network**.

> In GlucoDisplay this source is marked **BETA**: it has been tested with Juggluco's web server, but not yet with readings from a real sensor. Keep your sensor alarms on in Juggluco.

> Juggluco shows its labels in your phone's language. The screenshots are from a phone in English.

---

## Step 1: Turn on Juggluco's web server (phone A)

**1.** In Juggluco, tap the **left side of the graph** to open the menu, then tap **Watch**.

<img src="images/en/juggluco-1-menu.png" width="420" alt="Juggluco menu with Watch highlighted">

**2.** Next to **Web server**, tap **Config**.

<img src="images/en/juggluco-2-watch.png" width="320" alt="Juggluco Watch screen with the Web server row highlighted">

**3.** In the web server screen:

1. Tick **Active**.
2. If GlucoDisplay is on **another phone**, untick **Local only**. If it's on this same phone, you can leave it ticked.
3. Tap **Save**.

<img src="images/en/juggluco-3-webserver.png" width="440" alt="Juggluco web server settings: Active ticked, Local only unticked, Save">

**Optional: a password.** With **Local only** unticked, any device on your Wi-Fi can read the readings. To prevent that, type a password in the **api_secret** field at the top and tap **Save**. You'll type the same password in GlucoDisplay.

---

## Step 2: Find phone A's address (only with two phones)

On **phone A**, open Android's **Settings → Wi-Fi** and tap the network you're connected to (1). On some phones the address is under **Advanced** (2). Look for **IP address** (3): it looks like `192.168.1.20`. Menus vary slightly between brands.

<img src="images/en/android-wifi-ip.png" width="640" alt="Android Wi-Fi network details showing the IP address">

> Your router may give phone A a different address after a restart. If GlucoDisplay stops connecting one day, check the address again. To avoid this, most routers can reserve a fixed address for a phone (look for "DHCP reservation" or "static IP" in the router's settings).

---

## Step 3: Connect GlucoDisplay (phone B)

**1.** In GlucoDisplay, open **Settings → Your account** and choose **Juggluco, xDrip+ or Nightscout**.

<img src="images/en/glucodisplay-1-source.png" width="550" alt="GlucoDisplay: choosing Juggluco as the source">

**2.** In **Address**, type phone A's address from step 2, for example `192.168.1.20`. Juggluco's port, 17580, is added automatically.
If Juggluco is on this same phone, just tap **This phone**.

<img src="images/en/glucodisplay-2-address.png" width="550" alt="GlucoDisplay: address field">

**3.** If you set a password in Juggluco, type it in **API secret**.

**4.** Tap **Test connection** (1). You should see **✓ Connected** with the latest reading (2). Then tap **Save** (3).

<img src="images/en/glucodisplay-3-test.png" width="550" alt="GlucoDisplay: connected, then Save">

That's it. The display now shows Juggluco's readings, with the trend arrow and the graph.

<img src="images/en/glucodisplay-4-display.png" width="550" alt="GlucoDisplay showing a reading from Juggluco">

---

## If something doesn't work

| GlucoDisplay says | What to check |
|---|---|
| **Can't reach the web server** | **Active** is ticked in Juggluco (step 1). With two phones: **Local only** is unticked, both phones are on the same Wi-Fi (not a guest network), and phone A's address hasn't changed (step 2). |
| **Wrong API secret** | The password in GlucoDisplay must match Juggluco's **api_secret** exactly. If Juggluco has no password, leave it empty. |
| **Connected, but no readings yet** | GlucoDisplay reached Juggluco, but Juggluco has no readings to give yet. Check that Juggluco is receiving from the sensor. |

Juggluco must keep running on phone A for readings to keep arriving. When Juggluco first starts, it asks to run in the background; allow it.

# Analog Keyboard Humanizer

### Make analog keyboard movement feel more like a thumbstick.

Analog keys give you control over how far you move. Getting four separate
fingers to move together as smoothly as one thumb is the tricky part.

Humanizer sits between your analog keyboard and PC, letting you soften presses
and releases, shape turns, and explore more fluid movement inside the stick's
outer edge. You choose how much help you want, and you can watch the difference
as you tune.

It works with the keyboard's existing **XInput left-stick output**. Your analog
key depth still matters. Buttons, triggers, and the right stick pass through
unchanged. Normal keyboard input also passes through when your keyboard sends
it alongside XInput.

Set up your preferred button layout and analog output curve in your keyboard's
own software, then save that setup to the keyboard before using Humanizer.

**[Download the latest Humanizer](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/releases/latest/download/Humanizer-Studio-Waveshare-RP2350-USB-A.zip)**

For Waveshare RP2350-USB-A. Includes firmware, Humanizer Studio, and the PDF guide. [Watch the Video Guide](https://youtu.be/y3IP-UFUWn0) · [All Releases](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/releases) · [Report a problem or share feedback](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/issues)

![Humanizer Studio with tuning controls and Live Preview](docs/user-guide/screenshots/overview.png)

## What you'll need

- An **analog keyboard with XInput gamepad mode**, capable of saving its
  left-stick mapping onboard. DirectInput and ordinary digital keyboard mode
  aren't supported.
- A [**Waveshare RP2350-USB-A**](https://www.waveshare.com/rp2350-usb-a.htm).
  Current builds and setup instructions are for this board.
- A Windows PC, a USB data cable, and **Chrome or Edge** for the configurator.

The connection is simple:

**Keyboard → board's USB-A port → board's USB-C port → PC**

## Get started

Prefer a walkthrough? [Watch the setup and tuning video guide on YouTube](https://youtu.be/y3IP-UFUWn0).

### 1. Set up your keyboard

In your keyboard's own software, enable **XInput / Xbox controller mode** and
map four analog keys to the left stick. WASD is a familiar starting point:
W = up, A = left, S = down, D = right.

Save that setup to the keyboard. Before using the adapter, check that a light
press moves the stick a little and a deeper press moves it farther. Humanizer
receives that stick movement, so you can use a different key layout if you prefer.

If you plan to use **Stick Curves** in Humanizer, start with **Linear** in your
keyboard's gamepad settings. Otherwise, both curves will shape your movement.

**If your keyboard offers square or circular stick output, choose square.**
That gives Humanizer's Circularity control the most room to shape the outer edge.

### Using XIM MATRIX

With keyboard passthrough, you can map just your movement keys to the **XInput
left stick** and bind the remaining keys directly in **MATRIX Manager**. If your
keyboard software offers **Mute mapped keys only**, select it so movement keys
don't also type letters.

You can still map controller buttons, triggers, and the right stick in your
keyboard's own software. Both approaches work.

### 2. Install the firmware

> **Before updating**, back up any setups you want to keep using
> **Profiles → Save config** in your current Studio.

Download the firmware package linked above and extract the ZIP. Always use
the `.uf2` firmware and `Analog Gamepad Helper.html` from the same ZIP.

1. Connect the board's USB-C port to your PC using a data-capable cable.
2. Enter its bootloader:
   Hold **BOOT**, tap and release **RESET**, then release BOOT.
   You can also hold BOOT while connecting USB-C.
3. A removable drive appears. Copy the included **`.uf2` firmware file** onto it.
4. The drive disappears as the board restarts. That's expected.
5. Plug your configured keyboard into the board's USB-A host port.

The HTML configurator stays on your PC; it doesn't go onto the bootloader drive.
Keep a copy of your previous working firmware when updating.

Board instructions: [Waveshare RP2350-USB-A](https://www.waveshare.com/wiki/RP2350-USB-A).

### 3. Open Humanizer Studio

Open **`Analog Gamepad Helper.html`** in Chrome or Edge. Studio runs from that
local file; there's no account to create.

Click **Link to hardware**. If prompted, select **Humanizer Studio** and click
**Connect**.

An adapter with no saved configuration starts with **Clean Slate**.

### Optional Waveshare enclosure

Want to print a case for your **Waveshare RP2350-USB-A**?
[Download the enclosure STL files](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/releases/download/enclosure-v2/Waveshare-Humanizer-Enclosure-v2.zip).
The ZIP contains **Top_v2.stl** (top shell with the logo and B/R markings) and
**Bottom_v2.stl** (bottom shell). The firmware package works with or without the
optional case.

### 4. Find your feel

On your first visit, Studio starts with **Clean Slate**, so there's no need to
reset anything before experimenting. When you come back, it restores your last
browser setup until you link; linking automatically loads the adapter's settings.

Settings take effect while you're linked, so you can adjust a slider and try
the movement immediately. A useful first experiment is:

1. Choose **Exponential**, then try **10% Response** and **10% Return**.
2. Try quick presses, gradual releases, and rolling between neighboring keys.
3. Compare **Phase-Aware** at the same values, then adjust to taste.

Try [tuning with two keys](#tune-smoothing-with-two-keys) to find the lowest
settings that feel smooth and responsive on your keyboard.

For a ready-made setup, open **Profiles → Browser presets → Load a preset**.
Selecting a preset applies it immediately. No separate config file is needed.

- **Balanced** is a gentle starting point with one steady response speed.
- **Guitar Pandas' Settings (Classic)** uses more smoothing on light presses.
  Response is 50/25/10% for low, medium and full deflection, with 10% Return
  and 25% Thumb Strength.
- **Guitar Pandas' Settings (Curved)** pairs 59/35/20% Response, 12% Return
  and 35% Thumb Strength with **Roll Control 01** at 80% strength. Try it
  if you find it hard to keep a steady speed while rolling between keys.
- **Clean Slate** turns movement effects off. It's the first-time default.

![Guitar Pandas' Settings (Curved) selected in Browser presets](docs/user-guide/screenshots/browser-presets.png)

Here are the settings for **Balanced**.

| Setting | Value |
| --- | --- |
| Circularity | On, 3% |
| Response | Phase-Aware, Global 10% |
| Return | 10% |
| Stick Curves / Anti-Deadzone | Off / 0% |
| Maximum Angular Offset | 2° |
| Outward Arc / Return Arc | Up to 2° each |
| Wander Amount / Speed | 10% each |
| Thumb Emulation | On, Simple, Strength 25% |

### Tune smoothing with two keys

**Higher smoothing doesn't mean more realistic movement.** Use just enough to
smooth out the little steps you see in the trail while keeping strafing responsive.

1. In **Response**, choose **Global**. Set **Response** and **Return** to 0%.
   In **Live Preview**, choose **Side by side** to compare raw input with
   processed output.
2. **Press slowly.** Press forward and right together (for example, W and D)
   so the dot moves diagonally away from center. If the trail looks like
   tiny stairs, raise **Response** a little and repeat until the steps smooth out.
3. **Release slowly.** Ease both keys up together so the dot travels back
   toward center. Raise **Return** a little at a time until that part of
   the trail looks smooth.
4. **Check the feel.** Strafe left and right, then stop. If direction changes
   feel sluggish, lower **Response**. If you keep moving after letting go,
   lower **Return**.

It's fine if the two values differ or the trail still has a little wobble.

### Start fresh whenever you like

**Reset All Values** loads Clean Slate. Smoothing, arc, offset, wander and
Anti-Deadzone are at zero. Thumb Emulation and the response curve are off.
Circularity is at 50% with **Apply Circularity unchecked**. All deflection
smoothing points are zero too. Inactive Advanced controls keep their normal
defaults, ready for when you choose to use them.

You can load that same starting point from **Profiles → Clean Slate**. It's
built into Studio and always available, even if you haven't saved any profiles.

For a single tuning section, **Revert** restores that section from the active
profile. **Turn off** removes that section's effect. Both leave the other
sections alone and are also available in **All Tunings**.

## A quick tour of the tuning pages

| Page | What to explore |
| --- | --- |
| **Response** | How smoothly the stick follows your presses and direction changes. Choose Exponential or Phase-Aware. |
| **Return** | How smoothly it moves inward as you ease off the keys, including during a roll. It follows your selected Response model, with its own amount. |
| **Circularity** | The shape of the outer edge. Turn **Apply Circularity** on to use it; lower values make the boundary rounder. |
| **Angular Offset** | A little variation in the direction a movement starts. |
| **Arc** | A varying bend while moving outward or returning inward. |
| **Wander** | Small changes in direction while holding steady, with separate amount and speed controls. |
| **Thumb Emulation** | Extra help connecting turns and controlling their radius. It starts off; enable it and raise Strength to try it. |
| **Stick Curves** | How stick travel maps to output after smoothing. Anti-Deadzone works independently. |
| **All Tunings** | Every tuning section together, with Live Preview still available. |

Each control has its own explanation in Studio, so you don't need to memorize
the settings before trying them.

**Want finer control?** Response's deflection-based smoothing lets you use
different amounts for light, medium, and full stick movement. Its advanced curve
has ten standard points and room for ten custom points you can add and drag.
When using either deflection-based mode, the Global smoothing slider is disabled.

**Thumb Emulation** has a Simple preset and six Advanced controls. Simple always
uses its preset; Advanced brings back your custom values. Strong settings can
make changes in direction or circle size take noticeably longer, so try small
adjustments first.

### Stick Curves and Anti-Deadzone

**Smoothing** controls how quickly the stick responds. A **stick curve** changes
how much output you get at each position after smoothing. It keeps your direction.

Open **Stick Curves**, turn on **Enable Response Curve** and try **Resistance**
for finer walking control. Start with **Global** smoothing for one steady response
speed, or use **Deflection Based** if you prefer more smoothing on light presses.

**Want steadier turns?** Select **Roll Control 01** in Stick Curves to try
just the curve from the Curved preset. Turn on **Show test input**. At 80%
strength with Anti-Deadzone off, moving the slider from 43% to 60% raises
output from 43% to about 50%. That gives you more travel for a small change
in speed.

![Roll Control 01 at 80% strength with the gold bars at 43% and 100%](docs/user-guide/screenshots/stick-curves.png)

- **Gold bars** set the range the curve shapes. Start at 10–90% to keep
  light presses and the last push to full speed familiar. Roll Control 01
  starts at 43% to leave lighter presses alone. Moving a bar stretches or
  compresses the shape. Outside the bars, response stays linear before
  Anti-Deadzone.
- **Curve strength** blends your curve with Linear (dashed). The dots
  follow the bright line showing actual output. Drag a dot or type a value.
  Click between the bars to add a point, up to 16. Right-click to remove one.
  At 0% strength, dots move only sideways.
- **Flat sections** can make turns look unnaturally uniform. If Studio
  highlights a section in amber, try a gentle upward slope or lower the strength.
- **Anti-Deadzone** can help if slow walking cuts out. Try lowering your
  game's left-stick inner deadzone first. If needed, use the smallest lift
  that helps. A 2% lift turns 12% output into 13.76%. Center stays at zero,
  and the lift works even with the response curve off.

## See what your settings are doing

**Live Preview** shows the keyboard's incoming stick movement and Humanizer's
processed output. View them together, side by side, or show processed movement
alone. Use **Expand preview** when you want more space.

In **Preview appearance**, choose colors, lines, dashes or dots, thickness,
opacity, and trail fade. These change the view, not your movement settings.

Under **Diagnostics**, the **Press & release timing** test puts numbers to the
feel: press and hold one direction, then release when prompted. It shows how
much extra time your settings take to reach full movement and return to center.
The graphs compare raw and processed movement, with the added delay labeled
between their markers.

That is **movement settling time inside Humanizer**, not total keyboard-to-screen
latency. “Raw” here means the stick output your keyboard reports before
Humanizer processes it.

## Keep a setup you like

- **Save to device** stores your entire current configuration in the Waveshare's
  onboard memory, including any changes you've made. Once saved, you can close
  Studio. The Waveshare keeps using those settings, including after unplugging
  and reconnecting; the configurator does not need to stay open.
- **Exit Without Saving** returns to the last saved device settings.
- **Browser presets** in Profiles are handy for keeping named setups in the
  same browser on the same computer. Clearing browser data can remove them,
  and they may not follow you to another browser or copy of Studio.
- **JSON config files** are portable backups. In **Profiles → Config files**,
  choose **Save config** to keep a copy you can restore, move to another computer,
  or share. Choose **Load config** to open one.

### Share a profile or just a curve

Copy a code into a forum post or message. The person receiving it can
review the name and settings before loading.

- **Full setup (AKH)** — In **Profiles**, choose **Share profile**, check
  or edit the name and select **Copy code**. To try someone's setup, choose
  **Load profile code**, paste the code and select **Load profile**.
  Choose **Save current settings to browser** to keep a named copy.
- **Stick curve only (AKC)** — In **Stick Curves**, choose **Share curve → Copy code**.
  To try one, choose **Load code**, paste it and select **Load curve**.
  This leaves your response curve switch, Anti-Deadzone and other tuning
  alone. Use **Save curve** to keep a browser copy or **Download JSON**
  for a backup. Restore a curve file with **Load JSON**.

Loading a preset, file or code applies it live when linked. Choose
**Save to device** when you want to keep the current tuning on the Waveshare.

**To change your setup later:** reopen Studio, click **Link to hardware** if
it hasn't already linked, make your changes, then click **Save to device**
again. You can close Studio once the settings are saved.

## Need a hand?

If nothing moves, check the basics first: **XInput mode**, an onboard left-stick
mapping, keyboard in **USB-A**, and a data-capable **USB-C** connection to the PC.
Some keyboards take a few seconds to initialize; Turtle Beach can take longer
than Wooting.

If Studio won't link, try Chrome or Edge and make sure the HTML and firmware
came from the same release package. If the port chooser is empty, check the
USB data cable and that the board is running the current firmware. Close other
applications or Studio tabs using its serial port before trying again.

Found a bug? Open **Diagnostics → Report A Bug** to visit our public
[GitHub Issues page](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/issues).
Choose **New issue**, describe what happened and what you expected, and include
your keyboard, build version, and settings if known.

**A recording is optional.** For movement problems, **Diagnostics → Record
stick movement** can save a diagnostic JSON file. Drag that saved file into
your issue's description or use GitHub's attachment button. You can report a
problem without a recording; Studio doesn't upload anything automatically.

Have feedback or a feature idea? Open **Diagnostics → Share Feedback / Suggest A Feature**
to post or join a conversation in [GitHub Discussions → Ideas](https://github.com/Rambosstic/Analog-Keyboard-Humanizer-/discussions/categories/ideas).

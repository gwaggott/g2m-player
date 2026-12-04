# Raspberry Pi 4: the player with a synth, headless

Set up 2026-11-15. A Raspberry Pi 4 Model B (2 GB) running Raspberry Pi OS
Lite (Debian 13), a Line 6 HX Stomp as its USB audio interface, JACK, and
mod-host with the player and synthv1:

```
HX Stomp dry guitar (capture 5) → player (LV2) → synthv1 (LV2) → HX Stomp outputs 1/2
```

It works: the synth follows the guitar, and JACK shows no xruns while
playing.

## Build

CI's `linux-arm64` job (`.github/workflows/player.yml`) builds every format
for 64-bit ARM Linux, tests it, and packages it with `v1-0-alpha2-lite.g2m` (the default) and
`v1-0-alpha2.g2m` bundled and a `raspberry-pi/` folder (`start-midiriff.sh` and this file):
copy its `LV2/midiriff.lv2` to `~/.lv2` on the Pi. It is built on Ubuntu 22.04,
whose older C library also runs on Raspberry Pi OS (Debian 12 and 13).

Tried 2026-12-04 with the v1.0-alpha4 release's
`midiriff-1.0.0-linux-aarch64.zip` on the Pi above (Debian 13): its
`midiriff.lv2` copied to `~/.lv2` (no libraries missing), started with
`start-midiriff.sh`, the bundled `v1-0-alpha2-lite` playing (Plain output,
Natural bends, Virtual FM-1 as the synth). 2 xruns while the chain started,
none after, and it played fine (the user).

Or the Pi builds the LV2 plugin itself (about 15 minutes with `-j4`, LVGL
included). Packages, beyond the LV2, lilv and JACK development ones:

```bash
sudo apt install cmake libgl-dev libx11-dev libxext-dev libxrandr-dev libxcursor-dev libdbus-1-dev
```

The X11 and OpenGL ones are only for the plugin's UI, which mod-host never
shows but the build still compiles.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DG2M_PLUGIN_FORMATS=lv2 \
  -DG2M_BUNDLED_MODELS="models/mdm-pitch-offset-p999-f16.g2m"
cmake --build build -j4 && ctest --test-dir build && cmake --install build   # into ~/.lv2
```

Bundle a format version 6 model: its float16 weights are what make it fit
on the Pi (`performance-plan.md`, "Float16 weights on the Pi 4"). The
one above is private (made with IDMT and the MDM Strat), so that build is
for the Pi only, not to be shared. The shareable models, all version 6
and projected at 0.999, on the Pi (`g2m-bench`, mean per block against the
1,333 µs budget):

| Model | MACs per block | µs per block | Budget | Measured |
|---|---|---|---|---|
| `v1-0-alpha2-lite` (the default since v1.0-alpha4) | 676 k | 323–339 (p99 397–428) | 25 % | 2026-12-02, `--seconds 30` |
| `v1-0-alpha2` | 1.05 M | 509 | 38 % | 2026-11-28, with the rational `tanh` (547 µs, 41 %, before it; `performance-plan.md`, step 5) |
| `v1-0-alpha` (no longer bundled) | 1.04 M | 543 | 41 % | 2026-11-23, before the rational `tanh` |

`mdm-pitch-offset-p999-f16` took 513 µs (38 %) on 2026-11-23. On the Pi
`v1-0-alpha`'s MIDI was identical to the reference on two files, outputs
within 2.8e-5.

## Run

`packaging/raspberry-pi/start-midiriff.sh` (copied to the Pi's home folder)
starts JACK on the interface, then mod-host, loads the player and the
synth, and connects them; `start-midiriff.sh stop` stops both. Its settings are
variables at the top: the card (`hw:Stomp`), the period (256 frames, 3
periods), the dry input, the outputs and the synth. Logs go to
`~/midiriff-logs/`.

The player starts with the first bundled model (`v1-0-alpha2-lite` in the
release packages). Others, through mod-host's commands (port 5555), after
the script:

- another bundled model: `param_set 0 model_choice 2` (`v1-0-alpha2`);
- a model file: `patch_set 0 https://github.com/gwaggott/midiriff#model
  /path/to/model.g2m`;
- the output: `param_set 0 output_mode 1` (MPE), `param_set 0 bend_mode 3`
  (Auto), and so on, by the parameter symbols in the plugin's TTL.

Things the script takes care of:

- **synthv1 starts Qt**, which aborts without a display (and takes
  mod-host with it): mod-host runs with `QT_QPA_PLATFORM=offscreen`.
- **No feedback port:** with `-f` mod-host waits for a client on it before
  it answers commands. Without one, `param_get` can't read the player's
  output ports (input level, notes, model status).
- **The HX Stomp's dry signal is USB capture 5** (the user, 2026-11-15);
  outputs 1/2 are its main outputs. It's quiet: the script sets the
  player's Input Gain to +12 dB (`INPUT_GAIN`; below).
- Adding plugins and connecting clients gives a few xruns (14 at start-up
  on 2026-11-15, 2 on 2026-12-04); none follow. **Any JACK client starting or stopping costs about 15 xruns**
  (a MIDI monitor started and stopped five times: 73), so don't attach tools
  to JACK while playing.

## Live use (2026-12-04)

For playing live the Pi runs mod-ui (pedalboards in a browser, on port
8888) instead of `start-midiriff.sh`, starts whenever the HX Stomp is
plugged in or switched on, takes the Stomp's MIDI, and survives having its
power pulled. The files are in `packaging/raspberry-pi/live/` (in the
release packages, `raspberry-pi/live/`). They assume mod-ui in
`~/src/mod-ui` with its venv `modui-env`, its data in `~/mod-data`, mod-host
in `/usr/local/bin` and the user `geoff`: change those to match.

### Starting with the Stomp

`90-hx-stomp.rules` (in `/etc/udev/rules.d/`) names the Stomp's sound card
(USB 0e41:4246) for systemd and starts `stomp-live.target` whenever it
appears, before or after the Pi boots. The target is bound to the card and
keeps three services running (`Upholds=`), each of which stops with the
one before it:

- `stomp-jack.service`: JACK on `hw:Stomp`, with `-X seq` for its MIDI,
  real-time limits, and `JACK_NO_AUDIO_RESERVATION=1` (a system service has
  no session bus to reserve the card through);
- `stomp-mod-host.service`: mod-host with mod-ui's feedback port;
- `stomp-mod-ui.service`: mod-ui, which loads the last pedalboard.

Switching the Stomp off stops them; switching it on again brings them back
with the pedalboard (about 20 s). `sudo systemctl stop stomp-live.target`
stops the chain by hand (e.g. for `start-midiriff.sh`, which uses the same
mod-host port); `start` or the Stomp coming back starts it.

`logind-keep-ipc.conf` (in `/etc/systemd/logind.conf.d/`) with
`sudo loginctl enable-linger geoff` is needed too: otherwise systemd-logind
deletes the user's shared memory and semaphores when their last login ends,
and JACK, which runs as that user, dies with "JACK semaphore error" as soon
as an ssh session closes.

```bash
sudo install -m644 90-hx-stomp.rules /etc/udev/rules.d/
sudo install -m644 stomp-live.target stomp-*.service /etc/systemd/system/
sudo install -D -m644 logind-keep-ipc.conf /etc/systemd/logind.conf.d/keep-ipc.conf
sudo install -m755 live-mode /usr/local/bin/
sudo loginctl enable-linger geoff
sudo systemctl daemon-reload
sudo udevadm control --reload && sudo udevadm trigger --action=add --subsystem-match=sound
```

### The Stomp's MIDI

`-X seq` makes the Stomp's USB MIDI JACK's `system:midi_capture_2` /
`midi_playback_2` (1 is ALSA's Midi Through), with the port names mod-ui
expects; `-X raw` works too but mod-ui names its ports badly. In mod-ui the
Stomp is "HX Stomp MIDI 1", enabled per pedalboard (separate MIDI devices,
not "All MIDI"). What the Stomp sends by default (2026-12-04): a PC on
channel 1 when its preset changes (PC 114 / 115 for the presets tried), and
CC 64 on channel 1 from a footswitch set to it.

- **Sustain:** the Stomp's MIDI into MidiRiff's MIDI input; its Sustain CC
  is 64, so that footswitch is the sustain pedal (`MidiRiff_organ` has this
  connection).
- **Pedalboards and snapshots:** mod-ui loads pedalboard n of the current
  bank on PC n on channel 16, and snapshot n on PC n on channel 15
  (`midiChannelForPedalboardsNavigation` / `...SnapshotsNavigation` in
  `~/mod-data/profile5.json`, set with mod-ui stopped: only MOD's hardware
  menu sets them). The Stomp sends them from each preset's Command Center
  (an Instant command, sent when the preset loads); its own preset PCs on
  channel 1 don't reach mod-ui's switching.
- **Other controls:** mod-ui's MIDI learn, saved with each pedalboard.

### Pulling the plug: live and edit modes

`live-mode live` makes the SD card's root and boot partitions read-only
(raspi-config's overlay filesystem, the `overlayroot` package): every change
goes to RAM and is lost at power-off, so pulling the power can't corrupt
the card. `live-mode edit` makes them writable again; both reboot (about a
minute until the chain is back). `live-mode status` shows the mode.

- Make changes (save pedalboards, MIDI learn, settings) in edit mode, then
  go back to live. In live mode a saved pedalboard, or which pedalboard was
  last loaded, is gone at power-off: the Pi starts with what was saved in
  edit mode.
- `sudo overlayroot-chroot` (or remounting `/media/root-ro` read-write)
  makes a small permanent change without switching modes.
- In live mode `/boot/firmware` is read-only:
  `sudo mount -o remount,rw /boot/firmware` before a kernel upgrade (better:
  upgrade in edit mode).
- `systemd-remount-fs.service` fails in live mode ("overlay: No changes
  allowed in reconfigure"): harmless.
- The Pi has no clock of its own and can't save the time in live mode: after
  a power cut its clock starts from when live mode began, until NTP sets it.

Tried 2026-12-04: the power pulled several times while playing; the chain
came back each time, the root filesystem stayed clean and unwritten since
going live, and the boot partition checked clean. The synth is playable
about 10 s after the Pi has booted (when the USB keyboard's lights come on;
the user).

## Measured (2026-11-15)

JACK at 48 kHz, 256-frame periods ×3 (5.3 ms each), the player with
`mdm-pitch-offset-p999-f16` and synthv1 at its defaults:

- JACK's DSP load 43–46 %; mod-host's real-time thread about 45–50 % of a
  core; the Pi at 44 °C, not throttled.
- No xruns over minutes of playing.
- 136 note-ons in the first two minutes; the chords came out as chords.

## Input gain (2026-11-15)

The player's velocities by Input Gain, the guitar playing throughout, 20 s
a step, up from 0 dB and back down (note-ons and velocities, up / down):

| Gain | Note-ons | Velocity median | p90 | Max |
|---|---|---|---|---|
| 0 dB | 67 / 88 | 33 / 23 | 51 / 35 | 68 / 45 |
| +6 dB | 95 / 90 | 53 / 56 | 75 / 89 | 92 / 102 |
| **+12 dB** | 110 / 111 | 66 / 65 | 99 / 97 | 111 / 115 |
| +18 dB | 140 / 132 | 90 / 108 | 120 / 120 | 125 / 124 |
| +24 dB | 185 / 358 | 115 / 118 | 126 / 126 | 127 / 127 |

From +18 dB the velocities pile up at 127 and the note count climbs (extra
notes). +12 dB spreads the velocities over most of the range with a few
more notes than +6 dB (110 against 90–95; softer notes found, or a few
extra): the script's default, and it sounds right played (the user, 2026-11-15). It depends on the level the Stomp
sends, so set it again if that changes.

## Open

- **Latency:** not measured. JACK's buffering is 3 periods (16 ms), plus the
  model's label delay (5.2 ms) and the HX Stomp's own; a shorter period (128)
  doubles the per-period overhead with this load.
- **Starting at boot** without mod-ui (`start-midiriff.sh` as a service);
  with mod-ui it's done ("Live use", above), and the synth's sound is saved
  with the pedalboard.
- **A way to switch live / edit mode without ssh** (a small web page, or a
  button on the GPIO pins).
- **A gig mode: the Pi's own Wi-Fi hotspot** for mod-ui from a phone where
  there's no known network (considered 2026-12-04, not started). The Pi 4's
  Wi-Fi can be an access point (NetworkManager reports AP mode):
  - a NetworkManager hotspot profile (it hands out addresses itself:
    mod-ui at `http://10.42.0.1:8888/`), set up in edit mode, so it works in
    live mode;
  - started automatically when no known network is found within about 30 s
    of booting, so there's no mode to remember. The one radio can't
    comfortably join a network and be a hotspot at once;
  - WPA3 with a strong password is the protection (mod-ui has no login of
    its own); no MAC whitelist, since phones use a random MAC per network
    and MACs can be copied anyway. WPA3 as an access point on the Pi's
    Broadcom firmware is untested: if it won't start, WPA2 with a long
    random password (20+ characters) is about as safe;
  - hiding the SSID is optional: it keeps the name out of the audience's
    Wi-Fi lists but isn't security (phones broadcast the name when looking
    for it) and can make reconnecting slower;
  - to check: the phone staying on a network without internet (Android asks;
    iOS may send `.local` lookups over mobile data, so use the IP), a fixed
    channel (2.4 GHz is crowded at venues; 5 GHz on a non-DFS channel,
    36–48), and no xruns with mod-ui open on the phone.

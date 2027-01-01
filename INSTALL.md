# Installing OldFinger

OldFinger runs on [kanata](https://github.com/jtroo/kanata), a free keyboard remapper. kanata reads your keyboard, applies the layout, and passes the result to your computer. Your keyboard itself is not changed, and stopping kanata gives you your normal keyboard back.

OldFinger is made for Linux and tested there (on NixOS). On macOS the typing, chords, layers and Clear Pending work; the screen brightness keys don't, and the media and mouse keys haven't been checked. kanata itself runs on Microsoft Windows, and the Moonlander works with almost any computer, but I haven't tested OldFinger there.

**ZSA Moonlander owners:** you don't need any of this. Open the [Oryx layout](https://configure.zsa.io/moonlander/layouts/70Qwy/latest/0), add it to your account, and flash it as usual.

## Before you start

1. Download [`kanata/oldfinger.kbd`](kanata/oldfinger.kbd).
2. Save it as `~/.config/kanata/oldfinger.kbd`, or anywhere you like.

## Linux

I use OldFinger on NixOS (see below). On other distributions, install kanata and set it up with kanata's own [Linux setup guide](https://github.com/jtroo/kanata/blob/main/docs/setup-linux.md), which covers the permissions kanata needs and how to start it automatically. Use `oldfinger.kbd` as the config file.

These generic steps haven't been tested with OldFinger.

### NixOS

NixOS has a kanata module, which also sets up the permissions kanata needs.

1. Save `oldfinger.kbd` next to your `configuration.nix` (usually in `/etc/nixos/`). If your configuration is a flake, also run `git add oldfinger.kbd`: a flake can only see files that git tracks.
2. Add this to `configuration.nix`:
   ```nix
   services.kanata = {
     enable = true;
     keyboards.internal-laptop.configFile = ./oldfinger.kbd;
   };
   ```
3. Run `sudo nixos-rebuild switch`. The service is named after the keyboard in the config, so it's called `kanata-internal-laptop`. (`internal-laptop` is just a name. It doesn't limit kanata to the laptop's keyboard.)
   - `systemctl status kanata-internal-laptop` shows whether it's running.
   - `journalctl -u kanata-internal-laptop` shows its messages.
   - `sudo systemctl restart kanata-internal-laptop` restarts it.

With `configFile`, the module ignores its `devices` option, so kanata reads every keyboard; the file tells it to leave the Moonlander alone.

**Author's note: how I rebuild.** My `oldfinger` folder is its own git repo inside my `~/nixos` folder. It's listed in the nixos repo's `.gitignore`, so the two folders stay two separate repos, one for NixOS and one for OldFinger. My NixOS flake reads OldFinger from GitHub, not from that folder. So after pushing an OldFinger change to GitHub, I run:

```bash
cd ~/nixos
git pull
nix flake update oldfinger
sudo nixos-rebuild switch --flake .#nixos
```

## macOS

These notes worked at one time, but they haven't been retested recently. If something has changed, kanata's own [macOS setup guide](https://github.com/jtroo/kanata/blob/main/docs/setup-macos.md) is the reference.

On macOS, kanata needs Karabiner's virtual keyboard driver. It doesn't need the rest of Karabiner.

1. Install the driver and kanata:
   ```bash
   brew install --cask karabiner-elements   # provides the driver
   brew install kanata
   ```
   kanata's [release notes](https://github.com/jtroo/kanata/releases) say which driver version each release needs. If they don't match, install that driver version directly.
2. Activate the driver and allow it under **System Settings → General → Login Items & Extensions** if asked:
   ```bash
   /Applications/.Karabiner-VirtualHIDDevice-Manager.app/Contents/MacOS/Karabiner-VirtualHIDDevice-Manager activate
   systemextensionsctl list | grep -i karabiner     # should say [activated enabled]
   ```
3. **Important:** open Karabiner-Elements → **Devices** and *uncheck* your physical keyboards, so that kanata can use them instead.
4. Give your terminal **Input Monitoring** permission (System Settings → Privacy & Security), then run:
   ```bash
   sudo kanata --cfg ~/.config/kanata/oldfinger.kbd
   ```

To start it at boot, create `/Library/LaunchDaemons/com.kanata.plist`, replacing `YOURNAME`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.kanata</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/kanata</string>
    <string>--cfg</string>
    <string>/Users/YOURNAME/.config/kanata/oldfinger.kbd</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><dict><key>SuccessfulExit</key><false/></dict>
  <key>StandardErrorPath</key><string>/tmp/kanata.err</string>
</dict>
</plist>
```

```bash
sudo launchctl load /Library/LaunchDaemons/com.kanata.plist
```

On a Mac, Meta is Cmd and Alt is Option. The Custom layer's brightness keys (`l` and `;`) and Print Screen (`'`) do nothing on a Mac.

## If something goes wrong

- **Keyboard stuck or behaving oddly:** hold Left Ctrl and Space, then press Esc. That stops kanata and gives you your normal keyboard back. On NixOS, start it again with `sudo systemctl restart kanata-internal-laptop`.
- **Nothing changes:** check that kanata is running. On NixOS: `systemctl status kanata-internal-laptop`.
- **kanata won't start, or you edited the file:** check that kanata accepts the layout file. The published file has been checked many times, so this mostly matters after your own changes:
  ```bash
  kanata --check --cfg ~/.config/kanata/oldfinger.kbd
  ```
  On NixOS, the kanata module doesn't check a config file you provide, so run the check yourself: `nix run nixpkgs#kanata -- --check --cfg ./oldfinger.kbd`.

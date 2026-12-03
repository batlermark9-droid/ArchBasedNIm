# NimOS (Arch-based)

A fast, minimal Linux built on **Arch Linux**: live USB + guided installer + the `nim-*` tools.
Real `pacman`, the AUR (Google Chrome etc.), NVIDIA's own driver, and a graphical desktop of your choice.

## 1. Build the ISO (no installs needed)
1. Put these files in a **private GitHub repo** (see the tutorial in chat), branch `main`.
2. Open the **Actions** tab. **Build NimOS ISO** starts by itself (or press **Run workflow**).
3. When it turns green, open the run, download the **NimOS-iso** artifact, and unzip it to get `nimos-....iso`.

(On an Arch machine you can also run `sudo bash mkarchiso/build-iso.sh`.)

## 2. Write it to a USB stick
- **Rufus:** select the ISO and, when asked, choose **DD Image mode**.
- Or **Balena Etcher**, which always writes the image exactly.

## 3. Boot it
Boot the laptop from the USB (F12 / Esc / F2). If it won't boot, turn **Secure Boot** off in firmware setup.
You land on a root prompt automatically.

## 4. Install
```
nmtui          # Wi-Fi: Activate a connection (installation downloads packages)
nim-install
```
`nim-install` checks the internet, **checks every package exists before it erases anything**, asks for
disk, hostname, user, password, timezone, keyboard, desktop (XFCE, KDE Plasma, GNOME, LXQt, MATE, Cinnamon, Sway),
and NVIDIA driver (RTX 20 series and newer, including RTX 50), then installs and **verifies the boot files**
before telling you to reboot. If it stops, it prints the exact line that failed. Backup plan: `archinstall`.

## After install
| Command | What it does |
|---|---|
| `nim-pkg install name` | Install a package (pacman) |
| `nim-aur` then `yay -S google-chrome` | Set up the AUR and install Chrome |
| `nim-desktop` / `nim-desktop gpu` | Switch desktop / show graphics + NVIDIA status |
| `nim-update` | Update everything (with a rollback point) |
| `nim-info`, `nim-dash` | Dashboard and menu |
| `prime-run <program>` | Run a program on the NVIDIA GPU (laptops with two GPUs) |

## Layout
```
.github/workflows/build.yml     builds the ISO in an Arch container
mkarchiso/build-iso.sh          starts from Arch's official "releng" profile and applies NimOS
mkarchiso/packages.txt          extra packages in the live ISO
airootfs/                       files copied into the live ISO (installer + tools)
```

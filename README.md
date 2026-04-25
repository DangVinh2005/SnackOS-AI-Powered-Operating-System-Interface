# SnackOS

> **A custom Ubuntu Noble (24.04) live distro with a built-in JARVIS AI Agent and a full SIEM stack.**
> Built from scratch via debootstrap, boots directly from ISO, supports persistent storage via a `writable` partition.

```
  ███████╗███╗   ██╗ █████╗  ██████╗██╗  ██╗ ██████╗ ███████╗
  ██╔════╝████╗  ██║██╔══██╗██╔════╝██║ ██╔╝██╔═══██╗██╔════╝
  ███████╗██╔██╗ ██║███████║██║     █████╔╝ ██║   ██║███████╗
  ╚════██║██║╚██╗██║██╔══██║██║     ██╔═██╗ ██║   ██║╚════██║
  ███████║██║ ╚████║██║  ██║╚██████╗██║  ██╗╚██████╔╝███████║
  ╚══════╝╚═╝  ╚═══╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝
  Build System  —  Production Grade
```

---

## Features

| Component | Details |
|---|---|
| **Base** | Ubuntu 24.04 Noble, XFCE4 desktop, LightDM with autologin |
| **JARVIS AI** | Streaming AI chat (Groq primary / DashScope fallback), auto-executes bash blocks, SIEM-aware context |
| **OpenClaw** | AI agent gateway running in the background at `localhost:18789` |
| **SIEM** | Suricata (pcap mode), Filebeat, Auditbeat, Fail2ban, UFW |
| **Persistence** | OverlayFS mounted from a `writable` partition — survives reboots |
| **Plymouth** | Custom kawaii pastel theme with animated progress bar |
| **Wallpaper** | Auto-generated via Python + Pillow: glassmorphism circles + sakura blossoms |
| **Hotkeys** | sxhkd daemon — Super+J (JARVIS), Super+Shift+S (SOC), Print (screenshot), and more |

---

## Project Structure

```
.
├── build_snackos_hotkey_persist.sh        # Host build script: debootstrap → squashfs → ISO
├── chroot_setup_snackos_hotkey_persist.sh # Runs inside the chroot: installs packages & config
├── host-siem-setup.sh                     # Installs ELK Stack (Docker) on the host machine
└── SnackOS.png                            # (optional) Logo — place next to the build script
```

---

## Build Requirements

- Ubuntu 22.04 / 24.04 host (or equivalent)
- RAM: ≥ 4 GB (mksquashfs uses ~35% of available RAM)
- Disk: ≥ 20 GB free
- CPU: any (more cores = faster compression)
- Internet connection to download packages

Required tools are **installed automatically** by the build script:

```
debootstrap  squashfs-tools  xorriso  grub-efi-amd64-bin
mtools  dosfstools  wget  curl
```

---

## Building the ISO

### First build (from scratch)

```bash
sudo bash build_snackos_hotkey_persist.sh
```

The build runs through 10 steps automatically:

1. Check and install host dependencies
2. Clean up old build directories
3. Debootstrap Ubuntu Noble (cached after first run)
4. Copy scripts and logo into the chroot
5. Run `chroot_setup_snackos_hotkey_persist.sh` inside the chroot (~10–20 min)
6. Copy kernel + initrd, generate package manifest
7. Compress filesystem → `filesystem.squashfs` (xz, all CPU cores)
8. Write GRUB config (4 boot entries)
9. Build UEFI EFI image (`BOOTX64.EFI`)
10. Package the final ISO with xorriso

**Output:** `build/out/snackos-noble-amd64-YYYYMMDD.iso`

### Build modes

| Command | Description | Estimated time |
|---|---|---|
| *(default)* | Fresh build, reuses debootstrap cache | ~20–40 min |
| `--skip-wipe` | Keep existing chroot, only rebuild squashfs + ISO | ~5–10 min |
| `--only-iso` | Repackage ISO from existing chroot | ~2–3 min |
| `--force-wipe` | Delete everything including cache, full rebuild | ~30–50 min |

### Options

```
Usage: sudo bash build_snackos_hotkey_persist.sh [OPTIONS]

  -v, --verbose    Print detailed output from every command
  --jobs N         Number of CPU cores for mksquashfs (default: all)
  --mirror URL     Ubuntu APT mirror URL (default: archive.ubuntu.com)
  -h, --help       Show usage
```

### Adding a custom logo (optional)

Place a file named `SnackOS.png` next to the build script before running. It will be used for the Plymouth boot splash and the LightDM greeter.

---

## Writing the ISO to USB

```bash
sudo dd if=build/out/snackos-latest.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

You can also use GUI tools like **Balena Etcher**, **Ventoy**, or **Rufus**.

### GRUB boot entries

| Entry | Description |
|---|---|
| SnackOS XFCE | Normal boot — quiet splash, persistence enabled |
| SnackOS XFCE (safe graphics) | `nomodeset` for older GPUs or VMs |
| SnackOS XFCE (debug) | No splash, full systemd log to console |
| SnackOS XFCE (RAM) | Load entirely into RAM, no persistence |

---

## Default Credentials

| Field | Value |
|---|---|
| Username | `snack` |
| Password | `snack` |
| Sudo | Passwordless (`NOPASSWD:ALL`) |

---

## Post-Boot Setup

### Required — JARVIS API Keys

Edit `~/.config/snackos/jarvis.env`:

```bash
# Primary AI: Groq (LPU inference — fastest, ~0.3s TTFT)
export GROQ_API_KEY="gsk_..."              # https://console.groq.com
export GROQ_MODEL="llama-3.3-70b-versatile"

# Fallback: Alibaba DashScope / Qwen
export DASHSCOPE_API_KEY="sk-..."          # https://bailian.console.aliyun.com
export DASHSCOPE_MODEL="qwen-plus-latest"

# TTS (optional)
export JARVIS_SPEAK="0"                    # Set to 1 to enable voice output
```

Re-open a terminal or run `source ~/.config/snackos/jarvis.env` to apply.

### Optional — Enable Persistence

To keep your data across reboots, attach a second disk or create a blank partition, then run:

```bash
sudo snackos-enable-persistence
# Confirm and reboot to activate
```

**Persisted directories:** `/home/snack`, `/etc/snackos`, `/etc/NetworkManager/system-connections`, `/var/log/snackos`, JARVIS cache.

---

## Hotkeys

> Edit `~/.config/sxhkd/sxhkdrc` to customize · Reload: `pkill -USR1 sxhkd`

| Key | Action |
|---|---|
| `Super + J` | Toggle JARVIS Panel (cyberpunk terminal) |
| `Super + Shift + J` | JARVIS quick-input popup (rofi) |
| `Super + Shift + S` | SOC Dashboard (Suricata live alerts) |
| `Super + O` | OpenClaw Agent Dashboard |
| `Super + T` | Terminal (xfce4-terminal) |
| `Super + F` | File Manager (Thunar) |
| `Super + B` | Firefox |
| `Super + M` | System Monitor (btop) |
| `Super + Q` | Kill window |
| `Super + Escape` | Reload hotkeys |
| `Print` | Full-screen screenshot |
| `Shift + Print` | Region screenshot |

---

## JARVIS AI Agent

Open with `Super+J` or run `jarvis-chat` in any terminal.

```
You> ask anything — JARVIS answers and auto-runs bash commands if needed

You> /siem summary          # Summarize current SIEM events
You> /siem triage           # Show only HIGH/CRITICAL alerts
You> /siem explain          # Explain the current alert
You> /siem hunt <IP|user>   # Threat hunt by indicator
You> /siem tune             # Suggest noisy rules to suppress
You> /siem status           # Check SIEM service status
You> /siem watch            # Toggle real-time alert watcher
You> /run <shell command>   # Run a shell command directly
You> /oc <task>             # Send a task to OpenClaw agent
You> /mem                   # View or edit persistent memory
You> /stats                 # Session statistics
You> /face [mood]           # Preview JARVIS face expressions
You> /help                  # Show all commands
```

JARVIS automatically executes `bash` blocks from its own responses. It only prompts for a follow-up when a command fails.

---

## SOC Dashboard

```bash
snackos-soc live        # Real-time alert stream (tail -f eve.json)
snackos-soc summary     # Top signatures and source IPs
snackos-soc triage      # HIGH/CRITICAL alerts only
snackos-soc auth        # Analyze auth.log for brute-force attempts
snackos-soc status      # Service and log file status
snackos-soc demo        # Demo mode — no Suricata required
```

Shortcut: `Super + Shift + S`

---

## Host SIEM Setup (optional)

Install an **ELK Stack** (Elasticsearch + Logstash + Kibana) on the **host machine** to receive and visualize logs forwarded from the SnackOS VM:

```bash
sudo bash host-siem-setup.sh
```

The script automatically:
- Installs Docker if not present
- Detects the VMware network interface and host IP
- Creates `~/snackos-siem/docker-compose.yml` with ELK 8.13.0
- Configures a Logstash pipeline for Beats input (port 5044)
- Deploys a Flask-based HTTP Alert Receiver (port 9999)
- Adds UFW rules scoped to the VMware subnet only

**Endpoints after setup:**

| Service | Address |
|---|---|
| Kibana | http://localhost:5601 |
| Elasticsearch | http://localhost:9200 |
| Logstash (Beats) | `<vmnet-ip>:5044` |
| Alert Receiver | `<vmnet-ip>:9999` |

**Connect SnackOS VM to the host SIEM:**

```bash
# Run inside the SnackOS VM
snackos-siem-configure <host-ip> 5044
```

**Helper scripts (created in `~/snackos-siem/`):**

```bash
./watch-alerts.sh    # Live-tail incoming alerts on the host terminal
./siem-summary.sh    # Daily alert summary grouped by severity and source
```

---

## System Utilities

| Command | Description |
|---|---|
| `snackos-doctor` | Full system health check |
| `snackos-update` | Update JARVIS, OpenClaw, Firefox, and APT packages |
| `snackos-enable-persistence` | Format a disk with label `writable` for persistence |
| `snackos-siem-configure <host> [port]` | Point Filebeat at a remote Logstash instance |
| `snackos-install-openclaw` | Install or reinstall OpenClaw |
| `snackos-update-firefox` | Update Firefox to the latest release |
| `openclaw-dashboard` | Open the OpenClaw UI in Firefox |
| `jarvis-panel` | Open JARVIS in a cyberpunk-styled xterm |
| `jarvis-popup` | Quick-input prompt via rofi |

---

## Notable Packages

**Desktop:** xfce4, xfce4-goodies, thunar, lightdm-gtk-greeter, mousepad, ristretto

**Security:** suricata, auditd, filebeat, auditbeat, ufw, fail2ban

**AI / Agents:** JARVIS (Python venv), OpenClaw, rofi

**Tools:** btop, xterm, wmctrl, xdotool, scrot, jq, git, python3

**Browser:** Firefox (installed directly from mozilla.org, not via snap)

**Fonts:** JetBrains Mono, Noto Sans, Noto Color Emoji

---

## License

Build scripts in this repository are released under the **MIT License**.
All third-party software installed during the build is subject to its own respective license.

---

## Credits

- Base OS: [Ubuntu](https://ubuntu.com/) 24.04 Noble
- Desktop: [XFCE](https://www.xfce.org/)
- IDS / SIEM: [Suricata](https://suricata.io/), [Elastic Stack](https://www.elastic.co/)
- AI Inference: [Groq](https://groq.com/), [Alibaba DashScope](https://dashscope.aliyun.com/)
- AI Agent: [OpenClaw](https://openclaw.ai/)

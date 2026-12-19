# tailmon

Agentless CPU / GPU / RAM / IO / disk monitor for the machines on your [Tailscale](https://tailscale.com) tailnet,
plus tools to find, grep and open files on all of them at once.

```
tailmon  2026-10-19 19:52:13

server-1         64 cores  load 0.10 0.07 0.07
  CPU  ··········   0.1%
  RAM  █·········   8.0%  10.0G / 125G  swap 27.4M/32.0G
  IO   disk r 0B/s      w 40.0K/s    net rx 37.6K/s   tx 6.2K/s
  HDD  █████·····  50.2%  /                        55.8G  free of 125G    inodes  15.2%
  HDD  ███████···  74.3%  /home                    2.2T   free of 10.5T   inodes   5.9%
  HDD  ███████···  74.1%  total                    2.2T   free of 10.6T   inodes   6.1%
  TEMP CPU0 35°C  CPU1 31°C  pch_wellsburg 59°C
```

- **Zero install on the monitored hosts.** Hosts are discovered with `tailscale status --json`; each online
  Linux peer is probed over SSH by piping a small, standard-library-only Python script to `python3 -`.
  Nothing is copied or left behind. The local machine is probed directly, and may also be a Mac.
- **Single file, no dependencies.** Just Python 3 and the `tailscale` and `ssh` CLIs.
- **Live view.** `-w 1` keeps one SSH session per host open and streams a sample every second. Hosts that
  join or leave the tailnet are picked up automatically, and dropped connections are retried.
- **NVIDIA GPUs** are reported (utilization, memory, temperature) when `nvidia-smi` is available.
- **Temperatures.** CPU, GPU, NVMe / SATA disk and board sensors, each checked against its own limit.
  Overheating hosts are listed at the top in red, and `--alert CMD` runs a command (a desktop notification,
  an e-mail, …) when one gets too hot.
- **Traffic between hosts.** `tailmon flows` (or `--flows` in the live view, off by default) shows who
  talks to whom and how fast, with the TCP services behind each link, from tailscale's per-peer counters and `ss`.
- **Electricity cost.** Each host's power draw and what it costs per 24 h (CZK by default), measured
  by the server's power meter, a laptop's battery or a Mac's power telemetry where there is one, estimated
  otherwise (from the CPUs' measured draw when RAPL is readable).
- **In the browser.** Three web pages, each its own command and port: `web` (8767), the live dashboard
  with history, storage and SLURM; `htop` (8766), an htop of every Linux and macOS host side by side; and
  `serve` (8765), a volume slider per host. See [Web interfaces](#web-interfaces).
- **Tailnet file tools.** `search` finds files by name and `grep` searches their contents across all
  online Linux and macOS peers, without installing anything on them.
- **Hosts approve what runs.** `tailmon gate install` gives tailmon its own SSH key, which each host only
  accepts for the exact tailmon scripts it approved (by SHA-256): no shell, no forwarding, no other code.
- **Light LyX files.** `lyx` converts a document's EPS figures to PNG on the hosts that hold them, so
  LyX opens it fast through the mounts.
- **Tailnet mounts.** `mount` puts every online Linux and macOS peer's filesystem under `/media/tailscale/<host>` with
  `sshfs`, so ordinary programs (image viewers, scripts, …) can open files from all machines at once,
  with the same path layout on every host.

## Requirements

On the machine running tailmon:

- Python ≥ 3.6
- `tailscale` CLI, logged in to your tailnet
- `ssh` with key-based (non-interactive) access to the hosts you want to monitor
- for `mount` only: `sshfs` (FUSE; e.g. `sudo apt install sshfs`)

On each monitored host:

- Linux with `python3` ≥ 3.6 on the `PATH` (the probe reads `/proc` and `/sys`)
- optionally `nvidia-smi` for GPU stats, and `ss` (iproute2) for `flows`
- for `mount`: SFTP enabled in `sshd` (the OpenSSH default)

Non-Linux and offline peers are listed as "not probed". macOS hosts aren't monitored (no `/proc`), but
`search`, `grep`, `mount`, `volume` and the gate work on them: turn on *Remote Login* (System Settings →
General → Sharing) and use the `python3` of the Command Line Tools (`xcode-select --install`) or Homebrew.

## Installation

tailmon is a single script. To run it as `tailmon` from anywhere, link it into a directory on your `PATH`:

```sh
mkdir -p ~/.local/bin && ln -s "$PWD/tailmon.py" ~/.local/bin/tailmon
```

The examples below use `tailmon`; without the link, run `./tailmon.py` from the repository instead.

### Tab completion

`tailmon` then Tab lists the commands, then each command's options and arguments (and the Tailscale hostnames
after `--hosts`). Enable it in your shell's startup file:

```sh
# ~/.zshrc (after compinit; add `autoload -U compinit && compinit` if your .zshrc has none)
eval "$(tailmon completion zsh)"
# ~/.bashrc
eval "$(tailmon completion bash)"
```

The macOS installer already puts the zsh completion in `/usr/local/share/zsh/site-functions`, so zsh only needs
`compinit`.

### macOS installer

`macos/build-pkg.sh` (run on a Mac) builds `macos/build/tailmon-<version>.pkg`, a graphical installer that puts
`tailmon` in `/usr/local/bin` with its man page and zsh completion, offers to install the Command Line Tools if Python 3 is
missing, and adds a `tailscale` command when the Tailscale app is installed without one. Without a Mac, run the
*macOS installer* workflow from the GitHub Actions tab and download the `.pkg` from the run. Set `SIGN_ID` (and
`NOTARY_PROFILE`) to sign and notarize it; an unsigned package opens with right-click → *Open*, or *Open Anyway*
in System Settings → Privacy & Security. To uninstall: `sudo /usr/local/share/tailmon/uninstall.sh`.

## Manual page

A man page is included. Read it in place with `man -l tailmon.1`, or install it:

```sh
mkdir -p ~/.local/share/man/man1 && cp tailmon.1 ~/.local/share/man/man1/   # just for you
sudo install -m644 tailmon.1 /usr/local/share/man/man1/ && sudo mandb        # system-wide
man tailmon
```

## Usage

### Monitoring

```sh
tailmon                              # one snapshot of every online Linux node
tailmon -w 1                         # live view, refreshed every second
tailmon -w 5                         # ... every 5 seconds
tailmon --hosts web-1,db-1           # only these Tailscale hostnames
tailmon --json                       # machine-readable snapshot
tailmon -w 60 --log m.jsonl          # keep a history: one JSON object per host per sample
tailmon -w 60 --log m.jsonl --quiet  # same, without drawing (for cron / systemd)
```

Colors are green / yellow / red at < 70 % / ≥ 70 % / ≥ 90 %. Set `NO_COLOR=1` to disable them.

### Temperatures

```sh
tailmon -w 5 --alert 'notify-send -u critical "$TAILMON_HOST is hot" "$TAILMON_SENSOR $TAILMON_TEMP°C"'
tailmon -w 60 --quiet --alert 'echo "$TAILMON_HOST $TAILMON_SENSOR $TAILMON_TEMP°C" | mail -s hot me@example.org'
tailmon --quiet || echo "something is hot"    # snapshot: exit status 3 when a sensor is at its limit
```

The `TEMP` row shows, per sensor chip, its hottest reading: `CPU` (one per socket: `CPU0`, `CPU1`), `GPU0` …,
disks by name (`nvme0`, `sda`), and board chips by driver name (`acpitz`, `nct6776`, `pch_*`, …). Each
reading is compared to the limit the sensor itself reports (`temp*_max`, the throttling point; `crit` − 10 if it
only has a critical one), or else to 85 °C for CPUs and GPUs, 65 °C for disks and 80 °C for the rest. It turns
yellow ("warm") within 10 °C of that limit and red ("hot") at it; any warm or hot sensor is also listed in a
`HOT` / `WARM` line at the top of the screen, worst first, as `host sensor temp/limit`.

`--alert CMD` runs `CMD` with `sh` each time a sensor becomes hot (once, until it cools below its limit and
heats up again), with `TAILMON_HOST`, `TAILMON_SENSOR`, `TAILMON_CHIP`, `TAILMON_KIND` (`cpu`, `gpu`,
`disk`, `other`), `TAILMON_TEMP`, `TAILMON_LIMIT` and `TAILMON_LEVEL` in its environment. A snapshot runs it
for every hot sensor and exits with status 3; with `--quiet` or `--json` each hot sensor is also printed on stderr.

Readings come from `/sys/class/hwmon` (or `/sys/class/thermal` where there is none) and `nvidia-smi`, as
the SSH user, no root needed. NVMe drives have a sensor out of the box; SATA disks need the kernel's
`drivetemp` module on that host (`sudo modprobe drivetemp`, and `echo drivetemp | sudo tee
/etc/modules-load.d/drivetemp.conf` to keep it after a reboot). Limits can be set by hand in the config
(`temp_high`), e.g. for a disk that the vendor rates lower.

### Electricity cost

Each host's header line (and its card in `tailmon htop`) shows its power and what 24 hours at that rate cost,
with a `POWER` total for all hosts:

```
biatri-2         128 cores  load 15.09 20.08 26.54   473 W  11.4 kWh 68 CZK/24h
bumblefoot       48 cores  load 8.79 8.30 8.25   ≈204 W  4.9 kWh 29 CZK/24h
POWER            5 hosts  954 W  22.9 kWh 137 CZK/24h at 6 CZK/kWh  (measured: biatri-1, biatri-2; the rest estimated)
```

The power comes, in this order, from the server's own power meter (ACPI `power_meter`, e.g. Intel Node
Manager or HPE iLO, which measures the whole box at the wall), from the battery of a laptop running on it,
on a Mac from the power telemetry of the `AppleSmartBattery` service (MacBooks and recent Mac minis;
refreshed every few tens of seconds), or from an estimate, marked `≈`:

- a base for the chassis (laptop 4 W, desktop 25 W, server 60 W),
- the CPUs: what they draw, measured by RAPL (`package-N` and `psys` in `/sys/class/powercap`) or by the
  `zenergy` / `amd_energy` drivers on AMD, when readable; else each package's rated power (RAPL's PL1,
  readable without root) at 15 % when idle up to 100 % as the load grows,
- 0.15 W per GB of RAM, 6 W per hard disk and 2 W per SSD,
- the GPUs' own reading (`nvidia-smi`, `amdgpu`),
- then ÷ 0.88 for the power supply.

Expect ±30 % for an estimate; on the htop page, hover the cost to see its parts. Macs without power
telemetry get 4 W plus up to 30 W with load.

Since 2020 the kernel makes RAPL's `energy_uj` readable by root only (a side-channel fix), so the CPU part
is then the rated-power guess. To let the SSH user read it on a host, accepting that trade-off:

```sh
echo 'ACTION=="add", SUBSYSTEM=="powercap", RUN+="/bin/chmod a+r /sys%p/energy_uj"' |
  sudo tee /etc/udev/rules.d/90-rapl.rules
sudo chmod a+r /sys/class/powercap/intel-rapl:*/energy_uj   # now, until the next boot
```

The 24 h figure uses the mean of the readings seen since tailmon started (in a live view), or the current
reading (in a snapshot). Set your price and the hosts you measured yourself in the config:

```json
{"kwh_price": 6.5, "currency": "CZK", "power": {"luzicka": 85}}
```

### Traffic between hosts

```sh
tailmon flows                        # snapshot: who exchanged how much with whom over 1 s
tailmon flows -w 2                   # live
tailmon -w 1 --flows                 # the usual live view, with a FLOWS section at the bottom
tailmon flows --json                 # the merged links
```

```
FLOWS            5 links between hosts, 1 quieter hidden
  biatri-2         ⇄ mac-mini         █·········  → 5.8K/s    ← 408B/s    ssh@biatri-2 4.8K/s
  bumblefoot       ⇄ mac-mini         █·········  → 3.6K/s    ← 936B/s    ssh@bumblefoot 2.6K/s
  biatri-1         ⇄ bumblefoot       ··········  → 1.2K/s    ← 52B/s     ssh@biatri-1 1.1K/s
```

One line per pair of hosts, busiest first: the rate each way (`→` from the left host to the right one) and
the TCP services behind it, as `service@server` (the host that listens). The bar is logarithmic, from
1 KB/s to 1 GB/s. It is off unless asked for (`--flows`, `tailmon flows`, or `"flows": true` in the config,
which `--no-flows` overrides): each probe then also, at every sample,

- reads tailscaled's byte counters per peer (all traffic over the tailnet, any protocol, WireGuard overhead
  included) from its LocalAPI socket, falling back to `tailscale status --json`, and
- lists the established TCP sockets with `ss -ti`, with their byte counts (kernel ≥ 4.2), which names the
  services and also covers traffic between hosts over LAN addresses.

Both ends of a link report it; tailmon keeps the larger reading each way, so peers that are not probed
(macOS, phones) still show up through the Linux hosts they talk to. No root needed. Not seen: UDP outside
the tailnet, and TCP connections that open and close between two samples. tailmon's own SSH sessions are
visible too (about 20 KB per host for a snapshot, ~1 KB/s for a live stream).

Cost on the probed host, measured at one sample per second with ~180 TCP sockets: about 20 ms of CPU per
sample (2 % of a core), mostly `ss`; it grows with the number of sockets. On a gated host, approve the new
probe once (`tailmon gate approve`).

### Web interfaces

tailmon has three web pages, each served by its own command on its own port; run any or all of them at once.

| Command | Port | What it shows | Listens on by default | Can change anything? |
|---|---|---|---|---|
| [`tailmon web`](#dashboard-in-the-browser) | 8767 | the `-w` dashboard: bars, history sparklines, storage, users, SLURM | `127.0.0.1` | no |
| [`tailmon htop`](#htop-of-every-host-in-the-browser) | 8766 | an htop of every host: per-core CPU, memory, processes | `127.0.0.1` + this PC's Tailscale IP | no |
| [`tailmon serve`](#sound-volume) | 8765 | a volume slider and mute button per host, plus a JSON API | every interface (`0.0.0.0`) | yes: the volume |

Which one: `web` to see how busy every host is and how it has been lately, `htop` to see *what* is
running (command lines included), `serve` to turn the sound up or down from a phone. All three take
`--port`, `--bind`, `--token` (then open `http://...:PORT/?token=TOKEN`) and `--hosts`. Their defaults
differ on purpose: `serve` is meant for any device on the LAN, `htop` for the tailnet (command lines can
hold secrets), `web` for this PC; to open `web` from another machine, give `--bind` this PC's Tailscale IP.

### Sound volume

```sh
tailmon volume                       # volume of every host
tailmon volume 40                    # set every host to 40 %
tailmon volume +5 --hosts asus       # step up (or -5 down) on one host
tailmon volume mute --exclude luzicka   # also unmute, toggle
tailmon serve                        # web page for the whole network: http://<this-pc>:8765/
tailmon serve --bind 100.x.y.z --token s3cret   # tailnet only, and http://...:8765/?token=s3cret
```

Each host's default output is driven with `wpctl` (PipeWire), `pactl` (PulseAudio), `amixer` (ALSA) or,
on macOS, `osascript`, whichever answers first, as the SSH user; nothing is installed remotely. The sound server must be running,
i.e. someone logged into a desktop session as that user. `serve` shows a slider and a mute button per host
and exposes a JSON API: `GET /api/volume` lists the hosts, `POST /api/volume/<host>` with
`{"action": "set", "value": 40}` (or `up`, `down`, `mute`, `unmute`, `toggle`, `get`) changes one.
macOS, Windows and Android hosts are included too (monitoring stays Linux-only):

- **Windows**: enable the OpenSSH server (Settings → System → Optional features → *OpenSSH Server*, then
  `Start-Service sshd; Set-Service sshd -StartupType Automatic` in an admin PowerShell). PowerShell drives
  the default playback device through the Core Audio API; nothing else to install. Set the Windows login
  in `users` in the config if it differs from yours.
- **Android**: install [Termux](https://f-droid.org/packages/com.termux/) and
  [Termux:API](https://f-droid.org/packages/com.termux.api/) from F-Droid (the same source for both), then
  `pkg install openssh python termux-api && passwd && sshd` in Termux (port 8022; add your key to
  `~/.ssh/authorized_keys`) and a `Host <phone> / Port 8022` entry in `~/.ssh/config`. This sets the media
  volume, in Android's 15 steps; Android has no mute for it, so `mute` remembers the level and sets 0.
- **iPhone**: not possible, iOS lets no app set the system volume from outside.

It listens on every interface by default with no password: anyone who can reach the port can change the
volume. Use `--token`, or `--bind` with this PC's Tailscale IP so only the tailnet can reach it.

### Dashboard in the browser

```sh
tailmon web                          # dashboard at http://localhost:8767/, sampled every 2 s
tailmon web -w 1 --hosts biatri-1,biatri-2
tailmon web --bind 100.x.y.z --token s3cret   # from the tailnet: http://...:8767/?token=s3cret
```

The same data as `-w`, in the browser: one card per host with CPU / RAM / GPU bars, sparklines of the
last 300 samples (CPU, GPU, network, disk IO), storage, logged-in users and the SLURM queue, plus
tailnet-wide totals at the top. It follows the system's light or dark theme. It listens on localhost
by default; with `--bind`, anything that can reach the address sees every host unless `--token` is set.

### htop of every host, in the browser

```sh
tailmon htop                         # opens http://localhost:8766/; other machines: http://<this-pc>:8766/
tailmon htop -w 1 --hosts biatri-1,biatri-2
tailmon htop --bind 127.0.0.1        # this PC only
```

One card per host (this one first): per-core CPU bars (a grid of small gauges past 24 cores), memory (used in
green, cache in yellow) and swap, tasks, load and uptime, then the processes with htop's columns (PID, USER,
PRI, NI, VIRT, RES, S, CPU%, MEM%, TIME+, Command). Click a column to sort every host by it, a host's name
to show it full width with all its processes, type in the filter to keep matching commands, users or PIDs.
CPU% is per core, as in htop: 400 % is four cores busy. Other users' processes are in blue. Linux hosts are
read from `/proc`; macOS ones with `ps`, `vm_stat` and `sysctl` (no per-core bars there).

Each host sends its 40 busiest processes by CPU and its 40 biggest by memory (`-n`) every 2 seconds (`-w`),
over one SSH stream, only while the page is open: after 20 seconds with no page asking (tab closed, hidden
or paused), the streams stop and the hosts do nothing; they come back when you look again. Reading `/proc`
costs about 80 ms of CPU per refresh on a host with 700 processes (4 % of a core at the 2 s default).

It listens on `127.0.0.1` and on this PC's Tailscale address, so any machine of your tailnet can open
`http://<this-pc>:8766/` (MagicDNS name) while the LAN and the internet can't reach it: command lines can hold
sensitive arguments. `--bind ADDR` listens on that address only (`127.0.0.1`: this PC only; `0.0.0.0`:
everywhere, better with `--token`). On a gated host, approve the new
script once (`tailmon gate approve`).

### Files across the tailnet

```sh
tailmon search /var/log --name '*.log'            # find matching files on every peer
tailmon search Marques -i                         # names containing 'marques', any case, under ~
tailmon search Marques -i --live                  # first 5 results on screen as they come, all in a log
tailmon grep 'ERROR|WARN' /var/log -i             # grep file contents across the tailnet
tailmon search /media --name '*.pdf' -vv --timeout 0  # live progress, no time limit
tailmon search ~/Documents --name '*invoice*' -i     # case-insensitive: also Invoice.PDF
tailmon grep --fixed-strings 'needle' /home --hosts server-1 --json
tailmon mount                                     # every peer's / at /media/tailscale/<host>
tailmon mount --path /data --hosts gpu-box,server-1
tailmon umount                                    # unmount everything under /media/tailscale
```

`search` and `grep` use the same SSH configuration as monitoring. They skip hidden files, `/proc` and
sshfs mounts below the root (peers under `/media/tailscale` can mount each other in a loop; `--boom`
lifts this guard) by default, limit output to 1,000 results, and only search online Linux and macOS peers. Use
`--hidden`, `--proc`, `--boom`, `--max-results N`, `--hosts host1,host2`, `--exclude host3`, and `--json`
as needed (`--exclude biatri-1` leaves out a host whose huge disks would make everyone wait; the `exclude`
config key does it for good). `grep`
uses Python regular expressions; use `--fixed-strings` for literal text.
`search` matches files and directories (shown with a trailing `/`); a `--name` without `*`, `?` or `[`
matches anywhere in the name, and `-i` ignores case.

`--live` shows results without waiting for the slowest host: a progress line per host and the first
5 results (`--top N`), redrawn in place, while every result is appended to a log the moment it is found
(`--log FILE`, default `~/.cache/tailmon/search-<time>.log`; follow it with `tail -f`). Ctrl-C stops all
hosts and still prints what was found. `--log` also works without `--live`.

Each host gets 300 seconds (`--timeout SEC`, `0` for no limit); a host that runs out of time keeps what
it found so far, and the error says which path it was reading. `-v` prints a per-host summary (matches,
time, walk rate, directories and files walked, depth reached below the root) on stderr. `-vv` also shows a
live progress bar per host with the walk rate, the current depth / deepest so far and the path being
searched, redrawn in place without scrolling. It costs a little extra traffic: each host sends its
position twice a second, only when it changed, which also shows where a slow disk is stuck:

```
asus             ████████████████████ 100%    699 found    1.5s   22.8k/s  done: 5366 dirs, 28871 files, depth 9
luzicka          ██████··············  31%  49954 found   56.7s    3.1k/s  depth  4/11  …/Bibliography/EPJ Applied Physics/1998
```

The walk rate (directories plus files per second) shows where searching is fast. Walking a tree is
bound by latency, not bandwidth: each directory listing is a round trip, so a host reads its own disks
far faster than another host can read them through sshfs, even on a fast LAN. Walking the same tree,
with warm caches on the host holding it:

| Tree on (link to this PC)    | walked by that host | walked here through sshfs |
|------------------------------|---------------------|---------------------------|
| asus (internet, ~20 ms)      | 165k/s              | 0.3k/s (~550× slower)     |
| biatri-1 (LAN, 0.3 ms)       | 165k/s              | 2.4k–10.5k/s (16–70× slower) |

This is why `search` and `grep` skip sshfs mounts by default: each peer searches its own drives and only
the matches cross the network.

`mount` makes the whole tailnet look like one directory tree, so any local tool works on it:

```sh
tailmon mount
ls /media/tailscale/                              # one entry per host
du -sh /media/tailscale/*/data/results            # same path on every machine
eog /media/tailscale/gpu-box/home/me/plots/*.png  # open remote files with local programs
tailmon umount
```

`mount` needs `sshfs` locally (`sudo apt install sshfs`) and a mount root you own; create it once with
`sudo install -d -o $USER -g $(id -gn) /media/tailscale`, or pick another one with `--root DIR`. Each peer is
mounted read-write as your SSH user at `/media/tailscale/<host>` (the `--path` directory, `/` by default); the
local machine gets a symlink there instead, so all hosts share one path layout. Mounts reconnect after
network drops; running `mount` again only fills in missing or stale ones. `umount` also takes `--hosts`.
Mounts don't survive a reboot: run `tailmon mount` again (e.g. from your session startup).
Don't run it with `sudo`: it must use your own SSH keys and user.

On a Mac the default root is `~/tailscale` (macOS's system disk is read-only, so there is no `/media`), and
`mount` needs FUSE-T and its sshfs: `brew install --cask macos-fuse-t/homebrew-cask/fuse-t &&
brew install macos-fuse-t/homebrew-cask/fuse-t-sshfs` (no kernel extension, no reboot). `umount` uses `umount`.

On macOS, a search over SSH can't see `~/Documents`, `~/Desktop`, `~/Downloads` and other protected
folders until you allow it: System Settings → General → Sharing → Remote Login → ⓘ → *Allow full disk
access for remote users*.

### Light LyX files over the tailnet

A LyX document whose figures sit on other machines (e.g. `/media/tailscale/luzicka/...`) opens slowly:
LyX reads every EPS through sshfs and renders it locally, and a plot exported as EPS easily weighs 10 MB.
`tailmon lyx` converts each EPS figure to `<name>.eps.png` next to it, **on the host that holds it**,
then points the document at the PNGs:

```sh
tailmon lyx -n talk.lyx       # dry run: which figures, on which hosts
tailmon lyx talk.lyx          # convert and repoint (previous version kept as talk.lyx~)
tailmon lyx --back talk.lyx   # point at the original EPS files again, e.g. for print quality
```

```
talk.lyx
  luzicka      converted     12.1M -> 61.5K   3eV-1600.0nm_TwoBandsOnePhoton.eps
talk.lyx: 3 figure(s), 1 EPS on luzicka; repointed 1 to PNG, 12.1M of EPS -> 61.5K of PNG
```

- Paths under an sshfs mount (`tailmon mount`) are converted by that host over SSH with Ghostscript, so
  the EPS never crosses the network; other paths are converted locally. Hosts work in parallel.
- A PNG newer than its EPS is reused, so running it again is cheap; `--force` converts again.
- The PNG carries the EPS's physical size (`--dpi`, default 150), so `width`, `height` and `scale` in LyX
  stay right. PNGs also let pdfLaTeX compile the document directly.
- A figure that cannot be converted (missing EPS, no `gs` on the host, read-only directory) keeps its EPS
  and is reported; the exit status is then 1.
- If LyX has the file open, use *File ▸ Revert to Saved* afterwards.

Needs `gs` (Ghostscript) and `python3` on each host holding figures.

### Sharpness of every machine

`tailmon sharpness` scores how well each online Linux or macOS machine is set up for remote work, by running
[BorderlineComputing](https://github.com/tjyderrien/BorderlineComputing)'s `env-sharpness.py` on it (piped over
SSH through a login shell, so the machine's own PATH counts; nothing is installed):

```sh
tailmon sharpness                     # one row per machine: role, 7 category scores, overall, target
tailmon sharpness --hosts asus,mac-mini -n 10
tailmon sharpness --servers biatri-1,biatri-2   # what each workstation is checked against
tailmon sharpness --json
```

```
                 role            net   login     ssh   files   tools   shell toolkit  OVERALL  target
asus             workstation     100     100     100     100     100     100      71     95.9  above 90
biatri-1         server          100      75      20     100      88      37       -     69.9  BELOW 80
```

Each machine is judged on what it is for: a `workstation` (target 90) must reach, log in to and mount the others;
a `server` (80) needs good SSH and shell settings; `hpc` (70), a shared computing centre without sudo, only what one
user can set up in `$HOME`. The machine guesses its role; set it with `"roles"` in the config. Only machines below
their target get a list of fixes, and `setup-env.py` from BorderlineComputing applies the fewest that clear it.
`env-sharpness.py` is found as `env-sharpness` on the PATH or through `"env_sharpness"` in the config.

### Tasks each host ran

```sh
tailmon tasks                    # the last 3 Todoist tasks each host ran
tailmon tasks -n 5 --hosts biatri-2,bumblefoot
tailmon tasks --json             # with session IDs, folders, start and end times, cost
```

Lists the tasks that [`claude-explorer dispatch`](https://github.com/tjyderrien/ClaudeXplorer) handed to
Claude Code agents, grouped by host, newest first, with their state (`running`, `done`, `failed`, `limit`),
cost, and the Claude session (its hash, as in `claude-explorer`) and folder the agent worked in. Tailnet hosts that ran nothing are listed as `no task`. The data comes from the comments dispatch
posts on each task ("Agent started on …", "Agent on …"), for open tasks labelled `@claude-running`,
`@claude-done` or `@claude-failed`, and for tasks you ticked off in the last `--days` days (default 60,
shown as `[closed]`).

It only reads: nothing is changed in Todoist or on the hosts. It uses `TODOIST_API_TOKEN`, or `todoist_token`
in `~/.config/tailmon.json` or `~/.config/claude-explorer.json`.

### Gate: hosts approve what tailmon runs

By default tailmon logs in with your normal SSH key, which can run anything on the host. With a gate, it
uses a key of its own that each host ties, in `~/.ssh/authorized_keys`, to a small forced command (the
gate) instead. The gate reads the script tailmon sends, and runs it only if its SHA-256 is in the host's
`~/.config/tailmon/approved`; anything else (a shell, another script, port forwarding, a terminal) is
refused and logged in `~/.config/tailmon/gate.log`. So a stolen or misused tailmon key can only run the
scripts the host approved, and a changed tailmon has to be approved again.

```sh
tailmon gate install                 # every online Linux, macOS and Android host (or --hosts a,b)
tailmon gate status                  # ask each gate, with the gate key, whether it runs this tailmon
tailmon gate approve                 # after updating tailmon.py: approve its new scripts
tailmon gate hashes                  # the SHA-256 to approve by hand on a host
tailmon gate remove --hosts asus     # back to your normal login on that host
```

`install` logs in once with your normal key. It creates the gate key `~/.ssh/tailmon_gate` here if
needed, copies the gate to `~/.local/share/tailmon/gate.py` on each host, approves this tailmon's four
scripts (monitoring probe, file tool, volume, htop) and adds one line to `authorized_keys`, after a backup
(`authorized_keys.before-tailmon`):

```
restrict,command="/usr/bin/python3 /home/you/.local/share/tailmon/gate.py" ssh-ed25519 AAAA… tailmon-gate@pc
```

The forced command uses the absolute path of `python3` as the host's login shell finds it, since `sshd`
runs it with a bare `PATH` (Homebrew's `/opt/homebrew/bin` or Termux's would be missed). Gated hosts are
listed in `gate_hosts` in the config. tailmon then reaches them with the gate key only
(`IdentitiesOnly=yes`, no shared `ControlMaster` connection) and a command only the gate understands, so
if a host lets the connection in with another key, the command fails instead of running unchecked.

On a host, its owner can manage the gate without tailmon (use the `python3` from the `authorized_keys` line):

```sh
python3 ~/.local/share/tailmon/gate.py list             # approved scripts, latest runs and refusals
python3 ~/.local/share/tailmon/gate.py approve <sha256> [name]
python3 ~/.local/share/tailmon/gate.py revoke <sha256>
```

Your normal key keeps working for your own logins, and `mount` still uses it: SFTP gives access to all
files, which a gate can't narrow down. Windows hosts have no gate yet and keep the normal key.

### Same version everywhere

`tailmon --version` prints this tailmon's version. `tailmon version` asks every online Linux and macOS host,
this one included, which tailmon it has installed (the one its login shell finds, else `~/.local/bin/tailmon`):

```
$ tailmon version
tailmon 1.1 (/home/me/TailScale-Monitor/tailmon.py)
laptop           1.1
server-1         1.0    older
server-2         -      not installed (no tailmon on the login PATH or in ~/.local/bin)
```

It exits with status 1 when a host differs, so it can run from cron. Copies from before 1.0 show as
`older than 1.0 (no --version)`.

## Versioning

tailmon's version is `X.Y`, in `__version__` at the top of `tailmon.py`, and each release is tagged `vX.Y`.

- **X**, the major version, goes up when a change breaks compatibility: a subcommand or option is removed or
  renamed or its meaning changes, a config key in `~/.config/tailmon.json` must be edited, the `--json` or
  `--log` output changes in a way that breaks its readers, or hosts must re-run `tailmon gate install` (the
  gate's protocol changed). Y then restarts at 0: 1.4 → 2.0.
- **Y**, the minor version, goes up for every other change: new subcommands, options or fields, fixes,
  speedups, documentation. 1.4 → 1.5.

A change to one of the scripts sent to the hosts (probe, file tool, volume, htop) is minor, but gated hosts
must approve it once with `tailmon gate approve`.

Bump the version in the commit that makes the change; the commit message says what broke when X goes up.
Run the same version on every machine: `tailmon version` shows the ones that differ.

## Configuration

Optional, in `~/.config/tailmon.json`. Any key you set overrides the built-in default:

```json
{
  "users": {"gpu-box": "alice"},
  "default_user": "admin",
  "identity": "~/.ssh/id_ed25519",
  "exclude": ["printer-pi"],
  "sample_seconds": 1.0,
  "discover_seconds": 30.0,
  "temp_high": {"disk": 55, "nvme": 70},
  "temp_warn_margin": 10.0,
  "gate_key": "~/.ssh/tailmon_gate",
  "gate_hosts": ["asus", "mac-mini"]
}
```

| Key                | Meaning                                                                                  |
|--------------------|------------------------------------------------------------------------------------------|
| `users`            | SSH user per Tailscale hostname                                                          |
| `default_user`     | SSH user for hosts not listed in `users` (default `null`: your `~/.ssh/config` / local username) |
| `identity`         | SSH private key passed with `-i` (default `null`: your usual SSH keys / agent)           |
| `exclude`          | Tailscale hostnames never to probe                                                       |
| `env_sharpness`    | BorderlineComputing's `env-sharpness.py`, run by `sharpness` (default `null`: `env-sharpness` on the PATH) |
| `roles`            | Role per Tailscale hostname for `sharpness`: `workstation`, `server` or `hpc` (default: each machine guesses) |
| `sample_seconds`   | Measurement window for rates (CPU %, disk / network throughput) in snapshot mode         |
| `discover_seconds` | In watch mode, how often to re-run `tailscale status` to find new or departed hosts      |
| `temp_high`        | Temperature limits in °C by kind (`cpu`, `gpu`, `disk`, `other`) or chip (`nvme`, `coretemp`, `nvidia`, …; a chip beats its kind), replacing the sensor's own limit (default `{}`) |
| `temp_warn_margin` | A sensor turns yellow this many °C below its limit (default `10`)                        |
| `gate_key`         | tailmon's own SSH key for gated hosts (default `~/.ssh/tailmon_gate`, created by `tailmon gate install`) |
| `gate_hosts`       | Hosts reached through their gate, kept up to date by `tailmon gate install` / `remove` (default `[]`) |
| `kwh_price`        | Price of a kWh, all in (energy, distribution, taxes), for the cost per 24 h (default `6.0`) |
| `currency`         | Its currency (default `"CZK"`)                                                           |
| `power`            | Power in W of hosts you measured yourself (plug meter), replacing tailmon's reading (default `{}`) |
| `flows`            | Show the FLOWS section in the monitor without `--flows` (default `false`)                |

tailmon runs `ssh <short-name>` with the Tailscale address pinned as `HostName`, so `Host <short-name>` entries in
`~/.ssh/config` (`User`, `IdentityFile`, …) apply as they would for a plain `ssh <short-name>`.
SSH connects with `BatchMode=yes` (it never prompts) and `StrictHostKeyChecking=accept-new`.

Nothing is required: with no config file, tailmon connects to each host the way a plain `ssh <host>` would.

## What is measured

| Row    | Source                                                                                          |
|--------|-------------------------------------------------------------------------------------------------|
| CPU    | `/proc/stat`, over the sample interval; plus core count and load average                        |
| RAM    | `/proc/meminfo`: used = total − `MemAvailable`; swap                                            |
| GPU    | `nvidia-smi`: utilization and memory per GPU                                                    |
| TEMP   | `/sys/class/hwmon` (`/sys/class/thermal` if empty) and `nvidia-smi`: hottest reading per chip, against its limit |
| IO     | `/proc/diskstats` (physical disks only) and `/proc/net/dev` (excluding `lo`, docker, veth, bridges, tailscale) |
| HDD    | `statvfs` on local filesystems ≥ 1 GiB (ext*, xfs, btrfs, zfs, …), with inode usage when the FS reports it, plus a per-host total |
| (Mac)  | when tailmon itself runs on macOS, the local machine is probed too: CPU from `host_statistics`, RAM from `vm_stat` (used = app memory + wired + compressed, as in Activity Monitor), IO from `ioreg` and `netstat -ibn`, HDD from `mount` (an APFS container counted once) |
| TOTAL  | storage summed over all hosts, shown only when at most one Linux host is offline or unreachable (then marked incomplete). Excluded and non-Linux peers don't count |
| USERS  | `who`: interactive logins; people other than the SSH user are highlighted                        |
| POWER  | the server's power meter (`/sys/class/hwmon/*/power1_average`), a discharging battery, a Mac's `AppleSmartBattery` telemetry, or an estimate from RAPL (measured, or PL1 and load), RAM, disks, `nvidia-smi` and `amdgpu` |
| FLOWS  | with `--flows`: tailscaled's per-peer byte counters and `ss -ti` TCP sockets, merged from both ends of each link |
| SLURM  | `sinfo` / `squeue`, when installed (refreshed at most every 10 s): node state and CPU allocation, then the job queue. Hosts reporting the same cluster show it once |

## License

[MIT](LICENSE)

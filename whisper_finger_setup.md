# Talk Caret: setup from a bare machine (whisper-finger)

This tutorial sets up Talk Caret from the `whisper-finger` repository, from nothing:

- the **dictation server** (Parakeet and Whisper models, built on whisper.cpp) on **MicroK8s + Juju** on a machine with an NVIDIA GPU,
- reachable **only over WireGuard**,
- and the **clients**: a Linux desktop daemon, an Android app and a widget.

The repository's own `README.md` has the overview. The design reasons are in `client/DESIGN.md` of that repository.

Every step comes from a working installation, but the procedure has not been run start to finish on a blank machine. Steps marked *(untested)* have not been run at all.

```
client ──WireGuard──► 10.8.1.4:8080 ──MetalLB──► dictation-server pod ──Vulkan──► GPU
```

| Machine | Role | Needs |
| --- | --- | --- |
| **server** | runs everything | Ubuntu, NVIDIA GPU, 40 GB free disk, on the WireGuard network |
| **workstation** | builds and deploys | the repository, Multipass, Juju client, WireGuard |
| **build VM** | Multipass VM on the workstation | 4 CPUs, 8 GB RAM, 40 GB disk |
| **client** | dictation (may be the workstation) | WireGuard, sections 9 to 10 |

> The server has **no authentication**. Anyone who can reach its address can use it, so keep that address on WireGuard only.

---

## Values to replace

Every example uses these values. Replace them with yours before running anything.

| Value used here | Meaning |
| --- | --- |
| `cluster-root.home` | server's name; must resolve on the server, workstation and build VM |
| `10.8.1.2` | Juju controller (port 17070) |
| `10.8.1.4` | dictation server (port 8080). Also in `redeploy.sh` |
| `dictation-server.home` | its DNS name, pointing at `10.8.1.4`: the clients' default address (a setting in both) |
| `git.home`, `OWNER` | your Gitea and its user, for releases (section 11); `publish.sh` takes both from the git remote |
| `10.8.1.2-10.8.1.254` | MetalLB pool: free addresses inside your WireGuard range |
| `copilot-sandbox` | build VM's name |

WireGuard peers must route the pool to the server. Put it (for example `10.8.1.0/24`) in the clients' `AllowedIPs`.

---

## 1. Server: GPU driver

Check that the CPU has the instruction sets the model needs. All four must appear. In a VM, set the CPU type to `host`:

```bash
grep -owE 'avx|avx2|fma|f16c' /proc/cpuinfo | sort -u
```

Install the full driver, not `nvidia-headless-*` (which lacks Vulkan):

```bash
sudo apt install nvidia-driver-580-server
sudo reboot
```

Then verify:

```bash
nvidia-smi
ls /usr/share/vulkan/icd.d/ | grep nvidia
```

Driver branch 580 is the last one for Maxwell cards (GTX 9xx). Newer cards can use a newer branch.

---

## 2. Server: MicroK8s

MicroK8s must be the **classic** snap. The strict build cannot run the GPU operator.

```bash
sudo snap install microk8s --classic --channel=1.35/stable
sudo usermod -aG microk8s $USER && newgrp microk8s
microk8s status --wait-ready
microk8s enable dns hostpath-storage registry
microk8s enable metallb:10.8.1.2-10.8.1.2
```

The one-address pool is temporary. It makes sure the Juju controller gets `10.8.1.2`. Section 4 widens it.

### If a DNS server only answers for a private zone

Here the router (`10.8.0.1`) answers only `.home`. Pods may then fail with `REFUSED`, because CoreDNS forwards to the host's resolver list and picks one at random. Give that server only its zone.

With WireGuard, edit `/etc/wireguard/wg1.conf` and, in the `[Interface]` section, replace `DNS = 10.8.0.1` with:

```ini
PostUp = resolvectl dns %i 10.8.0.1; resolvectl domain %i ~home
PreDown = resolvectl revert %i
```

Then restart the tunnel and CoreDNS:

```bash
sudo systemctl restart wg-quick@wg1
microk8s kubectl -n kube-system rollout restart deploy coredns
grep nameserver /run/systemd/resolve/resolv.conf   # must no longer list 10.8.0.1
```

Or, only inside the cluster, add a block for the private zone to CoreDNS and name the public resolvers in the default block:

```bash
microk8s kubectl -n kube-system edit cm coredns
```

```
home:53 {
    errors
    cache 30
    forward . 10.8.0.1
}
.:53 {
    ...
    forward . 1.1.1.1 8.8.8.8
    ...
}
```

---

## 3. Server: container registry

The MicroK8s registry speaks plain HTTP, so containerd must be told to accept it:

```bash
getent hosts cluster-root.home
D=/var/snap/microk8s/current/args/certs.d
D=$D/cluster-root.home:32000
sudo mkdir -p "$D"
sudo tee "$D/hosts.toml" >/dev/null <<'END'
server = "http://cluster-root.home:32000"

[host."http://cluster-root.home:32000"]
  capabilities = ["pull", "resolve"]
END
```

> The registry has no authentication and listens on every address of the server. Whoever can push to it decides what runs. Block port 32000 from untrusted networks in your firewall.

---

## 4. Server: Juju

```bash
sudo snap install juju --channel=3.6/stable
mkdir -p ~/.local/share/juju
microk8s config | juju add-k8s mk8s --client
juju bootstrap mk8s cluster \
  --config controller-service-type=loadbalancer
```

The cloud must not be called `microk8s`, because Juju reserves that name.

Then keep the controller's address and widen the MetalLB pool:

```bash
K="microk8s kubectl"
$K -n controller-cluster annotate svc controller-service \
  metallb.universe.tf/loadBalancerIPs=10.8.1.2 --overwrite
$K -n metallb-system patch ipaddresspool \
  default-addresspool --type merge \
  -p '{"spec":{"addresses":["10.8.1.2-10.8.1.254"]}}'
$K -n controller-cluster get svc controller-service
```

`EXTERNAL-IP` must be `10.8.1.2`. Create the model and set a password for remote login:

```bash
juju add-model dictation mk8s
juju change-user-password admin
```

---

## 5. Server: GPU in Kubernetes

```bash
microk8s enable nvidia --gpu-operator-driver host
watch microk8s kubectl get pods -n gpu-operator-resources
```

If that namespace is empty, use `microk8s kubectl get pods -A`. Once the pods are `Running` or `Completed`, turn off the monitoring component (it does not support Maxwell cards) and check the result:

```bash
microk8s kubectl patch clusterpolicy cluster-policy \
  --type merge \
  -p '{"spec":{"dcgmExporter":{"enabled":false}}}'

microk8s kubectl get node -o \
  jsonpath='{.items[0].status.allocatable.nvidia\.com/gpu}{"\n"}'
```

The last command must print `1` (one per GPU). Nothing else may be using the GPU.

---

## 6. Workstation: tools and the build VM

Install the tools and log in to the controller:

```bash
sudo snap install multipass
sudo snap install juju --channel=3.6/stable
juju login -u admin 10.8.1.2:17070 -c cluster
juju models
```

`juju models` must list `dictation`.

Create the build VM and mount the repository in it. Run this from the repository's folder, somewhere under your home:

```bash
VM=copilot-sandbox
multipass launch 24.04 --name $VM \
  --cpus 4 --memory 8G --disk 40G
multipass exec $VM -- sudo snap install lxd
multipass exec $VM -- sudo lxd init --auto
multipass exec $VM -- sudo usermod -aG lxd ubuntu
multipass exec $VM -- sudo snap install rockcraft --classic
multipass exec $VM -- sudo snap install charmcraft --classic
multipass mount "$PWD" $VM:/home/ubuntu/whisper-finger
multipass restart $VM
multipass exec $VM -- ls
multipass exec $VM -- curl -s http://cluster-root.home:32000/v2/_catalog
```

`ls` must list the repository, because `multipass exec` starts in the VM's copy of the current folder. The last command must print JSON.

---

## 7. Workstation: build and deploy

Check that the scripts are executable:

```bash
ls -l redeploy.sh charm/src/charm.py rock/files/dictation-entrypoint
```

All three must be executable (`chmod +x` if not). Also check that `loadbalancer-ip` in `redeploy.sh` is your address.

Then build and deploy:

```bash
./redeploy.sh
juju status -m cluster:dictation --watch 5s
```

The first run builds the image and the charm, pushes the image and deploys. For a server with another name, run `REGISTRY=name:32000 ./redeploy.sh`.

The pod restarts once to get the GPU, then downloads the model (488 MB). The application becomes `active`.

### Choose the models

Use one model per language:

- **Parakeet** (637 MB, 1.9 s for 11 s of speech on a GTX 960M) for everything it knows.
- A **Whisper** model for Chinese, which Parakeet does not know.

```bash
juju config -m cluster:dictation dictation-server \
  models="auto=parakeet-tdt-0.6b-v3-q8_0 zh=small"
```

- `auto` means the model detects the language. Parakeet always does, for 25 European languages. The first entry also takes every language not listed.
- The clients offer exactly these languages. They read `/info.json`.
- Only one model is on the GPU at a time. A request in the other language loads its model from disk first.
- `prompts` (default `zh=以下是普通话的句子。`) steers Chinese output to Simplified characters. See `juju config ... prompts` for details.

---

## 8. Check the server

On the server:

```bash
microk8s kubectl -n dictation get svc dictation-server-lb
microk8s kubectl -n dictation logs dictation-server-0 \
  -c dictation | grep -iE 'using vulkan|gpu found'
```

The Service must show `10.8.1.4`, and the log must contain `using Vulkan0 backend`. `no GPU found` means it fell back to the CPU. The text is still right, but much slower.

### DNS name

Give the server a name in your DNS. Here the router (`10.8.0.1`) answers `.home`, so add a host record `dictation-server.home` → `10.8.1.4`. With dnsmasq, that is the line:

```
address=/dictation-server.home/10.8.1.4
```

Other routers have a "static DNS" or "hosts" page. The clients use the name, so the address can change later without rebuilding them.

### From a client, over WireGuard

```bash
getent hosts dictation-server.home
W=https://github.com/ggml-org/whisper.cpp/raw/v1.9.5
curl -sfLo jfk.wav $W/samples/jfk.wav
time curl -s http://dictation-server.home:8080/inference \
  -F file=@jfk.wav -F response_format=text
```

Run it twice. The first request after a start is about 6 s slower. On a GTX 960M this 11 s clip takes about 3 s after that.

---

## 9. Desktop client (Linux, X11)

Install it on the machine you dictate on (Debian, Ubuntu, Parrot and similar).

### Option A: from the apt repository

Use this once a version is published (section 11). It also brings updates with `apt upgrade`:

```bash
G=http://git.home/api/packages/OWNER/debian
K=/etc/apt/keyrings/talk-caret.asc
sudo curl -fsSo $K $G/repository.key
echo "deb [signed-by=$K] $G stable main" |
  sudo tee /etc/apt/sources.list.d/talk-caret.list
sudo apt update && sudo apt install talk-caret
```

### Option B: build it here

Needs only `dpkg-deb`. The package goes into `dist/`:

```bash
client/desktop/build-deb.sh 0.2.0
sudo apt install ./dist/talk-caret_0.2.0_all.deb
```

### Start it

The package brings its dependencies and works with any release that has Python 3.11 or newer. It starts nothing by itself:

```bash
talk-caret daemon
talk-caret autostart on     # start the daemon at each login of this user
talk-caret status           # must show the daemon and the server "ready" (exit code 0)
```

`autostart on` writes `~/.config/autostart/talk-caret.desktop`; `autostart off` removes the start at login.

To remove it: `talk-caret autostart off`, then `sudo apt purge talk-caret`.

To run from the repository without building, install the packages named in `build-deb.sh` and start `client/desktop/talk-caret daemon`.

### Hotkeys

| Default hotkey | Does |
| --- | --- |
| Ctrl+Alt+R | start (record), in the chosen language |
| Ctrl+Alt+L | choose the next language the server offers (for example `auto`, `zh`); shown briefly |
| Ctrl+Alt+S | stop |
| Ctrl+Alt+X | cancel: drop what has not been typed yet |

The languages are those of the server's `models` setting. `talk-caret status` lists them.

### How text is delivered

Text appears at the cursor while you talk. If the cursor is not in a text field, or you switch windows before the text arrives, it goes to a small pad window instead. The clipboard is only used where the client cannot tell whether a text field has focus. The daemon logs where each piece went and why, never the text itself. `talk-caret pad` shows the pad.

### Command line

| Command | Does |
| --- | --- |
| `start [LANG]`, `stop`, `toggle`, `cancel` | what the hotkeys do |
| `language [LANG]` | the next language the server offers, or the one given |
| `file FILE...` | transcribe recordings in any format `ffmpeg` reads (`-` for stdin). `--start 1:30` begins there, for example after an error. Text goes to stdout |
| `cache`, `cache N`, `cache clear` | the last transcripts (100 by default, `cache.size`): list them, print one (0 is the oldest, -1 the newest), or forget them |
| `last` | the newest transcript |
| `retry` | send again what the server did not take (kept in `~/.local/state/talk-caret/failed`) |
| `language [LANG]` without the daemon | saves the choice for its next start |
| `server` | the server, read now from `/info.json`: per language its model, piece length and hotkeys |
| `status` | the daemon, and the same information about the server |
| `keys`, `keys add KEYS ACTION [LANG]`, `keys remove KEYS`, `keys free` | the hotkeys. `free` lists combinations the desktop does not use (GNOME's shortcuts, read with `gsettings`, Ubuntu's and your own included). `add` refuses one the desktop uses; `--force` insists |
| `config` | where the settings are, and whether they are valid |

Exit codes: 0 done, 1 failed (also: not recording, or daemon not running), 2 wrong usage.

Only the recording commands need the daemon. It holds the microphone between `start` and `stop`, owns the hotkeys and the pad, and types what arrives after `stop`. The CLI talks to it over a Unix socket (`$XDG_RUNTIME_DIR/talk-caret.sock`, readable only by you): one line per command, one JSON reply. Everything else reads the settings, `/info.json` and the cache itself on each run.

### Settings

Settings are optional, in `~/.config/talk-caret/config.toml`. The defaults are in `client/desktop/talk_caret/config.py`:

```toml
[server]
url = "http://dictation-server.home:8080"  # plain http only to LAN/VPN addresses; else https://

[cache]
size = 100                        # transcripts kept for `talk-caret cache`; 0 = none

[hotkeys]                         # replaces all the defaults
"f9" = "start"                    # the chosen language
"shift+f9" = "start zh"           # or a fixed one the server offers
"f10" = "stop"
"ctrl+f10" = "cancel"

[delivery]
unknown = "paste"                 # text field or not? paste, type or pad

[delivery.apps]                   # per window class: xprop WM_CLASS, second name, lower case
slack = "paste"
```

Wayland and macOS have no adapter yet. Bind your own keys to `talk-caret start` and `talk-caret stop` in the desktop's settings, and the text goes to the pad. Wayland needs XWayland for it, which most desktops provide by default.

### Desktop troubleshooting

| Symptom | Cause or check |
| --- | --- |
| `... is taken by another program`, or `also the desktop's ...` | choose another combination. `talk-caret keys free` lists unused ones |
| Never see the pad | `talk-caret status` must say `pad ok`; try `talk-caret pad`. If it is OK, everything was typed |
| `server ... not reachable` | WireGuard is down, or the server is still loading its model |
| `plain http only to LAN/VPN addresses` | the address is public: use https, or the VPN address |
| Text goes to the pad in an app where it should not | set `[delivery.apps]` to `type` or `paste` for that app |
| A failed recording | `talk-caret retry` sends it again. Audio is kept in `~/.local/state/talk-caret/failed` |
| `setting server.prompt is no longer used` | remove it. Prompts are set per language on the server (`juju config ... prompts`) |

---

## 10. Android client

Needs Android 10 or newer, and the WireGuard app with `10.8.1.0/24` in the peer's `AllowedIPs`. Without it, the phone reaches `10.8.0.x` but not the server.

### Install

In [Obtainium](https://obtainium.imranr.dev), add the app with the releases page `http://git.home/OWNER/talk-caret/releases` (section 11). If Obtainium does not recognise the address as Gitea or Forgejo, choose the source type "HTML" for the same page. The repository must be readable without login, or you must give Obtainium a token. Obtainium then offers updates. *(untested with this Gitea)*

To install an APK without Obtainium, copy it to the phone and open it, or use `adb install -r` with USB debugging on.

### Using the app

- **App:** the orange button records (a timer and a level meter show while recording), and a second tap stops. Tap a transcript to copy it. Hold it to show all, share or delete (with Undo). 🔍 searches, 📁 picks a recording, ⚙ opens settings. Everything stays in the app. Audio that could not be sent is kept, with a button to send it again.
- **Widget:** long-press the home screen, choose Widgets → Talk Caret, and drag the round button into place. Tap it to record (the button turns red and a notification offers Stop). Tap again to copy the text to the clipboard. It is also saved in the app and shown in a notification. Allow the microphone in the app first.
- **Language:** the button left of the record button cycles the languages the server offers (for example AUTO, ZH). It is hidden when the server offers only one. Chinese text is joined without spaces.
- **Recordings:** share an audio or video file to Talk Caret, open it with Talk Caret, or press 📁. The file is decoded on the phone and sent in pieces, with a notification showing progress and a Cancel button. If the network or the server fails, the app stops and keeps its place. **Retry** (in the app or the notification) continues from the last piece that came back. **Keep text** saves what has arrived so far. The app keeps its own copy of the audio until then. The language switch is hidden when the server detects the language itself.
- **⚙ Settings:** the server address (checked on Save), the app version, the length of recording pieces (to measure the server), the times of the last recordings, keyboard settings, and **All…** to share or delete every transcript. Plain `http://` is allowed only to LAN and VPN addresses. Anything else must be `https://`.
- **Voice keyboard:** ⚙ → Keyboard settings, enable "Talk Caret voice", and pick it with the keyboard switcher in any text field. Open the app once first to grant the microphone permission. It is off in password fields.

### Build

Builds on any Linux machine, needing about 5 GB of tools outside the repository. Android Studio works too: open `client/android`.

```bash
sudo apt install openjdk-17-jdk-headless unzip
D=~/android
mkdir -p $D/sdk/cmdline-tools && cd $D
G=https://dl.google.com/android/repository
curl -fLo t.zip $G/commandlinetools-linux-13114758_latest.zip
unzip -q t.zip
mv cmdline-tools sdk/cmdline-tools/latest
export ANDROID_HOME=$D/sdk
$D/sdk/cmdline-tools/latest/bin/sdkmanager --licenses
$D/sdk/cmdline-tools/latest/bin/sdkmanager \
  "platforms;android-36" "build-tools;35.0.0"
```

Java 21 works where 17 is not packaged. Gradle itself comes through `./gradlew`.

### Signing key

Make the signing key once, on the machine that keeps it. It needs `keytool` or just `openssl`.

> **Back it up with its password.** An update signed with another key is refused, and then the app must be removed first, along with its transcripts.

```bash
client/android/build.sh key
```

The key is stored at `~/.local/share/talk-caret/android-release.p12` (or the path in `TC_KEYSTORE`).

### Build the APK

With `ANDROID_HOME` set as above:

```bash
client/android/build.sh 0.2.0
```

Or keep the key on the host and build in the Multipass VM (the tools live in the VM's `~/android/sdk`). The key goes through a pipe and exists in the VM only in memory during the build:

```bash
client/android/build-in-vm.sh 0.2.0
```

Both run the unit tests and write `dist/talk-caret-0.2.0.apk`, signed. Every release needs a higher version number.

Moving from an APK built with the debug key (the first test builds) to the release key: share the transcripts (⚙, All…), uninstall the app, then install the release.

---

## 11. Releases

### Gitea requirements

- Gitea **1.20 or newer** (for the Debian registry; this installation runs 1.22.6).
- **Anonymous reading**, or apt and Obtainium cannot fetch anything:
  - set `REQUIRE_SIGNIN_VIEW = false` under `[service]` in `app.ini`, then restart Gitea;
  - set the owner's profile visibility to Public (packages follow it);
  - make the `talk-caret` repository public. Private repositories stay private.

Check without a token:

```bash
curl -s http://git.home/api/v1/version
curl -s -o /dev/null -w '%{http_code}\n' http://git.home/OWNER/talk-caret/releases
```

The first prints the version. The second prints `200`. The message "Only signed in user is allowed to call APIs" means the setting is still on.

This Gitea answers on `http://` only, which is why the commands in sections 9 and 10 use `http`.

### Publish a version

One version number is used for both clients. Commit and push first. Then, with a Gitea access token (scopes: package and repository, write) stored in `~/.config/talk-caret/gitea-token` (mode 600) or in `GITEA_TOKEN`:

```bash
client/desktop/build-deb.sh 0.2.0
client/android/build.sh 0.2.0
client/publish.sh 0.2.0
```

Or all three at once, with the APK built in the VM (see `build-in-vm.sh`):

```bash
client/release.sh 0.2.0
```

`publish.sh` uploads the `.deb` to Gitea's Debian registry (distribution `stable`, component `main`; Gitea signs the repository). It creates the release `v0.2.0` for the pushed commit with the APK and the `.deb`. It takes the Gitea host from the git remote, over `https://`, or over `http://` when https does not connect. Set `GITEA_URL` to override. A version is uploaded only once.

*(Tested against a stand-in server, not yet against Gitea.)*

---

## 12. Server API

For other clients. All inference goes through this API:

| | |
| --- | --- |
| Transcribe | `POST http://10.8.1.4:8080/inference`, multipart form |
| `file` | WAV, MP3, FLAC or OGG; 64 MB at most |
| `language` | one of `/info.json`'s `languages`; picks the model. Other values go to the first model |
| `response_format` | `json` (`{"text": ...}`, the default) or `text` |
| What it offers | `GET /info.json`: `languages`, `models` and `max_seconds` per language (the longest piece to send) |
| One at a time | requests queue on the server; another language may first load its model |
| Ready? | `GET /health` answers 200 once the first model is loaded |

---

## 13. Everyday use

| Task | Command |
| --- | --- |
| Update after changing `rock/` | `./redeploy.sh rock` |
| Update after changing `charm/` | `./redeploy.sh charm` |
| Change the models | `juju config -m cluster:dictation dictation-server models="auto=small"` |
| See which languages it offers | `curl -s http://dictation-server.home:8080/info.json` |
| Change the address | `juju config -m cluster:dictation dictation-server loadbalancer-ip=10.8.1.5` |
| Server log | `microk8s kubectl -n dictation logs dictation-server-0 -c dictation -f` |
| Charm log | `juju debug-log -m cluster:dictation --replay` |
| Remove, with the models | `juju remove-application -m cluster:dictation dictation-server --destroy-storage` |

Model names are those of `ggml-<model>.bin` at <https://huggingface.co/ggerganov/whisper.cpp>, or `parakeet-...` from <https://huggingface.co/ggml-org/parakeet-GGUF>. Both run in `dictation-server` (`rock/dictation-server/`, built on whisper.cpp). Measured speeds and error rates are in the charm's `models` description: `juju config -m cluster:dictation dictation-server`.

---

## 14. Troubleshooting

| Symptom | Cause or check |
| --- | --- |
| GPU operator: `path "/" is mounted on "/" but it is not a shared or slave mount` | MicroK8s is the strict build. `snap list microk8s` must say `classic` |
| `juju add-k8s`: `is the name of a built-in cloud` | use a name other than `microk8s` |
| `hook failed: install` | `charm/src/charm.py` is not executable. Fix it, then `cd charm`, pack, and `juju refresh -m cluster:dictation dictation-server --path ./dictation-server_amd64.charm --force-units` |
| `blocked: run: juju trust ...` | run that command |
| `allocating`, no pod | `juju resources -m cluster:dictation dictation-server`: `-` means no image. Use `./redeploy.sh rock` |
| Pod `Pending`, `Insufficient nvidia.com/gpu` | another pod holds the GPU, or section 5 is not finished |
| `ImagePullBackOff` | section 3, on the server |
| Stays at `loading ...` | the model download. Read the server log. `curl: (6)` or `(7)` means DNS: see section 2 |
| `no GPU found` | `juju debug-log`. The charm patches the StatefulSet for the GPU: run `juju trust`, see section 5 |
| No answer from a client | WireGuard `AllowedIPs`; `get svc dictation-server-lb`; `getent hosts dictation-server.home` |
| Too slow | use a smaller model, for example `base.en` (English only) |
| Parakeet log says `wrong script, retried` | it heard Cyrillic or Greek and retried. If `still wrong` appears often, use a Whisper model with `language` |
| Phone reaches `10.8.0.1` but not `10.8.1.4` | the tunnel's `AllowedIPs` lacks `10.8.1.0/24` |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/krusader-banner-dark.png">
    <img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/krusader-banner.png" alt="Krusader" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/junkerderprovinz/krusader/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/krusader/build.yml?branch=main&label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/krusader/actions/workflows/lint.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/krusader/lint.yml?branch=main&label=Lint&style=for-the-badge&logo=githubactions&logoColor=white" alt="Lint" height="36"></a>&nbsp;
  <a href="https://hub.docker.com/r/junkerderprovinz/krusader"><img src="https://img.shields.io/docker/pulls/junkerderprovinz/krusader?style=for-the-badge&logo=docker&logoColor=white&label=Pulls&color=1d99f3" alt="Docker Pulls" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/krusader/pkgs/container/krusader"><img src="https://img.shields.io/badge/Arch-amd64%20%7C%20arm64-success?style=for-the-badge&logo=linux&logoColor=white" alt="Arch" height="36"></a>&nbsp;
  <a href="https://github.com/selkies-project/selkies"><img src="https://img.shields.io/badge/Web-Selkies-3daee9?style=for-the-badge&logo=kde&logoColor=white" alt="Selkies" height="36"></a>&nbsp;
  <a href="#4-what-it-does"><img src="https://img.shields.io/badge/Languages-33-3daee9?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Languages" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white" alt="License: AGPL-3.0" height="36"></a>
</p>

<br>

<p align="center">
A modern, plug-and-play Docker image for <b>Krusader</b> on Unraid. Twin-pane file
management in your browser, powered by Selkies, with Dark Mode, Kate as
external editor, full archive support and 33 UI languages, all configurable
from the Unraid template, no SSH or config-file editing required.
</p>

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [How it compares](#5-how-it-compares)
6. [Getting started](#6-getting-started)
7. [How AI is used here](#7-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <a href="https://ca.unraid.net/apps/krusader-1gjxcb9125o7ip"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="Install from Unraid&#x27;s Community Applications" width="168.773" height="54.278"></a>
  <a href="https://mos-official.net/apps.html?search=Krusader"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/zimaos-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Install from the ZimaOS and CasaOS store" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/umbrel-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Install from the umbrelOS community app store" width="168.773" height="54.278"></a>
  <br>
  <a href="https://github.com/junkerderprovinz/truenas-apps#krusader"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Install on TrueNAS with a ready-made YAML file" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/krusader/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p align="center">
  <a href="https://github.com/junkerderprovinz/cannoncommander"><img src=".github/assets/cannoncommander-ad.png" alt="CannonCommander, Krusader's cousin and a smarter two-pane file manager for your server: it knows the cache, the array and sleeping disks, copies run in the background with an undo, and it is a real web app instead of a streamed desktop. Why don't you try?" width="100%"></a>
</p>

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10030.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10944.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(11858.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

The files and folders in these pictures are made up.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/screenshots/krusader-panes.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/screenshots/krusader-panes-light.png" alt="Krusader in dark mode with a folder of movies on the left and a downloads folder on the right" width="100%"></picture></p>

### Two panes, one browser tab

Krusader is KDE's twin pane file manager, here with all your shares in reach. Copy or move files from one side to the other with a single key.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/screenshots/krusader-extract.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/screenshots/krusader-extract-light.png" alt="The right click menu on a RAR archive in Krusader, with the Extract submenu, Rename with KRename and the copy and move actions" width="100%"></picture></p>

### Right click, extract here

It opens RAR, 7z, ZIP and a dozen more formats. KRename is in the same menu when a whole batch needs new names.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

- **Selkies instead of noVNC.** H.264 video for a smooth desktop at 60 fps, a real clipboard in both directions, and file upload and download from the browser.
- **Dark Mode** for Krusader, Kate and the rest of KDE. One variable switches to light.
- **Icons that follow the row colour.** Krusader is built from source with a patch that tints each file icon in its row's text colour, so icons stay readable on any highlight.
- **Kate, KRename and Kompare included.** Kate is the editor behind F4, KRename renames hundreds of files at once, and File → Compare by Content opens a real diff.
- **Remote folders over SFTP, SMB, NFS and fish** through Tools → New Net Connection, next to FTP and WebDAV.
- **Archives out of the box:** RAR, 7z, ZIP, TAR, GZ, BZ2, XZ and more, with Extract RAR here in the right-click menu.
- **33 languages**, picked from a dropdown in the Unraid template.
- **The desktop follows your browser window**, so there is no screen size to set, and quitting Krusader starts a fresh one instead of leaving a black screen.
- **Your settings survive updates**, and the image runs on amd64 and arm64.

<br>

<p><a id="5-how-it-compares" href="#5-how-it-compares"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-how-it-compares-dark.svg"><img src=".github/assets/sections/5-how-it-compares.svg" alt="5. How it compares" width="100%"></picture></a></p>

<!-- comparison-table: written by .github/assets/gen-comparison-table.mjs -->
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/comparison/comparison-dark.svg"><img src="https://raw.githubusercontent.com/junkerderprovinz/krusader/main/.github/assets/comparison/comparison.svg" alt="This Krusader image next to the binhex, jlesage and ich777 images: hardware-accelerated rendering, browser clipboard, upload, dark mode, Kate, batch rename, RAR and a language menu." width="100%"></picture></p>



<details>
<summary>The table as text</summary>

| | **This image** | binhex | jlesage | ich777 |
|---|:---:|:---:|:---:|:---:|
| Web stack | **Selkies** | noVNC | noVNC | noVNC |
| HW-accelerated rendering | ✅ | ❌ | ❌ | ❌ |
| Browser clipboard | ✅ | ⚠️ Only through the clipboard box in the noVNC side panel. | ⚠️ Syncs only in Chromium over HTTPS, otherwise a side panel box. | ⚠️ Only through the clipboard box in the noVNC side panel. |
| File upload via WebUI | ✅ | ❌ | ❌ | ❌ |
| Dark Mode default | ✅ | ❌ | ❌ | ❌ |
| Kate as editor | ✅ | ❌ | ❌ | ❌ |
| Batch rename (krename) | ✅ | ❌ | ❌ | ❌ |
| RAR right-click | ✅ | ❌ | ❌ | ❌ |
| Language dropdown | ✅ (33) | ❌ | ❌ | ❌ |
| Multi-arch | ✅ amd64 + arm64 | amd64 | ✅ | amd64 |
| Base | LinuxServer | binhex/Arch | jlesage/Alpine | ich777/Debian |

✅ yes · ⚠️ partly · ❌ no · ❓ undocumented.

</details>
<!-- /comparison-table -->

<br>

<p><a id="6-getting-started" href="#6-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-getting-started-dark.svg"><img src=".github/assets/sections/6-getting-started.svg" alt="6. Getting started" width="100%"></picture></a></p>

On Unraid, install Krusader from [Community Applications](https://ca.unraid.net/apps/krusader-1gjxcb9125o7ip). The defaults work as they are. Check the storage path (`/mnt` by default, which shows every share and disk, and where both panels open on the first start), the language and the theme, and set a WebUI password if the server can be reached from outside your network. The first start takes 30 to 60 seconds.

Then open `https://<server-ip>:3001/` and accept the self-signed certificate once. The Selkies client needs HTTPS. Port `3000` is plain HTTP and only works behind a reverse proxy that handles TLS.

Without Unraid:

```bash
docker run -d --name krusader --shm-size=1gb \
  -p 3001:3001 \
  -e PUID=99 -e PGID=100 -e KRUSADER_LANG=en \
  -v /path/to/appdata/krusader:/config \
  -v /mnt:/storage \
  junkerderprovinz/krusader:latest
```

`--shm-size=1gb` keeps KDE rendering smooth; the Unraid template sets it for you. Known problems and their fixes are in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### Other Docker hosts

[compose.yaml](compose.yaml) runs Krusader on any Linux server with Docker. Put it in a folder of its own, point the folders under `volumes` at your files and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install Krusader from the [MOS Hub](https://mos-official.net/apps.html?search=Krusader).
- **ZimaOS and CasaOS:** add the [community store](https://github.com/junkerderprovinz/zimaos-apps#install) and install Krusader from it.
- **umbrelOS:** add the [community app store](https://github.com/junkerderprovinz/umbrel-apps#install) and install Krusader from it.

### Proxmox VE

Krusader runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, Krusader needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/krusader` on the host. Proxmox still calls this a technology preview.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install krusader
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for Krusader and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/krusader`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for Krusader and paste [compose.yaml](compose.yaml).

On its first start the container takes over the folders under `volumes`. Set `PUID` and `PGID` to your own user's IDs so the files stay yours and you can still open them over the network. `id` over SSH shows them, and the first user on a Synology is usually 1026 in group 100.

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="7-how-ai-is-used-here" href="#7-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/7-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/7-how-ai-is-used-here.svg" alt="7. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas or feature requests? Please [open a GitHub issue](https://github.com/junkerderprovinz/krusader/issues).

<br>

<sub>The packaging in this repository is AGPL-3.0. Krusader and the bundled KDE, Qt, Selkies, unrar and LinuxServer components keep their own licences; see [LICENSE](LICENSE).</sub>

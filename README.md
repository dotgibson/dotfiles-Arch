<!-- Back to top link -->
<a id="readme-top"></a>

<!-- Project Shields -->
<div align="center"><nobr>

[![dotgibson][dotgibson-shield]][dotgibson-url]<!--
-->[![CI][ci-shield]][ci-url]<!--
-->![Last Commit][lastcommit-shield]<!--
-->[![Contributors][contributors-shield]][contributors-url]<!--
-->[![Forks][forks-shield]][forks-url]<!--
-->[![Stargazers][stars-shield]][stars-url]<!--
-->[![Issues][issues-shield]][issues-url]<!--
-->[![MIT License][license-shield]][license-url]

</nobr></div>

> [!NOTE]
> **Community-maintained.** This repo still gets every Core release, and its CI still
> runs, but new tools and features land first on the three fully maintained OS repos:
> [dotfiles-MacBook](https://github.com/dotgibson/dotfiles-MacBook),
> [dotfiles-Windows](https://github.com/dotgibson/dotfiles-Windows) and
> [dotfiles-Debian](https://github.com/dotgibson/dotfiles-Debian). Issues and pull
> requests are welcome; fixes here are best-effort.

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/dotgibson/">
    <img src="https://raw.githubusercontent.com/dotgibson/.github/main/profile/logo.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">🏛️ dotfiles-Arch</h3>

  <p align="center">
    The Arch OS-native layer — rolling-release, pacman + AUR, over the shared Core.
    <br />
    <a href="https://dotgibson.g3rt.com/docs"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://dotgibson.g3rt.com/playground/">View Demo</a>
    &middot;
    <a href="https://github.com/dotgibson/dotfiles-Arch/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/dotgibson/dotfiles-Arch/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#languages">Languages</a></li>
        <li><a href="#tools">Tools</a></li>
      </ul>
    </li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#whats-in-this-layer">What's In This Layer</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![dotfiles-Arch — terminal demo][product-screenshot]](https://dotgibson.g3rt.com)

**`dotfiles-Arch` is the OS-native layer for Arch Linux** — one node in a
cross-platform dotfiles system. The shared **Core** (zsh, tmux, Neovim, git,
starship, mise) is authored once in
[`dotfiles-core`](https://github.com/dotgibson/dotfiles-core) and vendored under
`core/` as a pinned, filtered copy, so a clone is self-contained. This repo adds only what
is genuinely Arch: `pacman`, the AUR, `multilib`, and mirror management — leaning
on Arch's deep official repos so there are no `curl | sh` fallbacks.

Arch is stamped from the [`dotfiles-Fedora`](https://github.com/dotgibson/dotfiles-Fedora)
template per the [porting matrix][porting]. The full docs live on the
[documentation site][docs].

The system is three layers, each building on the one below:

| Layer         | Lives in                                                                                              | Owns                                                  |
| ------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **Core**      | [`dotfiles-core`](https://github.com/dotgibson/dotfiles-core) → vendored into every OS repo's `core/` | zsh, tmux, nvim, git, starship — identical everywhere |
| **OS-native** | `dotfiles-{MacBook,Windows,Fedora,Arch,Debian,openSUSE,Alpine,Gentoo}` (this repo among them)         | package manager, clipboard, paths                     |
| **Role**      | `dotfiles-Offense`, `dotfiles-Defense`                                                                | offensive / defensive tooling                         |

### Languages

No new languages — this layer is shell and package config over
[Core's language stack](https://github.com/dotgibson/dotfiles-core#languages).

### Tools

- [![Arch Linux][arch-shield]][arch-url]
- [![pacman][pacman-shield]][pacman-url]
- [![AUR][aur-shield]][aur-url]
- [![paru][paru-shield]][paru-url]
- [![Reflector][reflector-shield]][reflector-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

An Arch box and **Git**. On a **fresh or minimal** install you first need stage-0
groundwork — a `sudo`-capable user, `git`, and a UTF-8 locale — before
`bootstrap.sh` can run; `archinstall` and ArchWSL already give you that. The
walkthrough is on the hub:

> **[→ Arch stage-0 setup][arch-setup]**

### Installation

```bash
git clone https://github.com/dotgibson/dotfiles-Arch ~/dotfiles-Arch
cd ~/dotfiles-Arch
./bootstrap.sh
exec zsh
```

`core/` is a vendored copy and is **already present** in a clone — there is no
submodule step. `bootstrap.sh` is idempotent: it does a full `pacman -Syu`,
installs the package list, and symlinks Core + the Arch layer into place. Flags:
`--dry-run` (preview everything, change nothing), `--links-only` (re-link without
touching `pacman`), `--no-flatpak`, `--desktop` (also install the i3 desktop, reached
over RDP), `--only`/`--skip` (wire a subset of module
groups). Run `./bootstrap.sh --help` for the full list.

**On a Steam Deck** (SteamOS), or any Arch box where you have no admin rights, install into
your home folder instead. SteamOS replaces its system on every update, so packages do not
last there:

```bash
./bootstrap.sh --home-only
```

It downloads the tools into `~/.local`, checks each one's SHA-256, and never asks for a
password. Open a new terminal afterwards. Later runs remember the choice.

Local checks live in the root `Makefile`, which speaks the fleet-wide `make`
vocabulary ([dotfiles-core#691][vocab]): `make lint` runs the same gate as CI,
`make test` runs the `test/` suite, `make dry-run` previews a full bootstrap,
`make packages-check` verifies every package name still resolves, `make check` runs
all three, and `make secrets` runs gitleaks. `make` on its own lists them.
`make bootstrap-dry` still works as an alias for `dry-run`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- WHAT'S IN THIS LAYER -->
## What's In This Layer

Only what changes with the OS. The heavy lifting — the shell modules, editor, and
prompt — comes from vendored Core; this repo owns the Arch specifics:

- `bootstrap.sh` — `pacman` provision + Core/OS symlink wiring (idempotent)
- `install/packages.txt` — the `pacman` package list (modern CLI stack)
- `os/arch.zsh` — clipboard + package-manager aliases → `~/.config/zsh/80-os.zsh`
- `Makefile` — local entry points: lint, check, dry-run, test, package + secret checks
- `test/` — the repo's test suite (`make test`; run in CI by `packages.yml`)
- `SETUP.md` — the from-scratch author walkthrough (mirrored on the hub)
- `core/` — vendored from `dotfiles-core` (read-only here; edit upstream)

The things that actually bite on Arch — the rolling-release rule (never
`pacman -Sy <pkg>` without `-u`), the un-automated AUR (`paru`), opt-in
`multilib`, and the absent transaction undo — are written up on the hub,
alongside the per-distro **[porting matrix][porting]**:

> **[→ dotfiles-Arch on the documentation hub][repo-docs]**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

This is an **OS-native layer**, so the contribution rule is a boundary rule:

1. **Never hand-edit `core/`.** It is a vendored copy of `dotfiles-core` and is
   overwritten on the next sync. Fix shared config **upstream** in
   `dotfiles-core`, run `make audit` there, then `make sync` fans it out here.
2. **Keep changes genuinely Arch.** If it would be identical on every distro, it
   belongs in Core; if it changes with the operator, it belongs in a role repo.
3. **Green the lint gate.** This repo's CI runs shellcheck + `bash -n` / `zsh -n`
   on the repo-owned shell (the vendored `core/` is excluded — it is gated
   upstream).

Bugs and ideas: open an
[issue](https://github.com/dotgibson/dotfiles-Arch/issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Garrett Allen - [@gerrrrt](https://x.com/gerrrrt) - [LinkedIn](https://linkedin.com/in/garrettallen2)

Project Link: [dotgibson](https://github.com/dotgibson/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- Markdown Links & Images -->
[product-screenshot]: assets/demo.gif
[repo-docs]: https://dotgibson.g3rt.com/docs/repos/dotfiles-Arch
[porting]: https://dotgibson.g3rt.com/docs/reference/porting-matrix
[vocab]: https://github.com/dotgibson/dotfiles-core/issues/691
[arch-setup]: https://dotgibson.g3rt.com/docs/guides/arch-setup
[dotgibson-shield]: https://img.shields.io/github/v/release/dotgibson/dotfiles-core?style=plastic&label=dotgibson&labelColor=181717&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAIAAAD8GO2jAAAF1klEQVR4nLSWbUxT7RnHr9PT09MXSltaoC9QXkqR16Iwhb0Iw8VYYE7jPri5aBaZzpmFZbpolpn4QeMyM%2BM%2B7MVt0Q9LNJIlxCzqxGWS6aKAig51vBQKIi3QltpCS0%2Fbc879pD1N3%2Bnz4fG5Pl2977v%2F331d131f5%2BZrddWQZAgAgy9uCRlefICzT6GeIsP%2FXF15kahmu9JglGmLRQoRQdIQWgu77BuWGe%2Fo%2BOqym8odApaWomTT1%2Bl2HqirahaTuJ9kQMggkgYhDRGfRiQDZBi9fuf52%2BD7l1b3ZhRcmq%2FMnBHmibuO7fvWoTalVoDjQRwL8RGgEOtzB0MbtBDnkRjGR0AgTK%2BQfNukr1LKXlhXKZpJSxTKGoFSq9vf16tQ8%2FiEh094Vu0L449mLGMup20DRWuFYVCiFm%2BvU36nTbOlMB%2BnCDxIOBzhvv6nFpc3TS0dUKDRHzh1Jk9O8wlPYN326Oa%2FJobnN8shAOxqKjrdXa8WSnGKWPewR%2FuHLG5P8oKUFJHi%2FH19F6UKEQ%2BnbJap27%2B%2BtWR15VAHgLkV%2F%2F0xW6OuQCfNE4PgmyX6f0xZKYbJDuj43lmtoYqHU%2FaZdwNXr4eoUG51zqgw%2B%2FCtrbm0UCeRynBhqVj2YC4RNC%2FuqStbKkydAODzeO7%2B6QYTpnOIYgB729R729RY9DAGafb0wDOHLwAA5vKK1mJNFoCpsxeLLn%2Fy91uU359719%2FfVXL%2BSM35IzU9rcXciCcQujz0imOfbGhOB0jkGo2hFQBW7Quzr0Zzq6vyBT%2FuKY%2BHErfBmQWLK1Lhr6l1OkleCqC0poPb%2FuTwv3OrA8DPDhgkokgLmLX77o86kqcGJmaj5xjr1JWlAAr1Js75MDEGAAI%2B1mvWX%2F1JY29XmYDPS5ZoNsrM24si1xSh3%2FRbGBYlz%2F73g41ztqliqYv1onyVHgDocMjjXASAKycavlqnZBHa2ajcasjv%2B8MbAPhRV9nI5MezB41crIPPHWOW9Gtl9XhDDCMCokIqSwGQ4shvyucFhEQCnqlSdm9k%2BdKt6XM%2FqO7aof7t8YbIIW5SHdpVIhUTAOAP0L8bmM3MHgJwByidQCgnhSmAqOEYnQ8AgRBr%2FuUzKsgggIs3pyVCfkeTCgAmFtaNOgm39C%2F3511r2W8JYvIAJbIaAwQ3vKAEoVgRaTQIBYKxqxgMs6euvdUXiQDgeHd5rV7K1fb2kC2rOgaYghQBMJ5grI3HUGuuhQiNIOWq8sy%2FLTgCKplgT0ZtCyprWw7%2FvKCyNr6yQqYg8cim59a9KQDnwv84R1%2F99UwAzsMya4vxeOYLN7YePGG%2BcAPjxXS%2BoavknFfOlRTAh8nHKNqLa1v2ZwK6dxQZtHk5ahu3%2FcYmLsoh%2B%2FsUgN%2BztDQzEvkYFBurGnan%2FS1%2B1P98L1FbxLIPzh193X%2FtwbmjiGUBYHd5nVFRCABPlxdtfh%2B3LHGKxof%2Bqo90C6yj58yi9Tm1kWjr94ZXsGhTuDuynAx2z0245yY4X06Kf9HWFd0N%2BuPbsUR64%2B3a57Erig2qIoOIlJSUNE69GWTZRFufXvRNL%2Fo2ywyJE1fMP6xWqHBEP5yfvP7%2FbAAAsFufG01mkVCqkGvLyrbNTD2mw9kfDckmE0oudx9rUZfhiF5Zd%2F%2F00QDF0NkBTJhanB3e0riHJIRKhXarqWfdu%2Bx0WnOot1ftuNR90lhQzEO0L7B2YvCm3b%2BWNI%2ByffSLq757%2BPcquYaIvBtgdcXycuzO9MzTFdccd9IwDNMVlDaXbzPXtxsVhQRDEQzl8i6d%2Buf12Y%2BONDVMo6vOfHWJxHLz3l811u8WAEZABCNAAHSI8n8k2HABKRJjLJ8JECxFMAE%2BHXhiGb7yn35vcCNDKVsEcSuv%2BEpn%2B7Etla0CwAQIOBLBhrkt85kAnwm8mX95e%2FTOa9vUZiIxQI43r0Kura9uN5SYNMoyuVDGZ2nK73C65iy28Rezo44152bSKYAvz3ifVA1lDn0WAAD%2F%2F%2FWvXexgMwqgAAAAAElFTkSuQmCC
[dotgibson-url]: https://github.com/dotgibson/dotfiles-core/releases/latest
[ci-shield]: https://img.shields.io/github/check-runs/dotgibson/dotfiles-Arch/main?style=plastic&logo=githubactions&logoColor=white&label=CI
[ci-url]: https://github.com/dotgibson/dotfiles-Arch/actions?query=branch%3Amain
[lastcommit-shield]: https://img.shields.io/github/last-commit/dotgibson/dotfiles-Arch?branch=main&style=plastic&logo=git&logoColor=white
[contributors-shield]: https://img.shields.io/github/contributors/dotgibson/dotfiles-Arch.svg?style=plastic&logo=github
[contributors-url]: https://github.com/dotgibson/dotfiles-Arch/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/dotgibson/dotfiles-Arch.svg?style=plastic&logo=github
[forks-url]: https://github.com/dotgibson/dotfiles-Arch/network/members
[stars-shield]: https://img.shields.io/github/stars/dotgibson/dotfiles-Arch.svg?style=plastic&logo=github
[stars-url]: https://github.com/dotgibson/dotfiles-Arch/stargazers
[issues-shield]: https://img.shields.io/github/issues/dotgibson/dotfiles-Arch?style=plastic&logo=github
[issues-url]: https://github.com/dotgibson/dotfiles-Arch/issues
[license-shield]: https://img.shields.io/github/license/dotgibson/dotfiles-Arch.svg?style=plastic
[license-url]: https://github.com/dotgibson/dotfiles-Arch/blob/main/LICENSE
[docs]: https://dotgibson.g3rt.com/docs
[arch-shield]: https://img.shields.io/badge/Arch_Linux-1793D1?style=plastic&logo=archlinux&logoColor=white
[arch-url]: https://archlinux.org
[pacman-shield]: https://img.shields.io/badge/pacman-1793D1?style=plastic
[pacman-url]: https://wiki.archlinux.org/title/Pacman
[aur-shield]: https://img.shields.io/badge/AUR-1793D1?style=plastic
[aur-url]: https://aur.archlinux.org
[paru-shield]: https://img.shields.io/github/v/release/Morganamilo/paru?style=plastic&logo=gnometerminal&logoColor=24283B&label=paru&labelColor=BB9AF7&color=3D59A1
[paru-url]: https://github.com/Morganamilo/paru
[reflector-shield]: https://img.shields.io/badge/Reflector-425265?style=plastic
[reflector-url]: https://wiki.archlinux.org/title/Reflector

<div align="center">

<img src="https://deckyhub.com/favicon.svg" width="80" height="80" alt="">

# DeckyHub

**Your Decky plugin hub, right inside Gaming Mode. Every DeckyHub repository in one place.**

[![Release](https://img.shields.io/github/v/release/mazillka/deckyhub-plugin?color=1d75cc)](https://github.com/mazillka/deckyhub-plugin/releases/latest)
[![Plugin tests](https://img.shields.io/github/actions/workflow/status/mazillka/deckyhub-plugin/ci.yml?branch=main&label=plugin%20tests)](https://github.com/mazillka/deckyhub-plugin/actions/workflows/ci.yml)
[![Registry validate](https://img.shields.io/github/actions/workflow/status/mazillka/deckyhub-registry/ci.yml?branch=main&label=registry%20validate)](https://github.com/mazillka/deckyhub-registry/actions/workflows/ci.yml)
[![Website tests](https://img.shields.io/github/actions/workflow/status/mazillka/deckyhub-site/ci.yml?branch=main&label=website%20tests)](https://github.com/mazillka/deckyhub-site/actions/workflows/ci.yml)
[![Extension build](https://img.shields.io/github/actions/workflow/status/mazillka/deckyhub-ext/build-prod.yml?branch=main&label=extension%20build)](https://github.com/mazillka/deckyhub-ext/actions/workflows/build-prod.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)](LICENSE.md)
[![Support Development & Maintenance](https://img.shields.io/badge/Support_Development_%26_Maintenance-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mazillka)

[**Download DeckyHub**](https://github.com/mazillka/deckyhub-plugin/releases/latest) · [Install guide](https://github.com/mazillka/deckyhub-plugin#installing-deckyhub) · [Website](https://deckyhub.com/) · [Plugin catalog](https://deckyhub.com/plugins/) · [Report an issue](https://github.com/mazillka/deckyhub-plugin/issues)

<img src="https://raw.githubusercontent.com/mazillka/deckyhub-site/main/screenshots/hero.jpg" width="800" alt="DeckyHub: Decky plugins, straight from GitHub. Its Discover screen, with plugin categories and the most popular plugins.">

</div>

> [!CAUTION]
> **DeckyHub only fetches releases from their authors' GitHub repositories. It doesn't make, review or vouch for these plugins and isn't responsible for anything they do to your device or data. Install at your own risk.**

[DeckyHub](https://github.com/mazillka/deckyhub-plugin) is a [Decky Loader](https://decky.xyz/) plugin for finding, installing and updating plugins with your controller.

## Where to go

| I want to… | Go to |
| --- | --- |
| Install DeckyHub | The [install guide](https://github.com/mazillka/deckyhub-plugin#installing-deckyhub). You don't need this repository. |
| See which plugins it lists | The [plugin catalog](https://deckyhub.com/plugins/) |
| Check a plugin while reading its GitHub page | The browser extension: [Chrome Web Store](https://chromewebstore.google.com/detail/aiibhedbgiineocopdokapoaedeedhkc), [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/deckyhub/) or [other ways](https://github.com/mazillka/deckyhub-ext#install) |
| Add a plugin to the list | [How to contribute](https://deckyhub.com/contribute/) |
| Work on DeckyHub's code | [Getting the code](#getting-the-code), below |

## Repositories

This is the umbrella repository. It holds no code of its own: it pins five repositories as git submodules, so you can clone, browse and work on them together.

| Folder | Repository | What it is |
| --- | --- | --- |
| `deckyhub-plugin/` | [deckyhub-plugin](https://github.com/mazillka/deckyhub-plugin) | The DeckyHub plugin itself: its Python backend, its React/TypeScript screens, releases and tests |
| `deckyhub-registry/` | [deckyhub-registry](https://github.com/mazillka/deckyhub-registry) | The plugin list DeckyHub shows on Discover, plus release data, download stats, safety checks and the search for new plugins |
| `deckyhub-site/` | [deckyhub-site](https://github.com/mazillka/deckyhub-site) | The website, [deckyhub.com](https://deckyhub.com/) |
| `deckyhub-ext/` | [deckyhub-ext](https://github.com/mazillka/deckyhub-ext) | The browser extension that shows safety information on GitHub |
| `deckyhub-plugin-template/` | [deckyhub-plugin-template](https://github.com/mazillka/deckyhub-plugin-template) | A starting point for writing a Decky plugin that DeckyHub can list and update |

### How they fit together

```mermaid
flowchart LR
    authors["Plugin authors'<br/>GitHub releases"] --> registry["Registry<br/>plugin list, stats, scans"]
    registry --> plugin["DeckyHub plugin"]
    registry --> site["deckyhub.com"]
    registry --> ext["Browser extension"]
    authors -- downloads --> plugin
    plugin -- "README install steps,<br/>release notes" --> site
```

DeckyHub downloads the registry's plugin list when it starts, and reads listed plugins' recent releases from one file the registry builds every hour, so it doesn't spend a GitHub API call on each plugin. A change to the list that reaches the registry's `main` branch reaches installed DeckyHubs on their next restart, with no new plugin release. That's why changes to what the plugin reads must keep older releases working.

## Getting the code

Clone with all submodules:

```bash
git clone --recurse-submodules https://github.com/mazillka/deckyhub.git
```

If you already cloned without them:

```bash
git submodule update --init --recursive
```

Each submodule is a full clone of its repository. To work in one, follow that repository's own `AGENTS.md`, contributing notes and branch rules. Work starts from `develop`, for example:

```bash
cd deckyhub-plugin
git fetch origin
git switch -c <topic> origin/develop
```

Commit, push and open pull requests in the submodule's own repository. This repository only records which commit of each one it points to.

## Building and testing

This repository has nothing to build or test. Each project explains its own:

| Project | Instructions |
| --- | --- |
| Plugin | [CONTRIBUTING.md](https://github.com/mazillka/deckyhub-plugin/blob/main/CONTRIBUTING.md) |
| Registry | [Development](https://github.com/mazillka/deckyhub-registry#development) |
| Website | [Development](https://github.com/mazillka/deckyhub-site#development) |
| Browser extension | [Development](https://github.com/mazillka/deckyhub-ext#development) |
| Plugin template | [README](https://github.com/mazillka/deckyhub-plugin-template#use-it) |

## Updating the pinned commits

All the submodules track `main`, their stable branch (`branch = main` in `.gitmodules`). To move them to the newest `main`:

```bash
git submodule update --remote
git add deckyhub-plugin deckyhub-registry deckyhub-ext deckyhub-site deckyhub-plugin-template
git commit -m "chore: bump submodules"
```

`git submodule status` shows the commit each one is pinned to.

## Contributing

Issues and pull requests belong in the repository they're about:

- the plugin's behavior, screens, translations or releases → [deckyhub-plugin](https://github.com/mazillka/deckyhub-plugin/issues)
- adding, fixing or removing a plugin in the list → [deckyhub-registry](https://github.com/mazillka/deckyhub-registry/issues)
- the website → [deckyhub-site](https://github.com/mazillka/deckyhub-site/issues)
- the browser extension → [deckyhub-ext](https://github.com/mazillka/deckyhub-ext/issues)
- the plugin template → [deckyhub-plugin-template](https://github.com/mazillka/deckyhub-plugin-template/issues)

This repository takes only changes to itself: this README, the agent guides ([AGENTS.md](AGENTS.md)), its [skills](SKILLS.md) and the submodule pointers.

## License

GPL-3.0-or-later for this repository: see [LICENSE.md](LICENSE.md). Each submodule has its own license file.

Not affiliated with Valve or the Decky Loader project.

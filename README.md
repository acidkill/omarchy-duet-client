# Duet Client

[![Omarchy Marketplace – Verified snapshot](https://img.shields.io/badge/Omarchy%20Marketplace-Verified%20snapshot-238636)](https://plugins.omarchy.org/plugin.html?id=acidkill.duet)

[Duet Client in the Omarchy Marketplace](https://plugins.omarchy.org/plugin.html?id=acidkill.duet) lists the verified plugin v0.2.0 snapshot [c2892e9](https://github.com/acidkill/omarchy-duet-client/commit/c2892e91339e85bec47006ed85b43024a88cad54). The badge does not attest to newer plugin commits or the separate engine.

**Version 1.0.0** · Duet Client contributors · 2026-12-09 · HADS 1.0.0

## AI READING INSTRUCTION

Read `[SPEC]` and `[BUG]` for authoritative facts. Read `[NOTE]` for context. Treat `[?]` as unverified.

## 1. Requirements

**[SPEC]**
Duet Client adds a status and quick-actions widget to the Omarchy bar. It uses the companion `quick-actions-v1` engine, version 0.1.0.

- [Official Omarchy website](https://omarchy.org/) · [Official shell-plugin manual](https://omarchy.org/manual/shell-plugins/)
- [Duet Client engine source](https://github.com/acidkill/duet-client)
- [QML simulation preview](preview.png) · [License](LICENSE)

The preview is a QML simulation, not a real connected session or evidence of physical hardware acceptance.

**[SPEC]**
- Omarchy with its plugin manager.
- Duet Client engine v0.1.0, installed separately from its pinned release checkout.
- USB and GStreamer runtime support. See the proposed [Omarchy engine guide](https://github.com/acidkill/duet-client/blob/91b52bb4a63b0d2dcdebcb80437757430faca0c9/docs/omarchy.md) for Arch dependencies.
- The [Duet Display iPad app](https://apps.apple.com/us/app/duet-display/id935754064), an unlocked iPad, and a USB data cable.
- iPad keyboard, touch, and Pencil input are not supported by this candidate.

The engine checkout below pins the compatible source revision.

## 2. Install the engine

**[SPEC]**
From an Omarchy terminal, clone the companion source and install the pinned engine. Review the platform dependencies in the [engine guide](https://github.com/acidkill/duet-client/blob/91b52bb4a63b0d2dcdebcb80437757430faca0c9/docs/omarchy.md) first.

```sh
(
  set -eu
  git clone https://github.com/acidkill/duet-client.git
  cd duet-client
  git switch --detach 91b52bb4a63b0d2dcdebcb80437757430faca0c9
  bin/install-engine
  "$HOME/.local/bin/duet-engine" --version
)
```

The version output should include `0.1.0 (quick-actions-v1)`. The plugin does not fetch, build or install the engine.

## 3. Install the plugin

**[SPEC]**
After installing the engine, install and enable the plugin through Omarchy.

```sh
omarchy plugin add https://github.com/acidkill/omarchy-duet-client.git --enable
```

Connecting is a separate user action. Installation does not pair or connect the iPad.

## 4. Use

**[SPEC]**
The widget starts `$HOME/.local/bin/duet-engine watch --details`. It accepts only the fixed action arguments `clone`, `extend`, and `disconnect`. It does not evaluate shell input or download and run code.

Connect the unlocked iPad with a USB data cable and open Duet Display. In the Omarchy card, choose **Clone screen** or **Extend desktop**. In the system picker, select a physical display for Clone or the temporary `Duet-…` output for Extend. Check the picture on the iPad.

## 5. Remove the plugin

**[SPEC]**
Disconnect from the widget before removal, then disable and remove the plugin:

```sh
omarchy plugin disable acidkill.duet
omarchy plugin remove acidkill.duet
```

## 6. Optional: uninstall the engine

**[SPEC]**
Keep the engine if you still use it. To uninstall it, run this guarded command from the pinned engine checkout:

```sh
systemctl --user stop duet-engine.service && bin/uninstall-engine
```

Plugin removal does not uninstall the companion engine.

## 7. Scope

**[NOTE]**
The catalog uses manual setup. Install the companion engine before enabling the plugin. See the [engine's compatibility notes](https://github.com/acidkill/duet-client#3-compatibility-and-support) for hardware results and limitations.

## 8. Changelog

**[NOTE]**
- 0.2.0 — Initial proposed Omarchy bar widget documentation for quick-actions-v1 engine 0.1.0.

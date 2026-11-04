QLC+ uses the standard Qt translation system. Translatable strings live in `.ts` files (XML) spread across the source tree, and you edit them with **Qt Linguist**.

There are two applications to keep in mind:

* **QLC+ 4** (classic widget UI): main UI, Fixture Editor, Launcher, Web Access and the I/O plugins
* **QLC+ 5** (QML UI): main UI (`qmlui/qlcplus_xx_YY.ts`), Web Access and the I/O plugins

Web Access and the I/O plugins are shared: translating them helps both versions.

### Currently available languages

| Language | Code | QLC+ 4 | QLC+ 5 |
|---|---|:---:|:---:|
| Catalan | `ca_ES` | ✓ | ✓ |
| Czech | `cs_CZ` | ✓ | |
| Dutch | `nl_NL` | ✓ | ✓ |
| French | `fr_FR` | ✓ | ✓ |
| German | `de_DE` | ✓ | ✓ |
| Italian | `it_IT` | ✓ | ✓ |
| Japanese | `ja_JP` | ✓ | ✓ |
| Polish | `pl_PL` | | ✓ |
| Portuguese (Brazil) | `pt_BR` | ✓ | |
| Russian | `ru_RU` | | ✓ |
| Spanish | `es_ES` | ✓ | ✓ |
| Ukrainian | `uk_UA` | | ✓ |

Many of these are incomplete and need help. See "Check what is left to translate" below.

### What you need

* A GitHub account
* **Qt Linguist**. Pick one:
  * Linux: install it from your distribution (Debian/Ubuntu: `qt6-tools-dev-tools` or `qttools5-dev-tools`, Fedora: `qt6-linguist`, Arch: `qt6-tools`)
  * macOS: `brew install qt`, then run `linguist` from the Qt `bin` folder
  * Windows/macOS/Linux: install Qt with the official online installer (https://www.qt.io/download-qt-installer). Linguist is in the Qt `bin` folder
* Git, or the GitHub Desktop client (https://desktop.github.com/) if you are not familiar with the command line

### Contribute to an existing translation

1. **Fork** qlcplus on GitHub (guide: https://docs.github.com/en/get-started/quickstart/fork-a-repo). If you already have a fork, **sync it** with the main repository first so you work on the latest strings
2. Clone your fork to your computer
3. Open the `.ts` files for your language (see "Translation files" below) with Qt Linguist
4. Translate the entries marked as unfinished (the `?` icon in Linguist). When a translation is done, mark it as finished (Ctrl+Enter or the green tick). Check Linguist's warnings about missing placeholders like `%1` or a missing `&` accelerator
5. Save
6. Commit your changes and push them to your fork
7. Open a **pull request** to `mcallegari/qlcplus` (guide: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

Tips:

* Only change `.ts` files in your pull request. Keep it to one language per pull request
* Do not run `lupdate` or `./translate.sh update` yourself unless you are asked to. The maintainer refreshes all the `.ts` files with new strings before a release, and doing it in a pull request causes huge diffs and merge conflicts
* If a string is ambiguous, look at the "Source code" and "Context" panels in Linguist to see where it is used, or ask in the forum

### Check what is left to translate

On Linux/macOS (or Windows with Git Bash/WSL), from the source folder run:

```
./translate.sh report        # all files
./translate.sh report ui     # QLC+ 4 files only
./translate.sh report qmlui  # QLC+ 5 files only
```

It lists the number of unfinished strings per file.

### Test your translation

Generate the compiled `.qm` files from the source folder:

```
./translate.sh release ui     # QLC+ 4
./translate.sh release qmlui  # QLC+ 5
```

This creates `qlcplus_xx_YY.qm` files in the source folder. Copy the one for your language over the file with the same name in your QLC+ installation translations folder, then start QLC+:

* QLC+ 4: `qlcplus --locale xx_YY` (or `-l xx_YY`). Without the option, the system language is used
* QLC+ 5: choose the language from the main menu → Language

If you build QLC+ from source, the build runs this step automatically.

### Add a new translation

If your language is not in the list above, you can either ask the developers to create the files for you (open an issue or write in the forum), or create them yourself:

```
./translate.sh create xx_YY ui     # QLC+ 4: creates one file per folder
./translate.sh create xx_YY qmlui  # QLC+ 5: creates the main UI, Web Access and plugin files
```

`xx_YY` must be the language code followed by the country code, for example `pt_PT`, `sv_SE`, `zh_CN`.

Then translate the new files with Qt Linguist as described above, and include them in your pull request. Mention in the pull request that this is a new language: the developers will add it to the language lists used by the build and to the QLC+ 5 language menu.

### Translation files

The "Used by" column says which version uses each file.

| Translation file | Strings (approx.) | Used by |
|---|---|---|
| `qmlui/qlcplus_xx_YY.ts` | 1700 | QLC+ 5 |
| `ui/src/qlcplus_xx_YY.ts` | 1580 | QLC+ 4 |
| `fixtureeditor/fixtureeditor_xx_YY.ts` | 180 | QLC+ 4 |
| `launcher/launcher_xx_YY.ts` | 2 | QLC+ 4 |
| `webaccess/src/webaccess_xx_YY.ts` | 100 | both |

All the following plugin files are used by both versions:

| Translation file | Strings (approx.) |
|---|---|
| `plugins/artnet/src/ArtNet_xx_YY.ts` | 35 |
| `plugins/dmx4linux/DMX4Linux_xx_YY.ts` | 1 |
| `plugins/dmxusb/src/DMX_USB_xx_YY.ts` | 43 |
| `plugins/E1.31/E131_xx_YY.ts` | 25 |
| `plugins/enttecwing/src/ENTTEC_Wing_xx_YY.ts` | 8 |
| `plugins/gpio/GPIO_xx_YY.ts` | 9 |
| `plugins/hid/HID_xx_YY.ts` | 10 |
| `plugins/loopback/src/loopback_xx_YY.ts` | 5 |
| `plugins/midi/src/MIDI_xx_YY.ts` | 19 |
| `plugins/ola/OLA_xx_YY.ts` | 6 |
| `plugins/os2l/OS2L_xx_YY.ts` | 6 |
| `plugins/osc/OSC_xx_YY.ts` | 22 |
| `plugins/peperoni/Peperoni_xx_YY.ts` | 12 |
| `plugins/spi/SPI_xx_YY.ts` | 7 |
| `plugins/uart/UART_xx_YY.ts` | 1 |
| `plugins/udmx/src/uDMX_xx_YY.ts` | 11 |
| `plugins/velleman/src/Velleman_xx_YY.ts` | 1 |

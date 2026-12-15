# VQ40 Definitions

Community reverse-engineering and tuning definitions for the Nissan **VQ40DE** engine ECU family —
the 4.0 L V6 used in the Xterra, Frontier, Pathfinder, and related vehicles (and rebadges such as the
Suzuki Equator). The goal of this repository is to collect **TunerPro definitions (XDFs) for every
VQ40 ECU we can find or build**, together with the reference material needed to use them.

Initial release is limited, with more ECUs to be added over time.

> ⚠️ **Read the Liability Release and License below before using anything here.** Modifying an engine
> ECU can damage property, cause injury, make a vehicle unsafe or illegal to operate, and void
> warranties. These files are provided for **non-commercial use only**.

> **New to this?** Three repos work together for the Nissan VQ40DE V6 ECU — use them in order:
> 1. **[VQ_Flasher](https://github.com/aws4273/VQ_Flasher)** — connect to the ECU and **back up your stock tune**. *Start here.*
> 2. **VQ40 Definitions** (you are here) — open that backup in TunerPro to view and edit the tune.
> 3. **[VQ_Patch](https://github.com/aws4273/VQ_Patch)** — add extra features to your image.
>
> You need your **own** backup, read from **your own** ECU, to use these definitions. VQ_Flasher's
> README has a short [glossary](https://github.com/aws4273/VQ_Flasher#jargon-briefly) if the terms are new.

> **Support this work.** Developing and maintaining these tools isn't fast, free, or easy. If you
> find them useful, donations are appreciated — **[paypal.me/AL3C4274](https://www.paypal.me/AL3C4274)**.
> Donations support development only; they do **not** grant any commercial rights or license (see
> [LICENSE](LICENSE)).

---

## How you can help

I can build definitions for you from a **full `.bin` read**. The best way to help is to send one
from an ECU that doesn't have a definition yet. To get your ECU added:

1. In **[VQ_Flasher](https://github.com/aws4273/VQ_Flasher)**, run **ECU Info** on the **ECU**
   page, then do a **full 1 MB read** — it saves a backup `.bin` automatically.
2. Click **Save…** under the Output panel to save that session's log to a file.
3. **Zip both files** — the backup `.bin` and the saved log — and email them to
   **aws427301@gmail.com**.

Only send a read of **your own** vehicle, and don't post it publicly — a stock `.bin` contains
your **VIN**, which is why it goes by email rather than an Issue.

For questions or problems, open an [Issue](../../issues) and include the **Cal ID** — but please
don't attach `.bin` files there.

No warranty and no guaranteed response — this is a hobby project shared as is.

---

## What's in here

### `Definitions/`
[TunerPro](https://www.tunerpro.net/) XDF definitions, one per ECU. Open an XDF in TunerPro (RT or
desktop) alongside a BIN read from a matching ECU to view and edit the calibration. In TunerPro:
**File → Open Bin**, then **XDF → Load Definition File**.

Each definition is **partial** — only the structures that have been reverse-engineered so
far are included — and every item carries an **honest confidence tag** in its title:

| Tag | Meaning |
|-----|---------|
| `[OK]` | Proven — role and scaling confirmed (often verified on the vehicle). |
| `[~]`  | Lead — role understood, but scaling or exact behaviour not fully confirmed. |
| `[?]` / `[!]` | Unproven — treat as a guess; verify before relying on it. |

Treat `[?]` / `[!]` items as unverified, and confirm `[~]` scalings on the vehicle before trusting a
number. Each XDF's header explains how to read it.

### `Tuning Guides/`
Plain-language walkthroughs of what a calibration actually does and how to approach tuning it (pedal
feel, drive-by-wire behaviour, deceleration fuel cut / rev-hang, idle, and more). Open the `.html`
files in any web browser.

### `VQ40 Cal IDs.csv`
A reference catalog of VQ40DE calibration (software) IDs for the Xterra, Frontier, and related models,
cross-referencing part numbers, ROM IDs, and the drivetrain / feature configuration each one belongs
to. GitHub renders this file as a **searchable, sortable table** — just click it above.

Columns:

| Column | Meaning |
|--------|---------|
| `record_type` | `calibration` (a usable ECM cal) or `excluded` (e.g. the 4-cylinder QR25 ECMs, listed only to rule them out). |
| `model`, `model_year` | Vehicle and year range the calibration applies to. |
| `latest_software_pn` | Latest Nissan software part number (`23710-xxxxx`). |
| `latest_rom_id` | The ROM ID reported by the ECU for that software. |
| `older_or_service_pns_that_flash_to_it` | Earlier / service part numbers that supersede to the latest. |
| `drive`, `trans`, `cruise`, `vdc` | Drivetrain (2WD/4WD), transmission (AT/MT), and feature flags. |
| `emissions`, `fuel_or_other`, `techinfo_config`, `bulletins` | Extra configuration detail where known. |
| `source` | Where the entry came from (`CAT` = parts catalog, `INF` = service info, `RR` = RomRaider, etc.). |
| `notes` | Caveats, conflicts between sources, and anything uncertain. |

---

## Contributing

Definitions, tuning notes, and CAL-ID corrections for **any** VQ40 ECU are welcome. If you've reverse-
engineered part of another VQ40 calibration, or found an ECU/cal not yet listed, contributions that
keep the honest confidence tagging are appreciated. (See the License — contributions are accepted
under the same non-commercial terms.)

---

## What is *not* here

This repository contains original definition work, documentation, and reference data only. It does
**not** include any Nissan firmware (ROM images), the factory service manual, or other copyrighted
Nissan material. You must supply your own ROM, read from your own ECU.

---

## ⚠️ Liability Release

**Use everything in this repository entirely at your own risk.**

The materials here describe and enable modifications to motor-vehicle engine control unit (ECU)
calibrations. Modifying a vehicle's ECU can:

- damage the engine, drivetrain, or other property;
- cause the vehicle to behave unexpectedly or become unsafe, which may lead to **serious injury or
  death**;
- violate emissions, safety, warranty, or other laws and regulations in your jurisdiction; and
- void manufacturer and dealer warranties.

By using any file in this repository you accept that **you alone are responsible** for how it is used,
for verifying its correctness before relying on it, for the consequences of any modification you make,
and for ensuring your use complies with all applicable laws and regulations. The authors and
contributors provide these files "as is," make **no warranty** of any kind, and accept **no liability**
for any loss, damage, or injury arising from their use. This project is **not affiliated with,
authorized by, or endorsed by** Nissan Motor Co., Ltd. or any of its affiliates. Confidence tags are
honest but not guarantees — `[?]`/`[!]` items are unverified; confirm `[~]` scalings on the vehicle
before trusting them.

If you do not accept these terms, do not use the files.

---

## License

Released under a **custom non-commercial license based on the MIT License** — see [`LICENSE`](LICENSE)
for the full text. In short, you may freely **use, copy, modify, and share** these files **for
non-commercial purposes**, provided you keep the copyright and license notice, and:

- **No commercial use** — the files may not be sold, licensed for a fee, or used for commercial
  advantage or profit; and
- **No commercial derivation** — the files may not be used as a reference, source, or basis to create
  or generate any commercial tool, software, product, or service that is sold or offered for profit.

> Note: because of the non-commercial restriction this is **not** the standard MIT License and is not
> an OSI-approved open-source license (GitHub will label it "Other"). This license text is a starting
> point, not legal advice — consider having a lawyer review the wording before relying on it.

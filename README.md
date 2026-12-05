# Legal Stages + Loser Counterpick

An experimental standalone Skyline plugin for Smash Ultimate 13.0.5. It has two
separate features:

- **Legal stage pool** limits the stages the game may pick to the ones you
  check. It only narrows the game's own list; it never adds a stage.
- **Optimal counter pick** (optional) affects an accepted online 1v1 rematch.
  Under *your* preferred rules, it makes the game pick the loser's
  highest-ranked eligible stage.

The counterpick requires the stage pool to be enabled. Enabling the pool alone
never turns the counterpick on. With no settings files yet, both features
start disabled.

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

See [Validation](#validation). Download the experimental build from [Forgejo Releases](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/releases).
The release ZIP holds only this plugin's NRO. Install Online Deluxe from
[its own release](https://git.syntaxbyexample.com/intpa/ssbu-online-deluxe-rewrite/releases/latest).

## Current release

Legal Stages + Loser Counterpick **v0.1.0-alpha.3** (2026-10-24) is an experimental release for players who want to see stage-pool, results and save status in Online Deluxe.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [Atmosphère p1](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a failed module load. |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline fork](https://git.syntaxbyexample.com/intpa/skyline) | Protects the logger queue from simultaneous access. |
| Online Deluxe (menu only) | [0.8.0+ for the status table](https://git.syntaxbyexample.com/intpa/ssbu-online-deluxe-rewrite/releases/latest) | — | — |

### Install

1. Close Smash. Remove `libelite_legal_stages_public.nro` from `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/` if installed.
2. Download [legal-stages-counterpick-0.1.0-alpha.3-UNSTABLE.zip](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/releases/tag/v0.1.0-alpha.3), open it and copy its `atmosphere` folder to the SD card root. The installed file is `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libelite_stages_counterpick.nro`.
3. Keep `settings.toml` and `counterpick.cfg` in `sd:/ultimate/elite-legal-stages-public/`. Install Online Deluxe separately if you want the menu.

The separate NRO is an alternative to the ZIP. The separate `BUILD-INFO.json` and `SHA256SUMS` also stay on your computer.

**Update** — Replace the existing `libelite_stages_counterpick.nro` in that folder. Keep your settings and rankings.

**Uninstall** — Delete `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libelite_stages_counterpick.nro`.

### What changed

| Change | Guide |
| --- | --- |
| Read Pool, Results and Save at a glance. | [Settings](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/src/tag/v0.1.0-alpha.3/CONFIGURATION.md) |
| Move between editable settings without landing on status cells. | [Settings](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/src/tag/v0.1.0-alpha.3/CONFIGURATION.md) |

### Tested on

<details>
<summary>Feature test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Read Pool, Results and Save at a glance. | No | Yes |
| Move between editable settings without landing on status cells. | No | Yes |

</details>

### Known limits

- Use Online Deluxe 0.8.0 or later for the table. Older compatible versions show plain text.
- Counterpick requires your Preferred Rules, an enabled legal pool and an accepted 1v1 rematch. [Details](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/src/tag/v0.1.0-alpha.3/README.md).

Previous releases: [v0.1.0-alpha.2](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/releases/tag/v0.1.0-alpha.2) · [v0.1.0-alpha.1](https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/releases/tag/v0.1.0-alpha.1).

## In-game menu

The settings are one own page in the Online Deluxe window, in the same cycle as
the other plugins' pages. Hold **L + R** and press **D-pad Down** to step
through Deluxe's pages (Settings, the shared Plugins page when a plugin uses
it, each plugin's own page, Performance, Window Options) until
**Stages + Counterpick** appears. If it never appears, check that
**Window Options** doesn't hide it. Hold **ZR** and
press **Left** or **Right** to change the selected row. Up and Down move
between rows.

<video src="https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/media/blob/0bc9b5ec4f05c3eacee1e1c11a1fe87cc1cf178e" aria-label="Stages + Counterpick in Deluxe&#x27;s window: ZR + Right turns Legal stages On, then Battlefield is unchecked with ZR + Left and checked again with ZR + Right" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/stages-counterpick-page.mp4)

*In Eden, change the legal stage pool in Online Deluxe.*

<video src="https://git.syntaxbyexample.com/intpa/elite-stages-counterpick/media/blob/5cd9fbde4f7aaaee49433a9916f086d38ce917f3" aria-label="The Stages + Counterpick page with Legal stages On and only Lylat Cruise checked, then a Quickplay match that starts on Lylat Cruise" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/stages-pool-lylat.mp4)

*In Eden, a Lylat-only pool selects Lylat Cruise.*

Each accepted change is written by the settings worker. The draw thread does
not write files. A refused or failed write leaves the previous file in place
and puts the row back. Unchecking the last stage is refused.

**Stages + Counterpick** has **Legal stages**, the eleven stages, and
**Counterpick**. The rest of the page is passive status, not settings. The
cursor skips it and Left/Right do nothing there:

- **Needs pool** reads Yes while counterpick is on and the pool is off.
- A small table, **Pool | Results | Save**, with a check mark under a column
  that is ready and a cross under one that is not:
  - **Pool**: the stage-list hook is installed.
  - **Results**: the result and rematch hooks are installed.
  - **Save**: a cross while a save is running (yellow), after a failed save or
    when both settings files were refused at startup (red); a check only
    once a save succeeded or nothing is pending.

The table needs Online Deluxe 0.8.0 or later. With an older Deluxe the same
information appears as four plain lines instead: **Needs pool** (No or Yes),
**Stage filter** and **Rematch pick** (Ready or Unavailable) and **Save**
(Ready, Saving, Not saved or No file). Those older builds can still rest the
cursor on those lines. Nothing is written either way.
The page does not edit fighter orders. **Counterpick** only turns the feature
on or off and writes the existing rankings back with that toggle. Edit orders
in `counterpick.cfg`.

The pool rows and the counterpick toggle write different files. A pool write
does not replace the counterpick file, and a counterpick write does not replace
the pool file.

Settings live in `sd:/ultimate/elite-legal-stages-public/`:

- `settings.toml`: the stage pool, in the original Elite format.
- `counterpick.cfg`: the counterpick toggle and ordered fighter preferences.

The legal stage list is an ordinary text file you can edit without the menu:
`sd:/ultimate/elite-legal-stages-public/settings.toml`. It is the same file the
original Elite plugin used, so an existing one keeps working. Edit it with the
game closed; it is read once at boot. Full ordered rankings are edited in
`counterpick.cfg`. Both formats are in [CONFIGURATION.md](CONFIGURATION.md).

## How the counterpick decides

After an online 1v1 result, the plugin records the winner and loser. When both
players accept the rematch, it picks the first stage in the loser's order that
is both checked in your pool and allowed by the game for that pick.

- It acts only when your **Preferred Rules** setting is used for that pick.
  If the opponent's rules are used, the game's choice is left unchanged.
- An empty, missing or unmatched profile, or an unknown fighter, leaves the
  game's choice unchanged.
- Saving new settings cancels any pending counterpick from an earlier result.

## Recommendations

The shipped order in `defaults/community-v1.cfg` is a low-confidence snapshot
of one community publisher's per-fighter stage lists (retrieved 2026-10-16).
It is not a matchup analysis, and no stage is optimal for every fighter or
opponent. Coverage:

- 88 fighters have a nine-stage order. Richter has only the three stages that
  the source page lists.
- Pokemon Trainer and Pyra/Mythra group keys have no profile. Their separate
  forms do have profiles.
- Northern Cave and Hollow Bastion are never ranked by default.

Sources, hashes and caveats are in
[defaults/provenance.json](defaults/provenance.json). Replace any order with
your own.

## Validation

Validation retained for the unchanged selection policy, plus checks of the new
Deluxe page:

- The preceding standalone build passed 81 host tests. The first page build
  passed eight page/ABI tests and reran sixteen settings tests; the current
  build, with the status table, passed ten page/ABI tests. Each had
  zero-warning Clippy for host and native targets, no-default builds and the
  release build. These counts overlap; they are not a combined unique-test
  total.
- With the first page build, in Training, the Deluxe page appeared alongside
  the other plugin pages. Both toggles saved, existing fighter rankings stayed
  intact, and hook/save statuses read Ready. Earlier fresh-process persistence
  evidence remains applicable to the unchanged file format and storage
  functions.
- With the current build, in an emulator, the status table drew centered, the
  cursor skipped it in both directions, the pool saved off and on and read
  back, **Save** showed a check once saving finished, and the emulator exited
  normally.
- In an emulator LAN-online Quickplay match with the local player's preferred
  rules on, the remote Mario lost. Both players accepted the rematch, and the game
  loaded Pokemon Stadium 2, Mario's first preference in the test profile.
- With the local Mii Brawler losing instead, the native proposal and actual
  accepted rematch both selected Final Destination, Brawler's first preference.
- Turning counterpick off preserved the native Smashville pick on an accepted
  rematch, with the legal stage pool still enabled.
- With local Preferred Rules off, the native adapter retained the game's
  choice and the accepted rematch used the opponent's Small Battlefield setting.
- The final pair completed both games and returned to character select after
  the native rematch timeout. Tests used the standalone plugin with the full
  Training Modpack and no original Elite Legal Stages NRO. The opponent had
  no Skyline NRO plugins installed.
- With the first page build installed on **both** peers and Preferred Rules enabled,
  the local Brawler lost and both accepted the rematch. The native proposal
  selected Final Destination and both games loaded that stage. The rematch
  ran and both eventually returned to character select. Both emulators then
  exited normally. The second match's automation assertion stopped because its
  hit counter missed projectile damage; the planned final No/No sequence was
  not executed, so that sequence is not claimed as a pass.

<details>
<summary>Scope of the recorded feature tests</summary>

- The status page, stage pool and counterpick have no dedicated console result
  in these records. The plugin was listed in reports for unrelated crashes
  from November 4 to 8, 2026.
- Online play through Nintendo's servers (Quickplay, including Elite Smash),
  offline modes and local wireless. Every match above was emulator LAN-online
  Quickplay.
- The stage pool on its own, beyond one match: with a Lylat Cruise-only pool
  on both peers, one emulator LAN-online Quickplay match loaded Lylat Cruise
  (the clip above). One match does not show that an unchecked stage is never
  picked. The other matches above checked the counterpick.
- Compatibility with arbitrary opponent mods.

Test-driver navigation and timed-input failures were recorded separately from
feature outcomes; they are not counted as passes.

</details>

## Building

The dependency-free policy library is in `src/`; the Skyline adapter and menu
are in `native/`. Host checks from the repository root:

```text
cargo test --all-targets --features native-construction-alpha
cargo clippy --all-targets --features native-construction-alpha -- -D warnings
cargo build --no-default-features
cargo test --manifest-path native/Cargo.toml --features adapt-native --lib
```

Run the native build from `native/`, using the AArch64 Skyline target:

```text
cargo skyline build --release --no-default-features --features adapt-native
```

Without `adapt-native`, the build installs no hooks. The native plugin
resolves Deluxe at runtime and does not link an ImGui client. The original
plugin binary and game assets are not included.

## License

MIT. See [LICENSE](LICENSE).

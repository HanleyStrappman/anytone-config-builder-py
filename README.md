# Anytone Config Builder

[![Run it in your browser](https://img.shields.io/badge/run%20it-in%20your%20browser-2ea44f?style=flat-square)](https://hanleystrappman.github.io/anytone-config-builder-py/)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE.md)

Builds the four channel, zone, scanlist and talkgroup files that the Anytone CPS
imports, from four readable CSV inputs you can keep under version control. From
the same inputs it can also build a qdmr codeplug for the RadioFoundry editor
and a DM-32UV; see [The qdmr codeplug](#the-qdmr-codeplug).

**<https://hanleystrappman.github.io/anytone-config-builder-py/>** — nothing to
install, no account, no upload. Your CSVs stay on your machine; there is no
server to send them to. See [Website](#website) for how that works.

![The builder having run the PNW example set, listing the six generated files
with their sizes and a button to download them as a
zip](docs/screenshot.png)

The DMR and analog files are available on the
[PNWDigital.net](https://pnwdigital.net/files/) site.
You will need to generate the airband files yourself.

Codeplug files are opaque: hard to diff, hard to audit, hard to prune, and easy
to get subtly wrong by hand. Keeping the *source* of your codeplug as CSV and
generating the rest means adding a repeater is one new row rather than an
afternoon of clicking.

This is a Python 3 port of [K7ABD's original Perl
tool](https://github.com/HanleyStrappman/anytone-config-builder). See
[Differences from the Perl original](#differences-from-the-perl-original) for
where the two diverge.

AG7T did use [claude-code](https://claude.com/product/claude-code)
to help analyze the various CPS formats and write the code.
This was done under direct guidance of AG7T who takes
full responsibility for the code. AG7T finds test cases written by
claude-code to be outstanding and that produces a level of quality that
exceeds many hobby projects like this one.

## Requirements

Python 3 and nothing else — no third-party packages at any version. (The Perl
original needed `Text::CSV_XS`.)

## Install

Most people do not need to — the [website](#website) runs the same builder with
nothing to install, and a checkout runs without installing anything either.
Install to put the command on your PATH.

```sh
pip install .                    # from a checkout
pip install dist/anytone_config_builder-*.whl
```

Either puts `anytone-config-builder` (and the shorter alias `acb`) on your PATH,
and carries the channel-defaults files along with it, so an installed copy needs
no `--config` and works from any directory.

To build the distribution yourself:

```sh
python -m build          # writes dist/*.whl and dist/*.tar.gz
```

The version is `__version__` in `anytone_config_builder/__init__.py`, and
nothing else reads it from anywhere else.
[bump-my-version](https://github.com/callowayproject/bump-my-version) moves it
there and in `pyproject.toml`, then commits and tags `v<version>`:

```sh
uvx bump-my-version show-bump     # what each bump would produce
uvx bump-my-version bump patch    # or minor, or major
```

It refuses to run on a dirty tree, so commit your work first. It is a
release-time tool only; the package itself still installs nothing.

## Usage

The output directory must already exist; the builder will not create it.

Installed, the command is `acb`. From a checkout it is
`python -m anytone_config_builder`, or `anytone_config_builder/builder.py`
directly — the three take identical arguments, and the rest of this README
writes `acb`.

```shell
mkdir -p output

acb \
    --analog-csv=Analog__PNW-Community-260307.csv \
    --digital-others-csv=Digital-Others__PNW-Community-200926.csv \
    --digital-repeaters-csv=Digital-Repeaters__PNW-all-2026-08-29.csv \
    --talkgroups-csv=Talkgroups__PNW-all-2026-08-29.csv \
    --output-directory=output
```

Errors go to stderr and name the file and line they came from:

```text
ERROR: Invalid Power Level: 'Massive' is not one of: Low, Mid, High, Turbo [On line #1 of Analog file.]
```

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `--analog-csv` | *required* | Analog channels. |
| `--digital-others-csv` | *required* | One-off DMR channels. Not used by `qdmr`, which doesn't require it. |
| `--digital-repeaters-csv` | *required* | The repeater × talkgroup matrix. |
| `--talkgroups-csv` | *required* | Talkgroup names and IDs. |
| `--am-air-csv` | *optional* | AM airband channels. Only format `3` reads the result; `qdmr` doesn't use it. |
| `--output-directory` | *required* | Where the output files are written. Must exist. |
| `--config` | *packaged* | A directory of extra CPS formats, read on top of the ones that ship. |
| `--sorting` | `alpha` | `alpha`, `repeaters-first`, or `analog-first`. |
| `--nicknames` | `prefix` | `off`, `prefix`, `suffix`, `prefix-forced`, `suffix-forced`. |
| `--hotspot-tx-permit` | `same-color-code` | `same-color-code` or `always`. |
| `--cps-format` | `1` | Which output format to write: a CPS layout, `0` through `4` shipped and more added with `--config`, or `qdmr`. |

`--sorting` controls zone order: `alpha` sorts every zone by name, while
`repeaters-first` and `analog-first` put the repeater zones before or after the
analog and digital-other ones.

`--hotspot-tx-permit=always` sets TX Permit to `Always` on channels whose RX and
TX frequencies match, which is what a hotspot wants.

### Output formats

`--cps-format` names the output format: one of the CPS formats below, or the
[qdmr codeplug](#the-qdmr-codeplug).

### CPS formats

CPS versions disagree about the shape of the import files, and which shape yours
wants is a property of the CPS rather than of the radio — a newer CPS for the
same radio can read a different layout. So the layouts are numbered, and
`--cps-format` picks one. Formats `0` to `2` and `4` agree on the file names and
differ only in contents; format `3` writes the names AT-D890UV CPS 1.05 uses.

These five are the ones that ship, not the ones the tool can write: a format is
a file in the config directory, and adding one is adding that file. See
[Adding a CPS format](#adding-a-cps-format) below.

| | `0` | `1` | `2` | `3` | `4` |
| --- | --- | --- | --- | --- | --- |
| Verified against | AT-D868UV CPS | the Perl original | AT-D878UVII, and AT-D878UV on later firmware | AT-D890UV CPS 1.05 | AT-D878UVII CPS v4 |
| Channel file | `channels.csv`, 38 columns | `channels.csv`, 51 | `channels.csv`, 55 | `Channel.CSV`, 77 | `channels.csv`, 56 |
| Zone file | `zones.csv`, 5 columns | `zones.csv`, 11 | `zones.csv`, 12 | `DMRZones.CSV`, 12 | `zones.csv`, 12 |
| Talkgroup file | `talkgroups.csv`, 5 columns | `talkgroups.csv`, 7 | `talkgroups.csv`, 5 | `DMRTalkGroups.CSV`, 5 | `talkgroups.csv`, 5 |
| Scanlist file | `scanlists.csv`, 12 columns | `scanlists.csv`, 18 | `scanlists.csv`, 18 | `ScanList.CSV`, 18 | `scanlists.csv`, 18 |
| Frequencies | five decimals | as written in the input | five decimals | five decimals | five decimals |
| Airband | not read | not read | not read | `AMAir.CSV`, `AMZone.CSV` | not read |

The numbers run oldest CPS to newest, and each is a fixed identifier — a format
discovered later is appended rather than slotted in. **Format `1` is the default
because it is the layout the Perl original wrote**, so a command line that names
no format keeps producing what it always has.

Format `0` is the narrowest: its channel row is format `1`'s first 38 columns
(with `Scan List` named `CH Scan List`), its zones and scanlists carry no RX/TX
frequency column beside each channel they name, and its talkgroups have no
`Country` or `Remarks`.

Format `2` differs from `1` in the channel row from column 11 onward, so
importing `1` output into a CPS that wants `2` would land every field in the
wrong column. Formats `2` and `3` share a layout; `3` simply continues past
column 55 with a tail of NXDN and miscellaneous settings, and splits the TX
color code into its own `txcc` column (always the same value as the RX one).
Both add a trailing `Zone Hide` to zones and drop `Country` and `Remarks` from
talkgroups.

Format `4` is format `2` with the channel row one column wider: column 20 is
renamed `RX Color Code` and a trailing `TxCC` repeats its value, the same split
format `3` makes at column 76. Its zone, scanlist and talkgroup files are
byte-identical to format `2`'s, so the only thing that picks between them is
whether your CPS wants 55 channel columns or 56.

Format `3` is also the only one whose file names differ, because CPS 1.05 handles
the AM airband alongside DMR and keeps the two apart by name: the DMR zones and
talkgroups take the prefix, leaving `AMZone.CSV` and `AMAir.CSV` for the airband.
Those two are written only when `--am-air-csv` gives them something to hold —
without it neither file appears and the CPS keeps whatever airband channels the
radio already has.

Any format will write the airband pair if asked, since the pair has only one
shape; passing `--am-air-csv` to any format but `3` warns that the CPS that
format targets will not read them, but still builds everything.

One AT-D878UV shows why this is a CPS property and not a radio one: exported
from two CPS versions, its channel file came out 52 columns wide from the older
and 55 from the newer, while its zones, scanlists and talkgroups were identical
either way. The 55-column one is format `2`. The 52-column layout is a strict
prefix of it and is **not** a format this tool writes — update the radio's
firmware and it becomes a format `2` radio.

If an import is rejected or lands values in the wrong fields, try another
format rather than assuming your radio's name picks it — export a codeplug from
your own CPS and compare its headers against the four generated files.

### The qdmr codeplug

`--cps-format=qdmr` is not a CPS layout. It writes one file, `codeplug.yaml`: a
qdmr 0.15.1 codeplug for the [RadioFoundry](https://radiofoundry.org) Codeplug
Editor, which imports it into a DM-32UV running RadioFoundry firmware. It is
built from the analog, digital-repeaters and talkgroups files:

- Each analog row is an FM channel, with a zone for each `Zone` value.
- Each repeater is a zone of one DMR channel per timeslot that carries a
  talkgroup, named `ARA TS1`, `ARA TS2` and so on. `--nicknames` picks prefix or
  suffix; with `off`, or no nickname, the zone name is cut to fit. The channel
  listens to a group list of that timeslot's talkgroups and transmits on the
  first of them; pick another talk target on the radio.
- Repeaters carrying the same talkgroups on a timeslot share a group list.
- The contacts are the talkgroups some channel uses.

Checked against: the RadioFoundry Codeplug Editor as of 2026-12-07, importing
qdmr 0.15.1 and writing it to a DM-32UV running RadioFoundry firmware. Built from the PNW
files of 2026-11-07, the codeplug worked on the air through West Tiger Mtn 2 UHF
and the MM/RexX hotspot, on the Parrot talkgroup.

Some things are left for the editor:

- **Digital-others and airband are not used.** `--digital-others-csv` is not
  required; give it, or `--am-air-csv`, and the build warns that it was
  ignored.
- **No scan lists.** Build your own.
- **No Radio ID.** Add yours, from [RadioID.net](https://radioid.net), in the
  RadioFoundry editor or qdmr before writing to the radio.
- **No radio settings.** Set them in the RadioFoundry editor or qdmr.

RadioFoundry holds 1,024 channels, 1,024 contacts, 68 zones of 80 channels and
76 group lists of 32 talkgroups. Over any of these, the build still writes
everything, and warns with the count; delete what you don't want in the editor.
The full PNW set is over on zones (91) and group lists (83).

Channels outside the DM-32UV's bands are written as given. In the PNW set, the
analog channel `FM 223.5` and the repeater `Tacoma/Baldi 2` are 220 MHz, which
the DM-32UV doesn't have; delete them in the editor.

On the radio, the channel knob steps through channels, so on a repeater it
moves between the TS1 and TS2 channels, not between talkgroups. Two
RadioFoundry settings make the per-timeslot channels easier to use:

- **Talkgroups on Up and Down.** Set **Settings > Keys > Up/Down on Home** to
  **Talk target**. **Up** and **Down** then step through the channel's
  talkgroups, and the knob still changes channel. To make a talkgroup the
  channel's default, pick it in the talk target picker (the **Talk target**
  side key) and hold **OK**.
- **Both timeslots at once.** A short press of **Monitor** on a DMR channel
  turns on digital monitor, which plays calls on either timeslot and any
  talkgroup, one call at a time. **PTT** still sends on the channel's own
  timeslot, so to answer a call on the other one, turn the knob to the
  repeater's other channel. **Settings > Monitor by default** turns digital
  monitor on whenever you select a DMR channel.

### Adding a CPS format

A format is not a list in the code — it is a file. Every
`channel-defaults-<name>.csv` in the config directory is a format, named after
whatever stands where `<name>` is, and that one file is usually the whole of it:

```text
channel-defaults-D578UV.csv     ->  --cps-format=D578UV
```

`qdmr` is taken by the [qdmr codeplug](#the-qdmr-codeplug), so a
`channel-defaults-qdmr.csv` is an error.

The file gives the value for every CPS field the inputs do not mention, one row
per column, holding the column number, the heading your CPS gives it, and the
default:

```csv
0,No.,REQUIRED
1,Channel Name,REQUIRED
...
20,RX Color Code,0
21,Slot,1
22,Scan List,REQUIRED
```

Which of the builder's fields lands in which column is worked out from those
headings, so a CPS that uses the names Anytone has used so far needs nothing
else. `REQUIRED` marks a column the inputs must fill; a build that reaches one
still empty stops and says which.

Everything a channel layout cannot say — what the other three files are called,
and the handful of places their shape differs — defaults to what formats `2`,
`3` and `4` all do, which is what a newer CPS is most likely to want. A CPS that
disagrees needs a `format-<name>.csv` beside it, also CSV, a key and a value per
row:

| Key | Default | |
| --- | --- | --- |
| `label` | the format name | What the website calls it in the format menu. |
| `tested` | `no` | Whether it has been checked against a real CPS export. |
| `freq_decimals` | `5` | Decimal places for frequencies, or `as-is` to pass the input through. |
| `zone_hide` | `yes` | The trailing `Zone Hide` column on zones. |
| `talkgroup_notes` | `no` | `Country` and `Remarks` columns on talkgroups. |
| `member_freqs` | `yes` | RX/TX frequency columns beside each channel zones and scanlists name. |
| `airband` | `no` | Whether this CPS reads the `AMAir.CSV` / `AMZone.CSV` pair. |
| `file.channels` etc. | `channels.csv` etc. | What this CPS calls each of the four outputs. |
| `column.<n>` | *derived* | Force column `<n>`, for a heading the builder does not recognise. Empty unmaps it. |

Rows beginning with `#` are comments. A key that is not one of these is an
error rather than something skipped, because a misspelled `zone_hide` that
quietly did nothing would produce a codeplug the CPS imports without complaint
and fills in wrong. The five packaged formats are defined this way and nothing
else — `anytone_config_builder/config` is worth reading as the worked example.

Unless a format says `tested,yes`, building on it warns that it has not been
checked against a real CPS export. Nothing stops you; compare what comes back
against a codeplug exported from your own CPS before trusting it.

`--config` names a directory of your own. It is read **on top of** the packaged
one rather than instead of it, so it need hold only what you are adding, and a
format of the same name as a packaged one replaces it:

```console
$ mkdir ~/cps-formats
$ cp channel-defaults-D578UV.csv ~/cps-formats/
$ anytone-config-builder ... --config=~/cps-formats --cps-format=D578UV
```

The website can do the same thing without a checkout: under *CPS format*, open
"My CPS is not in the list". The section explains the two files, offers the
packaged formats for download as something to start from, and takes the result
back through the same picker. It joins the menu for as long as the tab is open
— nothing is stored, so keep your copy where you keep your other codeplug CSVs.

### Nicknames

Append `;NICK` to a zone name in the repeaters file and the nickname can be
worked into each channel name, which helps when every repeater's channels are
otherwise named identically after their talkgroups. With `Ariel/Ariel VHF;ARA`
as the zone name, the zone is still called `Ariel/Ariel VHF` and its channels
come out as:

| `--nicknames=off` | `--nicknames=prefix` | `--nicknames=suffix` |
| --- | --- | --- |
| `Audio Test 2` | `ARA Audio Test 2` | `Audio Test 2 ARA` |
| `BC 1` | `ARA BC 1` | `BC 1 ARA` |
| `California 1` | `ARA California 1` | `California 1 ARA` |

Talkgroup names take a `;nick` suffix too, used when the full name plus the zone
nickname will not fit in 16 characters. The `-forced` modes always use the short
form even when the long one would fit.

`prefix` is the default: with `off`, every repeater in the matrix produces a
channel named after nothing but its talkgroup, so the thousands of channels
collapse onto a hundred-odd names and the CPS has no way to tell them apart.

## Input files

Plain ASCII CSV, editable in any spreadsheet. The files in the repo root are a
working PNW set you can copy and adapt.

### Analog

`Zone, Channel Name, Bandwidth, Power, RX Freq, TX Freq, CTCSS Decode, CTCSS Encode, TX Prohibit`

- **Zone**, **Channel Name** — up to 16 characters
- **Bandwidth** — `25K` for FM, `12.5K` for NFM
- **Power** — `Turbo`, `High`, `Mid`, `Low`
- **RX/TX Freq** — MHz
- **CTCSS Decode/Encode** — tone in Hz, a DCS code such as `D023N`, or `Off`
- **TX Prohibit** — `On` or `Off`. Useful for receive-only entries such as NWS
  weather channels

### Digital-Others

One-off DMR channels — simplex, hotspots, digital APRS.

`Zone, Channel Name, Power, RX Freq, TX Freq, Color Code, Talk Group, TimeSlot, Call Type, TX Permit`

- **Talk Group** — must match a name in the talkgroups file
- **TimeSlot** — `1` or `2`
- **Call Type** — `Group Call` or `Private Call`
- **TX Permit** — `Always`, `ChannelFree`, `Same Color Code`, `Different Color Code`

### Digital-Repeaters

Where most of the work happens. The first six columns describe the repeater:

`Zone Name, Comment, Power, RX Freq, TX Freq, Color Code`

**Comment** is for your own notes and is ignored. Every remaining column is
headed with a talkgroup name, and each cell holds the timeslot that talkgroup
uses on that repeater — `1`, `2`, or `-` if it isn't carried. Append `P` (for
example `1P`) for a private call.

That matrix is multiplied out into one channel per repeater per talkgroup, so
adding a repeater means adding one row.

### Talkgroups

Two columns, no header: the talkgroup name and its numeric ID. Names must match
the ones used in the two DMR files above.

### Airband

`Zone, Channel Name, Frequency`

Optional, and passed with `--am-air-csv`. `Airband__PNW.csv` in the repo root is
a starting point to fill in.

- **Zone**, **Channel Name** — up to 16 characters
- **Frequency** — MHz, written out to four decimals

One row per channel *per zone*. Unlike the analog file, a channel name repeated
across zones is **one** airband channel with two memberships, not two channels —
the radio keeps a single flat airband table that the zones then name. The same
name at two different frequencies is an error, since one table entry cannot be
both.

## Output

For the CPS formats, four files, ready to import — plus two more when
`--am-air-csv` is given. (The qdmr codeplug is the one `codeplug.yaml`; see
[The qdmr codeplug](#the-qdmr-codeplug).) The
names below are what formats `0` to `2` and `4` write; format `3` writes the same four as
`Channel.CSV`, `DMRZones.CSV`, `ScanList.CSV` and `DMRTalkGroups.CSV`.

- `channels.csv` — one channel per row in the analog and digital-others files,
  plus one per repeater/talkgroup pair from the matrix
- `zones.csv` — one zone per zone named in the analog and digital-others files,
  plus one per repeater
- `scanlists.csv` — one per zone from the analog and digital-others files, and
  one per *talkgroup* from the repeaters file, so hitting scan while listening
  to a talkgroup sweeps that talkgroup across every repeater carrying it
- `talkgroups.csv` — the talkgroup list
- `AMAir.CSV`, `AMZone.CSV` — the airband channel table and the zones over it,
  only when `--am-air-csv` is given. Same name whichever format is chosen.

The CPS caps a scanlist at 50 channels and a zone at 250. Anything longer is
truncated with a warning on stdout.

### Radio limits

How many of each thing the radio itself holds is a different matter, and going
over one is an error rather than something to truncate: the CPS would refuse
the import anyway, and quietly dropping the four-thousand-and-first channel is
a worse answer than saying so. The numbers are the AT-D890UV's, applied
whichever CPS format you build for (the qdmr codeplug checks RadioFoundry's
instead, and only warns):

|                  | limit |
|------------------|-------|
| channels         | 4000  |
| zones            | 250   |
| scanlists        | 250   |
| talkgroups       | 10000 |
| airband channels | 256   |
| airband zones    | 16    |

Each is checked as the input is read, so the message names the file and line
that went over. Talkgroups are counted as *defined* in the talkgroups file,
not as referenced by a channel.

An input file over 10MB, or a single CSV field over 4096 bytes, is refused
before it is parsed. Neither is a size any real codeplug input approaches; the
limits are there so a corrupt or hostile file is turned away rather than read
into memory — which matters most in the browser, where it lands in the wasm
heap.

The config directory supplies the value for every CPS field the inputs don't
mention, in a file per CPS format. The packaged one is
`anytone_config_builder/config`, wherever that package happens to live, and it
is always read. `--config` names a second directory read on top of it, which is
how a format is added without touching the package — see
[Adding a CPS format](#adding-a-cps-format). To change the defaults every
generated channel starts from, edit the packaged files in a checkout, or put an
edited copy of the one format you care about in a `--config` directory of your
own.

## Before importing into the CPS

- **Duplicate names.** Repeater channels are named after their talkgroups, so
  the same name recurs across repeaters. Enable *Tools > Mode >* "Contact name
  is not unique / Channel name is not unique" first, or the import will fail.
- **Radio ID.** The output references a radio ID named `DMR ID`. Under the
  *Digital* tab, add your DMR ID to the Radio ID List under that name.
- **Contacts.** Not generated. Start from a codeplug that has them, then import
  these files over the top.

## Differences from the Perl original

- **Over-long names are truncated, not fatal.** Zone names, channel names and
  contacts longer than 16 characters are reported as `Invalid <thing>:
  '<original>' is more than 16 characters, truncated to '<what it kept>'` and
  the build continues. The Perl stopped instead, which meant one long name in a
  community input file cost you the whole run.

  The talkgroup table is keyed on the same shortened name, so a channel pointing
  at an over-long talkgroup still resolves. Two talkgroups sharing their first
  16 characters collapse into one entry the radio cannot tell apart, and warn.

  A run that truncates still exits **0** — check stderr, not the exit status, if
  you need to know whether anything was cut.
- **Errors go to stderr**, warnings to stdout. The Perl printed both to stdout.
- **A blank line mid-file is skipped** rather than parsed as a row, because
  Python's `csv` yields `[]` where Perl's `Text::CSV` yields a one-element row.
- **`--cps-format` is new.** The Perl only ever wrote the one layout, which
  survives as format `1`, the default. The other four, and any you add
  yourself, are layouts it could not write at all.
- **`--nicknames` defaults to `prefix`**, where the Perl defaulted to `off`. On
  a repeater matrix of any size `off` names every channel after its talkgroup
  alone, so a run with no flags produced thousands of channels sharing a hundred
  names — files the CPS accepts but the radio cannot be used with. Pass
  `--nicknames=off` for the Perl's behaviour.
- **Scanlist rows fill all 18 columns.** The Perl emitted only 12 values under
  its own 18-column header, so everything from `Priority Channel 1` onward sat
  one column to the left and `Dwell Time[s]` was missing entirely. The values now
  written are the ones AT-D878UV and AT-D890UV exports both contain, identically
  on every scanlist.

Argument handling deliberately keeps `Getopt::Long`'s habits: an unknown option
warns on stderr and prints usage, stray non-option arguments are ignored, `--`
ends option parsing, and unique option prefixes such as `--sort` are accepted.

## Known issues

- **CTCSS tones are passed through as written.** An input of `123` stays `123`,
  where a radio's own export says `123.0`. Harmless if your CPS is relaxed about
  it; normalise the input file if it is not.
- **Zones are written with `Zone Hide` off.** Formats `2` and `3` end each zone
  row with `0`, where a radio's own export writes `1` on every zone. The CPS
  accepts `0` — it is what the AT-D890UV CPS 1.05 imported — and appears to
  normalise the column on export.
- **Analog channels carry digital defaults.** They get `Busy Lock/TX Permit` from
  the defaults file where a radio would write `Off`, and their `Contact` is left
  blank where the CPS back-fills a placeholder talkgroup. Harmless — the CPS
  normalises both on import — but it is why generated and exported files differ
  on analog rows.

## Website

The same builder runs in a browser, for people who would rather not install
Python at all. `site/` holds the page and `build_site.py` assembles it:

```sh
python3 build_site.py
cd site-build && python3 -m http.server 8000
```

`site-build/` is the whole site — static files, nothing to run on the server.
The builder is stdlib-only and therefore runs unmodified under
[Pyodide](https://pyodide.org), so the visitor's CSVs are never uploaded; there
is no server to upload them to. The page calls the same `cli()` the `acb`
command does, over the same packaged channel-defaults files, so its output is
byte-for-byte what the command line would have written — including for a CPS
format the visitor adds, which the page hands to the builder the same way
`--config` does.

The wheel is rebuilt on every run and the page reads its version from
`manifest.json`, so a `bump-my-version` bump reaches the site by rebuilding it
rather than by editing anything.

Pyodide is served from the site itself. `build_site.py` fetches the 6MB core
build, which takes `site-build/` to about 13MB — only the core is needed, since
the builder is unpacked straight onto `sys.path` rather than installed with
`micropip`, so none of Pyodide's bundled packages are wanted.

It is served rather than linked because a worker loads it with
`importScripts()`, which takes no `integrity` attribute: there is no way to
pin what a CDN returns. Whatever it served would run in the worker, same
origin, over whatever CSVs the visitor picked. Hosting it removes the question.

If you would rather have the smaller upload and accept that:

```sh
python3 build_site.py --pyodide-cdn
```

A CDN build needs `https://cdn.jsdelivr.net` added to both `script-src` and
`connect-src` in the policy below, and in the `<meta>` tag in `site/index.html`.

### Deploying

Every path in the page is relative, so the site works at a domain root, in a
subdirectory, or under the `/<repo>/` path GitHub Pages serves a project from —
without rebuilding.

#### GitHub Pages

This is where the published site lives, and pushing a tag is the whole release:

```sh
uvx bump-my-version bump patch    # commits and tags v<version>
git push --follow-tags
```

`.github/workflows/publish-site.yml` then runs the four regression suites,
refuses to continue if the tag and `__version__` disagree, runs `build_site.py`,
and deploys `site-build/` to Pages. Pushing to `master` publishes nothing, so
work in progress on the default branch cannot reach visitors. The Actions tab's
*Run workflow* button redeploys the current tag without cutting a version.

Two things need setting once, per repository. Pages has to build from
Actions rather than from a branch:

```sh
gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow
```

And the `github-pages` environment has to let tags deploy. GitHub creates that
environment with a branch policy allowing the default branch and nothing else,
so the build succeeds and the deploy is rejected with "not allowed to deploy to
github-pages due to environment protection rules" — which only shows up on a
real tag, never on a `workflow_dispatch` run from `master`:

```sh
gh api -X POST repos/<owner>/<repo>/environments/github-pages/deployment-branch-policies \
    -f name='v*' -f type=tag
```

Two things that usually break WebAssembly on a static host are not problems
here: Pages serves `.wasm` as `application/wasm`, and an artifact deployed by
`actions/deploy-pages` is served as-is with no Jekyll pass, so no `.nojekyll` is
needed. What Pages *cannot* do is set response headers — see below.

#### Your own server

```sh
rsync -a --delete site-build/ user@host:/var/www/acb/
```

An nginx server block. The `.wasm` type is the part that bites: nginx's stock
`mime.types` had no entry for it before 1.21, and the wrong type stops
WebAssembly instantiating. With `nosniff` set below it is no longer merely
likely to break — a `.wasm` served as the wrong type will not be sniffed back
into working — so keep the `types` line.

```nginx
server {
    listen 443 ssl;
    server_name acb.example.org;
    root /var/www/acb;

    types { application/wasm wasm; }

    gzip on;
    gzip_types text/css application/javascript application/json text/csv
               text/x-python application/wasm;

    # Everything the page loads is its own; 'wasm-unsafe-eval' is what Pyodide
    # needs to compile its WebAssembly.  Kept in one file because add_header is
    # not additive: a location block that sets any header of its own drops every
    # add_header inherited from here, so each one below has to include it again.
    include /etc/nginx/snippets/acb-security-headers.conf;

    location / { try_files $uri $uri/ =404; }

    # The wheel carries its version in the filename, so it can cache forever;
    # index.html must not, or a rebuild goes unnoticed.
    location ~ \.whl$ {
        include /etc/nginx/snippets/acb-security-headers.conf;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }
    location = /index.html {
        include /etc/nginx/snippets/acb-security-headers.conf;
        add_header Cache-Control "no-cache";
    }
}
```

`/etc/nginx/snippets/acb-security-headers.conf`:

```nginx
add_header Content-Security-Policy "default-src 'none'; script-src 'self' 'wasm-unsafe-eval'; worker-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'none'" always;
add_header X-Content-Type-Options nosniff always;
add_header Referrer-Policy no-referrer always;
```

`site/index.html` carries the same policy in a `<meta>` tag, so the page is
covered even on a host you do not control. That tag is not a substitute for the
header: it applies to the document alone, and a dedicated worker takes its
policy from the headers its *own script* is served with. Since the worker is
where Pyodide is loaded and compiled, the header is what actually constrains
the part that matters.

Which GitHub Pages cannot do: it serves no configurable headers, so on
`github.io` the worker runs under no policy at all and only the `<meta>` tag's
cover of the document survives. Self-hosting behind the block above is the
stricter deployment, and remains the one to choose if that matters to you.

What is actually lost is defence in depth, not the privacy claim: the page has
no upload path to begin with, which is what keeps your files local, and the
worker fetches nothing that is not its own. But it does mean the vendored
Pyodide matters more on Pages, not less. `importScripts()` takes no `integrity`
attribute and there is now no CSP behind it either, so a `--pyodide-cdn` build
published here would have nothing whatsoever constraining what it ran.

No `Cross-Origin-Opener-Policy` or `Cross-Origin-Embedder-Policy`: nothing here
uses `SharedArrayBuffer`, so cross-origin isolation would cost compatibility
and buy nothing.

## Tests

```sh
python3 tests/test_output_regression.py
python3 tests/test_error_regression.py
python3 tests/test_args_regression.py
python3 tests/test_format_regression.py
python3 tests/test_web_equivalence.py
```

Golden-file regression tests covering the generated files for all five packaged
CPS formats and the qdmr codeplug across all 30 combinations of `--sorting`,
`--nicknames` and `--hotspot-tx-permit`, 70 malformed-input cases, 25
command-line cases, and 30 format-discovery cases. They need nothing installed and run from any directory.
See [tests/README.md](tests/README.md) for how to re-record them after an
intentional change.

The fourth is not a golden-file test: it runs the [website](#website)'s builder
and the command line over the same inputs and asserts they cannot be told apart,
which is the promise the website makes to someone who cannot check it themselves.

## License

GPL-3. Copyright (C) 2020 Andrew B Dickinson (K7ABD) for the original tool,
Copyright (C) 2026 Scott Robinson (AG7T) for the Python port and test suite.
See [LICENSE.md](LICENSE.md).

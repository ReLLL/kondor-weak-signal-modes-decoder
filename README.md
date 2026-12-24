# Kondor Weak Signal Modes Decoder: FT8 / FT4 / WSPR / FST4 / FST4W / JS8 / Q65

🚨 **This plugin is obsolete.** A significantly improved version is now built into **SkySDR**, a powerful SDR application for Windows, macOS and Linux, supporting over 40 radio modes and decoders, including the latest digital modes.

⭐ **[Download SkySDR at skysdr.com](https://skysdr.com/#downloads).**

**Receive-only FT8, FT4, WSPR, FST4/FST4W, Q65 and JS8 decoding, a DX map, and reception logging for SDR++, SDR++Brown and SDR# (SDR Sharp).** FT8, FT4 and WSPR start on; enable the other modes in Settings. See the stations you hear, their countries, receiver SNR, approximate distances and recent exchanges without opening a separate mapper.

Created by [ReLLL](https://github.com/ReLLL). Free software under GPL-3.0-or-later.

## Credits

This plugin builds on the weak-signal protocols, decoder algorithms and software developed by the **WSJT-X / WSJT development team**, including **Joe Taylor K1JT, Steve Franke K9AN, Bill Somerville G4WJS and Nico Palermo IV3NWV**, and many other contributors. Our FT8/FT4 decoder comes through **MSHV**, adapted by **Hrisimir Hristov LZ2HV**, and SDR++Brown. We thank the protocol designers, decoder developers, maintainers and testers whose work makes this possible.

ReLLL develops this plugin's receiver integration, mapping, reception history and interface. See [full credits](CREDITS.md) for upstream projects, authors and source references, and [third-party notices](THIRD_PARTY_NOTICES.md) for licenses. Upstream credits do not imply endorsement.

FT8/FT4 reception tables and details show decoder confidence. Questionable decodes remain in history for inspection but do not establish map spots, distance records or DX activity bearings. See [confidence and reception reliability](docs/DECODER_RELIABILITY.md).

## Download and install

🚨 **This plugin is obsolete.** A significantly improved version is now built into **SkySDR**, a powerful SDR application for Windows, macOS and Linux, supporting over 40 radio modes and decoders, including the latest digital modes.

⭐ **[Download SkySDR at skysdr.com](https://skysdr.com/#downloads).**

## Features

- **At a glance:** unique countries, unique stations, farthest distance with country, active decoding uptime, stations heard in the last five minutes, and the latest three calls with country, distance and receiver SNR. DX ACTIVITY BEARING summarizes distant reception within the shared filters. With either saved-history option on, an amber clock value after uptime shows elapsed time from the oldest retained reception; hover for its start date and meaning.
- **Three reception views:** Unique stations, All messages and Countries heard. Repeated messages stay visible in All messages; country summaries show distinct senders, mean distance/SNR and the last five senders. Each table remembers its layout and sort.
- **Waterfall corner:** optional, initially on. Every new reception appears with its flag, country, sender, distance, SNR and full italic message, including repeats. Rows pulse for two seconds and expire after an adjustable 10 seconds. The farthest reception stays below, with a trophy and flag; only its Farthest label is gold.
- **Flags and details:** flags precede country names in all tables. The details pane separates station, country, distance, signal and message colors; receiver SNR follows the continuous map color scale. Drag its horizontal divider to adjust and remember its height. Double-click a country to see all its matching receptions, including repeats, newest first.
- **Distance units:** kilometers by default, with a saved miles option in General settings. Tables, map tips, statistics, details, notifications and distance filters follow this choice.
- **Flexible workspace:** resizable window, visible map/table splitter, sortable columns with saved drag order, widths and visibility, map-only and table-only views. Newest **Station first heard** comes first by default; repeats retain the original first-heard time.
- **Message detail:** callsign, country, grid, band, receive mode, SNR, approximate distance, message text, Msg age, Msg first heard and Station first heard. One row per callsign across bands and modes, with the latest matching message and receiver values. Age values show seconds with ago through 600 seconds, then date/time in the computer's time zone; sorting uses timestamps. Hover reveals local timestamps with the UTC offset; right-click opens Google, QRZ or HamQTH for the transmitting or addressed station.
- **DX map:** Esri street map by default, Humanitarian OpenStreetMap or bundled offline world map. Country names, day/night shading, home marker, continuous SNR coloring (default on, optional), faint country highlights, and dark-blue animated dotted arcs between addressed stations with received location evidence. Arcs follow the host's visible spectrum, including zoom and pan.
- **Focused reception:** one compact, responsive filter bar shared by the map and all table tabs, with band/mode filters, CQ/general-call and two-way message filters, search, exclusions and time windows. Sender, Target and Mod identify the transmitter, addressed callsign and latest receive mode; numeric ranges cover every signal, age and reception-count column.
- **Clear visual feedback:** nine-second reception highlight, latest-batch map halos and green age values, green country cells for the three most recently discovered countries, retained across message updates, and bold gold for the farthest station's country and distance.
- **Reversible false-decode filter:** optional Remove likely falses hides unresolved sender hashes and checks identified senders' received/cached grids against callsign-country outlines, with border tolerance and portable-station exceptions. It updates existing and new entries in views and reception statistics while preserving saved records. Valid portable/remote stations and unresolved hash receptions can also be hidden; this heuristic starts off.
- **Compact controls:** a fixed status bar shows fading operation messages without shifting the workspace. Default sorting restores the newest-first order; Restore defaults resets preferences and layouts after confirmation while preserving reception history and home setup.
- **Persistent logs:** UTF-8 CSV with UTC dates, callsigns, SNR, frequency, distance and message details. Commas, quotes and line breaks are escaped. Choose the file location and size limit in Settings.
- **Bounded database history:** the default keeps up to 100,000 saved receptions, then deletes the oldest in background batches until 95,000 remain. Checks run every 30 minutes and at startup. Settings > History > History DB shows record count, database size and retained start date, and lets you change both thresholds or disable the limit. CSV logs have a separate size limit. Saved statistics describe retained history. Larger limits can slow searches and filters.
- **Saved-message cleanup:** preview and confirm one-off deletion by local date range, country, missing distance or missing grid. SQLite and known CSV logs are cleaned together, map/table statistics update, and SQLite is compacted in the background. Delete transmitter and Ignore transmitter are separate actions, each with an optional checkbox to combine them.
- **Quick time windows:** choose Last hour, Last 6 hours, Last 24 hours, Last 7 days or Last month in the shared filter bar. All clears the time limit for both views; Reset clears reception filters too. Time windows remain available when saved history is enabled.
- **Optional GridTracker feed:** direct local UDP using WSJT-X packets, initially off, with `127.0.0.1:2237` ready to enable. No separate bridge is required for this feed.
- **Quiet defaults:** alert sounds, map marker counts and both saved-history options start off. Individual alert sounds are selectable.

The decoder window starts hidden each time the host launches. Enabled reception, logging and notifications continue in the background. Click Open Kondor Decoder in the host's plugin panel to show current data.

Closing the decoder window keeps reception, logging, alerts and integrations running while the sidebar switch is on. Open brings the window forward with current data and preserves its size and position. Each host starts with empty visible views and fresh session statistics by default. **Use saved history for stats** includes retained receptions in the totals. **Use saved history for everything** also restores the map, table and first-heard times. Both start off and load in the background; uptime always measures this session's active decoding. Live reception, table/map updates and logging continue while history is enabled. Clear asks for confirmation and preserves saved logs. Its checked **Reset stats** option returns to session mode and turns off both history options.

Map markers and table rows share station actions. Ignore transmitter blocks future receptions and keeps saved data. Delete transmitter removes saved receptions and allows new ones. Each confirmation offers one unchecked checkbox to also do the other operation. Unresolved and malformed identities are accepted; rows with no transmitter identity match only that exact message. Unignore allows future receptions without restoring deleted records.

🚨 **This plugin is obsolete.** A significantly improved version is now built into **SkySDR**, a powerful SDR application for Windows, macOS and Linux, supporting over 40 radio modes and decoders, including the latest digital modes.

⭐ **[Download SkySDR at skysdr.com](https://skysdr.com/#downloads).**

## WSPR, FST4, FST4W and Q65 reception

Version 1.0.39 also receives **WSPR, FST4, FST4W and Q65**, using pinned official WSJT-X decoder routines. FT8, FT4 and WSPR start on, with switches together in the main window. FST4, FST4W and Q65 start off and can be enabled in **Modes...** or **Settings > Reception**. Saved on/off choices are remembered. **Sequence: All** is the default and checks every supported sequence length at once; choose one length to reduce decoder work. Q65 still needs matching tone spacing: All supports A-C; D requires 30 seconds or longer and E requires 60 seconds or longer. Q65 currently decodes individual sequences without cross-sequence averaging. FT8/FT4 keep their existing controls.

The same map, tables, countries, saved history and CSV logging handle the new receptions. The shared **Mod** filter selects a protocol; **Beacon** selects WSPR/FST4W messages. Details show reported transmitter power separately from the SNR measured at your receiver. Map shapes identify mode: circles for FT8/FT4, squares for WSPR, triangles for FST4, diamonds for FST4W and hexagons for Q65. Distances remain relative to your home grid; beacons have no QSO target or communication arc. GridTracker forwarding currently covers FT8/FT4.

Capture waits for complete UTC sequences. In All, the progress bar follows the shortest length while longer lengths collect in parallel; 30-minute modes need a full uninterrupted 30-minute sequence after its UTC boundary. Tuning, stopping or changing modes discards partial audio. Sequence lengths share audio blocks. Additional modes use a separate bounded worker, with at most four capture channels, 96 MiB of capture audio and 32 queued jobs referencing at most 96 MiB of unique audio. Expired or excess jobs are skipped and counted. See [mode configuration and validation](docs/MULTIMODE.md).

Click a station row or use Up/Down in its table to select and highlight it on the map. Double-click a table row or click a map station to open details. Closing details keeps the station selected.

### JS8 reception

Enable **JS8** in **Modes...** or **Settings > Reception**. It starts off and remembers your choice. **Speed: All** receives Normal (15 s), Fast (10 s), Turbo / JS8 40 (6 s) and Slow (30 s); experimental JS8 60 is excluded. Tune a capture covering a JS8 dial preset, such as **7.078 MHz** or **14.078 MHz**. JS8 uses octagonal map markers and the existing tables, filters, home distances and history.

The receive-only decoder and message parser come from pinned [JS8Call](https://github.com/js8call/js8call) source, developed by **Jordan Sherer KN4CRD**, **Allan Bazinet W6BAZ** and contributors, building on WSJT-family work. Longer messages appear as frames arrive and are marked **incomplete** until their final frame and any required checksum pass. Missing headers remain unattributed fragments; ordinary message text is never treated as proof of a sender or location. A separate bounded JS8 worker keeps its decoding and recovery apart from FT8/FT4. [JS8 behavior and limits](docs/MULTIMODE.md#js8-reception).

## Screenshots

Live reception in SDR++Brown, showing the DX map, reception tables, country flags and waterfall notifications.

![Live FT8/FT4 reception with the plugin and waterfall notifications](docs/images/live-reception-overview.jpg)

![Decoder workspace with country statistics, map and unique stations table](docs/images/decoder-workspace.jpg)

## Read the numbers correctly

Distance uses the great-circle path between your home grid center and a received station grid center. `*` before a distance marks recent cached grid evidence. **Approximate unknown distances based on country** is available in Settings > General and starts on. `[C]` marks a near-side country-grid estimate when normal grid evidence is unavailable. It works with existing and new visible receptions and stays separate from station positions and distance records. Country-name variants are recognized, including European/Asiatic Russia and Turkey; these regional labels use the whole-country outline for this coarse estimate. Missing or ambiguous outlines stay unknown. A callsign prefix identifies a DXCC entity rather than an exact transmitter location. See the [distance explanation](docs/USER_GUIDE.md#colors-and-distance-evidence) for limits.

**DX activity bearing** and its compass follow the shared reception filters and the current session/history scope. They summarize short-path bearings from home to the farthest matching stations in the selected time window. All with saved history includes retained historical and live receptions; Last 15 minutes limits the sample to those 15 minutes. Historical/custom date ranges use matching past receptions without an additional age cutoff. All supported modes can use received/cached grids or, when country estimates are enabled, the existing near-side country-grid approximation. `[C]` marks a bearing containing country estimates; hover for the sample and estimate count. Country-only directions are coarse and cannot locate the transmitter within its country. It describes observed reception activity in the selected period, not measured arrival direction or a propagation forecast. An older history selection does not describe current conditions. An addressed message and an arc do not prove a completed contact.

[User guide](docs/USER_GUIDE.md) explains the columns, colors, settings, map cache, scientific limits and GridTracker setup. The same essentials are available in the plugin's **Help** dialog.

## CPU and memory on macOS

Measured on an Apple M2 Max with 12 cores and 32 GB RAM, receiving 40m FT8 and FT4 from a 3.2 MS/s SDR capture. Each state ran for about 60 seconds with the same 1512 x 921 Brown window. Totals include Brown and the decoder helper.

| State | Average CPU | Average memory |
| --- | ---: | ---: |
| Plugin unloaded | 30.5% | 576 MB |
| Decoding, window closed | 34.6% | 901 MB |
| Decoding, map and tables visible | 47.5% | 873 MB |
| Sidebar switch off after decoding | 28.4% | 941 MB |

100% CPU means one core. Memory is macOS physical footprint in decimal MB. These are short measurements on quiet live RF; decoding load, map rendering and caches affect the results. Closing the window reduced CPU while reception continued. Switching the plugin off stopped decoding but retained an idle helper and cached memory; unloading it is a different state. The active helper averaged about 1% CPU and 277 MB. No separate mapper helper was used; GridTracker and the legacy decoder were off.

## Build and contribute

See [building and releasing](docs/RELEASING.md) and the [Windows build guide](docs/WINDOWS.md). The decoder uses pinned SDR++Brown/MSHV code, with FFT plan lifetime fixes. History uses SQLite and polygon triangulation uses Mapbox Earcut. macOS dialogs and sound use AppKit; Windows uses native Windows dialogs and a separate decoder process connected through the SDR# SDK. [Third-party notices](THIRD_PARTY_NOTICES.md).

## Feedback wanted

Also try [Maverick Text Modes Decoder: CW / RTTY / JS8 / Olivia / PSK31 / PSK63](https://github.com/ReLLL/maverick-text-modes-decoder), our companion plugin for text modes. Test both plugins and share reception reports, bugs or ideas through their GitHub Issues or [@FoxOnTheRunTr](https://x.com/FoxOnTheRunTr).

We need your feedback: reception results, bugs, feature ideas and general UI suggestions. Post to **[@FoxOnTheRunTr on X / Twitter](https://x.com/FoxOnTheRunTr)** or open a **[GitHub issue](https://github.com/ReLLL/kondor-weak-signal-modes-decoder/issues)**. Tell us what worked and what felt confusing.

For a bug report, include the plugin version, SDR application/build, operating system, radio hardware, mode and steps to reproduce it. Relevant messages or screenshots help; review them for private information before sharing.

🚨 **This plugin is obsolete.** A significantly improved version is now built into **SkySDR**, a powerful SDR application for Windows, macOS and Linux, supporting over 40 radio modes and decoders, including the latest digital modes.

⭐ **[Download SkySDR at skysdr.com](https://skysdr.com/#downloads).**

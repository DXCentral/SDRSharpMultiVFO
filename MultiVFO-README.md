# Multi-VFO for SDR#

Preview **0.4.0.0** · DX Central Studio · SDR# 1922 Beta / .NET 10 on Windows. The installed version appears in the dock and full interface. AnyCPU assembly; see VALIDATION.md for actual tested hosts.

Keep any number of quick-switch VFO memories. Each saves frequency, label, demodulator mode, filter bandwidth, button color, group, spectrum-marker choice and Auto Tune inclusion choice. One receiver/VFO is active at a time.

## Arrange and sort in 0.4.0

Click **Arrange** beside **+ VFO** in the compact or full view. Both views enter the same mode. VFO buttons show grips; clicking selects a button instead of tuning or opening an editor. Auto Tune is temporarily held while arranging, without changing your persistent Pause setting. Click **✓ Done** to return to normal controls; an enabled, unpaused scanner starts a fresh dwell before its next visit.

- **Sort ▾** offers Frequency low-to-high/high-to-low and Label A–Z/Z–A. Empty VFOs stay at the end; equal values retain their relative order. A blank label uses the displayed frequency text.
- Select a button and use **↑ Up / ↓ Down** to move it one position earlier/later in the visible sequence.
- Drag a button onto the left half of another button to insert before it, or the right half to insert after it. An insertion line shows the target side.

Actions apply to the selected group. **All groups** rearranges the whole collection; a specific group leaves other groups in their existing positions. The resulting custom order is saved automatically and survives restart. Labels, IDs, groups, colors, modes, filters, spectrum flags and Auto Tune choices travel with each memory. VFO letters/numbers describe their current button positions.

Auto Tune continues to scan in ascending frequency order, independently of the button arrangement. Arrange mode is temporary and is not restored after restarting SDR#.

## Changes in 0.3.1

The compact dock now keeps the Auto Tune enable checkbox and live countdown/status beside Power, Pause/Resume, Show Full and the layout menu when the panel is wide enough. Narrow docks use a second header line above the VFOs. Long status text is shortened to fit; hover for the full text. The former checkbox/status rows below the VFO list are removed. Scanning behavior, settings and saved memories are unchanged.

## Changes in 0.3.0

- Auto Tune now scans marked VFOs in ascending frequency order and wraps, revisiting continuously active signals.
- Clear Pause / Resume Auto Tune buttons beside Power in compact and full views. Pause holds indefinitely and survives restart; Resume begins a fresh dwell.
- Adjustable minimum dwell between visits: 15 seconds for a new profile, 1–3600 seconds allowed. Existing saved dwell values are retained.
- Optional outside-band visits on tunable live sources, off by default. Activity cannot be checked before those visits.
- The existing unlimited scrolling VFO collection, groups, labels, colors, saved modes/filter widths and spectrum markers remain available.

## Install or update

1. Finish recordings and close the target SDR# instance.
2. Extract the install ZIP into the folder containing SDRSharp.exe, preserving Plugins/SDRSharp.MultiVFO/SDRSharp.MultiVFO.dll.
3. Replace the old DLL and keep only one copy in SDR#'s plugin scan locations. Store backups outside the SDR# installation. Keep SDRSharp.config to retain your preferences.
4. Open Menu → Plugins → Navigation : Multi-VFO.

The original ten slots migrate automatically, retaining labels, colors, mode, frequency and bandwidth. They begin in Ungrouped. Install ZIPs are for use/sharing; source ZIPs are for developers. Neither contains SDR#, your personal settings or recordings.

## Groups and unlimited VFOs

Use **+ VFO** to add a memory. Select or create a group such as MW, FM, NWR, HF or Radio Vision. **Groups...** in the full interface (or the compact panel's **...** menu) adds/renames/removes groups. Removing a group moves its memories to Ungrouped; it does not delete those memories.

The group selector filters the buttons. All groups shows the complete collection. There is no fixed memory-count limit. All matching buttons appear in one continuous scrolling view. Wide views show up to nine buttons per row; narrower panels use fewer columns. There are no twelve-button pages and no fixed saved-memory count limit. Use the scrollbar to reach later rows. Both compact layouts and the full view share the selected group. The current group is saved across normal restarts.

Click a saved VFO to recall its frequency, mode and filter bandwidth on the current receiver/source. Empty legacy slots open their editor. Right-click a button to save the current tuning, edit, change/reset its color, clear it, mark it on the spectrum, select it for Auto Tune, or delete that button. Clear keeps an empty placeholder; Delete removes it.

Saving the current tuning into an existing slot retains its label, group, color and marker/Auto Tune choices. Recall respects the current source's captured/locked band and native receiver limits. It does not select a different receiver or source.

## Spectrum markers

In the editor or right-click menu, enable **Show on spectrum**. A line and label appear at that saved frequency whenever it is in SDR#'s visible spectrum, using the VFO's custom color. Hover near its line for the label, frequency and group. All marked groups may appear, regardless of the current button filter. Nearby labels use several rows; crowded labels may be omitted while their frequency lines remain visible. An empty VFO has no marker.

## Auto Tune scanner

Mark individual VFOs with **Auto Tune on activity**, then enable the global **Auto Tune** control. Auto Tune is off by default. Marked memories across all groups are considered, regardless of the visible group filter.

The scanner waits your configured dwell, visits the lowest eligible frequency, then advances through the next eligible frequencies and wraps to the beginning. For 9490 and 9687 kHz with a 15-second dwell, it visits 9490, then 9687 after at least 15 seconds, then 9490 again. Continuously active signals stay eligible; they do not need to become quiet to re-arm. Quiet or stale channels are skipped. If none qualifies, the receiver stays where it is until activity is confirmed. A sole active target can remain tuned.

**Show Full → Auto Tune** provides:

- **Minimum dwell / time between visits**: 15 seconds for new profiles, adjustable 1–3600 seconds. Existing saved values are retained.
- **Activity threshold**: estimated spectral SNR, 8 dB by default, adjustable 1–60 dB.
- **Confirm activity for**: sustained activity for 250 ms by default, adjustable 100–10000 ms.
- **Allow visits outside the captured IQ bandwidth**: disabled by default; requires a tunable live source.

**Pause Auto Tune** holds the current tuning indefinitely while leaving manual tuning and VFO buttons available. Both views immediately show an accented **Resume Auto Tune** button. Explicit Pause persists across normal restarts. Resume and manual tuning begin a new full dwell before another automatic visit. Changing scan settings also restarts the dwell. Scanning is held while playback is stopped or an active modal dialog is open. Power off stops recall, activity analysis and spectrum markers without deleting memories.

The activity monitor reads full-band IQ without modifying it. It uses an 8192-bin spectrum up to about twenty times per second, comparing average saved-channel power against nearby median spectral noise. The channel and noise-reference bins must fit inside captured IQ; channels too close to the usable edge may be skipped. The scanner requires a recent, confirmed observation; activity is not a guarantee of speech, identification or intelligible audio. A carrier or interference can qualify. This does not create simultaneous receivers, and it follows the currently supplied stream during IQ playback/rewind.

### Optional outside-band visits

When enabled, an out-of-band marked VFO may be visited in the same frequency order **without a prior activity check**. Such a visit may be silent. After tuning, the newly captured band is measured and the next dwell applies. The setting does not open another receiver, bypass a locked source or jump outside an IQ recording. SDR# may reject a frequency according to its tuning style/source limits.

Moving the receiver center can affect other full-band plugins, current IQ recording coverage or a temporary Live Rewind buffer; existing host/plugin protections still apply. Leave this option off when you need to keep the captured band fixed. Hardware retuning across bands needs live field testing; controlled native validation uses recorded IQ and verifies recorded-source limits.

## Dock layouts

Use **... → Side panel / Horizontal strip**. Horizontal falls back to the side layout at narrow widths. **Show Full** opens the full interface; closing it returns to the dock. Clear **Use compact Show/Hide panel** to dock the full interface instead. SDR# controls docking position and stacking.

Frequency entry accepts Hz, kHz, MHz and GHz. Custom color buttons work in either compact layout and in the full view. Keyboard focus and accessible button names include the VFO label/frequency.

## Source and license

Source builds use the SDR# .NET 10 VDK with ../lib reference assemblies, Shared/Studio/*.cs and Shared/PluginWindowHost.cs. Place the project beside those folders. Use the VDK's documented native build/deploy/run workflow. Do not distribute SDR# runtime or reference assemblies with this plugin. See LICENSE.txt and VALIDATION.md.

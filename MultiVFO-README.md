# Multi-VFO for SDR#

Preview **0.2.1.0** · DX Central Studio · SDR# 1922 Beta / .NET 10 on Windows. The installed version appears in the dock and full interface. AnyCPU assembly; see VALIDATION.md for actual tested hosts.

Keep any number of quick-switch VFO memories. Each saves frequency, label, demodulator mode, filter bandwidth, button color, group, spectrum-marker choice and activity-triggered tuning choice. One receiver/VFO is active at a time.

## Changes in 0.2.1

- Replaced twelve-button pages with a single scrolling collection in both the full interface and compact layouts.
- Rows wrap at a maximum of nine buttons, preserving the narrow side-panel layout.
- Group filters, labels, custom colors, spectrum markers, Auto Tune choices and saved identities are retained.
- Ordinary refreshes reuse the existing button controls and do not repaint unchanged buttons or rebuild their tooltips. Adding/deleting memories or changing groups adjusts the displayed collection.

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

## Auto Tune: first preview

Mark individual VFOs with **Auto Tune on activity**, then enable the separate global **Auto Tune** control. It is off by default. The compact dock has a quick Auto Tune switch; full-view Auto Tune settings provide:

- **Wait between switches**: 20 seconds by default, adjustable from 1–3600 seconds.
- **Activity threshold**: estimated spectral signal-to-noise ratio, 8 dB by default (1–60 dB).
- **Confirm activity**: sustained threshold crossing for 250 ms by default (100–10000 ms).

This is a read-only full-IQ activity monitor. It samples an 8192-bin spectrum about twenty times a second when the input rate allows, independently of audio processing. Detection compares average channel power with the median nearby spectral noise level. Lower input rates need longer FFT frames. A trigger recalls the saved frequency, mode and filter bandwidth. Monitoring covers marked VFOs across all groups inside the current captured IQ band; the desired channel and nearby noise-reference bins must fit in that band. It does not tune the receiver around to search outside the current bandwidth. Broader spectrum data from SpyServer does not substitute for IQ that was not received.

After a trigger, the configured wait prevents another jump. Manual tuning or a manual VFO recall starts the same wait. Channels need one second below threshold, with 3 dB hysteresis, before they can trigger again. A continuous signal therefore does not repeatedly steal tuning. Bursts during the wait are ignored until that channel re-arms. If multiple fresh candidates are queued together, the highest estimated SNR is selected. Old observations are discarded. Only an observed in-band target can be selected; SDR#'s native tuning-style behavior still applies.

Auto Tune is paused while playback is stopped or a modal dialog is open. It analyzes the IQ stream currently supplied by SDR#, including file playback or rewound IQ; it is not a separate always-live receiver. The global choice, per-VFO choices and threshold/wait values persist on normal exit. Turning VFO recall off also disables its automatic tuning and markers.

Activity is not station identification, intelligible-audio detection or a guarantee that a frequency is clear. Existing AM carriers, interference, wideband FM and changing local noise can all affect spectral SNR. Start with a few quiet channels, adjust the threshold to your noise conditions and test before unattended use. This first Auto Tune preview needs field testing across bands and receiver setups.

## Dock layouts

Use **... → Side panel / Horizontal strip**. Horizontal falls back to the side layout at narrow widths. **Show Full** opens the full interface; closing it returns to the dock. Clear **Use compact Show/Hide panel** to dock the full interface instead. SDR# controls docking position and stacking.

Frequency entry accepts Hz, kHz, MHz and GHz. Custom color buttons work in either compact layout and in the full view. Keyboard focus and accessible button names include the VFO label/frequency.

## Source and license

Source builds use the SDR# .NET 10 VDK with ../lib reference assemblies, Shared/Studio/*.cs and Shared/PluginWindowHost.cs. Place the project beside those folders. Use the VDK's documented native build/deploy/run workflow. Do not distribute SDR# runtime or reference assemblies with this plugin. See LICENSE.txt and VALIDATION.md.

# REAPER scripts

Lua ReaScripts for the WAP mix. Pure REAPER API. No SWS or JS extension.

## Install

1. Choose **Actions** > **Show action list** > **New action** > **Load ReaScript**.
2. Select the `.lua` file.
3. Optional: select the script in the action list. Click **Add** under Shortcuts and press a key.

## Scripts

| Script | What it does |
|---|---|
| `wap_build_mix_template.lua` | Builds the full WAP template from the Routing page: tracks, folders, sends, sidechain hubs, names, group colors, pans and widths. Panned mono sources get stereo pan mode with width `0`. Sets the `fx_crush` return fader to `-13 dB`, `fx_melodic_crushed` to `-3 dB`, the `gtr_rhy_amp_b` folder to `-8 dB`, `orch_str` to `-14 dB`, the snare plate send to `-12 dB`, and the `syn_ld` delay throw send to `-inf`. No plugins. The `ggd_drums` track gets 64 channels and 16 pre-fader sends (`-10 dB`) into the kit tracks, as in the reference project; insert GetGood Drums on it. Hubs have Master/Parent Send off and key channels `3/4` (`sc_spotlight` on `gtr_rhy_bus`: `5/6`). **Update mode:** if any track name matches the template, it updates the project in place. It lists every difference (channels, parent send, color, spacer, pan, width, template fader levels, sends, missing tracks), then asks: Yes = apply all, No = review each (Yes / No / Cancel per change), Cancel = stop. Missing tracks go in at the template level. A template track in the wrong folder: it offers to move it (child tracks go with it) under its template parent. A send between two template tracks that the template does not define: it offers to delete it. Sends to other tracks stay. Names used more than once are left alone. A track with an old template name (`RENAMED_FROM` table) is matched when the new name is missing, and it offers to rename it. Never deletes tracks, never touches plugins. If tracks exist but none match, asks to append (Yes = append, No = cancel). Edit the `TEMPLATE` table at the top to change the layout. One undo step. Prints a report to the ReaScript console. |
| `wap_normalize_tracks_common_gain.lua` | Per track, applies one gain to all audio items so the loudest item peaks at `-10 dBFS`. Changes take volume only, so clip-gain rides and item balance stay. Skips MIDI, empty and silent items. Runs on every track. Switches at the top of the file: `ONLY_SELECTED_TRACKS` and `SKIP_DI_TRACKS` (off by default; turn DI skip on if the amps are already dialed). DI skip matches `bass_di`, `gtr_rhy_di_l`, `gtr_rhy_di_r` (and the older `gtr_rhy_l`, `gtr_rhy_r`) and any track name ending in `_di`. One undo step. Prints a report to the ReaScript console. |

## Template v1.7 changes

**Rhythm guitars:**
- `gtr_rhy_pitch` is gone. `gtr_rhy_di_l` and `gtr_rhy_di_r` sit directly in `gtr_rhy_bus`, Master/Parent Send off. Each DI carries its own pitch shifter.
- Each DI sends post-fader at `0 dB` to its side of two amp pairs: `gtr_rhy_amp_a_l` / `_r` and `gtr_rhy_amp_b_l` / `_r`.
- Amp A is the main pair (Disruptor on Protomech): two 4-channel tracks, pan `100% L` / `100% R`.
- Amp B is the stringy pair (Disruptor on Replica): folder `gtr_rhy_amp_b` at `-8 dB`, with `gtr_rhy_amp_b_l` / `_r` at pan `80% L` / `80% R`.
- New `fx_rhythm_room` return (4 channels, gray) in `instrument_bus`, directly above `gtr_rhy_bus`. `gtr_rhy_bus` sends to it post-fader at `-12 dB`, audio `1/2` only.

**Crush bus:**
- `instruments_crushed` is now `fx_melodic_crushed`: 4 channels, its own rust color, fader `-3 dB`, spacer above.
- `sc_spotlight` sends to it post-fader at `0 dB` into `3/4`.
- `fx_crush` (drums) moves to `-13 dB`.

**Bass:**
- `bass_low` and `bass_high` have Master/Parent Send off. Each sends post-fader at `0 dB` to `bass_bus`.
- `bass_high` has 4 channels. `sc_snare` keys it post-fader into `3/4`.

**Strings:**
- `orch_str_vln` and `orch_str_vc` merge into one `orch_str`: 4 channels, fader `-14 dB`, `fx_hall` send at `-12 dB`.

**Melody and vocal sends:**
- `gtr_oct` sends to `fx_hall` at `-16 dB` and to `fx_inst_dly` at `-14 dB`. Its width stays `100%`; narrow it by ear (about `90%`) to pull the pair in a little. `gtr_oct_l` / `_r` pan `100% L` / `100% R`.
- `gtr_amb` sends pre-fader to `fx_hall` at `-14 dB`.
- `vox_ld_bus` sends to `fx_vox_hall` at `-16 dB`. Its `fx_vox_dly` send is `-12 dB` (was `-inf`).

**Spacers:** new spacers above `fx_melodic_crushed`, `instrument_bus`, `fx_rhythm_room`, `gtr_oct` and `gtr_amb`. The rhythm spacers sit above `gtr_rhy_di_l`, `gtr_rhy_amp_a_l` and `gtr_rhy_amp_b`.

**Updating a v1.6 project:**
- Update mode offers to rename `instruments_crushed` to `fx_melodic_crushed`, `gtr_rhy_l` / `gtr_rhy_r` to `gtr_rhy_di_l` / `_r`, `gtr_rhy_amp_a` to `gtr_rhy_amp_a_l`, and `orch_str_vln` to `orch_str`. Sends to the old names follow the tracks.
- It offers to move the DIs out of `gtr_rhy_pitch` into `gtr_rhy_bus`, and inserts `gtr_rhy_amp_a_r`, `gtr_rhy_amp_b_l`, `gtr_rhy_amp_b_r` and `fx_rhythm_room`.
- No track is deleted. `gtr_rhy_pitch` and `orch_str_vc` stay and the report lists them under "Tracks not in the template". `gtr_rhy_pitch` still sends to the amps: delete it by hand, or the amps get the DIs twice.
- Plugins stay put. The old amp B plugin stays on the `gtr_rhy_amp_b` folder: move it to `gtr_rhy_amp_b_l` / `_r` by hand. Move the pitch shifter from `gtr_rhy_pitch` to each DI.

## Template v1.6 changes

**Octave melody pair:**
- `gtr_oct` becomes a folder in `gtr_mel_bus`. It holds `gtr_oct_l` (pan `70% L`) and `gtr_oct_r` (pan `70% R`), both width `0`.
- `gtr_oct` itself has no pan and width `100%`, so the folder keeps the two sides apart.
- Use it for double-tracked melodies: same notes, two real takes, one on each side.

**Strings only:**
- `orch_brass`, `orch_choir` and `orch_perc` are gone. `orch_syn_bus` keeps `orch_str_vln`, `orch_str_vc` and the synths. The bus name stays.

**Updating a v1.5 project:**
- Update mode offers to recolor `gtr_oct` to the folder shade, reset its pan to center and its width to `100%`. It inserts `gtr_oct_l` and `gtr_oct_r` under it.
- Items on the old `gtr_oct` stay on that track, which is now the folder. Move them to `gtr_oct_l` or `gtr_oct_r` by hand.
- No track is deleted. `orch_brass`, `orch_choir` and `orch_perc` stay, with their `fx_hall` sends. The report lists them under "Tracks not in the template". Delete them by hand if they are unused.

## Template v1.5 changes

**Parallel crush bus:**
- New `instruments_crushed` track in `print_bus`, directly above `instrument_bus`. It is a plain track, not a folder. White, like the other `print_bus` children.
- `bass_bus`, `gtr_rhy_bus`, `gtr_ld_bus` and `orch_syn_bus` each send to it post-fader at `0 dB`, audio `1/2` to `1/2`. On `gtr_rhy_bus` (6 channels) only `1/2` goes, so the sidechain keys on `3-6` stay out.
- No send from `drum_bus`, `gtr_mel_bus`, `sfx_bus` or the vocals. Its parent send feeds `print_bus`.
- The chain and blend live on the Mix Bus page.

**Updating a v1.4 project:**
- Update mode inserts `instruments_crushed` directly under `print_bus`, above `instrument_bus`, and adds the four sends.
- If you already made the track by hand with the same name, it keeps the track and adds only the missing sends.

## Template v1.4 changes

**Rhythm guitars:**
- New `gtr_rhy_pitch` folder, first in `gtr_rhy_bus`. It holds `gtr_rhy_l` and `gtr_rhy_r` and carries the pitch shifter. Master/Parent Send is off.
- `gtr_rhy_pitch` sends post-fader at `0 dB` to `gtr_rhy_amp_a` and `gtr_rhy_amp_b`. Both amps get the same shifted signal.
- `gtr_rhy_amp_a` is no longer a folder. The DIs have no sends of their own.
- The spacer moves from above `gtr_rhy_amp_b` to above `gtr_rhy_amp_a`.

**Updating a v1.3 project:**
- Update mode inserts `gtr_rhy_pitch` directly under `gtr_rhy_bus`, above `gtr_rhy_amp_a`, with parent send off and both sends. It has no children yet, so it stays silent.
- It offers a color change on `gtr_rhy_amp_a` (folder shade to track shade) and the spacer move.
- It offers to move `gtr_rhy_l` and `gtr_rhy_r` into `gtr_rhy_pitch`. Items, FX and sends go with them. `gtr_rhy_amp_a` becomes a plain track.
- It offers to delete the old `gtr_rhy_l` / `gtr_rhy_r` sends to `gtr_rhy_amp_b`. Without this, amp B gets the DIs twice.
- If you decline: drag the DIs into `gtr_rhy_pitch` and delete those sends by hand. Steps are on the Routing page.
- A non-template track in a moved folder moves with it. One in the folder they leave stays. The report lists both under "Move notes".

**Also in v1.4:** a spacer above `drum_bus`.

## Template v1.3 changes

**Vocals:**
- One `vox_ld_dbl` replaces `vox_ld_dbl_bus`, `vox_ld_dbl_l` and `vox_ld_dbl_r`. It sits in `vox_ld_bus`, centered, width `0`. Widen it in choruses with a doubler plugin.
- New `vox_harm_bus` folder in `vox_bgv_bus`. It holds `vox_harm_hi_l` / `vox_harm_hi_r` (pan `±65%`) and `vox_harm_lo_l` / `vox_harm_lo_r` (pan `±40%`). It replaces `vox_harm_hi` and `vox_harm_lo`.
- The `fx_vox_plate` send moves from `vox_ld_bus` to `vox_ld` and `vox_ld_dbl`. Screams keep the slap and the delay throws on `vox_ld_bus`.

**Guitars:**
- `gtr_ld_bus` no longer keys `sc_spotlight`. Only `vox_ld` and `vox_scrm` feed it.
- `gtr_cln_l` and `gtr_oct` pan to `±65%`.
- `gtr_ld` pans to `10% L`, `gtr_ld_harm` to `40% R`.

**FX and synths:**
- `fx_hall` moves out of `orch_syn_bus` to directly under `instrument_bus`. Its sends do not change.
- The `snr_bus` send to `fx_snr_plate` drops from `0 dB` to `-12 dB`. The tom plate send stays at `-10 dB`.
- `syn_ld` gets a post-fader send to `fx_inst_dly` at `-inf`, for automated throws.

**Updating a v1.2 (or older) project:**
- Update mode adds the new tracks and sends, and sets the new pans and send levels.
- The old `vox_ld_dbl_bus`, `vox_ld_dbl_l`, `vox_ld_dbl_r`, `vox_harm_hi` and `vox_harm_lo` stay. The report lists them under "Tracks not in the template".
- The v1.4 script offers to delete the old sends `vox_ld_bus` to `fx_vox_plate` and `gtr_ld_bus` to `sc_spotlight`, and to move `fx_hall` out of `orch_syn_bus`.
- No track is deleted. Move your items to the new tracks by hand. Then delete the old tracks yourself if you want them gone.

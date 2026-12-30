# VocalPlus-Releases

Automatic signed releases and updates for YARG Vocal+.

## Current release v2.13.7

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.13.7.zip) · [SHA-256](latest-v2.sha256.txt) · [Previous installer v2.13.6](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.13.6.zip)

With automatic updates enabled, open the official YARC Launcher to check for v2.13.7. Close YARG normally so a queued update can finish. For a new installation or manual upgrade, extract the entire ZIP and run **Setup.cmd**.

### v2.13.7 Full-song editing, drift correction and custom duets

- **See the whole song.** In the music library, open a vocal song’s options and choose **Preview lyrics → Full song**. For supported local audio, Vocal+ builds a waveform in the background and caches volume levels. For packed songs, try the playback scan.
- **Edit a section.** Jump to a named section, zoom up to 32× and choose the timeline size. Use **Start phrase range** to drag or nudge several phrases together. Undo, redo and draft recovery are available.
- **Correct drift.** With an isolated vocal track, choose **Correct drift → Preview corrections**. Vocal+ looks for nearby entrances that agree, skipping uncertain and manually timed phrases. Listen before choosing **Save for this chart**. Automatic shifts can be removed separately.
- **Make a duet from a solo chart.** Use **Assign singers** for individual lines or sections. Alternate sections can share named choruses. The cues leave YARG scoring, microphone routing and the song files unchanged.
- **Exchange lyrics.** Place a UTF-8 LRC, enhanced LRC or SRT file beside the song or in **Documents / VocalPlus-Lyrics**. Preview the replacement for the selected vocal part before saving. A chart with a vocal part is required.
- **Customize Stage Mode.** Open **Lyrics and Stage Mode → Karaoke presentation** to select slow waves, audio-reactive lights or a steady background and toggle score visibility.
- **Practice with feedback.** Press F8 in Practice to toggle coaching. Compare each singer’s detected pitch with the target. Two strong passes with enough coverage from each active singer raise the speed by five percentage points, up to 100%.

All 59 offline suites passed from the packaged source. Local HTTPS simulations covered upgrades from v2.12.4 through v2.13.6. Windows setup, live Nightly compilation, audio timing, microphones and TV output still need real-device verification.

### v2.13.6 Waveform editing, vocal timing and karaoke presentation

- **Edit along with the waveform.** Open a vocal song’s options in the music library and choose **Preview lyrics → Loop local audio**. Click the waveform to seek, drag word blocks, trim their ends or shift a selection. Zoom in or play at half speed for finer edits.
- **Check timing.** Choose **Scan vocal entrances** to sample up to 12 phrases on the selected part. This requires a separate vocal stem. A consistent offset across multiple clear entrances can suggest a chart-wide adjustment. Check the preview before choosing **Save for this chart**. Mixed tracks still support manual timing. Edits leave scoring and the original files unchanged.
- **Set up karaoke.** In **Lyrics and Stage Mode → Karaoke presentation**, choose the background, rolling transitions, timing ball and entrance cues. Fullscreen lyrics are for vocal-only sessions.
- **Save a duet.** Join two vocal profiles with one distinct mic each. On a harmony chart, open **Preview lyrics → Duet assignments**. Vocal+ checks both profiles and mic identities before recalling the pair. YARG retains control of input routing.
- **Find a song or practice a weak phrase.** Filter **Party queue → Find songs** by song status. Open **Last vocal performance** for pitch and entrance estimates. Save a phrase as a practice mark, then use F6 to select it and F7 to loop it in YARG Practice.
- **Check performance.** Open **System and repair → System health and live checks** for startup checks and measured editor, display and drawing times. Repeated layout warnings simplify captions for the current song.

All 59 offline suites passed, including a clean run from the packaged source. Local HTTPS update simulations covered v2.12.4 through v2.13.5. Windows installation, live Nightly compilation, audio timing, two-mic input and TV output still need real-device verification.

### v2.13.5 Audio-synced editing, duet practice and TV lyrics

- **Edit along with the song.** In the library, choose **Preview lyrics → Loop local audio**. Drag a word marker or adjust its timing in 5, 10, 25 or 50 ms steps. Undo or redo changes, compare the original and choose **Save for this chart**. Playback uses YARG’s local mixer, preview volume and censorship setting. Silent editing remains available. Edits affect the displayed lyrics only.
- **Practice separate entrances.** In **Lyrics and Stage Mode → Duet display**, use Auto or choose a part for each practice input. In Practice, F6 selects a saved mark, F7 loops, F9 toggles count-in and F10 restores the section. F2 and F3 adjust speed. Timing and pitch hints are estimates. Saved trends can retain best passes and suggest slower retries.
- **Set up a TV.** Extend the Windows desktop, choose an additional display in Stage Mode and open **TV display settings**. Set size, margins, colors, names, upcoming lines and stacked or side-by-side lyrics. Reversing the display order leaves mic assignments intact. Use **Remember and reconnect** to match the display by number and resolution.
- **Review the party queue.** Check setlist compares queued chart IDs, vocal parts and joined instruments with library metadata. Keep, move, replace or skip flagged songs.
- **Back up local changes.** Upgrade setup saves a pre-upgrade snapshot when settings exist. **Local backups and recovery** now includes chart edits, practice data, TV settings and named setlists. Keep backups private.
- **Check performance.** Compatibility check reports caption layout issues, mic interruptions, TV failures and editor playback errors. Repeated failures can suspend the affected display or playback feature until retry.

All 59 offline suites passed, including a rerun from the packaged source. Local HTTPS upgrade simulations covered v2.12.4 through v2.13.4. Live Windows installation, Nightly compilation, audio timing, two-mic input and TV output still need real-device verification.

### v2.13.4 Chart editor, duet display and practice loops

- **Edit one chart.** From the library, open the song’s options and choose **Preview lyrics**. Fix words and spacing, hide duplicate phrases, or adjust phrase and chart timing in 50 ms steps. Choose **Save for this chart** to keep the edits, size, spacing and placement across profiles. The original chart and scoring notes stay intact. The preview is silent.
- **Sing a duet.** Open **Lyrics and Stage Mode → Duet display** for stacked lyrics, side-by-side parts or larger solo turns. Side-by-side needs two chart parts and at least 880 pixels of panel width. Narrower panels stack the parts.
- **Practice a phrase.** Save up to eight marks per chart. With song monitoring on, F7 bookmarks a moment during regular play. In Practice, select a section, then use F6 to choose a mark, F7 to loop, F9 to toggle the count-in and F10 to restore the section. Pitch and entry comparisons for the first two inputs are estimates.
- **Manage a party.** Save up to 12 named setlists, shuffle the remaining songs or resume the active queue. Press Start at party results to access controller actions. **System and repair → Menu text** offers four sizes from 100% to 175%.
- **Check microphones.** With song monitoring on, watch for clipping, audio dropouts, possible duplicate inputs and disconnections. Optional pausing after 1.5 seconds offline is off by default. Resume manually once the input returns.

Keep a separate copy of the **Songs** and **Setlists** folders when moving PCs. The settings backup does not include those folders.

All 59 offline suites passed. Local HTTPS upgrade simulations covered v2.12.4 through v2.13.3. Live compilation, installation, rendering, controllers and physical microphone behavior still need Windows verification.

### v2.13.3 Party results, word-aware lyrics and microphone recovery

- **Party Mode** shows the next song and the queue count after a queued song finishes. Keep song monitoring on. Use **Continue** to open the next difficulty and Ready screen. Click an action or use F6 to play next, F7 to skip, F9 to undo the last removal, or F10 to replay. F5 dismisses the offer. Native setlists keep their own controls.
- **Adaptive lyrics** measure words before paging. Each harmony part has its own draw check and simplified fallback. Stage Mode can reuse measured pages from the main display.
- **Microphones** get bounded retries in menus for unambiguous saved endpoints and channels. YARG handles live capture during songs. Use **Check microphones → Sing to identify** for an eight-second routing check. Vocal+ leaves uncertain assignments for you to review.
- **Preview lyrics** in a vocal chart’s library options to inspect phrases and harmonies, adjust text size, spacing and placement, and apply or undo changes for the selected profile.
- **Bookmarks** are available with song monitoring enabled. Press F7 during play or press both gamepad sticks together. Review marked phrases in **Lyrics and Stage Mode → Preview recent songs**. The last-song report includes frame stalls and capture interruptions. No audio is saved.

All 59 offline suites passed. The 130,498 isolated C# checks include simulated and repeated cases. Local HTTPS upgrade simulations covered v2.12.4 through v2.13.2. Windows installation, live Nightly compilation, controller navigation, physical input recovery and projector output still need real-device verification.

### v2.13.2 Party playback, solo microphone training and lyric recovery

- **Party queue** is available in the normal music library on compatible Nightly builds. Add a vocal chart from its song options. Choose **Play next** to open YARG’s difficulty and Ready screen. Keep song monitoring enabled to remove completed songs from the queue.
- **Check microphones → Train** guides one singer through a 16-second check. After three clean runs, look for a suggested gate. With two singers, use **Identify inputs** to check for swapped channels. Gain and assignments stay under your control.
- **Lyrics** can split long phrases at timed syllable boundaries and recover when expected draws are missed. Repeated missed draws return the chart to native lyrics.
- **Lyrics and Stage Mode → Preview recent songs** lets you inspect up to three vocal charts played this session, switch harmony parts, compare high contrast and preview audience lyrics without audio.
- **System and repair** adds Couch Mode, controller focus underlining where supported, portable settings backup and selective restore. Keep your backup private.
- **Run compatibility check** inspects loaded features. Save diagnostics for local review of slow frames, lyric recovery and hook availability.

All 59 offline suites and 130,095 isolated C# checks passed. Local HTTPS upgrade simulations covered v2.12.4 through v2.13.1. Windows installation, live Nightly compilation, controller navigation, microphone behavior and projector output still need real-device verification.

### v2.13.1 Returning bands, microphone feedback and saved party queues

- **Players and calibration** remembers your speaker label for each Windows output. If speakers and a soundbar share a splitter, choose the one you hear before calibrating.
- **Automatic difficulty** lets a group save its choices once. On a matching setup, Vocal+ restores available difficulties through YARG, which saves them to player profiles. Ready players keep their choices. You still assign devices and start the song in YARG.
- **Check microphones** separates measured loopback timing from signal quality. Last song compares levels with recent performances. Repeated interruptions prompt a wired comparison. Gain and gate settings stay under your control.
- **Lyrics and Stage Mode** saves viewing preferences and offers an eight-second audience preview. Adjust audience timing separately by up to 250 ms. Optional reconnection matches display number and resolution, so identical screens can swap.
- **Party queue** searches YARG's loaded library by title, artist, vocal part count and favorites. Save up to 50 charts. Choose the song in YARG and keep song monitoring on to remove played songs from the queue.
- **System and repair** offers larger text and can set damaged preferences aside without resetting profiles or calibration. Choose Expert Mode for the full menu.
- Fixed duet sample pairing after the analyzer clock passes 24 hours. Smooth highlighting allocated about 61% fewer bytes in an isolated 60,000-call benchmark.

All 59 offline suites and 128,813 isolated C# checks passed, including a simulated 48-hour session. Local HTTPS upgrade tests covered v2.12.4 through v2.13.0. Windows setup, YARC launch, live Nightly compilation and physical microphone and display behavior still need real-device verification.

### v2.13.0 Setup, duet soundcheck, Stage Mode and Party Mode

- **Optimize My Setup** reviews connected players and starts the remaining guided checks or opens a matching preset for review. See separate audio, video and microphone confidence ratings. If two speaker setups share a Windows output, choose a **Playback route** label before calibrating each one. Auto keeps your existing presets.
- **Everyone Ready** highlights unresolved calibration checks. Late arrivals can review their setup while others are ready. YARG retains control of instrument assignments and starting the song.
- **Duet Soundcheck** shows live levels and scores the separate turns and joint test. After three clean guided checks you can see sensitivity guidance for each input. Vocal+ leaves gain and direct monitoring unchanged.
- **Karaoke Stage Mode** adds fullscreen lyrics for vocal-only songs, viewing distance presets and an optional audience view on an extended display. Unity may keep a secondary display active until YARG closes.
- **Party Mode** suggests player rotations and songs by vocal part count from charts played during this party. Keep song monitoring on for session totals and suggestions.
- **System** includes an anonymous local session export, Nightly recovery options and performance regression warnings. The renderer now reuses the lyric lane list across frames.

All 59 offline suites and 122,948 isolated C# checks passed, including a simulated 24-hour microphone session. Local HTTPS upgrade simulations covered v2.12.4 through v2.12.9. Windows setup, YARC launch, live Nightly compilation, physical microphone behavior and dual-display rendering still need real-device verification.

### v2.12.9 Calibration confidence, returning players and vocal levels

- **Last song** and **Input correction** show how consistent your timing is and estimate how many more songs will help. A steady shift across five qualifying charts over at least four days can prompt a timing check. Assisted calibration remains the default.
- **Band Ready** shows progress as players join. **Remember this lineup** suggests roles and difficulties. You can approve a personal settings restore for the next matching multiplayer Ready screen. A changed input or local edit blocks the restore.
- **Duet Soundcheck** learns each singer’s soft, typical and loud levels after three clean guided turns on the same input. **Quick soundcheck** uses those levels to suggest mic placement or gain checks. Vocal+ saves no audio and leaves interface gain and direct monitoring alone.
- **Upcoming phrase** has separate previews for all three vocal parts. **Session performance** offers Economy, Adaptive and Full effects. Enable monitoring and saved trends to compare frame times across releases, starting with v2.12.9.
- The new updater retries an interrupted download once outside the launch gate and checks the installed version and setup receipts. Every downloaded package still needs a valid signature.

All 58 offline suites and 77,505 isolated C# checks passed, including a simulated 12-hour microphone session. Local HTTPS simulations covered upgrades from v2.12.4 through v2.12.8. Windows setup, YARC launch, in-game rendering and physical microphone behavior still need live verification.

### v2.12.8 Timing convergence, Band Ready and adaptive vocal checks

- **Last song** marks timing as settled after three distinct charts with consistent, precise results near the target. When timing varies, automatic trials require stronger evidence. Retained trials show the change in mean absolute error on the same two charts. Assisted remains the default.
- **Remember this lineup** saves individual preferences for returning players. Review settings even when only part of the band returns. Changed inputs require review. **Resume Fix All** offers matching unfinished checks for up to seven days.
- **Quick soundcheck** takes eight seconds. Start with two seconds of quiet, then sing for three seconds each. Both inputs need three clean guided turns, a recent check, clear separation from room noise and enough peak headroom. Quick checks leave learned levels unchanged. Use **Duet Soundcheck** to update them.
- **Last song** compares each singer’s level and volume range with guided turns and flags recurring overlap. Check for bleed by singing separately. Vocal+ leaves hardware gain unchanged.
- Adaptive captions enlarge sparse held phrases and show shared harmony entrances. **Basic settings** offers fewer menu choices. **System** includes session performance, individual category resets and Nightly compatibility details.

All 57 offline suites and 76,294 isolated C# checks passed, including an eight-hour simulation with 2.88 million paired microphone readings. Local HTTPS tests covered upgrades from v2.12.4 through v2.12.7. Windows installation, live Nightly compilation, YARC behavior and physical microphones still need live verification.

### v2.12.7 Timing recovery, hands-free band setup and Duet Soundcheck

- **Calibration** can remember paused trials for up to 30 days when song monitoring and **Remember trends across launches** are enabled. Three distinct clean charts let learning restart after a failed trial. After a manual undo or cancellation, select **Resume trials with fresh charts** to resume early.
- **Ready** prepares checks for a stable lineup and prioritizes changed inputs. Select **Fix All** to work through pending checks. Complete the taps and microphone steps when prompted. Assignment changes interrupt the sequence.
- **Duet Soundcheck** guides you through 3 seconds of silence, 5 seconds per singer, then 8 seconds together after clean individual turns. You can reset gain history separately for each input. Vocal+ leaves physical gain unchanged.
- **Band profiles and recovery** keeps three previous versions of each saved slot. Review a restore to choose specific files or matching profile settings. Automatic restoration still requires approval.
- Try **Couch XL / duet** for larger lyrics. Adaptive lines improve spacing and long-phrase layout. The launcher panel shows update stages and offers a local status report.

All 57 offline suites and 75,735 isolated C# checks passed, including repeated simulations. Local HTTPS tests covered upgrades from v2.12.4, v2.12.5 and v2.12.6. Windows installation, compilation against installed Nightly assemblies, launcher behavior and physical microphone testing still need live verification.

### v2.12.6 Protected profiles, calibration follow-up and duet balance

This release includes the changes developed in v2.12.5. You can update directly from v2.12.4.

- **Band profiles and recovery** can restore saved styles and singer sync for an approved group at Ready. Edits made after approval pause automatic replacement. To keep those edits, save a new slot or replace the older one. To use the saved copy, review the slot and approve replacement. Anyone who enabled automatic restore in v2.12.5 needs to renew approval before it can overwrite profiles.
- **Input correction** compares timing across charts and adapts automatic trial size to the evidence. A failed or inconclusive trial pauses new automatic trials for that setup during the session. Select the player and choose **Resume trials with fresh charts** to start over. Two different charts still have to improve before a trial is retained.
- **Check mic levels and separation → Sing together** compares both inputs over eight seconds and flags changes in which singer is louder, clipping and insufficient overlap. Use **Guided pair** for individual gain advice. The song report withholds mic ratings and balance comparisons for suspected duplicate channels.
- Harmony comparisons avoid temporary trimmed strings. Microphone reports reuse the level calculation until another sample arrives.

All 57 offline suites and 63,190 isolated C# checks passed, including repeated simulations. Local HTTPS tests covered upgrades from v2.12.4 and v2.12.5. Windows installation, compilation against installed Nightly assemblies, YARC launch and physical microphone testing still need live verification.

### v2.12.4 Timing forecasts, multiplayer setup and duet balance

- **Calibration** can prompt you to verify timing after three different charts show a consistent shift. The forecast leaves saved offsets unchanged. With **Remember trends across launches** enabled, you can restore your last verified calibration for the same setup and undo the restore.
- **Quick Setup → Prepare to Play** highlights unresolved checks, flags controller swaps and suggests saved band setups. Choose **Resolve next** to start a pending check or expand the list to see each player's status.
- **Check mic levels and separation** shows live balance with two separate inputs. **Guided pair** compares several samples per singer and flags repeated imbalances across clean checks. Capture gaps can prompt a wireless or USB check. Speaker monitoring delay requires a separate test.
- Karaoke badges follow syllables and pauses. The bouncing guide follows text length, and matching harmony lines can display a combined part label. Use separate duet rows for independent colors.
- **System** shows feature changes since the previous launch. You can retry isolated features on the next launch, request a return to previous gameplay during a trial and review rollback history.
- The signed installer has 100 entries, down from 158. Windows self-tests remain included. Development tools and offline tests are packaged separately.

All 56 offline suites and 62,253 isolated C# checks passed. A local HTTPS simulation verified the upgrade from v2.12.3. Windows installation, compilation against installed Nightly assemblies, YARC launch and physical mic timing still need live verification.

### v2.12.3 Reconnect recovery, clock protection and duet checks

- In **Quick Setup → Prepare to Play**, reconnect a device to the same player in YARG. Choose **Resume** to repeat the interrupted check. The queue keeps verified steps when the setup still matches. Checks you deliberately skipped stay deferred until you rescan or start a new setup.
- The lobby watches for changes in the playback and display settings exposed by YARG. Audio and video clock warnings stay pending beyond the eight-song history window, up to 30 days. Verification clears them. Instrument learning pauses while verification is due and previously saved corrections remain in place. Turn on **Remember trends across launches** to retain history between sessions.
- Choose **Check mic levels and separation → Guided pair** to compare two distinct channels, including microphones on different pages. Stay quiet first, then sing separately as prompted. Each direction gets a separation estimate in dB. The check uses unsmoothed signal levels and stops if a channel changes hands. It can flag a shared mix, swapped inputs, clipping, noise and gaps. Speaker monitoring delay needs a separate check.
- This release includes the v2.12.2 improvements. The lobby shows per-player readiness, the mic guide requests a third run when two loopbacks disagree, and a saved verified calibration can be reviewed before restoring. **Voice sync and duet preview** includes simultaneous parts. **System** adds local diagnostic reports and update history.

All 55 offline suites and 62,190 isolated C# checks passed. A local HTTPS simulation verified the direct upgrade from v2.12.1. Windows installation, compilation against installed Nightly assemblies, YARC launch and physical microphone timing still need live verification.

### v2.12.1 Calibration learning, multiplayer setup and singer timing

- **Quick Setup → Prepare to Play** and the guided queue refresh after two consistent observations of a lineup change. New band saves remember roles and device labels. Review a matching setup to restore settings. Join players and assign controllers or microphones in YARG.
- **Calibration → Input correction** adds direct access to cross-session learning. Remembering trends and automatic trials are separate opt-ins. Assisted remains the default. When learning is enabled, local history retains up to six trend summaries and three reference charts per setup for 30 days. A new retained correction rolls back when two distinct reference charts each worsen by more than 4 ms without an intervening good reference. Unrelated songs no longer count against it.
- **Vocals → Voice sync and duet preview** lets each joined singer keep a personal lyric offset and highlight color when changing parts in the same layout. These are visual settings. For capture timing, use **Microphone calibration** to compare two speaker loopback measurements. Late and dropped inputs are tracked per supported calibrated channel. A queued microphone recheck now retains the saved measurement needed to start the guide.
- **Lyrics & Appearance → Karaoke timing** adds TV and projector readability, singer countdowns, and smoother highlighting. Longer vocal phrases can resume after shorter overlapping phrases. Timeline lookups and text rendering have been optimized.
- **System → Updates and version history** shows local update and trial receipts and up to eight recorded installations. Compatibility and performance flags changed Nightly assemblies and offers feature-specific guidance. Interrupted plugin upgrades can recover a missing cached DLL from a verified backup.

All 53 offline suites and 58,049 isolated C# checks passed. The signed upgrade from v2.12.0 was simulated. Full Windows compilation against installed game assemblies, YARC launch and physical microphone timing still need live verification.

### v2.12.0 Prepare to Play, calibration management and vocal diagnostics

- Join your players in YARG, then open **Vocal+ settings → Quick Setup / Prepare to Play**. One click checks the lineup, looks for saved profiles and lists the remaining tests. Resolve shared inputs or possible microphone swaps in YARG. Choose **Begin** to start the first check. Applying presets and restoring a profile still require confirmation.
- **Calibration → Input correction** starts in Assisted mode for new installations. Automatic instrument trials are optional and can affect scoring. Shared timing shifts and inconsistent hits pause individual learning. Review up to six earlier correction values per setup. Prepare to Play flags missing combined checks and requests reverification at 30 days.
- **Vocals → Last song / timing and mic diagnostics** shows quiet and active levels, abrupt silences, capture gaps and duet imbalance. Two qualifying interrupted songs can queue a mic check. Use **Guided pair** with separate input channels to check routing and bleed. These readings cannot measure speaker monitoring delay.
- **Lyrics & Appearance → Karaoke timing** adds upcoming singer cues, break progress and optional bouncing syllable guidance, adaptive contrast and instrument highway protection. Smart wrap can split longer lines at word boundaries.
- **System → Compatibility and performance** shows timing and memory measurements. A local compatibility report is generated once per session when the adapter is ready and idle. Export a dated copy after a song to include recent measurements.

All 52 offline suites and 21,695 isolated C# checks passed, including simulated layouts and the signed upgrade from [v2.11.9](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.11.9.zip). Full compilation with installed game assemblies, native Windows launch and physical device timing still need live verification.

### v2.11.9 Calibration review, band profiles and vocal sync

This update includes the v2.11.8 changes. You can upgrade directly from [v2.11.7](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.11.7.zip). Saved measurements, approved corrections and band profiles carry over. Timing evidence starts fresh to keep Manual sessions and different correction amounts separate.

- Open **Calibration center → Input correction**. Assisted is the default. Automatic is opt-in and can affect scoring. A trial uses a 2–5 ms step with a 15 ms overall limit in either direction. Replay two different reference charts to verify improvement. The review shows chart names or codes, progress, remaining attempts and an option to undo the last retained step. Song titles stay in memory. Chart-only offsets require separate approval.
- **Band profiles and recovery** saves up to eight setups. Review the changes before restoring a matching lineup. Choose profile settings only to keep calibration, device settings and difficulties. A recovery copy preserves existing values before changes.
- Under **Lyrics and appearance → Voice sync and duet preview**, compare the original and adjusted timing at normal or half speed. Fine-tune the lyrics, individual harmony parts and supported vocal highway in 1 ms steps. These visual adjustments leave scoring unchanged.
- In **Live microphone meters**, start Guided pair for a countdown, separate level checks and bleed feedback. A difference of at least 6 dB between clear samples is flagged. Microphone capture adjustments can affect scoring and do not change speaker monitoring delay.
- All 51 offline suites and 13,919 isolated C# checks passed. Signed upgrade simulations covered v2.11.7 and v2.11.8. Windows compilation against an installed game, native YARC launch and real hardware performance still need live verification.

### v2.11.7 Band preparation, timing history and score review

- Open Calibration center → Prepare entire band to review disconnected inputs, preferred player mismatches, shared microphones and pending tests. Remember this lineup saves a local fingerprint. Players still confirm their own calibration checks.
- A compact results strip rotates through player summaries on supported score screens. The detailed report remains under Last song / timing and mic diagnostics. Choose Trend history and results strip to change its visibility or enable local history across launches.
- Cross-session history is off by default. When enabled, it keeps up to six chart summaries per setup for 30 days, without song titles, player names or audio. The evidence percentage tracks progress toward three consistent charts. A repeated chart counts once.
- The instrument A/B check compares current timing with a predicted adjustment using the same taps. A separate measurement and confirmation are required to save a change. Optional Precision mode requires 24 taps, including three independent check taps.
- Passive microphone monitoring can resume on the same identifiable channel after a disconnect. Pause settings include quick lyric controls. Compatibility and performance shows monitoring work time.
- All 49 offline suites passed, including signed upgrade and rollback tests. The C# and simulated checks passed 4,411 cases. Windows compilation against the installed game, in-game display fit and real hardware timing still need live verification.

### v2.11.6 Song diagnostics and multiplayer reverification

- Open Last song / timing and mic diagnostics in Vocal+ settings to review the last completed song. The report includes instrument hit patterns, observed timing corrections, microphone levels, clipping, capture gaps and frame pacing. Monitoring and notifications can be disabled separately. History stays in memory for the session. Optional local exports omit names, titles and raw audio.
- Consistent early or late hits on two different charts can suggest a test change of up to 15 ms for a calibrated instrument. Replaying one chart counts once. Unstable or ambiguous sessions suppress suggestions. Hit timing includes player and chart effects. Verify changes with the guide before saving.
- The guided queue flags affected players when hardware, native input or shared timing changes. Confirm each test to record verification. Choose Verify entire band to check everyone. The Ready screen rotates longer lists and shows saved audio and video offsets when space permits.
- Live microphone meters include a four-second bleed test, adjustable warning sensitivity, duplicate input warnings and local microphone preferences. YARG controls device assignment.
- All 48 offline suites passed, including signed upgrade and rollback checks. The C# policy, timeline and simulated gameplay tests passed 3,692 checks. Windows compilation against the installed game, in-game timing and live multiplayer hardware still need verification.

### v2.11.5 Resume verification and choose the next player

- If a guide saves audio and video and the combined check is interrupted, open that player's calibration page and choose Resume combined check. The guided queue also offers Combined check only when both measurements match. Finishing the check leaves the offsets unchanged.
- Choose next player or device lets you select any pending test. Recheck saved audio and video lets you verify existing pairs, including earlier saves. Earlier releases have no recorded combined check.
- The Ready footer flags pending checks. The synchronization dashboard shows the last solo, band or visual result for matching settings and hardware. Recheck after changing the band or timing owner. Singer alignment still requires visual confirmation.
- The instrument check now requires at least two final taps within 30 ms of the target as well as a consistent fit. A change of input, controller, profile, saved values or applicable preset can invalidate a test.
- All 47 offline suites passed, including the signed update from v2.11.4. The isolated C# policy suite passed 1,341 checks. Simulated queue, guide and Ready All tests passed. Windows compilation against the installed game, launch behavior, real controller and microphone timing, and display fit still need live verification.

### v2.11.4 Adaptive calibration and multiplayer synchronization

- Steady tests can finish after 10 responses (11 for controller audio). Uneven timing can extend the test to 24. The final two or three responses check the proposed timing. Review the comparison with any matching previous result and confirm before saving. The instrument guide opens combined verification automatically. Singers still confirm final visual alignment.
- Open Calibration Center → Multiplayer synchronization dashboard to compare the shared clock, individual timing estimates, microphone loopback and hardware evidence. The dashboard leaves saved settings unchanged.
- In multiplayer Ready setup, press START and scroll past the last player to Team. Use Left or Right to choose Calibrate all, Ready all or Restore saved difficulties. **Pressing Green twice on Ready all within five seconds may start the song.** The guided calibration queue never readies players.
- Added a warnings-only footer, device nicknames, preferred player reminders, sustained microphone level warnings, separate duet parts for harmony charts, instrumental countdown and projector margins. YARG retains device assignment.
- The watcher recognizes numbered YARC downloads and staged installations. The status panel separates helper installation from gameplay startup confirmation.
- All 46 offline suites and 760 isolated C# policy checks passed. Synthetic timing, karaoke and simulated multiplayer tests also passed. The full plugin still requires the local Windows compile and YARG startup checks. Physical latency, reconnect behavior, rendering and performance need live testing.

### v2.11.3 Solo calibration and guided multiplayer queue

- On the solo Ready screen, use Yellow on the assigned instrument controller or F8 on the keyboard while unready on the main card. Solo START keeps its usual action. With multiple players, press START, select an unready player, then press Yellow.
- Choose Guided calibration queue from the player page or calibration center. Check missing audio, video and mic loopback results separately. Start each test, approve the result, skip a device or pause and rescan. Review matching hardware presets before restoring. The queue leaves Ready status unchanged.
- The Ready footer uses text and color for saved confidence and reserves space for the native strip. Added stray tap filtering, drift checks and stale input rejection. The gameplay changes use the existing guarded local trial.
- All 45 offline suites passed, including signed feed and simulated upgrade checks. The isolated C# self-test passed 593 checks on Linux. The full plugin still needs Windows compilation and live YARG verification for controller navigation, display fit and timing.

### v2.11.2 Ready calibration status and quick access

- Read-only Ready screen status shows saved measurement state for joined players, separate instrument audio/video ratings, microphone measurement counts and hardware evidence. Disable the indicator in Saved timing. It is advisory, never prevents Ready or applies offsets.
- In multiplayer, START opens player setup, select a player, YELLOW opens their calibration center only when unready, connected and the native dialog is available. LEFT/RIGHT change difficulty and GREEN toggles Ready. Solo START behavior remains native; calibration center remains available in main settings.
- Cached hardware observation at 2.5 seconds (5 seconds under elevated menu work), one shared observation per refresh, no per-repaint device or file checks. Separate harmony captions have contrast-backed part badges.
- 44 offline suites passed (1,349 PASS reports, including 256 eligibility combinations). Windows/Unity compile, actual Ready screen fit, controller navigation, physical hardware and startup performance require machine-local validation. Signed updater, local trial and rollback retained.

### v2.11.1 automatic session presets and unified calibration center

- Optional (default OFF) automatic preset matching at native song initialization. Uses one session snapshot for shared timing owner, instrument and microphone calibration; no active calibration file or history writes. Requires compatible hooks, exact profile/device/observed hardware, usable display and playback endpoint, normal speed, native auto-calibration disabled, and non-replay/non-practice gameplay. New differing confirmed measurements on current hardware take precedence; absent or unusable snapshots retain existing calibration. b4522 native constructor context inspected; actual gameplay remains unverified.
- Unified calibration center lists connected human players, instrument audio/video confidence, microphone measurement status, automatic selection status, and direct access to player tests, presets and band verification. Forget an exact saved preset without changing active calibration. Menu verification forecasts automatic preset selection.
- Four built-in lyric style presets: projector/large, high contrast, compact band, warm stage. Apply only appearance fields; display mode and timing unchanged.
- 43 offline suites passed (1,075 reported checks). No additional background scanning, bounded song initialization selection; skipped when disabled or no presets folder. Actual Windows compilation, Unity gameplay, physical accuracy, UI fit and startup performance require local validation. Stable fallback, signed updater and rollback retained.

### v2.11.0 hardware presets and quick guided calibration

- Save and restore consistent, measured instrument audio/video, vocal-profile audio/video, and stable-endpoint microphone loopback calibrations for an exact profile/device/observed hardware context. Up to 24 setups per device, explicit confirmation, atomic existing timing records, undo, readback and revalidation. No cross-profile copying or automatic offset changes; restored values are not new measurements. Vocal-profile presets require fresh native input evidence (or a matching captured preset).
- Basic calibration is the default, with advanced independent tests, manual offsets, and history grouped separately. Instrument quick guide skips the intervening page after a confirmed audio save and opens the silent video test with the explicit start control. Finish verification and review a preset directly.
- Selected-profile and band comparison recommend matching hardware presets or retests. Separate nonselectable live feedback label reduces button text crowding. Reuse lyric line-height measurement content; share hardware observation for the band page rather than polling per frame.
- 42 offline suites passed (1,034 reported checks). Actual Windows compilation, Unity gameplay, physical hardware accuracy, menu fit and startup performance remain unverified. Existing signed updater, machine-local trial, stable fallback and rollback retained.

### v2.10.9 band calibration verification and diagnostics

- New controller-accessible band comparison shows each uniquely assigned instrument's saved audio/video measurements, predicted shared and relative highway timing, and the latest gameplay observation for that profile/device in this YARG process. Native spawn clock and active note and beatline position reads must all be observed before reporting a highway correction as observed; a valid zero correction is distinguished from invalid offsets. These are runtime code-path observations, not physical calibration accuracy measurements.
- Silent saved-video verification uses a calibrated test highway without opening the audio mixer. Audible and silent verification share the actual presentation-clock math and keep saved offsets unchanged. Live last-hit, running median and variation feedback updates only on accepted taps.
- Rate-limited advisory monitoring reports sustained native shared-clock movement (at least 20 ms on three consecutive two-second observations) for eligible highway sessions; it does not infer latency from misses or adjust calibration. Runtime reports are bounded and in memory only.
- 41 offline suites passed (1,001 reported checks). Actual Windows compilation, Unity gameplay, display alignment, controllers and hardware accuracy still require machine-local validation. Stable fallback, signed updater, and automatic rollback retained.

### v2.10.8 independent instrument highway calibration (guarded gameplay candidate)

- Independent per-profile/device audio and video readings calculate a relative highway presentation offset, without changing the shared song audio or the input/scoring clock. Both saved readings are required; the optional highway setting defaults on for the candidate.
- Verified b4522 source shows separate native spawn and element-position clock reads. Exact native call-site checks and runtime note/beatline position proof are required before independent timing activates. Unsupported or ambiguous setups retain shared video; native auto-calibration, replay, practice and nonstandard speeds are excluded. A shared clock remains for the stage, vocals and song audio. Actual Harmony/Unity behavior has not been verified.
- Calibration history now shows change, range and signed bars; microphone guide provides actionable clipping, noise and weak-signal advice. Optional saved hardware-change reminders and a direct profile history entry.
- 40 offline suites passed (968 reported checks). Windows compilation, gameplay, real simultaneous calibration and performance remain unverified; existing signed installer, machine-local validation, stable fallback and automatic rollback retained.

### v2.10.7 microphone guide, history and controller navigation

- Guided microphone preflight checks three-second quiet and speaking samples through the existing native dashboard meter. Reports low signal, noise or clipping and requires successful quality review before quiet speaker loopback. Guided result requires explicit confirmation; standalone measurement remains accessible. No new audio recording or capture path.
- Local read-only history retains up to 12 saved measurements per profile/device/mode, timestamps, signed value, consistency, variation and change from previous result. Old calibration records remain readable.
- Profile selection shows whether the last detected hardware baseline differs. Reuses shared hardware observation only for a single page; exact save/test comparisons remain fresh.
- Controller navigation restores stable row identity for profile and mic selections and history; ambiguous or missing identities fall back to native index. Meter and instruction labels no longer consume selection. Existing ready/difficulty controls unchanged.
- 39 offline suites passed (940 reported checks). Windows compilation, native meter behavior, real calibration, controller focus, compatibility and performance require machine-local validation; stable plugin and rollback retained.

### v2.10.6 guided calibration, hardware evidence and profiles

- Named-profile three-step guide uses native audible ticks, silent video highway and read-only verification. Confirm each measured offset; only a successful save advances. Profile, device, observed hardware and native automatic timing override checks guard the guide. Exiting keeps previously confirmed steps.
- Read-only profile dashboard lists joined state, connected equipment, per-profile and per-device offsets/measurements and consistency ratings. Exact measurement-bound evidence sidecars preserve legacy calibration formats; older readings have no invented hardware baseline.
- Advisory hardware warnings compare assigned device identities, reported native latency and compensation, display mode, optional Unity audio properties and Windows default multimedia endpoint where available. Cannot guarantee detection of a YARG-specific endpoint or identical hardware lacking stable identity. No silent invalidation of saved calibration.
- Reuse the native audio result filtering, lazily enumerate cross-profile microphone records and reduce redundant device fingerprint work. Existing rollback, stable fallback and signed launch transport unchanged.
- 38 offline suites passed (914 reported checks). Windows compilation, real hardware/COM behavior, actual in-game layout, calibration accuracy and live performance remain unverified; local checks and automatic rollback guard the new gameplay candidate.

### v2.10.5 recovery, device monitoring and guided calibration

- Classify disk-full and access-denied filesystem failures; unchanged compatibility failures back off, while changed input stamps trigger a fresh check. Preserve strict launch admission and prior rollback. Bounded local recovery history appears in Diagnostics.
- Live dashboard detects device additions, removals, disconnects and reconnects when open; incomplete catalogs do not generate transitions. Manual refresh updates list membership without unexpectedly changing controller selection.
- Skip unchanged dashboard text assignments and report settings page construction cost separately. Bound exact device identity digest caching.
- Profile calibration presents audio with the native tick asset, silent single-color highway video and combined verification in sequence. Group saved values, undo, timing owner and feature preferences. Display sample quality; reject sparse/inconsistent samples; cancel on focus loss; fail silent video if native menu muting fails. Preserve existing shared-clock ownership and per-device timing math.
- 37 offline suites passed (851 reported checks). Windows compilation, gameplay, actual device behavior, native menu layout, timing and speed remain unverified; local validation and automatic rollback guard activation.

### v2.10.4 startup, maintenance and troubleshooting

- Streaming SHA-256 retains exact verification; recovery receipts include stage timing. No actual Windows startup speedup claimed.
- Guarded gameplay candidate caches bounded reflection metadata, reuses caption groups and uses exact typed layout keys.
- Idle maintenance reclaims only aged, private Vocal+ artifacts, with retained current/recent candidates, rollback backups, cache, settings and signed installers. Skips active updates, pending trials and links.
- In-game Troubleshooting center reports compatibility and device state and links to live testers without changing assignments or calibration.
- Persistent launcher panel distinguishes new validation from past rollback and explicit candidate rejection. Existing feature isolation, automatic trial and rollback remain intact.
- 36 offline suites passed (826 reported checks). Local compilation, gameplay, hardware, Windows recovery and performance remain unverified; local tests guard activation.

### v2.10.3 adaptive menus, recovery and diagnostics

- Restore native controller selection and scrolling after settings page rebuilds using the exact optional NavigationGroup.SelectAt signature and current-group guard, inspected at Nightly b4522 (17e82bec). Information rows do not consume navigation focus.
- Detect sustained main-thread work over budget using two 64-sample windows; reduce only device catalog and player setup display polling, and recover after two healthy windows. Native input, scoring, capture and lyric timing remain unchanged.
- Reduce pitch label measurement work with a bounded exact geometry cache and value-type captions; track lyric drawing separately from layout. Feature switch saves have readback verification.
- Restore missing trial cache DLL/hash from verified journal backup; reject unknown existing DLL. Missing or changed staged artifacts are rebuilt automatically while stable gameplay remains selected. Diagnostic receipts include failing stage and bounded compiler or API error; rollback fixture failures have their own status.
- 35 offline suites passed (798 reported checks). Actual Windows compiler, controller focus, rendering and performance still need live validation. Stable gameplay, gate, updater and signing trust unchanged.

### v2.10.2 feature isolation and performance diagnostics

- Optional dashboard, player setup, favorites and calibration startup hooks validate independently; a failing group is unpatched and quarantined for the exact tested game/core/plugin identity. Cleanup or receipt failures still reject the whole trial. A new runtime or candidate permits a fresh test; saved preferences are unchanged.
- Detected dashboard and player setup runtime faults isolate those menu features and defer cleanup to the main update loop. Calibration is all-or-native at startup and does not change hooks mid-song.
- In-game compatibility and performance page reports feature status, next-launch retry and main-thread average, peak and slow samples for selected work. Grouped lyric settings; dashboard reuses a sorting list and avoids unchanged text updates.
- Persistent launcher indicator reports isolated features for the verified trial. 34 offline suites passed (781 reported checks). Actual Windows compilation, live integration, game behavior and measured performance remain pending. Permanent gameplay, gate and signing trust unchanged.

### v2.10.1 guarded gameplay activation and feature controls

- Staged gameplay can activate automatically on the next gated launch after exact runtime, source, API, compilation and local rollback transaction validation. The previous verified gameplay plugin remains backed up.
- A unique launch challenge requires an in-game startup confirmation; missing confirmation, reported critical faults, incompatible runtime or interrupted publication restores the prior plugin at the next safe recovery. The same rejected candidate/runtime combination is not retried automatically.
- Vocal+ settings adds global independent switches for device dashboard and meters, one-controller player setup, Favorites Only and profile/device calibration. Changes save immediately and apply on the next game launch. The launcher panel reports validation, trial and fallback status.
- 33 offline suites passed (763 reported checks). Windows compilation, live launcher integration, hardware and Unity gameplay remain unverified; local validation gates activation. Existing native launch gate and signing trust are unchanged.

### v2.10.0 compatibility, performance and player setup interface

- Inspected Nightly b4522 and upstream development commit 2aaebdc90d19; expanded private API validation for player cards, seats, navigation, controller bindings and microphone metering.
- Staged player setup uses cached rows, adaptive five/six-player layout, and live native checks for all mutations.
- Staged microphone ownership is conservative for shared BASS channels, with bounded refresh and immediate focus transitions.
- Launcher status reports validation stages and limited automatic retry for timeouts. Existing production gameplay and launch gate remain unchanged.
- 33 offline suites passed (756 reported checks). Windows compile, in-game rendering and real gameplay still need confirmation; staged code is not activated.

### v2.9.9 player setup refinement and safe preview testing

- Staged player setup now handles native Ready cards without selectable difficulties and cycles unavailable selections in either direction.
- Windows preview compiles and runs a standalone C# self-test of the same candidate player setup policy before API and compilation tests.
- Preview can run while the official launcher is open and Nightly is stable. It yields to game launches or Nightly updates and uses private reference snapshots.
- Persistent indicator shows validation progress and policy/contract/compiler failure separately. Candidate remains inactive; installed gameplay, gate and signing trust are unchanged.
- 32 offline suites passed (740 reported checks); actual Windows self-test, compilation, launcher integration and gameplay still need confirmation.

### v2.9.8 preview validation and status

- Adds signed candidate source hashes, reference snapshots and metadata-only private API contract checks before compile.
- The persistent launcher panel distinguishes the last preview validation from the installed version and reports failures or missing inputs. No candidate gameplay is activated.
- 31 offline suites passed (722 reported checks). Existing stable gameplay, gate and trust remain unchanged. Live Windows validation and gameplay are not yet verified.
- Preview runs only when both YARC and YARG are closed, with local diagnostic receipts. No telemetry is uploaded.

### v2.9.7 automatic idle gameplay compile validation

- Staged candidate refines individual player setup navigation, legacy mic-ready fallback, blocker indication, difficulty readback, mic focus/epoch cleanup and finite-sample handling. The candidate is not activated in this release.
- After verified Nightly recovery, both YARC and YARG must be closed for the independent compile-only test. Low-priority compiler uses private snapshots of references and sources, cancels when either app opens or the watcher generation changes. The temporary DLL is deleted; nothing is installed or executed.
- Compile result stays local in PreviewCompileStatus.json and PreviewCompile.log, visible through Diagnostics.cmd and UpdateSettings.cmd. Optional toggle in UpdateSettings.cmd option 6. No automatic telemetry upload.
- 30 offline suites passed (704 reported checks). Signed archive delivery and previous recovery regressions passed. Live Windows compilation, rendering and gameplay remain unverified. Existing gameplay, updater, gate and signing trust unchanged.

### v2.9.6 launcher recovery dashboard

- Separate Nightly recovery and launch gate health rows, including the previous blocked launch or verified fallback. Last verified recovery and adapter health are distinct from a successful game launch.
- Reject stale watchdog/health receipts and dead or reused process identities. Optional updater activity telemetry replaces the panel's admission-lock probe; existing updater transaction logic is unchanged.
- 27 offline suites passed (613 reported checks). Deferred device dashboard and individual ready/difficulty branch passed 46 separate offline checks but is not included in this release. Live Windows/YARC/Unity behavior still needs confirmation. Gameplay and gate unchanged.

### v2.9.5 persistent launcher status panel

- Live Windows indicator shows installed version, pending/installing/retry/ready status and last online check. Follows the official launcher when foreground; hides when it is minimized, another application is foreground or YARG runs. Independent nonactivating, mouse-transparent companion; no launcher UI modification.
- Automatically enabled, optional toggle in installed UpdateSettings.cmd option 5. Diagnostics includes optional panel errors.
- Existing update transaction, gate, notifications, gameplay and signing unchanged. 26 offline suites passed (578 reported checks, including 5,000 randomized panel placements). Actual Windows Forms rendering, DPI, focus and official launcher integration remain unverified.

### v2.9.4 update visibility

- Automatic Windows notifications when a verified update is queued, installing, delayed, or ready after verified installation. Notifications are deduplicated by version and phase; stale progress is suppressed.
- UpdateSettings.cmd displays the installed version and currently pending update, and Diagnostics.cmd includes progress notification status.
- No gameplay or launch gate changes; retains v2.9.3 recovery fix. All 25 offline suites passed (538 reported checks); Windows notification visibility and live installation remain unverified. OS notification preferences may suppress notifications.

### v2.9.3 recovery hotfix

- Fix the Windows recovery fixture that incorrectly added a 13th runtime reference despite the 12-entry signed baseline. The test now derives its reference list from the actual signed manifest.
- Retain the exact known-good v2.9.0 gameplay revision for this emergency release. Dashboard and individual-player setup refinements from v2.9.1–2.9.2 are deferred; those releases failed the installer fixture before compilation and publication.
- A future optional release update failure can proceed through normal verified recovery of a clean committed installed version. Partial publication journals, corrupt/mismatched receipts, incompatible Nightly and failed loader verification still block launch.
- 24 offline suites passed (505 reported checks); actual Windows execution remains to be confirmed. Existing settings, signing trust and launcher integration preserved.

### v2.9.2 device diagnostics and individual setup refinement (withdrawn from automatic feed)

- Inventory assigned and unassigned devices using YARG's input catalog, native join rules and microphone watcher. Show connected/assigned counts, ignored devices and a live list-change notification; refresh to see newly detected rows. Test unassigned controllers without autojoining; unassigned microphones must first be assigned to use live meters.
- Controller tester now provides recent and all-controls views, raw event counts, held duration, hit counts, numerical axis ranges and reset. Native navigation press/release tracking prevents test-specific release loss; restore the unclaimed-device handler when testing ends.
- Live microphone meters have fast attack, slower release, peak hold, a clipping-frame tally, distinct no-frame/disconnected/focus states and same-device analyzer recovery. Capture is released only when owned by Vocal+.
- Start at song setup to see player list and Ready count; use Up/Down to select, Left/Right or Yellow/Blue to cycle chart-supported difficulties, Green to toggle Ready and advance to the next unready player, Red/Start to exit. Native blockers remain active, with their reason shown. 
- All 24 offline suites passed (540 reported checks, including 3,000 randomized player list/difficulty cases). Signed update and rollback models passed. Actual Windows compilation, Unity rendering and physical hardware still require verification. Launch gate, signing key and existing saved settings unchanged.

### v2.9.1 device dashboard and individual player setup (withdrawn from automatic feed)

- Main settings > Vocal+ > Device dashboard and input testers: assigned devices, connection status, saved calibration, live raw controller buttons/axes/hit counts and last mapped menu action. Start exits the controller tester.
- Live microphone meters show RMS and peak dBFS, quiet/no-frame and near-clipping indicators. No recordings saved; release only dashboard-owned capture on exit.
- During song setup, Start on an eligible instrument opens individual player controls. Up/down chooses the player, left/right changes the available difficulty, Green toggles Ready, Red/Start exits. Native readiness restrictions still apply. Replaces the old microphone-only Start shortcut.
- All 23 offline suites passed, including independent dashboard/event/capture-ownership and player-selection models and existing signed update tests. Actual Windows compilation, Unity display and physical controllers/microphones remain unverified. Previous plugin retained if compilation fails.

### v2.9.0 calibration reliability refinement

- Instrument tests arm on a deliberate controller press; exclude that press, stale events and count-in. Silent video uses the input system clock and samples the visual position during repaint. Show live early/late timing.
- Separate solo and joined-band verification, using the same shared clock owner resolution as gameplay, including auto and hardware calibration precedence. Calculate residual around the expected beat to avoid whole-beat aliasing from large saved offsets. Periodic tests cannot uniquely identify a residual exceeding half a beat.
- Keep a fixed hit line; abort rather than save a clipped highway test. Show previous/new values and save timestamps, retain test results on failed saves, and prevent mouse fallback for disconnected named instrument profiles. Log applied instrument correction once per player.
- All 22 offline suites passed, including 10,000 shifted-beat cases, 2,000 shared-clock cases, signed archive and rollback models. Windows/Unity live compilation, physical timing and controller behavior remain unverified. Existing calibration files, trust key and launch gate unchanged.

### v2.8.9 instrument calibration and silent video highway

- Instrument tests use the installed native calibration music, 80 BPM ticks, event timestamps, native 50 ms audio spacing filter and nearest-beat median. A silent one-lane green note highway replaces flashing video calibration. Menu music is temporarily muted and restored. Combined preview uses the saved solo audio/video offsets, and reports a residual without modifying them.
- Store confirmed measurements and their date, count and variation independently by profile and controller fingerprint, with reset and undo. Require one uniquely identifiable attached controller; native menu/gameplay aggregates inputs without source identity. Serial-less identical hardware swapped one at a time cannot be reliably distinguished.
- Use instrument audio/video preferences for a solo or designated shared timing owner, retaining native automatic and hardware calibration precedence. Replace the native input offset with the audio measurement minus actual shared audio calibration for ordinary live 1x instrumental play. Replay, practice, ambiguous devices and uncalibrated devices retain native input timing. Video-only measurements do not claim to isolate controller latency.
- All 21 offline suites passed, including 5,000 randomized clock and correction cases, 1,000 native audio timestamp cases, signed package and update/rollback verification. Actual Windows compilation, controller bindings, Unity layout, physical latency and menu audio silence require live confirmation. The updater compiles before replacing the existing plugin.

### v2.8.8 automatic mic compensation and controller ready

- Automatically apply saved stable loopback calibration by singer profile and microphone endpoint/channel, including separately packed microphones sharing a vocal player. Subtract existing native audio and profile compensation rather than adding it twice. Prefer the profile measurement; a matching stable endpoint can reuse its previous calibration. Unknown or uncalibrated devices use native timing.
- A bounded vocal-only scoring buffer preserves corrected timestamp order for multiple microphones. It adds 120 ms plus the largest positive correction to vocal scoring evaluation while active; audio, monitor and highway clocks are unchanged. Practice, replay and non-1x playback opt out.
- Press Start on a joined instrument at song setup to ready eligible connected vocal cards. Native eligibility checks remain active, and the instrument's own Ready remains independent. Both options default on and can be disabled under Audio / video calibration tests.
- All 20 offline test suites passed, including 1,000 randomized 3-mic timing scenarios and signed update workflow. Exact Nightly source was audited; live Windows compilation, physical latency, controller navigation and actual scoring behavior are not yet verified. The installer retains the previous plugin on compile failure.

### v2.8.7 profile calibration and microphone diagnostics

- Separate audio and video preferences for each named profile. Automatically use a solo player's stored offsets through the native SongRunner clock. Multiplayer has one shared physical audio/video clock; designate a timing owner or use the native global values. Existing global YARG settings and native calibration/replay code are not overwritten.
- Audio/video tap tests offer a recommended profile value with explicit confirmation and a durable undo. Combined audible ticks and a visual flash allow adjustment in 10 ms steps; mark aligned, review, and confirm.
- Native microphone loopback test for each assigned mic, measured using BASS detector timestamps. Silent monitoring required: turn off software and hardware direct monitoring, place a mic by a speaker, then start. Save stable loopback measurements independently by profile and endpoint/channel. Reports the audio path plus mic capture/detection, not pure mic latency. Single-mic profiles can confirm a suggested native input offset and undo it; multiple mics can be tested separately, not given independent scoring clocks. No audio is recorded to disk.
- Offline owner/fallback, persistence/undo, recommendation, loopback and previous regression models passed, including 1,000 randomized timestamp scenarios and signed update/rollback tests. Live Windows/Unity compilation, device behavior and actual sync accuracy are pending. The updater compiles before transactional gameplay replacement.

### v2.8.6 favorites and calibration tests

- Native Favorites Only ON/OFF row at the top of the normal music library, with a separately persisted preference. Existing favorite songs, native search and filters stay intact.
- Vocal+ settings > Audio / video calibration tests: display YARG's global audio and video and the selected singer profile's input offset. Audio uses the installed YARG calibration ticks; video uses a silent flashing button. Collect taps, view median, variability, and estimated residual. No automatic changes to any offset.
- Offline filter/persistence/tap models, prior lyric regression checks, signed package and local HTTPS delivery/rollback tests passed. Windows compilation, live Unity UI, physical calibration timing and live official launcher operation are not independently verified; the updater compiles before transactional plugin replacement.

### v2.8.5 bounded proportional native lyric layout

- Fit visible native scrolling, static and held lyrics inside the projected vocal highway. Use uniform XYZ scaling rather than horizontal glyph compression.
- Keep the current lyric's native anchor and requested font size where possible, packing neighbors into the remaining space. Uncrowded rows remain unchanged; oversized phrases temporarily fit proportionally.
- Reversible transforms affect visual child text only. Native note timing, scoring, width caches, saved font settings and favorites are unchanged. Unsupported camera/root-text layouts opt out; very crowded lyrics can appear smaller.
- 371 offline checks passed, including 5,130 randomized bounded layouts and signed update workflow. Actual Windows/Unity behavior remains to be confirmed.

### v2.8.4 proportional native lyric reflow

- Remove horizontal compression; native text grows proportionally during the current song. Project actual lyric bounds into the vocal camera and spread overlapping neighbors in each visual row, anchored to the current lyric where possible.
- Only visual TMP child positions are shifted. Original positions are restored before each new layout, reuse and song change. Scoring, note timing and native width caches are unchanged. Gameplay-root text is not repositioned.
- Very dense lyrics could extend beyond the highway in v2.8.4; v2.8.5 adds bounded proportional fitting. Upcoming visual positions may still shift at phrase boundaries. No setting migration or gate changes.
- 365 offline checks passed, including 3,952 interval configurations and the signed update workflow. In-game Windows/Unity behavior still requires confirmation.

### v2.8.3 live font sizing

- Native scrolling, static and held static lyric size changes refresh existing and newly spawned pooled text after saving from the in-game menu. Karaoke, upcoming, pitch-label and harmony sizes continue applying live.
- That release used horizontal compression for mid-song enlargement; v2.8.4 replaces it with proportional visual reflow.
- Removed next-song labels from native size controls; existing profile settings and verified save receipts remain intact.
- 359 offline regression checks passed, including 676 native size combinations, pooled reuse and the signed update workflow. Actual Windows/Unity rendering and font changes during gameplay still need confirmation.

### v2.8.2 verified settings persistence

- Green SAVED receipt names the singer profile and local save time only after reading back the actual config file. Red NOT SAVED indicates a write or verification failure.
- Every appearance change autosaves; Save settings now allows explicit confirmation or retry. Failed saves retain in-memory edits and prevent silent reload or profile switch.
- Main menu remembers the last singer profile. Default remains independent; native scrolling/static sizes became live in v2.8.3.
- 346 offline regression checks passed; actual Windows/Unity rendering and the original intermittent report require in-game confirmation.

### v2.8.1 centered menu labels and matching harmony lyrics

- Vertically and horizontally center compact native button labels after layout, remove inherited offsets and margins, and use bounded autosizing within the actual row.
- Merge coincident harmony captions with matching current and visible upcoming lyrics by default, retaining distinct lyrics and staggered entrances. The first matching part supplies the displayed style. Toggle Merge matching harmony lyrics off to retain separate styles. Native chart notes and scoring are untouched.
- Collapse coincident matching custom Hybrid pitch labels. Explicitly enabled native highway lyrics are still native rendering; disable Keep native lyric lanes in Hybrid to remove that extra presentation.
- 330 offline regression checks passed, including 108 nested row geometries, harmony matching, and signed update workflow. Actual Unity rendering remains unverified.

### v2.8.0 compact settings, next-line sizing and preview corrections

- Instrumental gaps and intros no longer show an isolated upcoming lyric or empty karaoke panel. Current lyrics still appear at the configured lead time.
- Main and upcoming font requests now allocate caption row heights proportionally. The panel expands within existing screen caps. Extremely dense phrases and multi-harmony displays still may require font fitting.
- Smaller native Vocal+ dialog rows and button text, less spacing, no preview on the home category page. Relevant submenus have a shorter sample.
- Preview shares requested font sizes, row allocation and fit with the actual renderer; native font sizing and lead-time adjustment have contextual samples. Native TMP rendering and exact gameplay positioning remain approximations.
- 316 offline regression checks passed, including 20,004 timing samples, 13,284 sizing configurations and signed update workflow. Windows fixture compilation and actual Unity behavior remain unverified.

### v2.7.1 default highlighting

- Smooth Fill is now the default. Existing profiles using Active Syllable (the former default) migrate once on load. Earlier releases cannot distinguish deliberately selected Active Syllable from the old default; select it again if desired.
- Other highlight styles and saved presets are preserved. Shadows remain the default karaoke text effect; outline and separate pitch/harmony effect settings are unchanged.
- 301 offline regression checks passed, including default migration and signed update models. Windows/Unity visual behavior remains unverified.

### v2.7 harmony styles, additional typefaces, smart fitting and smooth highlighting

- Independent H2 and H3 chart harmony styles for Hybrid and Full karaoke captions. Each inherits the main appearance by default, or sets separate colors, font, weights, effects, relative size and spacing. Stored with the highway owner's singer profile and saved presets; not microphone-to-singer routing. Native merged lyric parts stay merged.
- 24 selectable typefaces including Game default, with a safe fallback for missing fonts.
- Smart wrap fits long phrases to available width and height; Single line and Classic fit alternatives. Extremely dense captions can still be small or clipped at the minimum font size.
- Smooth fill progressively colors letters within a syllable; Smooth syllable softly transitions the whole syllable. Complex scripts retain whole-syllable shaping. Both follow YARG visual time, not wall-clock timing. Existing highlighting styles are preserved.
- Selecting a harmony part previews that style; short and long sample phrases are available.
- 289 offline regression assertions passed, including 4,000 fit geometry configurations, 4,800 smooth-fill frames, profile/preset isolation, and signed update workflow. No gate or signing-key changes. C# fixtures and plugin compilation run at installation; real Windows/Unity gameplay remains unverified.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains the signed ZIP in base64. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. Existing epoch-2 signing key, native gate, and legacy feed unchanged.

Previous releases:
* [v2.8.4](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.8.4.zip) — proportional native reflow.
* [v2.8.3](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.8.3.zip) — live native font sizing.
* [v2.8.2](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.8.2.zip) — verified profile settings saves.
* [v2.8.1](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.8.1.zip) — row alignment and matching harmony lyrics.
* [v2.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.8.0.zip) — compact settings, upcoming font sizing and preview.
* [v2.7.1](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.7.1.zip) — Smooth Fill default.
* [v2.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.7.0.zip) — harmony styling, font choices, smart fitting and smooth highlighting.
* [v2.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.6.0.zip) — singer profiles, presets, live preview and tracking.
* [v2.5.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.5.0.zip) — lyric customization.
* [v2.4.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.4.0.zip) — native adapter updates.
* [v2.3.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.3.0.zip) — live gate policy upgrades.
* [v2.2.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip) — open-launcher signed updates.
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update checks.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — update notifications.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — trust bootstrap.

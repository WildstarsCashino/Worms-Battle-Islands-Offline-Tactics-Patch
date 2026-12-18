Worms: Battle Islands - Offline Tactics Patch v0.10
EXPERIMENTAL - PSP USA PSN v1.01 - NPUH10045 - PPSSPP

What's new in v0.10 - Show island XP
-----------------------------------
The new Show Island XP cheat adds read-only UI displays:
- On your profile's Statistics screen, the Rank line retains your rank
  name and now includes the actual total rank XP. The next-rank XP line
  also shows the actual island XP.
- On the end-of-match Rank page, the total experience line retains the
  rank XP and includes the local saved island XP. When the Rank page is
  unavailable under the existing match rules, use Statistics instead.
- Both displays read the game's existing profile data, including XP
  earned before installing this patch. There is no separate counter,
  no reset, no initial XP grant, and no recovery of previously missed XP.
- All five v0.9 cheat sections are byte-for-byte unchanged apart from
  their version labels. The new sixth cheat installs the UI hooks only.
- The added labels are in English; the original rank name is preserved.

Retained v0.9 - Optional facility replacement
---------------------------------------------------
- If an unlocked vacant plot exists, the selected prize uses that plot.
- If all unlocked plots are occupied, the native full-island warning
  and replacement chooser are restored. Choose the facility on YOUR
  island to replace and answer Yes to the game's swap confirmation.
  The swap happens only after winning the entire match.
- To keep your existing buildings, use Cancel/Back on the full-island
  replacement chooser (after dismissing the warning, not while a
  confirmation dialog is open). In offline CPU Tactics this chooses the
  no-replacement route: the selected prize is queued on a full win.
  The native warning and Cancel labels are not rewritten.
- Only an explicit Yes to the swap prompt authorizes an occupied plot
  overwrite. The patch verifies that exact plot, its previous byte,
  the selected prize and the same match. If a vacant plot becomes
  available before the award, that plot takes priority. If the intended
  plot changes or becomes locked, use a vacant plot or queue instead.
- Leaving the chooser is not intended to skip the prize; to skip the
  prize entirely, use the original No Item option before selecting it.
- The 50 island XP + 50 rank XP per full win, one capture/loss per full
  match, randomized CPU islands and original queue limits are unchanged.

Retained v0.8 - XP and Rank results
----------------------------------------
- A complete human victory in offline CPU Tactics is intended to award
  the same 50 island XP and 50 rank XP defined by v0.7.
- The reward is now attempted before the native post-match Rank page
  is constructed, and the Rank page can invoke the same guarded
  reward path if that earlier result path was bypassed.
- The native offline Rank-tab lock is bypassed only for a qualifying
  completed victory with a successful patch reward.
- A per-match results marker prevents duplicate XP and facility capture
  if both result paths are called, or if the results are revisited.
- CPU eligibility is recorded at the War Room: if the game changes a
  verified CPU slot's role field later, progression can still recognize
  that exact match and opponent profile. Unknown/local-human slots
  without such proof are rejected.
- No change to the 50/50 victory XP amount, one-capture/one-loss rules,
  loss/draw/unfinished-round XP policy, facility queue or generation.
- This does not retroactively grant XP for matches missed by v0.7.

Retained v0.7 facility loss rules
------------------
Each AI randomly chooses one occupied, unlocked plot on your island
before the War Room. If an AI wins the ENTIRE match, that CPU alone
receives its selected facility and your corresponding plot is emptied
without locking it. Losing a round, drawing, quitting without a full
winner, or winning the match does not remove a building. Only one
facility can be lost per completed match regardless of CPU count.

Selections are made once per new match and not displayed in the UI.
Skipping your own facility selection does not eliminate the AI's stakes.
AI islands are temporary and randomized in each new match; their stolen
facilities do not persist into future CPU islands. If your island is
empty, the recorded facility has changed, profile validation fails,
or the winning CPU has neither free space nor native reward-queue room,
no loss is applied. Existing pending native rewards may fill empty
plots after a match. No new loss notification/UI is added.

Retained v0.6 capture fix
-------------------------
v0.5 wrote the selected facility to the persistent profile before the
native post-match profile copy. The game could subsequently overwrite
that reward with the temporary match profile. v0.6 records the exact
facility from the confirmed native selection screen, validates the
opponent's slot at selection time, and awards it to the active match
profile. It mirrors island progression and rank XP/level to the saved
profile, and the native subsequent copy retains the award.

The chosen facility is never substituted with a different facility.
Normal native XP milestone rewards (including Runway at certain island
XP thresholds) can be granted separately.

OPTIONAL REPLACEMENTS: On a full island, a confirmed facility swap
allows the exact chosen existing building to be replaced by the prize
after a full human win. A vacant plot always takes priority. If no
replacement was confirmed and no unlocked plot is vacant, the game
queues the selected facility in its native pending reward list. A later
plot unlock can place it automatically. The native queue holds five
entries; if already full and no plot is empty, an unapproved replacement
cannot be forced and the capture cannot be added. XP may still be
earned. If the human's match island differs from the saved island at
reward time, the patch declines to modify either (including the XP
reward) to avoid unsafe merging.

All six cheats are disabled by default:
1. Name Fix v1.0 (unchanged)
2. Tactics CPU Opponents v1.0 (unchanged)
3. Random CPU Islands TEST v0.10 (same generator as v0.5)
4. Offline Facility Selection TEST v0.10
5. Offline Progression and Capture TEST v0.10
6. Show Island XP TEST v0.10 (new, display only)

Supports 1 human versus 1, 2 or 3 independently randomized CPU teams,
with five distinct facilities on each CPU's native-layout island.
All 16 facility types are in the CPU random pool. Choose ONE facility
from any opponent for the entire match. Only a full human victory earns
a selected capture and one native XP reward (50 island, 50 rank XP).
Skipping selection gives XP only on a human victory. A full CPU victory
transfers its chosen facility without a patch XP award; draws and
unfinished series do not transfer facilities.
No changes to online, campaign, hotseat-only, ordinary game modes,
allied games or matches with more than one human. CPU teams have
temporary islands. Only the winning CPU's preselected human facility
can transfer after a full CPU victory.

Install and verify
------------------
1. Back up normal PSP savedata (not merely the save state) and old INI.
2. Completely close the emulated game in PPSSPP.
3. Replace PSP/Cheats/NPUH10045.ini with the enclosed file.
4. Enable all six options, then launch from the title screen. Do not
   load a v0.9 or earlier patched save state; its patched MIPS hooks
   may prevent the new code from installing.
5. Open your profile Statistics screen before playing a match. Record
   current island layout, facility names, rank XP and island XP.
6. Start a fresh offline Tactics match. Choose an identifiable facility
   other than Runway, e.g. Covert Ops, from a CPU island. Note its name.
7. Win the entire match, return to your island; compare the facility
   types/slots. With vacant space, your old buildings should remain, the chosen
   facility should appear on an empty plot, and XP should increase. The Rank tab should be enabled at the final results screen, and the
   rank and island XP should each increase by 50. Native XP unlocks
   can produce additional facilities.
   Test a full island separately: choose a building to replace, confirm
   the swap, win, and check only that building is replaced. Then test
   Cancel/Back at the replacement chooser, win, and check old buildings
   remain. A queued reward need not be visible immediately.
8. Start a new Tactics match and deliberately lose the entire match.
   Compare your island against the pre-match layout. Exactly one
   occupied facility should be removed when CPU transfer succeeds.
   First test 1v1, then 1v2 and 1v3, including multi-round games.
9. Allow normal PSP saving, exit PPSSPP, restart and check persistence.

If anything differs, keep the backup and provide PPSSPP save states
immediately after confirming the facility, at the victory results
or defeat results screen, and on the island afterwards. Do not use experimental cheats
online. The patch cannot restore changes already made by prior versions.

Validation
----------
Four actual PSP save-state RAM images checked for hook signatures and
unused code caves. A MIPS instruction interpreter with mocked native
calls exercised selection, reward and native profile-copy regression,
Covert Ops vs Runway, CPU clone change, occupied/locked destination and
full island, native reward queue, XP unlock, full queue, divergent
profile safeguards, one/two/three CPU opponents, randomized CPU islands,
profile alias guard, loss/draw/incomplete matches, excluded game modes.
Additional v0.7 simulations checked every CPU winner in 2-4 team matches,
random selections covering every eligible plot, multi-round safeguards,
exact single removal and CPU receipt, repeat results, copy-back, empty
island, no-room/full queue, stale stake, changed plot, aliased profiles
and complete guarded CWCheat installation across all four RAM images.
v0.8: All five guarded CWCheat sections installed on four archived PSP RAM
images, and every installed cave word matched the generated assembly.
A MIPS interpreter using the archived result RAM with modeled CPU role and
mocked native reward/save calls checked the pre-constructor and fallback
Rank paths, 50 XP once, mirrored rank/island data, no repeat award,
the native Rank fast path, incomplete series, draw, CPU victory,
ordinary mode, online mode, divergent island safeguard, selected capture,
verified CPU-role normalization and unverified local slots.
The archived rank thresholds were checked (110 -> 160 XP crosses rank 2 -> 3).
The actual v0.7 failed victory save state was not supplied, so the precise
live failure is not confirmed.
Real PPSSPP gameplay, native functions' runtime behavior, UI and
persistent normal savedata have NOT been independently play-tested.
This is an experimental test build, not a confirmed final release.

v0.9 validation
---------------
All guarded INI writes installed on the four archived RAM images.
The prior v0.8 MIPS results/Rank tests were rerun unchanged.
Simulated the native full-island chooser entry, Yes-confirmation hook,
Cancel hook, actual selection record and victory award. Tested an exact
approved replacement, cancel-to-queue, newly available vacant plot,
changed/locked destination, unapproved destination, full queue, repeated
result, and native non-offline cancellation. These tests use a MIPS
instruction interpreter with mocked native game/UI routines. Native
replacement/cancel behavior and saving still require a live PPSSPP test.
No original game assets or executable are included.


v0.10 validation
----------------
All six sections installed on the four archived RAM images. All v0.8
progression and v0.9 replacement simulation regressions passed without
altering the previous patch code. New MIPS interpreter tests with
mocked native string formatting exercised existing island XP balances
0, 1, 50, 850 and 65535; the Rank/name, next-rank and result displays
used the expected numbers without changing profile data. A modeled 850
existing island XP balance with one 50-XP win displayed 900. Missing
profile data fell back to the original native text. The native island XP
getter/setter were checked to confirm the profile field is the same one
used by the game for unlocking island rewards.
Actual layout/readability in the PSP native UI has NOT been tested in
live PPSSPP. The original UI text could wrap or clip when displayed in
the game's fixed-width controls; please report if that happens.

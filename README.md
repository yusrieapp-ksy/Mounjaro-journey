# MORPHX (iOS PWA)

*Precision Body Recomposition & Metabolic Telemetry.* Formerly the Visbody & Mounjaro Tracker.

A single-page tracker that installs on an iPhone home screen, runs full-screen, and works offline.
Everything you enter stays on your device (IndexedDB and localStorage). Nothing is sent to a server.

## What's new in v10.13.0: calmer Dash, quick log, review and brief

- **Calmer Dash.** Recomposition & pace and Weight Trend now sit in a collapsed **Deep Dive** section. It remembers open or closed, and its charts redraw when opened. The amber backup banner and the two-button quick row are gone (the backup reminder is now a Coach item, and the floating + covers quick logging). Repeated caveats were merged: the "not medical advice" note stays above the fold, and the band and scan-noise notes stay in the Deep Dive.
- **Floating + button** on every tab. It opens a sheet with **+250 ml water**, **Quick protein** (grams and optional label, logged to today through the Food log handler), **Log AM weight** (kg and date, through the same saving as the Protocol tab) and **Add Bonus Activity** (jumps to that card).
- **Backup reminder.** The last JSON export time is stored under `morphx_last_json_backup_ts` and shown in Settings as a date, for example "2026-12-20 (5 days ago)" or "Never". When it is missing or 30 days old, one quiet Coach item says so and a tap starts the export. Exporting clears it. JSON only, no CSV.
- **12-Week Consistency** (Advisor): 84 days in Monday to Sunday columns for Protein minimum, Hydration and Circuit. Teal is met, dim is logged but not met, outline is not logged or upcoming. Tap a dot to read that day.
- **Weekly Review** (Advisor, follows the week switcher): energy versus estimated burn with the change on the prior week, protein against your minimum with the latest fat share, and one next-week focus taken from the lowest target.
- **Clinic Brief** (Advisor): protocol, weight and body composition, the selected week's scorecard and your notes for the doctor. **Copy Brief** uses the clipboard with a fallback for older iOS, and **Print / PDF** prints only the brief.
- **Repeat yesterday** (Food) copies only yesterday's food items and adds them to what is already logged. If yesterday is empty it says so and offers the latest earlier day. Saved meals (the star on an entry) already serve as favourites, so no second list was added.
- **Swipes.** Swiping the Advisor week header changes week, and swiping the Daily or Food date header changes day (50 px across and clearly sideways, never inside charts, inputs or scrolling chip rows). The arrow buttons and the existing page swipes still work.
- **Service worker v10.13.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.12.0: smaller losses count, and card labels follow the code

- **Fat share of weight lost** now needs only **0.1 kg (100 g)** of loss between your last two Visbody scans (was 1 kg). It still uses Visbody weight and fat mass only.
- **Small-delta guard.** A loss under 1 kg shows the percentage in a neutral colour with "Small delta (< 1 kg): estimate sensitive to scan noise". Under 0.1 kg, no change, or weight gain shows the dash with "Needs at least 0.1 kg (100 g) of loss between scans". If fat mass rose while weight fell, the card says so instead of showing a negative amount.
- **Wider view.** With 3 or more scans the card adds "Last 3 scans: X% fat (Y kg lost)" to smooth out single-scan noise.
- **Labels follow the code.** The 0.5 to 1.0% a week band, the 4-week pace window, the 2-week minimum, the gauge scale and the 5 kg milestone now come from constants at the top of the body analytics code, so the Recomposition card, the Goal projection and their notes cannot drift apart.
- **Diurnal offset badge** shows how many same-day scale and scan pairs it averages.
- **Service worker v10.12.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.11.0: Advisor protein uses your minimum

- **Advisor Scorecard protein** now judges each day against your **minimum** (your doctor's number, or the phase floor), the same value its subtitle shows: "Target 100 g minimum a day. Average on logged days: 114 g." A day at 109 g now passes even on a Dumbbell day with a higher day goal. The weekly score and the week-over-week change use the corrected pass rate.
- **Why the Advisor showed 6 days:** it is a rule, not a bug. Today only counts once it is a success, so a day still short of the target is left out until it ends. The same rule now applies to Hydration, Protein, Steps, Food logging, and Added sugar (today counts once the cap is passed), and each line says so.
- **Food tab** keeps the dashed day-goal line. Bars are green at the day goal, teal at your minimum, and red below the minimum. The protein tile reads "6 of 7 met minimum · 1 at day goal".
- **Dash** counts "days met your minimum" and shades today's protein teal between the minimum and the day goal.
- **Service worker v10.11.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.10.0: one protein story, and a smarter daily Coach

- **Protein now reads the same everywhere.** Your doctor's number is the **minimum**. Your day type (Rest 1.5, Half 1.6, Daily 1.7, Dumbbell 1.9 g/kg) sets a higher **day goal**. The Food tab card now shows the day goal and says which you have reached, for example "Minimum 100 g reached, 35.7 g more for your 150 g day goal". Before, it showed only the minimum while the Coach, pinned bar and Dash used the day goal. The minimum never drops below your doctor's number, and you can still turn day-type protein off in your preferences.
- **Evening check** separates the two, and adds calories left or over your max.
- **New daily Coach items.** A morning plan for today (day type, calorie max, protein, steps, circuit), core circuit progress after 4 pm, a steps pacing nudge when you are under 60% of your goal, a reminder to log steps after 8 pm (the budget uses the 2,000-step baseline until you do), and an "all targets met" message in the evening.
- **Coach shows up to 4 items** (was 3), most urgent first.
- **Service worker v10.10.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.9.0: no double-counted walks, and energy balance on the Dash

- **Already counted in my steps.** Walking, hiking, light jogging and custom activities now have a tick in the Bonus card. A ticked entry stays in the list (shown as "in steps") but is not added to your burn, so a walk that your step count already includes is not counted twice. The tick is on by default when you have logged steps for that day. Untick it for a walk your phone did not record. Older entries count as before.
- **Dash energy card.** A compact **Est. Energy Balance** card sits under Today at a glance: today's deficit or surplus, a burn bar (BMR, steps / routine, bonus), a food bar on the same scale, and a one-line summary. Tap it to open the full panel on the Nutrition tab. Until food is logged it shows "Log food to see your balance".
- **Service worker v10.9.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.8.0: bonus activities and energy balance

- **Bonus / Extra Activity card** on the Daily Log tab, below the Core & Posture circuit. Pick an activity (11 everyday options with standard MET values, or **Custom Activity...** with your own name and kcal), tap a duration (10, 15, 20, 30, 45, 60 or type your own) and **+ Add Activity**. The live preview shows `Est. Burn: ~110 kcal` using that day's AM weight (otherwise your latest weight, otherwise 88 kg). Add as many as you like per day, and delete any single one.
- **Optional by design.** Extra activities never change routine completion and never touch your calorie target. They are stored on that day's record as `extraActivities`, and older days without the field load as empty.
- **Est. Energy Balance** panel on the Nutrition tab, under Calories, for the selected day. Est. Total Burn is shown as a stacked bar of BMR, Steps / Routine and Bonus. Food Intake sits on the same scale, with a marker at your calorie target. The headline reads **Est. Deficit** (green) or **Est. Surplus** (amber). The **Bonus: +N kcal** pill jumps to the Daily Log card for that day.
- **Uses your existing numbers.** BMR is your effective BMR (scan, Katch-McArdle or Mifflin-St Jeor). Steps / Routine is that day's maintenance estimate minus BMR, so it follows your day mode, step count and ankle weights.
- **Service worker v10.8.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.7.0: next dose follows a rescheduled visit

- **One source for the next injection date.** The Dash coach card, the level curve and the Clinic card now all use the same date: your **Next dose date** if set, otherwise the **next visit** when sync is on, otherwise 7 days after your last shot.
- **Clinic & Follow-Up sheet:** new **Sync next dose date with next visit** toggle (turns on by default when you move the visit to 3 to 14 days after your last shot) and an optional **Next dose date** override. Sync accepts a visit 3 to 14 days after the last shot, and an override 3 to 28 days, so a far-off routine visit can't skip doses. Logging a new shot retires an old override or synced visit automatically.
- **Dash coach card:** shows "Injection day today" only on the effective date. When the dose is moved it shows a countdown such as "Next injection in 6 days (28 Dec) — delayed with appointment".
- **Level curve:** the "If next dose is taken" line, the Next dose marker and the green badge ("next dose due 28 Dec (5 mg planned)") use the effective date, and the chart window widens if the dose is moved out.
- **Clinic card:** shows a "Next injection" line when the dose is moved, and a plan that is already in effect shows the date it starts (the next injection) instead of an old date such as 10 Nov.
- **Mobile readout fix:** the red scrub readout now reads "Level 3.1 · If taken 8.1" instead of cutting off mid-word.
- **Service worker v10.7.0.** Upload `index.html` and `sw.js` together.

## What's new in v10.6.0: clinic controls move to Protocol

- **Clinic & Follow-Up card** on the Protocol tab, under the shot form. It shows the next appointment (date, time and a countdown badge), the appointment note, the planned dose change (only when a date is set) and a one-line summary of your notes for the doctor. Tap the card or **Edit** to change anything.
- **Edit sheet.** Appointment date, time and note, planned dose change date and dose, and notes for your doctor, all in one bottom sheet. **Save** applies at once, with no need to touch Save profile. **Clear plan** and **Clear** (appointment) reset those groups. The dose plan is hidden after the final Mounjaro shot.
- **Post-shot prompt.** After you log a new shot (not an edit), an **Update next appointment** banner appears on the card if the saved appointment is in the past or within 3 days.
- **Settings, Profile and goals** no longer has the appointment, time, note, planned dose or doctor-notes fields. A **Manage appointments, dose plan & doctor notes in Protocol** link jumps to the card. Pre-scan checklist and AM weigh-in day stay.
- **Nothing is migrated.** The same profile keys are used (`nextAppt`, `nextApptTime`, `apptNote`, `plannedDoseDate`, `plannedDose`, `doctorNotes`), so the Dashboard countdown, pre-scan card, level curve and doctor summary read exactly as before.
- **Service worker v10.6.0.** The install now fails (and retries later) if `index.html` itself can't be cached, and background cache writes are kept alive until they finish. Upload `index.html` and `sw.js` together.

## What's new in v10.5.0: audit fixes

- **Every day type has an editable circuit.** The hidden "Dumbbell & RDL" row is gone. Dumbbell days now show real routines (a starter **Dumbbell RDL** row, 3 sets, 10-12 reps) beside your core routines, and every row can be edited. Turn on **Edit** on the Daily tab and each row has move up, move down, edit (pencil) and delete (bin). **+ Add routine** works the same on a Dumbbell day. Routines now carry **sets, reps and weight** fields as well as name and target.
- **Separate defaults.** **Use as default for Dumbbell days** (shown while the Dumbbell type is selected) saves a Dumbbell template only. Daily, Half and Maint. share the Daily template (Half runs it at half reps) and Rest has no circuit, so none of them are changed. Past days you already logged keep their own routines. Edits you make on one date are saved to that date straight away.
- **No weekday names on the home scale.** The Weight Trend subtitle, the weight history header, the Fast Log header and the weekly check-in card no longer say "Tuesday". Your weigh-in day setting still schedules the weekly prompts.
- **Fasted AM is on for every date.** Changing the date in the weight form (Dashboard or Protocol tab) always starts with the pill on. Tap it off for a non-fasted reading. Saved entries keep their own flag, and older entries with no flag count as fasted.
- **Steps and distance.**
  - **Daily tab:** a live progress bar under the steps box, for example "6,157 / 8,000 steps (77%) - 5.40 km", with an estimate of kcal burned from steps (ankle weights included) and the calorie target for that day. The bar turns green at your goal.
  - **Dashboard:** a **Steps & Distance Trend** card with 7D, 14D, 30D and All. Bars are steps (green when you hit your goal), a dashed line is your goal, and the line on the right-hand axis is km. Tap a point to see the date, steps with % of goal, and km.
  - **Today at a Glance:** a new steps and distance row with a mini bar. Tap it to jump to the steps section on the Daily tab.
  - The target, chart and tile update as soon as you save steps. Your calorie budget already uses the steps for each date.

## What's new in v10.4.1: weigh-in day

- **Weigh-in day selector.** Settings, Profile and goals now has a 7-pill **Weekly fasted weigh-in day** (Sun to Sat, default Tuesday). It drives the weigh-in prompts, the check-in card, the week-strip star and the scorecard, so a moved appointment needs no code change. (The setting is stored as the existing `weighDay` in your profile.)
- **Fasted AM flag per entry.** Next to the morning weight box (Protocol tab Fast Log and the Dashboard **+ Weight** form) there is a **Fasted AM** pill. It defaults to on when the date is your weigh-in day and off otherwise. Switch it on for a one-off checkup on another day, and it shows "(one-off)". Each weight is saved with `isFastedWeighIn`.
- **History is protected.** Weights saved before this version have no flag, so they count as fasted when they fall on your weigh-in day. Before you change the weigh-in day, the app stamps those older weights with their own flag, so changing the day never relabels your history. *(Superseded in v10.5.0: an entry with no `isFastedWeighIn` flag now counts as fasted whatever its day, so the app no longer stamps old entries when you change the day.)*
- **Fix a past entry.** In the AM weight history table, tap the small **Fasted** or **Other** tag next to a weight to flip it.
- **Graphs.** On the Dashboard weight trend and the Body Comp weight chart, fasted weigh-ins are solid accent dots and other morning weights are hollow grey dots, with a small legend under the Dashboard chart.
- **Fewer repeat nags.** If a fasted weigh-in is already logged this week (for example a Friday checkup), the Tuesday prompt no longer shows.

## What's new in v10.4.0: day types

- **Five day types** replace the Dumbbell Day tick on the Daily tab: **Rest, Half (50%), Daily, Dumbbell, Maint.** Each date remembers its own type. Older days map on their own: a Dumbbell Day becomes Dumbbell and everything else becomes Daily.
  - **Rest:** budget is BMR x 1.15 plus the burn from your steps, protein 1.5 g/kg. The circuit is replaced by "Rest & Recovery Day: no core circuit scheduled", so nothing looks missed.
  - **Half:** the rest budget plus 100 kcal, protein 1.6 g/kg. The circuit shows at half reps with a 0.5x badge (12 rows become 6, 150 ab roller becomes 75, and so on; the push press shows "half sets / volume"). Ticking every item counts as a full day.
  - **Daily:** the standard steps-tier budget, protein 1.7 g/kg, full circuit.
  - **Dumbbell:** the standard budget plus the lifting bump, protein 1.9 g/kg, full circuit plus a "Dumbbell & RDL lifting session" tick.
  - **Maint.:** the standard budget with no deficit, protein 1.7 g/kg. The circuit is optional and not scored.
- **Protein follows day type** (Settings, Preferences, on by default). It never goes below your own or your doctor's number: the target for a day is the higher of the two. Turn it off to keep one fixed number.
- **Circuit.** The default circuit is now the 8-move Target Core & Posture Circuit, including **12 Barbell Rows (21kg)**. If you already had a saved circuit it is kept, and the barbell rows are added to the top once. Each routine keeps a rep count so half days scale automatically.
- **2,000-step baseline.** A day with no steps logged is budgeted at 2,000 steps (about 1.5 km), and the Daily tab says so ("Est. 2,000 steps (baseline)"). When you enter the real number it replaces the baseline, it is never added to it. This replaces the old "usual steps" guess.
- **Ankle weights.** A **+1 kg ankle weights** tick adds 13% to the walking burn without changing your step count.
- **Per-day graphs.** The Food tab calorie chart and the weekly strip compare each day with that day's own target. Within 10% is green, under is amber, over is red. Days that are not a standard day carry a small badge: R rest, half, D dumbbell, M maintenance, so a 2,300 kcal maintenance day shows green with an M. The protein chart and score follow each day's protein target too, and rest and maintenance days never count against the weekly circuit goal.
- **Paste Health** (Daily tab, next to steps). Copy "steps km" (for example `6157 5.4`) and tap it: today's entry updates and a toast confirms "Synced 6157 steps, 5.4 km". It accepts spaces or a comma between the numbers.

### Why Paste Health, and why no direct Health link
- A Home Screen web app on iOS cannot read Apple Health in the background, so the 2,000-step baseline carries the day and you reconcile once at night.
- A Shortcut that opens MORPHX by link would open it in a Safari tab, which keeps its own separate storage from the Home Screen app, so your data would split. Paste Health avoids that: the Shortcut only copies text, and the paste happens inside the Home Screen app. A short setup guide is under "One-tap Health sync" on the Daily tab. iOS asks once to allow paste.

## What's new in v10.3.0

- **Last 5 logged.** A collapsed list under the Food quick-paste box shows your last 5 different number sets (kcal, protein, fat, added sugar). Tap one to fill the box. It only uses what you have logged yourself. The quick-paste box itself already reads `400 37.2 9.7 2`.
- **Added sugar ceiling 25 g.** The default is now 25 g a day (Settings, Targets still lets you change it). If you had never changed it from the old 20 g, it moves to 25 g once.
- **Steps and km in one box** on the Daily tab: type `8450 6.2` (or `8,450 6,2`) and both fields fill in. The step calorie maths is unchanged.
- **7-day movement alert.** During a fat-loss block, if your 7-day average steps and km are 15% or more below the 14 days before, the coach says so and suggests a short walk. It needs at least 4 logged days this week and 7 in the baseline.
- **Two-stage weight bar.** The Dashboard progress bar is now Stage 1 (start weight to the gate) and Stage 2 (gate to target), each with its own percentage and an ETA from your 14-day pace. The gate is the resume weight of a paused creatine item if you set one, otherwise the Stage 1 gate in Profile and goals (default 80 kg, blank turns it off).
- **Fit Planner 0.5 cm badge.** A compact "About to drop a size" badge appears on the Dashboard when the estimated waist or chest is within 0.5 cm of the next size down. Tap it to open the Fit Planner. The earlier 3 cm alert stays.
- **30-day scan prompt.** When the latest Visbody scan is over 30 days old (and no tape in the last 7 days), the coach asks for a 2-minute tape (navel waist, neck, hip). The scan age line also turns amber.
- **Backup badge.** Settings, Data safety shows **Last backup: X days ago** (amber after 7 days) with a **Back up now** button. The Upgrade banner also offers "Back up first" when your last backup is over 7 days old.

## What's new in v10.2.1: update prompt

- **Upgrade banner.** When you push a new version to GitHub Pages, the app downloads it in the background and shows a **MORPHX update ready** banner with **Upgrade** and **Later**. Nothing reloads while you are typing, and your data is untouched.
- **Checks every time you return.** iOS keeps Home Screen apps suspended, so the app looks for a new version whenever it comes back to the screen or gets back online. Settings, About also has **Check for updates**.
- **One-time step for phones on an older version.** Phones that have v10.2 or earlier do not have the banner yet. On each one: open the app on Wi-Fi or data, wait about 5 seconds, swipe it closed in the iOS app switcher, then open it again (do it twice if the version in About still shows the old number). From then on the banner appears by itself.
- **Release checklist.** 1) Change `APP_VERSION` in `index.html`. 2) Change `VERSION` in `sw.js` to the same number with a `v` in front (for example `v10.3.0` with `10.3.0`). 3) Upload both files to GitHub and wait for the Pages deployment to finish. Open the app: the banner appears, tap Upgrade.

## What's new in v10.2

- **Pause / On hold for any medication or supplement.** In the pencil editor, switch on **Pause / On hold** and add an optional reason and a **resume weight (kg)**. The item moves to a muted **On hold** footer in the Daily checklist with an ON HOLD badge, its reason and resume weight, and a disabled checkbox. Past check-ins are never touched.
  - Paused days are not counted in the medication adherence score, so an intentional pause never lowers it.
  - The dumbbell-day creatine coach reminder stops while creatine is paused. When your latest morning weight reaches the resume weight, the coach shows a "resume it?" card for 7 days.
  - Every start, pause and resume is stamped with the date and your weight, shown under the item in Settings (for example "Active since 12 Oct, Paused 12 Dec at 90.0 kg") and in the plain-text doctor summary.
  - When creatine is resumed, a dashed **Creatine resumed** marker appears on the weight charts, and the rebound check allows 1.2 kg of muscle water for 21 days so a normal gain is not read as fat.
- **BMI chart.** Profile and goals has a **BMI reference standard**: Asian-Pacific (default: normal under 23, overweight 23 to 27.4, obese 27.5 and up) or WHO (25 and 30). The Dashboard body composition chart has a new **BMI** pill showing Visbody BMI, an optional dashed **scale BMI** line from your morning weights (toggle under the pills), dashed overweight and obese lines for your standard, a goal line at your target weight, and the Mounjaro cycle shading. The BMI tile in Settings now names the category.
- **Fit Planner** (the shirt icon, replaces the Asian Size Predictor).
  - Six measurements from your latest scan: neck, shoulder, chest, waist, hip and thigh. Waist and chest are moved by your weight change since the scan, using your own cm-per-kg history, and are marked "est." (switch off under Estimate between scans).
  - **Tops and outerwear:** letter size, body and garment chest, shoulder and a broad-shoulder flag. **Bottoms:** W x L, letter size and **thigh clearance** (slim, regular or athletic and tapered). **Formal and tailored:** collar, chest, waist, outseam and a waist-suppression flag.
  - **Athletic drop** (chest minus waist): under 14 cm regular, 14 to 18 cm athletic, over 18 cm V-taper.
  - **Sizing region** (Asian / MY cut or US / UK cut) and the existing Fitted, Regular and Relaxed drape.
  - **Closet anchors:** save one top and one bottom you own (for example "Airism Tee L, comfortable" or "Levi's 511 34x30, snug"). Snug anchors delay size-down alerts, loose ones bring them forward, and a bottom like 34x30 sets your length.
  - **Wardrobe timeline:** from your 14-day weight pace (or calorie deficit) it estimates when you cross into the next pants and top sizes, what the target-weight wardrobe looks like, and shows a **Buy now or Wait** advisory.
- Medication pause state and anchors are part of the JSON backup.

## What's new in v10.1: after Mounjaro

- **Mounjaro cycles.** Settings has a new **Mounjaro cycles** card. Each cycle has a first shot date and a final shot date (a planned date is fine, edit it if pens are spaced out). **+ Start new cycle** adds another cycle and never deletes anything. Older injections count as Cycle 1, and every new shot is tagged with its cycle.
- **Phases from the dates.** Active treatment runs until the final shot. Days 1 to 7 after it keep your treatment targets. Days 8 to 28 are the metabolic off-ramp: the calorie target steps up about 125 kcal each week toward maintenance (for Cut and Lean recomp goals), and a clearance bar shows roughly how much of the last dose is still active (half-life about 5 days). From day 29 the app is in maintenance. A cut goal turns into Maintenance on its own, and you can still pick Lean recomp or Lean bulk by hand. A 5% adaptation buffer applies to maintenance calories on days 8 to 35.
- **Dashboard strip** shows the phase, the clearance and today's calorie target during the washout and maintenance.
- **Body Comp tab.** In maintenance the Protocol slot in the bottom bar becomes **Body Comp**. It holds the phase card, the 7-day median weight band (default plus or minus 1.5 kg, editable), the two-sign rebound check, the post-Mounjaro baseline, weekly tape results, a body fat % chart, a weight chart and strength retention.
- **Rebound warning** fires only when both signs appear together: the 7-day median weight is above target plus the band, and the navel waist is up 1.0 cm or more across the last 3 weekly tape entries (2 weeks). It shows in the Body Comp tab and in the Today coach list.
- **Lock Post-Mounjaro Baseline** saves your last Visbody body fat % and muscle, the 7-day median weight and the navel waist. Later check-ins are compared with it and read as glycogen and water, steady, or fat regain.
- **Weekly tape and lift** (Daily tab, new collapsible card): navel waist, narrowest waist, hip, neck, plus a top dumbbell or kettlebell load. From these the app works out waist-to-height ratio (target under 0.50) and the US Navy body fat %. On days with both a tape and a Visbody scan, the Navy estimate is shifted to match Visbody, so the tape line continues from your last scan.
- **Three-tier BMR.** Visbody BMR when the scan is 30 days old or less. Otherwise Katch-McArdle from the 7-day median weight and the latest body fat % (scan or calibrated tape). Otherwise Mifflin-St Jeor. An older scan is used only if nothing else is possible.
- **Protein-first floor** after the final shot: at least 1.7 g per kg of target weight. The coach also flags a low 3-day step average and a due weekly tape.
- **Archive.** In maintenance the Protocol tab opens as a read-only **Mounjaro cycle archive** with weight and waist change per dose tier, Visbody progression and **+ Start New Mounjaro Cycle**. Reach it from Body Comp or Settings. Injection logging and its due reminders stop after the final shot.
- **Chart shading.** Mounjaro cycles are tinted on the Dashboard weight trend, the body composition trend and the new Body Comp charts.
- Cycles, the baseline and the band are included in the JSON backup and restore with it.
- **First step after updating:** open Settings, Mounjaro cycles and set the final shot date. Until you do, Cycle 1 stays open and the app behaves as before.

## What's new in v10.0: MORPHX

- **New name and look.** The app is now **MORPHX** everywhere: browser title, Home Screen name, manifest, header, lock screen, privacy shield, welcome screen and first-open screen. The subtitle is "Precision Body Recomposition & Metabolic Telemetry". The accent colour is a crimson red (Settings, Accent Color Theme still lets you pick another, including the old cyan).
- **New icon.** A letter-free emblem: a silver hexagon frame holding two stacked chevrons (crimson over silver) on obsidian carbon, for upward progress. New files: `apple-touch-icon-v3.png`, `apple-touch-icon-167-v3.png`, `apple-touch-icon-152-v3.png`, plus refreshed `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `favicon-32.png` and `icon.svg`. `manifest.webmanifest` has the new name.
- **Your data is untouched.** The database name (`VisbodyMounjaroDB_v6`) and every `vmt_*` key are unchanged, so scans, logs and settings carry over. Backups are now named `MORPHX-PRIVATE-backup_...json`; older backups still restore.
- **Six KPI cards.** A new **Muscle Share (SMM %)** card (skeletal muscle divided by body weight) balances the grid into 2 x 3 on a phone and 3 x 2 on a wider screen, so muscle gain shows even when the scale stays flat.
- **Lean bulk goal mode.** Profile, Goal mode now has **Lean bulk**: the calorie target is maintenance plus about 250 kcal, weight and muscle gains show in green, the protein suggestion applies, the progress bar works for a gaining target, and the projection card shows a gaining pace (0.25 to 0.5% of bodyweight a week).
- **Mounjaro tab is now Protocol.** Only the tab label and the hints that point to it changed. The injection form and history keep their names.
- **Quick log.** `+ Weight` (opens a small form that saves the AM fasted weight) and `+ Water 250 ml` (adds to today's water, with Undo) sit at the top of the Dashboard.
- **Weight chart readout** now wraps onto two lines instead of being cut off, and the series are named **Clinic (kg)** and **AM Scale (kg)**.
- **Cleanup.** The unused hidden `#visPage1Details` container is gone; the tiles live in `#visBreakTiles`.
- **Updating on an iPhone.** The installed icon and name only change when the app is added to the Home Screen again. Export a backup first (Settings, Backup), because removing a Home Screen app can remove its stored data. Then add it again and restore the backup.

## What's new in v9.4

- **Supplements that count as food now log themselves.** Ticking **Infinity Supa-EFA Omega 3** on the Daily tab adds a Snack entry to that date's Food log (12 kcal, 0.3 g protein, 1.2 g fat, 0 g sugar per softgel). Unticking removes it. Rosuvastatin and the zero-calorie creatine add nothing.
- **1× / 2× selector** on the item's card. One tap updates both the Daily check-in and the Food entry (2 softgels = 24 kcal, 0.6 g protein, 2.4 g fat). The choice is saved per day.
- **Editable for any item.** The pencil now has a "Counts as food" section: unit name, units per day and kcal, protein, fat and sugar per unit. Change them and the selected day updates if the item is already ticked. Leave it empty for items with no calories, and any custom item you add can log itself the same way.
- **Auto badge in the Food log.** These entries show an "Auto · Daily tab" badge, so you can see at a glance that they are already counted. Change them from the Daily tab (their edit and save-as-meal buttons are hidden, delete still works).
- Auto entries are skipped by "Copy previous meals" and by the Recent chips. Entries keep their own numbers, so editing an item never rewrites past days.
- **Catch-up for past days.** Open the pencil on an item that counts as food and tap "Add to Food log for past ticked days". It adds the entry to earlier ticked days, skipping days that already have it, a matching hand-typed entry (such as a Quick Paste of `12 0.3 1.2 0`) or a typed day total. It shows what it will do, asks first and saves a safety copy.
- Upload `index.html` and `sw.js` together (service worker `v9.4.0`).

## What's new in v9.3

- **Fresh start on every launch.** The Dashboard graph you pick (Lean mass, Waist and so on), the food bar's eaten/left flip, the injection-days toggle on the food chart and the projection's usual-range toggle are now remembered only while the app is open. Close the app and reopen it and everything starts from its defaults at the top of the Dashboard. Older saved choices are ignored.
- **Visbody tab, cleaner layout.** A **Report / Breakdown** switch sits at the top of the report card.
  - **Report** is the section slider (Composition, Posture Analysis, 14 Circumferences, Spine & Pain Risk, Glute Assessment) with the details of the tapped section **right underneath it**. It opens on Composition, which shows the Composition breakdown table.
  - **Breakdown** holds the Body Composition & Segmental Breakdown: the tappable Target & Remark tiles and the Segmental lean and fat table.
  - The duplicate Circumferences table is gone. Its changes now show on the 14 Circumferences tiles (including the two minimum-thigh tiles).
  - Leaving the tab resets it to Report and Composition.
- **Smoother horizontal sliders.** The Dashboard graph selector and the Visbody section slider fade out at the edge that has more to scroll, and the tab you tap glides to the centre.
- **Softer top edge.** Cards now fade out under the header as you scroll, and scroll targets keep a little space below it, so card titles are no longer clipped.
- **Composition breakdown footnote** moved behind a small (i) icon next to the title. Tap it to show or hide the note.
- **Circumference colours.** Changes in waist (high, mid, low) and hips are green when they go down and red when they go up. Neck, shoulders, chest, arms, thighs and calves use a neutral colour.
- Update the offline cache by uploading `index.html` and `sw.js` together (the service worker is now `v9.3.0`).

## What's new in v9.2

- **Lean mass is read from the Visbody PDF.** The report lists *lean mass* and *fat free mass* as two different numbers, so they are saved separately (`lbm` and `ffm`). Skeletal muscle (`smm`) is untouched. The same rows also give protein mass and mineral mass, and the app now saves their standard ranges. Also new: WHR, metabolic age, the Visbody score, Visbody's own target weight, fat mass and lean mass, the minimum thigh circumferences, and the Under / Normal / Over status under each segmental number.
- **Dashboard:** a Lean Mass card (change vs last scan and since your first scan with lean mass), a BMI / BMR / WHR / Waist strip, and a Lean mass chart option next to Fat mass and Muscle.
- **Visbody tab:** a Composition breakdown table with ranges and changes since the previous scan, a Segmental lean and fat table with statuses, and a full Circumferences table with changes.
- **Manual scan form:** an input for every new field. A manual save keeps the PDF-only extras on an existing scan.
- **Advisor:** lean vs fat loss between your last two scans, and logged intake against your measured BMR.
- **Posture and spine pages are read in full** (checked on a real 5-page report): posture score, head tilt, uneven shoulders and which side is higher, both knee angles, both leg angles, the cervical, thoracic and lumbar spine scores, and the neck, back and lumbar pain-risk scores. They show on the Visbody tab and have inputs in the manual scan form. A 3-page report (no posture or spine pages) leaves them empty and never clears values already saved for that date.
- Older scans show a dash for the new fields until you re-import their PDF. Nothing is guessed. Backups and snapshots carry the new fields automatically.

## What's new in v9.1

- **Every medication and supplement is editable.** A pencil icon sits on each item in the Daily tab, and Settings has a new Medications & supplements card. Edit name, dosage, scheduled time, schedule rule (Daily, Dumbbell Days only, or specific days of the week) and notes. Built-in items (Rosuvastatin, Omega-3, Creatine) can be edited too. Delete removes a custom item or hides a built-in one (restore from the hidden list). Past ticks are stored by item id, so history is never changed. The settings are in JSON export, import (merge and replace) and snapshots as `medConfig`.
- **Adaptive calorie burn:** a kcal/day range from your logged intake and AM weight trend over 28 days, shown beside your formula estimate. It shows a "Needs ~4 weeks of consistent food logs" badge until coverage is good enough.
- **What-if simulator:** sliders for daily calories, dumbbell sessions a week and steps. Shows a 4 and 8 week weight and body fat range, labelled as a projection range.
- **Pattern observations:** dumbbell frequency vs SMM, added sugar vs calorie control, and water vs next-day weight. Each shows its sample size (n) and says it is observational.
- **Day-type protein coaching:** about 2.0 g/kg on dumbbell days and 1.6 g/kg on core or rest days, in its own pill, separate from your doctor's fixed target.

## What's new in v9.0

- **One version number** drives the About line, the lock screen and the service worker. Settings (About & Legal) also shows the offline cache version and tells you if it is older than the app. The version pill left the header.
- **Cleaner header and Dashboard:** the theme toggle now lives only in Settings, the Size predictor button moved to the Visbody tab, and the four secondary Visbody charts became **one chart with a pill switcher** (Fat mass, Muscle, Visceral, Waist, and Water when your scans have it).
- **Macro-only food entry** (Settings, Daily helpers): hides saved meals, combos, Copy yesterday's meals and swipe-to-save. **Quick Paste** fills kcal, protein, fat and added sugar from one line such as `420 32 14 2`, `420, 32, 14, 2` or `420 kcal 32p 14f 2s`. The sticky bar now shows **kcal left, protein left and sugar left**. Tap it to flip back to what you have eaten.
- **Daily core vs dumbbell day:** Lifting Day is now **Dumbbell Day** and is only for extra dumbbell sessions. Finishing the kettlebell core never sets it. Creatine follows the Dumbbell Day toggle. **Use my core routine** (Daily tab, Edit) sets your kettlebell core as the default list without changing days you already logged.
- **Weigh-day check-in card** on the Dashboard: log your fasted weight, jump to the Visbody PDF upload, and see the evening gap (scan weight minus fasted weight) with your usual gap and that day's water and food. The PDF reader now stores the scan time.
- **Week budget (Mon to Sun)** on the Food summary tab: calories, protein and added sugar left for the week, each day's calorie target with dumbbell days marked. A guide, not a bank. Daily floors and limits still apply.
- **PDF reader:** reads body water, inside and outside water and the ECW/TBW ratio, and shows a water balance line on the Visbody tab.
- **Advisor:** a **Right now** coaching card (weigh-day steps, creatine on dumbbell days, evening protein and sugar headroom, omega-3 after dinner, water, injection and appointment prompts) and a **Recomposition & water check** that reads your last scans together with AM weights, evening gap and water. It uses plain rules, shows its confidence and is not a diagnosis.
- **Pre-appointment summary** in plain English (Dashboard Coach card and Settings), with Share and Copy.
- **Calendar reminders (.ics):** weekly weigh-in, last meal and drink before the scan, the scan, daily omega-3 and your injection, as repeating events in iOS Calendar.
- The weekly strip's star now follows your chosen weigh-in day.

## What's new in v8.9

**Data safety**
- **Data safety card (Settings):** a storage status pill (iOS Storage Protected or Standard), total data size, last backup date and time, and a **Backup Now** button. Backup Now uses the iPhone share sheet (Save to Files) and then shows what was exported, for example "Exported: 12 scans, 40 weights, 90 food days, 6 injections". Backup files are named `VMT-PRIVATE-backup_DATE_TIME.json` (renamed `MORPHX-PRIVATE-backup_...json` in v10.0; older files still restore).
- **Smarter reminders:** a one-tap backup offer after a Visbody PDF import, your weekly weigh-in (on your chosen weigh-in day) and a Mounjaro dose change, unless you backed up in the last 24 hours. If no backup has been exported for 7 days, a banner and an amber dot on the settings button return every 24 hours until you export. The app can only remind you while it is open.
- **Check / Import Backup:** the file is inspected before anything changes. It shows the counts, date range, an integrity check and how many records are new, the same or different compared with this phone. Choose **Close (inspect only)**, **Merge new records** (adds only what is missing, your phone's version wins on clashes) or **Replace everything** (asks twice). New backups carry the app version, record counts, every setting and a checksum. A passcode is never included.
- **3 rollback snapshots:** a compressed snapshot is saved automatically before every import, an erase and the first launch after an app update. **Restore previous snapshot (Undo)** lists them with timestamps.
- **Recently deleted (30 days):** deleted Visbody scans, AM weights and injections go to a bin you can browse and restore from Settings, with an Undo toast at the moment of deleting. Items are removed for good after 30 days. Restoring over a newer record keeps the newer one in the bin.
- **Data-loss detector:** if the phone had data before and now has none, the app offers to restore from the latest snapshot or a backup file.
- **Guarded Erase All Data:** type ERASE to enable the button, with an **Export Backup First** button in the same sheet. You can keep a recovery snapshot or delete everything including snapshots and the bin.
- **Switching phones guide** with the 4 steps and your current record counts to compare.
- Snapshots and the bin live in a separate small database (`vmt_safety`), so your main data is untouched.

**Privacy and security**
- **Content Security Policy:** limits where the page may connect to your own site and the library host used for the PDF reader (cdnjs). Libraries are still loaded from their CDNs. A **Run privacy test** button and a troubleshooting switch are in Settings. If the policy ever causes trouble, open the app address in Safari with `?nocsp=1` (or use the switch in Settings), and upload the previous `index.html` to roll back.
- **Privacy & what leaves my phone** card, the public-repository warning, and a suggested `.gitignore` (also provided as a file).
- **Optional 4-digit passcode** (salted SHA-256), locking on launch and after the delay you choose, blur in the app switcher, pauses after wrong attempts and a Forgot passcode path that erases the data. It is a privacy screen, not encryption.
- **Daily welcome screen:** once per day, with a time-aware greeting, your streak, today's focus (weigh-in day, injection status, appointment or goals) and a backup health pill. Tap anywhere or Enter app. It can be switched off in Settings.
- `noindex` meta tags, a referrer policy, the copyright notice in the HTML source and in **About & Legal**.

## What's new in v8.8

- **Profile adds sex, birth year and a goal mode** (Cut, Lean recomp, Maintain) as one source of truth, plus an appointment time and an editable pre-scan checklist. A Visbody PDF upload never changes sex, birth year or height, so a clinic kiosk typo cannot skew the maths.
- **BMR that always resolves.** Your latest scan BMR comes first. With no scan, the app estimates it with Mifflin-St Jeor from your profile and latest AM weight. The Profile summary shows which one is in use.
- **Adaptive daily calories.** The target now follows each day's steps and Lifting Day flag (x1.25 on a rest or low-step day up to x1.55 on a lifting day with 8,000+ steps). Today never drops below your usual steps. Cut subtracts your deficit, Lean recomp about 250 kcal, Maintain targets 100%. Your BMR (or your own floor) is always the minimum. Edit all, Activity level, **Auto** or a fixed level. Anything you set yourself still wins.
- **Traffic-light calorie bar:** amber under your BMR floor, green in the target zone, yellow above target but under maintenance, red over maintenance, with a legend and a one-line explanation of today's maintenance.
- **Recomp protein suggestion.** In Lean recomp the Food tab offers 1.6 to 2.0 g/kg as a suggestion with a one-tap Use button. Your doctor's target stays until you choose to change it.
- **Pre-scan prep card** on the Dashboard in the 24 hours before your appointment: tappable checklist with the time to stop eating and drinking, a progress bar and a celebration sound when everything is ticked.
- **Segmental lean and fat** are read from page 1 of the Visbody PDF (arms, trunk, legs) and shown in a **Left vs right balance** card on the Visbody tab with a Lean/Fat switch. The segmental fields are also in the manual scan form.
- **Virtual Advisor:** a **Muscle check (SMM)** card compares your last two scans against your AM weight loss (flagging a drop of 0.5 kg or more during rapid loss, and noting smaller dips as possible measurement variation), and a **Left vs right muscle balance** card flags gaps of 10% or more, and says when the gap repeats.
- **Clinic weight** on the Visbody tab is labelled as an afternoon reading. Pace, trend and goal date use AM fasted weights only.
- **Mounjaro overlay on the Food summary chart:** injection markers with shading for days 1 to 3 and days 5 to 7, with a toggle.
- **Daily tab:** Creatine lights up on a Lifting Day and dims on a rest day. A 1 to 3 muscle soreness toggle sits under Rosuvastatin and feeds the safety note and the doctor summary.
- **Copy yesterday's meals** on the Food tab (with Add or Replace, and Undo).
- **Backup prompt** after saving a weigh-in when you have not exported in the last 7 days. One tap opens the share sheet.
- Doctor summary adds goal mode, today's maintenance, muscle and balance notes and the soreness log.

## What's new in v8.7

- **Goal projection chart is simpler.** It now shows three clear lines: your weigh-ins (cyan), your pace (amber, solid) and the pace your target date needs (purple, dashed), plus a green dotted target line. Each path stops the week it reaches the target and is labelled with its date, and a "Today" marker separates the past from the forecast. The chart zooms in on your own weigh-ins instead of a full year.
- **Usual range is optional.** The 0.5 to 1.0% a week band is hidden until you tap **Show usual range** under the chart.
- **Colour key with the numbers.** The text under the chart is a key: each row has the same colour and line style as its line, with the date and kg/week.
- **Readout wraps.** The line above the chart that follows your finger now wraps onto two lines instead of being cut off.
- **Clearer wording** when your target date needs slightly more than 1.0% a week.
- **Louder, faster sounds.** Short punchy notes with a rising, celebratory feel, a master limiter so they can be loud without crackling, and a **Sound volume** slider with a Test button in Settings. Saving a weigh-in that is lower than your last one plays a celebration sound and shows how much you dropped. Reaching your target weight plays the fanfare.

## What's new in v8.6

- **Floating + button removed** from the Food tab.
- **Goal projection** (Dashboard): status (Ahead, On track, Behind, Steady pace and so on), kg to go, your pace from the last 4 weeks of AM weights, the date you reach your target at that pace, this week's aim in kg, and a chart with your weigh-ins, your pace, the 0.5 to 1.0% a week band and the pace needed for your target date. It also compares the intake you logged (with your scan BMR and activity level) with what the scale shows, and projects waist and body fat targets from your scans. Estimates only: loss usually slows, and dose changes are not modelled.
- **Profile & goals** (Settings): a summary (week of your journey, weight now, lost so far, BMI, waist-to-height ratio, next visit) and an editor for name, height, start and target weight, program start date, target date, target waist, target body fat, next appointment with a note, a planned dose change, your AM weigh-in day, and notes for your doctor. Each field says where it is used.
- **Planned dose change** feeds the level curve's "if next dose is taken" line. **Weigh-in day** replaces the fixed Tuesday in labels and the weekly scorecard. **Next appointment** shows a countdown chip on the Dashboard. The doctor summary adds a "Goals and notes" section.
- The first-run screen now explains what each field is for and adds an optional target date.

## What's new in v8.5

- **Size predictor has its own sheet.** The shirt button opens a slide-up Size Predictor. Settings now holds only app settings, backups and the doctor summary.
- **Food: log by meal.** Pick Breakfast, Lunch, Dinner or Snack instead of typing a name. Saved meals add a portion multiplier (0.5x, 1x, 1.5x, 2x) and **Save entries as a combo** bundles several entries into one reusable saved meal. A bar shows protein by meal. Daily targets collapse to one line until you tap Edit all.
- **Macro bar fix.** The sticky kcal / P / F / S bar now docks flush under the header with a solid background.
- **Bottom sheets** for editing a food entry, Visbody targets, routines and medications: they slide up, lift above the keyboard and close when you tap outside.
- **Injection site map.** A belly diagram with tappable Left and Right zones shows when each side was last used and outlines the suggested side. The appetite rating now starts at 5.
- **Level curve** adds up every logged dose (120 h half-life) over the last 28 days plus a 7-day projection, marks Now and the next dose, and shows the effect of taking it. It is an estimate.
- **Charts:** a readout line above each chart updates as you slide a finger across it, and charts with fewer than 2 points show a short empty-state message.
- **Recomposition and pace** on the Dashboard: fat share of the weight lost between your last two scans (needs at least 1 kg change), 4-week loss pace against the 0.5 to 1.0% a week reference band, an estimated target date and 5 kg milestones.
- **Backup restore preview** before anything is imported, **CSV export** (weights, scans, injections, intake) in Settings, and **days since last scan** on the Visbody tab.
- **Removed:** PDF/print export from the doctor summary (Share text stays).

## What's new in v8.4

- **One Daily targets card** under Added sugar. Tap **Edit all** to change protein, sugar, fat, and the calorie minimum and maximum in one panel. Every limit is labelled **auto** (calculated from your scan BMR, activity and deficit), **set by you** or **default**, and each auto-capable field has **Reset to auto**. The panel shows when each target was last changed.
- **Undo** instead of confirm: deleting a food entry or day total shows "Undo" for a few seconds.
- **Pinned status bar** (kcal, P, F, S) stays at the top of the Food tab, and a **+** button jumps to the add form when it is off-screen.
- **Sounds:** distinct tones for add, water and undo, plus alert tones for protein target reached and going over a limit (own toggle in Settings). Needs the iPhone ring/silent switch on ring.
- **Motion:** bars animate, numbers count up, tabs fade in, and reaching the protein target pulses the number. All of it respects iPhone Reduce Motion.
- **Swipes:** swipe a food entry left to delete (with undo) or right to save it as a meal. Swipe the Food or Daily page sideways to change the day.
- **Doctor summary** (Settings): weight trend, latest Visbody numbers, injections, 7-day intake and steps vs targets, and the targets themselves. Share as text. (There is no PDF export.)
- **Streak:** a "n-day streak" badge on Today at a glance counts consecutive days with food or water logged.

## What's new in v8.3

- **Today at a glance** on the Dashboard: calories, protein, fat, sugar and water against your limits, plus your 7-day protein average. Tap it to open Food.
- **Saved meals and editable entries.** Tap the star on a food entry to save it as a meal (one-tap chip with its protein). Tap the pencil to edit an entry's name or numbers.
- **Backup reminder** on the Dashboard when you have data and have not exported for 14 days (or ever). Tap Later to hide it for 3 days.
- **Weight chart trend line**: the average of your last three AM weights. Weigh-ins are weekly, so a 7-day window would hold one point; three entries smooths real noise.
- **Editable water and steps goals.** Tap "Goal ... edit" on the Food water card and "Steps goal ... edit" on the Daily tab.
- **Weekly averages vs targets** on the Food summary tab: this week and last week against your current targets.

## What's new in v8.2

- **Size predictor knows where you wear your trousers.** Pick Navel, Below belly or Upper hip for pants and jeans, and the app calibrates and counts down against the matching Visbody measurement (mid waist, low waist or hip). Calibration now accepts large gaps between a scan measurement and the label size.
- **Separate Calories, Fat and Added sugar cards on the Food tab**, each with its own bar. Fat and sugar have a maximum and turn red with an "Over by" message (and a pop-up when an entry pushes you over). Calories have a minimum (your scan BMR) and a maximum, with both marked on the bar.
- **Editable limits.** Edit targets sets protein, sugar max, fat max, calorie minimum and calorie maximum. Leave the fat or calorie maximum blank to follow the suggestion: scan BMR x activity level - daily deficit (fat is 30% of that maximum). It updates with each new scan. Each day keeps the limits it was logged with.

## What's new in v8.1

- **Tabs reset when you leave them.** Coming back to a tab always starts at the top of its first view (Visbody goes back to page 1, Food back to Food Intake Entry, edit modes close). Tapping the tab you are already on scrolls it to the top.
- **Workouts are saved per day.** Editing, adding or removing a routine on the Daily tab changes **that day only**. Past days keep exactly the routines they were logged with. A small *this day only* tag shows when a day has its own list. In **Edit** mode, *Use as default for new days* makes the current list the starting list for future days (days already logged are frozen first, so history never changes), and *Reset this day to default* undoes a day's changes.
- **Protein on the Food tab.** Enter protein per item or in the day total. A progress bar shows grams logged against your daily target. Tap **Edit targets** to change the protein target (default 100 g) and an optional **calorie floor** (leave blank to use the BMR from your latest Visbody scan). Each day keeps the protein target it was logged with, so changing it later does not rewrite earlier days. Protein also appears in the Intake Trend, the weekly scorecard and the Nutrition diagnostic.
- **Jeans in the size predictor.** A new Jeans card (waist in inches, with its own fit allowance and its own calibration box) sits next to Pants / Chinos.
- **Light and dark mode.** Settings, **Appearance**: Dark, Light or Auto (follows the iPhone). The sun/moon button in the header switches quickly. Charts and every screen follow the mode. In light mode a thin dark strip sits behind the iPhone status bar so the clock and battery stay readable.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Name, colours and icons for installing |
| `sw.js` | Offline support (service worker). Version `v10.6.0` |
| `apple-touch-icon-v3.png`, `apple-touch-icon-167-v3.png`, `apple-touch-icon-152-v3.png` | The icon iOS uses for Add to Home Screen (the `-v2` files can be deleted) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `favicon-32.png`, `icon.svg` | Manifest, browser tab and source artwork |

Everything sits in **one flat folder**. There is no `icons/` sub-folder, so upload every file to the root of the repository.

## Host it on GitHub Pages

1. On GitHub, create a new repository (for example `vm-tracker`). **Public** works on every plan. Private repos need a paid plan for Pages.
2. Upload every file in this folder to the root of the repository. Dragging the files into the web uploader is fine.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/vm-tracker/`.

The app uses relative paths throughout, so it works from that sub-folder URL without changes.

## Install on iPhone

1. Open the GitHub Pages URL in **Safari** (the most reliable browser for installing on iOS).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open the app from the new icon. **Enter your data in this installed copy.**

> **Important:** on iOS, Safari and the installed home-screen app keep **separate storage**. Anything you entered while browsing in Safari will not appear in the installed app. If you already have data somewhere, use **Settings → Export Backup** there and **Import Backup** in the installed app.

## First run (empty by default)

The app ships with **no data at all**: no sample scans, no sample weights, no name or goal weights. On first open it shows the onboarding screen (every field optional), then an empty dashboard.

- **Visbody scans:** Visbody tab, **Add a Visbody Scan**. Date plus the five core numbers are required; everything else is optional. Saving a scan on an existing date replaces it. The trash icon next to the date picker deletes the selected scan.
- **AM weights:** Protocol tab, **Fast Log**. The trash icon in the dashboard table deletes an entry.
- **Start over any time:** Settings, **Erase All Data** (asks twice). It clears every record, your profile, preferences and custom medications on that device.

> **Storage is per web address.** Data lives in the browser for the exact URL it was opened at. A brand-new GitHub Pages URL always starts empty. If you open the same URL you tested on before, or you used an older version of this app there, tap **Erase All Data** once first.

## Back up your data

Tap the sliders icon (top right), then **Export Backup**. On iPhone this opens the share sheet, so choose **Save to Files**. Do this regularly: if you delete the app or clear Safari data, the on-device data goes with it. The backup includes scans, AM weights, injections, daily logs (with each day's own workout list), food logs (with their entries and protein), custom medications, size settings, protein and calorie targets, light/dark choice and your profile.

## Updating the app

Edit the files on GitHub and commit. The app checks for a new version each time it opens with a connection and picks it up on the next launch. If you change `sw.js` or the lists inside it, also bump `VERSION` at the top of `sw.js`.

Your data is not affected by updates.

## Offline behaviour

The first launch must be **online** so the app can download Tailwind CSS, Chart.js and Font Awesome (all loaded from CDNs and saved for offline use). After that it opens with no signal.

If you ever want it fully self-contained, download those three libraries into the repo, point the `<script>`/`<link>` tags in `index.html` at the local copies, and remove the CDN entries from `CDN_ASSETS` in `sw.js`. Tailwind in particular should be replaced with a compiled stylesheet for a production setup.

## Notes

- **Visbody PDF upload:** the Upload PDF button reads the text inside the official 5-page Visbody report (composition, posture, circumferences, spine, glute shape) and saves it as a scan for the report's test date. An existing scan on that date is updated, and anything the PDF doesn't contain (shoulder width, 3D link) is kept as it was. Everything happens on the device. The first use needs a connection to download the PDF reader (pdf.js, loaded from cdnjs and cached for offline use). If a required number can't be found, what was read is filled into the **Add a Visbody Scan** form for you to finish. The overall spine score is a graphic in the PDF, so it is calculated as the average of the cervical, thoracic and lumbar scores. Posture values (forward head, rounded shoulders, pelvic shift) are in **cm**, as printed on the report.
- The Virtual Advisor briefings, diagnostics and weekly scorecard are built from your own logged entries. With no data they show a prompt instead of numbers. They are informational only and are not medical advice.
- The default medication checklist and starting circuit are defined in `index.html` as `DEFAULT_MEDS` and `DEFAULT_EXERCISES`. Add your own medications with **+ Custom Med**. On the Daily tab the circuit is editable **per day**: **Edit** renames or removes a routine, **+ Add routine** creates one, and **Reset this day to default** goes back to the default list, all for the selected date only. Use **Use as default for new days** to change the list future days start from.
- **Visbody targets and remarks:** tap any tile on the Visbody tab to set a target, which direction is better, and a short remark. Visceral level (9), muscle (protect lean mass) and your onboarding target weight are the only defaults.
- **Size predictor** (now the Fit Planner: the shirt button on the **Visbody** tab, moved there in v9.0): Asian sizing for T-shirts, shirt collar, pants and jeans from your latest Visbody numbers, with the next size milestone, centimetres to go and an ETA from your recent trend. Pick a fit (Fitted / Regular / Relaxed), and **calibrate** it by typing the pants, jeans and T-shirt size you wear today.
- **Food log:** add each meal or snack as you go (calories, protein, fat, sugar) and the day total builds up, like water. Or switch to **Enter day total** to type the whole day at once. Chips under the form re-add your usual items in one tap.
- **Home-screen icon:** the artwork is `icon.svg`. iOS keeps an old icon until the app is removed, so delete the home-screen app and add it again after an icon change. The icon files carry `-v3` in their names so Safari fetches fresh copies. If you ever change the artwork again, bump the suffix to `-v4` in `index.html`, `sw.js` and the file names.

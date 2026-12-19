# Bladder Diary: Fluid Balance 1.3 is on the App Store
Source: https://fluidbalanceapp.com/blog/fluid-balance-1-3/
Published: 2026-12-09 · App update · By Denis Zinin, developer of Bladder Diary: Fluid Balance.

Version 1.3 is on the App Store. It brings three things you asked for in emails and reviews: marking an urge or a leak that came without a trip to the toilet, counting the night by your own sleep instead of fixed hours, and importing a CSV back into the diary. And six new languages.

## Urges and leaks, separate from voids

Until now an urge or a leak could only be recorded together with a void: the urge as a rating on an output entry, the leak in its note. If you held off an urge or leaked and never went to the toilet, there was nowhere to mark it. Now there is: a mark of its own, without a void.

With an overactive bladder or leaks, what happens between voids matters to the clinician too: a sudden urge you managed to hold off, or a leak when you coughed, laughed or stood up. A diary for [overactive bladder and leaks](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) records both.

Turn it on in Settings: **Urges and leaks without a void**. After that the Output sheet gets a row under the presets, **Without a void**, with **Urge** and **Leak**. It is still two taps: Output, then Urge or Leak. The mark is saved at once, with Undo, like a preset.


In the diary it has its own row with an empty circle and no volume. Tap it to change the time, add a note ("coughing", "on the way home"), switch between Urge and Leak, or delete it.

**Your numbers stay the same.** An urge or a leak is not a void, so it is not in IN / OUT / BALANCE, in voids per day, in night voids or in the time between voids. A day with nothing but such marks is not counted as a day with entries: otherwise the average voids per day would creep down, and an empty cell in Stats would stop meaning "no diary that day".

**Where they turn up.** In the PDF report, a Without a void block on the first page gives the average per day and the total, and each mark sits in the log of all entries at its time. In the CSV they are rows of their own with the type `urge` or `leak`; the columns have not changed, so a spreadsheet built on the old export keeps working.

A leak on the way to the toilet still belongs to that void: rate it **4, Didn't make it**, with the [urge rating from 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). Leak is for the ones with no void after them.

Off by default. Until you turn it on, nothing changes.

## Night, by your sleep schedule

You can now tell the app when your night starts and ends, and it counts night voids by your sleep rather than by the same hours for everyone.

**Why it matters.** The International Continence Society defines the night by sleep, not by the clock: it is a person's main sleep period, from falling asleep to the time they intend to get up.[1] Until now the app counted 22:00 to 07:00 as night for everyone. If you sleep from midnight to eight or go to bed at nine, some of your [night voids](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) landed in the day and some day voids in the night. A reviewer on the App Store asked for this setting, and now it is here.

**How to set it.** Settings has a **Sleep** row: when you usually go to bed, from 18:00 to 02:00, and when you get up, from 04:00 to 12:00, on the hour. Until you change it, the night stays 22:00–07:00, as before.


The window is a counting rule, so it applies to past days too: change it, and night voids are counted again by it across your whole history, in Stats and in the report. The charts in Stats shade the night by it; the PDF prints it — "Night: output between 23:00 and 07:00" — so whoever reads the report knows which night was counted; and the `is_night` column in the CSV follows it.

## Import a CSV

A CSV can now go both ways: besides exporting it, you can load it back into the diary with **Settings → Import CSV**. That makes a real backup possible, if you keep one: export the diary, and bring it back whenever you need to, on the same iPhone or a new one, even without iCloud.

You can also try moving entries over from another app. If its export has the time, the type of entry and the volume, arrange them in a spreadsheet into the columns of our CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` or `output`) and `volume_ml` (in ml) — and the import will read them.


Before anything is saved you see what is in the file: how many new entries, urges and leaks, which days it covers, how many entries are already in the diary and how many lines could not be read. One tap on Import saves it all.

Importing the same file twice adds nothing: an entry already in the diary, with the same minute, type and volume, is skipped. Import is free, like export.

## Six new languages

The app now says hello in six more languages:

- 🇳🇱 **Hallo!** — Dutch
- 🇳🇴 **Hei!** — Norwegian
- 🇩🇰 **Hej!** — Danish
- 🇫🇮 **Moi!** — Finnish
- 🇵🇹 **Olá!** — Portuguese (Portugal)
- 🇹🇷 **Merhaba!** — Turkish


That makes twenty. The App Store page and the PDF report are in each of them too; CSV stays in English, so a file opens the same way everywhere.

Also in 1.3: a number of small fixes.

## Still true

The App Store privacy label is still Data Not Collected: no account, no server, no analytics inside the app, no third-party code. Entries live on your device and, if you turn it on, in your own private iCloud database — the [privacy policy](https://fluidbalanceapp.com/privacy/) has the details. The app still does not diagnose, does not compare your entries to any norm and does not remind you to drink; an urge or a leak is a mark you made, and what it means is a conversation with your clinician. Logging, Today, Stats, widgets, Apple Watch, iCloud, CSV export and import stay free, and Pro is still a one-time purchase rather than a subscription.

## Requirements

iPhone with iOS 18 or later, iPhone Duo included. Apple Watch with watchOS 11 or later. On an iPad it runs as an iPhone app. App Store category: Medical.

Questions or requests: [Support](https://fluidbalanceapp.com/support/) has the answers to the common ones and the address to write to.

## References

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917

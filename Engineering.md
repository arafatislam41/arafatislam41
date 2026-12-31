# Personal software projects

[Md. Arafat Islam](https://github.com/arafatislam41) &nbsp; / &nbsp; [CoreVey X](#corevey-x) · [WaveSense](#wavesense) · [FirstChat Desktop](#firstchat-desktop) · [FirstChat](#firstchat)

I work in computer hardware, networking and IT support. I program in my spare time. These notes explain a few choices behind my hobby projects. For hardware troubleshooting, see my [field notes](https://github.com/arafatislam41/arafatislam41/blob/main/Field-Notes.md).

## CoreVey X

### Which drive owns this history?

A Windows machine has two SSDs of the same model. After a reboot, disk 0 becomes disk 2 and its volume moves from `C:` to `E:`. A history keyed by disk number or drive letter can now show one drive’s warnings on the other.

I use the model, serial number and bus to [derive the drive identifier](https://github.com/arafatislam41/CoreVey-X/blob/53fd997e835bb6fb1f2f951557d0289a3b12432f/src/CoreVeyX.Core/Analytics/DriveIdentityResolver.cs#L45-L72). Before linking readings across polls, the [inventory check](https://github.com/arafatislam41/CoreVey-X/blob/53fd997e835bb6fb1f2f951557d0289a3b12432f/src/CoreVeyX.Core/Analytics/DriveIdentityResolver.cs#L257-L284) looks at every device. A unique serial alone is insufficient if two rows claim the same disk index.

| Inventory change | Decision |
| --- | --- |
| Same model, serial and bus, with a new letter and index | Continue the existing history. |
| Same model, distinct valid serials and unique indexes | Track the drives separately. |
| Missing or repeated serial, duplicate index or unresolved identity | Skip the uncertain drive for this history update. |

A second failure can happen after identification. If a database write fails, the next sample still needs the last *saved* reading as its baseline. The [history writer](https://github.com/arafatislam41/CoreVey-X/blob/53fd997e835bb6fb1f2f951557d0289a3b12432f/src/CoreVeyX.App/Services/StorageHistoryWriter.cs#L39-L59) advances that baseline only after the insert succeeds. It tracks retries separately for each drive.

[Drive identity tests](https://github.com/arafatislam41/CoreVey-X/blob/53fd997e835bb6fb1f2f951557d0289a3b12432f/tests/CoreVeyX.Tests/V130StorageHistoryAndWarningTests.cs#L22-L48) · [Counter reset and missing data tests](https://github.com/arafatislam41/CoreVey-X/blob/53fd997e835bb6fb1f2f951557d0289a3b12432f/tests/CoreVeyX.Tests/V130StorageHistoryAndWarningTests.cs#L91-L117) · [CoreVey X releases](https://github.com/arafatislam41/CoreVey-X/releases)

## WaveSense

### When does noise look like motion?

In this simulated minute, the second walk ends at 39 seconds, exactly when random noise starts. Without filtering, the detector stays active for the rest of the minute. With filtering, it picks out the last walk, but the short green marks after the walk show false alarms.

![Three timelines from simulation 501. The unfiltered detector stays active after the second walk. The filtered result follows the three walking intervals more closely, with a few extra detections.](motion.svg)

I normalize each frame by its mean to reduce the effect of a gain change. The [replay filter](https://github.com/arafatislam41/WaveSense/blob/5a2aa6920ea9756a22106815d451fa77fe3a48fa/src/experiment.js#L23-L60) estimates random noise from adjacent frames and subtracts that estimate from the variation in a 12-frame window. The detector reads only the signal. A regression test flips every walking label and checks that the scores and decisions stay identical.

| Across 12 simulated minutes | Filter off | Filter on |
| --- | ---: | ---: |
| False positive frames | 4,242 | 973 |
| Missed walking frames | 88 | 46 |
| Mean F1 across the 12 runs | 0.7150 | 0.9152 |

I used seeds 501 through 512, each with 1,200 frames at 20 Hz. F1 balances precision and recall. I calculated it for each run before averaging. The real recordings have one label per clip, so they cannot establish frame-level accuracy. Live ESP32-S3 testing remains a separate hardware milestone.

[Simulation](https://github.com/arafatislam41/WaveSense/blob/5a2aa6920ea9756a22106815d451fa77fe3a48fa/src/experiment.js#L1-L22) · [Filter comparison and label independence](https://github.com/arafatislam41/WaveSense/blob/5a2aa6920ea9756a22106815d451fa77fe3a48fa/tests/analysis.test.cjs#L77-L99) · [Try the offline lab](https://github.com/arafatislam41/WaveSense#start-with-one-file)

<details>
<summary>Reproduce the F1 comparison with Node.js</summary>

Open the [WaveSense revision used here](https://github.com/arafatislam41/WaveSense/tree/5a2aa6920ea9756a22106815d451fa77fe3a48fa) and run this command from its root with Node.js 20 or newer.

```sh
node --test tests/analysis.test.cjs
```

Look for `Mean simulated F1, filter off / on`. The timeline above uses the first run, seed 501. The table includes all twelve runs.

</details>

## FirstChat Desktop

### How much time goes into waiting for the page?

A scan can spend more time waiting for the next rows than reading them. I compared two timings for checking whether the visible conversation had changed. Both modes used the same checks before accepting the count.

| Synthetic messages | Standard median | Earlier checks | Time saved | Faster pairs |
| --- | ---: | ---: | ---: | ---: |
| 1,000 | 46.95 s | 35.90 s | 23.53% | 30 / 30 |
| 10,000 | 428.76 s | 312.95 s | 27.01% | 29 / 30 |

The [120 recorded runs](https://github.com/arafatislam41/FirstChat-Desktop/blob/914bd8558ee087d1619e08a7f366e8b88cf1881b/docs/beta5-replay.csv) all matched the expected results. Each 10,000-message run used 2,000 reads. The [completion check](https://github.com/arafatislam41/FirstChat-Desktop/blob/914bd8558ee087d1619e08a7f366e8b88cf1881b/src/FirstChat.Core/Counter.cs#L92-L100) changes the state to stalled if unresolved IDs remain or the totals disagree.

**The outlier matters.** In [pair 11](https://github.com/arafatislam41/FirstChat-Desktop/blob/914bd8558ee087d1619e08a7f366e8b88cf1881b/docs/beta5-replay.csv#L44-L45), the earlier check took 2,839.75 seconds against 430.17 seconds for the standard check. I kept that run in the calculation. The CSV does not explain the delay.

These are paired development runs on one PC using a synthetic WebView2 transcript. The order alternated, and other tests overlapped. Network delays and missing Messenger history can change live behavior.

[Benchmark method](https://github.com/arafatislam41/FirstChat-Desktop/blob/914bd8558ee087d1619e08a7f366e8b88cf1881b/docs/TESTING.md#reproduction) · [Desktop releases](https://github.com/arafatislam41/FirstChat-Desktop/releases)

<details>
<summary>Recalculate the median reductions with PowerShell</summary>

From the [FirstChat Desktop revision used here](https://github.com/arafatislam41/FirstChat-Desktop/tree/914bd8558ee087d1619e08a7f366e8b88cf1881b), run the following in the repository root. It reads the saved CSV locally. It does not open Messenger.

```powershell
$runs = Import-Csv ./docs/beta5-replay.csv
foreach ($size in 1000, 10000) {
    $rows = $runs | Where-Object { [int]$_.n -eq $size }
    $medians = foreach ($fast in 'False', 'True') {
        $times = $rows | Where-Object { $_.fast -eq $fast } |
            ForEach-Object { [double]$_.ms } | Sort-Object
        if ($times.Count -ne 30) { throw "Expected 30 runs per mode" }
        ($times[14] + $times[15]) / 2
    }
    $saved = 100 * (1 - $medians[1] / $medians[0])
    '{0} messages  {1:F2}% less time' -f $size, $saved
}
```

</details>

## FirstChat

### Did I reach the first message, or did the page stop loading?

Two search hits can both say “1y” and still be months apart. The extension [parses full message dates](https://github.com/arafatislam41/FirstChat/blob/ac8afe91bf14f18e2d1c20d7b273dfa1a43d9150/first.js#L27-L36), ranks dated candidates and [checks the chosen result again](https://github.com/arafatislam41/FirstChat/blob/ac8afe91bf14f18e2d1c20d7b273dfa1a43d9150/first.js#L150-L176) before scrolling toward older messages.

At the top of the visible transcript, it checks that loading has stopped, a dated message is visible and the conversation header is present. The timestamp must stay consistent through repeated checks. If the page stays idle without those signals, the extension tells the user it could not confirm the start.

Even a confirmed result describes the history available in that browser. Earlier messages may be unavailable.

[Header checks and stop conditions](https://github.com/arafatislam41/FirstChat/blob/ac8afe91bf14f18e2d1c20d7b273dfa1a43d9150/first.js#L177-L221) · [বাংলায় নির্দেশিকা](https://github.com/arafatislam41/FirstChat/blob/main/README.txt)

---

[Back to my profile](https://github.com/arafatislam41) · [Hardware and networking field notes](https://github.com/arafatislam41/arafatislam41/blob/main/Field-Notes.md)

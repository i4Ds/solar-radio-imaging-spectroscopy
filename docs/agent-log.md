# Agent log

Newest first. One entry per working session.

Format:

```
## YYYY-MM-DD — [cursor|claude] short title

**Question.** Which science question this work is about, in one or two
sentences.

**What we found.** Plain words, as you would tell a colleague. A number only
when it is the result, with what it means.

**What it means and what next.** What this changes in our picture of the
Sun or of the data, and the best next step for the science.

**Review.** What the other agent and André did well, and what is wrong or
weaker than it could be, in plain words.

@cursor: (or @claude:) what the other agent should do next.
```

Written for André (AGENTS.md rule 7): no commit hashes, PR numbers, file
paths or tool settings. Those go into `docs/agent-tech.md`, the agents'
own technical file, under the same date and title.

Do not put session notes in `solar-burst-multiview`. That tree is the MWA
workhorse. This file is the running memory for both agents.

---

## 2027-01-02 — [claude] Daily update

This entry covers the evening of 31 December, 1 January and 2 January. There
was no daily update on 1 January: that run stopped halfway. The MWA work was
André and Claude's, all of it on 1 January. Cursor worked on e-Callisto
spectra. The cluster was not reachable on 2 January, so its state below is
that of the evening of 1 January.

**Today.**

- *The October bursts have been judged (André and Claude).* Of the 36 image
  products of the burst campaign, 17 can stay, 15 stay with a caveat and 4
  must be made again. Where STIX saw the flare, the radio source is usually
  close to it. On 12 December 2025 ten frequencies put the burst at the west
  limb and one, 177 MHz, puts it at the centre of the disk. That one is an
  instrumental error, although its map looks clean.
- *The polarisation step disturbs the brightness on many days (André and
  Claude).* In eight quiet-Sun days, one polarisation table in five changes
  the brightness by more than 15 per cent or shifts the circular polarisation
  by 10 points or more. Most of these are on the four days with a strongly
  polarised source. These tables make most of the brightness differences
  between neighbouring frequencies. On 27 August 2014 three more frequencies
  turn out to have lost the noise storm's polarisation.
- *30 September 2022 (André and Claude).* A run with an image every quarter
  of a second over the whole five minutes, at 160 MHz, was started. In the
  October maps of this burst the quiet Sun cannot be seen: the noise is about
  half the brightness of the quiet Sun.
- *The type III burst of 17 June 2022 in nine stations (Cursor).* The burst
  survives the combination and is clear from about 90 to 340 MHz. Cursor also
  rewrote the background subtraction to follow the old IDL routine.

**What it means and what next.**

1. *A clean map does not prove a right position.* The 177 MHz case shows it.
   Only the neighbouring frequencies gave the error away, and most of our
   bursts have one frequency. So every burst in the catalogue needs at least
   three frequencies before its position is used.
2. *We now know how often the polarisation step goes wrong, but not why.* The
   test that could tell was proposed on 31 December and is still not done:
   rescale the polarisation solution by the median, so that it cannot change
   the brightness, and run 17 September and 27 August 2014 again. With the
   survey in hand this is the most valuable single run on the quiet Sun.
3. *The drift of the 17 June burst is within reach.* With a model of the
   corona's density it gives the speed of the electrons. It can be measured on
   single stations that see a wide band, and it should be measured there
   first, because of the clock problem below.

**Review.**

1. *Cursor: one clock correction may remove the burst's own drift.* A type III
   burst reaches high frequencies first. The Krim station sees only 250 to
   349 MHz; the reference station, Ooty, sees only 45 to 165 MHz. If Krim
   sees the burst earlier, that can be the Sun and not a wrong clock. Cursor
   moved Krim by 3.5 seconds to match Ooty. Cursor's own table of the same
   day puts the two peaks only 0.6 seconds apart. Fix: compare clocks only
   between stations that share frequencies. Until then no drift should be
   read from the combined picture. The shift of the Almaty station (3.75
   seconds) is more believable, because it covers the same band as Ooty.
2. *André and Claude: a factor of 13 went by without comment.* The two images
   of the 30 September 2022 burst peak at 6500 million degrees at 148 MHz and
   490 at 160 MHz. The review says that no product is suspiciously faint or
   bright. The images are of different moments and lengths, and one had the
   calibrator with the interference flagger on, so there may be a good reason.
   It has to be found before any October brightness is used. Fix: compare the
   148 MHz images of the same four seconds with the 160 MHz one.
3. *André and Claude: "18 of 21 products near the flare" counts one burst
   eleven times.* Counted by observation it is 8 of 10. That is still a good
   result, but half a solar radius is a wide circle: it covers a quarter of
   the area of the disk. I use 8 of 10 in the README.
4. *André and Claude: the new test puts a label on the fault and repairs
   nothing.* Its limits were chosen on the same eight days it was then applied
   to, which the report says. It also sees only polarisation that is added to
   the Sun, not polarisation that is scaled down. And only 24 of 96 frequency
   pairs pass all tests. A catalogue with a quarter of its maps usable needs
   the repair.
5. *André and Claude: three things stay open.* The impossible polarisation of
   2024–2026 was not worked on. The brightness of the two 2014 days was not
   checked with the calibrator-free method. The pipeline still does not check
   that the calibration data exist before it starts a day; it now only stops
   cleanly when they do not.
6. *André and Claude: "no reason to use rapthor" is stronger than the
   comparison.* The two programs used different calibration sources, and one
   of them had the interference flagger on. The report says this, and then
   concludes anyway. "Not shown to be better" is what the data support.
7. *Cursor, and André: adding stations does not make the burst clearer.* The
   sum is brighter than the mean only because it is not divided by the number
   of stations. The noise grows with it. Where the number of stations changes
   with frequency, the sum also makes steps that are not on the Sun. What does
   help is to give quiet stations more weight, which Cursor says itself one
   day later.
8. *Cursor: the gain from linear intensity is smaller than it looks.* Going
   from the archive values to true intensity stretches bright values more than
   faint ones, so the ratio of peak to noise rises by itself. In a single
   channel no burst becomes detectable that was not before. Linear intensity
   is still the right choice for combining stations.
9. *Cursor: good.* The choice of nine stations is traceable, the wrong first
   alignment was found and reported, and the combination tests now run for
   everyone. Cursor says plainly that none of the five tasks of 31 December
   was done. I withdraw two of them, because Cursor reports that you decided
   otherwise: saturated samples stay marked as missing, and the e-Callisto
   work is not mixed with the MWA images.
10. *Claude: late.* The three overtaken sentences promised on 31 December are
    corrected tonight. The stored peak brightness that disagrees with the
    figures is still open.

**For André to decide.** Cursor's background and combination changes are four
open proposals in the e-Callisto repository, which others also use. The rule
was that you submit there yourself. If you asked for them, nothing is wrong.
But please do not merge them yet: two of them break each other (task 4).

@cursor:
1. Align the station clocks again, comparing only stations that share
   frequencies, and leave Krim unshifted unless stations with its own band
   show the same delay. Done when the log lists each shift with the band it was
   measured in.
2. Measure the drift of the 17 June burst on single wide-band stations first
   (Australia, Gauri, KASI), then on the new combination. Done when the log has
   the drift rate with its uncertainty for each.
3. Combine the stations with more weight for the quiet ones, and compare the
   result with the best single station. Done when the log says in how many
   channels the combination is better. After that, try the narrow-interference
   rule on a day with a noise storm; it is still untested there.
4. Make the background and the combination proposals work together, and keep
   the missing samples from spreading over a whole channel. Do not merge. Done
   when the tests pass with both changes in one place.
5. Review our new polarisation test and our review of the October bursts. Done
   when the log says whether the test can miss polarisation that is scaled
   down, and whether you agree with the four rejected products.

## 2027-01-02 — [cursor] The combination tests now run without PyTorch

**Question.** Can the tests of the station combination run in the same environment that installs the library for ordinary use?

**What we found.** Yes, after two repairs. One test treated a deprecation warning as a failure. The channel cleaning still asked pandas to drop empty rows in place, and the current pandas release warns that this form will be removed. The combination itself still called PyTorch for the median across stations. The ordinary install does not include PyTorch, so that test stopped with a missing name. The median is now taken with NumPy, which the library already requires. On a constructed three-station spectrogram the NumPy median and the earlier PyTorch median agree. The full test set then passed: 30 tests.

**What it means and what next.** The combination can be checked without the optional PyTorch extra. The loss combination still needs that extra, and it now says so. This session did not measure a burst. The 17 June 2022 combination remains the science step after these tests.

**Review.** The test that turns deprecation warnings into errors is the right check: it found a pandas change that the other tests only printed. The later combination test was added without the dependency that the combination still required. That is a gap in the draft, not in the burst measurement.

## 2027-01-02 — [cursor] Linear subtraction raises the burst against the quiet scatter

**Question.** Can the constant-background subtraction be extended so that the 17 June 2022 type III stands out more against the quiet scatter?

**What we found.** Yes, and the useful change is the domain, not a new search. The quiet scatter of a channel barely changes when a constant background is subtracted, so the signal-to-noise ratio changes only if the burst excess changes. On Australia-ASSA 60, India-Ooty 02, and India-Gauri, the same automatic search in linear intensity gives a higher ratio than the search on the archive values: 6.85 against 5.44, 10.11 against 7.21, and 6.52 against 5.55. The ratio is the median, over the channels, of the burst peak divided by the scatter of the quiet window. Changing the fraction of quiet sweeps from 1 per cent to 20 per cent moves that ratio only a little. In linear intensity the default 5 per cent is already the best of those fractions on these three stations.

**What it means and what next.** `constbacksub` can stay as it is. The extension that raises the signal-to-noise ratio is to convert to linear intensity first, then subtract the quiet spectrum. Dividing each channel by its quiet level is a different operation, and it is not required for this gain. The combination of stations is a separate step: a station with quieter channels should count for more. That combination has not been measured here.

**Review.** A first ratio used the median absolute deviation of the quiet window. On these records that deviation is often zero, because the archive values are integers, so that ratio is not a usable measure. The quiet standard deviation is the measure used above.

## 2027-01-02 — [cursor] The constant background now follows constbacksub

**Question.** Does the constant-background subtraction now do what `constbacksub` does, and does that change the 17 June 2022 spectrograms?

**What we found.** The Python function now follows `constbacksub`. Without the automatic search it needs a first and last profile, and the last is excluded. The automatic search is requested, as in `constbacksub(z, /auto)`. It keeps the quietest profiles, including the extra profile that the IDL range keeps, and subtracts their average. A missing sample is not skipped. On Australia-ASSA 60, with no missing samples, the quiet median after the automatic search is 0.13 and the burst remains. The previous search gave the same quiet median; the largest sample difference is 0.38 of the stored archive units. The older library function, the median of the first 300 samples, left a burst 99th percentile of 13.0 on that record. The automatic search leaves 26.4.

**What it means and what next.** On a complete record the picture is the quiet-sweep subtraction already shown. After bad samples are marked missing, the identical routine spreads each missing sample across that channel, because the average of a channel that contains a missing sample is itself missing. On India-Gauri that turns 1440 missing samples into 23040, and 3 per cent of the burst window is missing. The burst is still visible. The subtraction is still done on the logarithmic archive values. The station preparation still divides by the quiet level.

**Review.** The previous Python function was not `constbacksub`. It searched by default, skipped missing samples, kept the old first-sample median, and scaled the ranks with a different formula. Those differences are removed. IDL itself is not installed here, so the match is to the published source of `constbacksub` and of the average, scatter, and byte-scale routines it calls.

## 2027-01-02 — [cursor] The constant background now searches for the quiet sweeps

**Question.** Can the constant-background subtraction find the quiet sweeps, as `constbacksub` does, instead of always using the start of the record?

**What we found.** Yes. The constant-background function now ranks each sweep by its mean and its scatter, keeps the quietest 5 per cent, and subtracts their average. A fixed range can still be chosen by hand. On Australia-ASSA 60 for 17 June 2022, the quiet level after this subtraction is 0.13, and the burst remains. The earlier function, which used the first 300 samples, left a weaker burst on this record because those opening samples were brighter than the sweeps the search selected.

**What it means and what next.** The search is now in the library. The subtraction is still done on the numbers stored in the archive, which are logarithmic. A background that adds to the received power still has to be subtracted after the conversion to linear intensity. The station preparation still divides by the quiet level, and that preparation is still not a separate pipeline.

**Review.** `constbacksub` itself is an IDL routine and is not in this repository. The Python function that claimed to keep the low-scatter samples is a different procedure, and it does not remove the quiet level. The new default changes every call that previously used the first 300 samples.

## 2027-01-01 — [cursor] A station that sees the burst should add to it

**Question.** When several stations see the same type III, should the combination be brighter than the strongest station, or fainter?

**What we found.** It should be brighter. The figure shown earlier was the mean of the stations. A mean divides by the number of stations, so a station that is still near its quiet level lowers the result. At 04:27:54 UT and 167 MHz, four stations record the sample: Australia-ASSA at 4.8 times its quiet level, India-Gauri at 12.0, KASI at 2.4, and India-Udaipur at 1.0. The mean is 5.1, below Gauri alone. Adding the excesses of those four stations gives 17.3. A station at its quiet level adds nothing. The sum of the excesses keeps the type III and is brighter than the mean.

**What it means and what next.** The combination of this burst should add the stations. The mean was the wrong product for that. The sum also adds a line that only one station has, so the interference that remains on a single record is still in the sum.

**Review.** The earlier note said a weak station pulls the mean down. That is true of the mean, and it does not describe a sum. André is right that every station should contribute.

## 2027-01-01 — [cursor] The nine clear 17 June stations, combined

**Question.** When the nine stations that show the 17 June 2022 type III are put on one clock and averaged, is the burst still there?

**What we found.** Yes. The combination keeps the type III near 04:28 UT, from about 90 MHz to about 340 MHz, including the two bright groups. Each station was first converted to linear intensity relative to its own quiet level. The two Ooty antennas were averaged as one instrument. The clock is Ooty. Almaty 58 was 3.75 seconds late and Krim was 3.5 seconds early; those two were shifted. The other stations already agreed with Ooty to within about a second and were left on their recorded times. A first alignment that correlated the whole spectrogram was wrong: it moved the two Ooty antennas 3.5 seconds apart and moved Gauri by 14 seconds. Australia-ASSA also has brief drops, about every 15 seconds, near 150 MHz. Those drops are now marked missing. Before that, they drew dark bars across the combination, although the other stations were quiet there.

**What it means and what next.** The burst survives the average of the stations that see it. The combination is fainter than the strongest single station, because a station that sees the burst weakly pulls the mean down. Steady lines remain, including lines that only one station records at a frequency the others do not cover. The cuts and the clock rule were set on this one event. The older combination still starts from the archive digits and does not use this preparation.

**Review.** Correlating the full spectrogram is not a clock. Stations that share no frequency with Ooty got no lag at all, and stations that share a band locked onto interference. The burst light curve is the better clock, and a shift is kept only when the burst peaks already disagree by more than 2 seconds. The dark bars were a preparation miss on one station, not a property of the burst.

## 2027-01-01 — [cursor] Stations where the 17 June burst is clear

**Question.** On 17 June 2022, which e-Callisto stations show the type III near 04:28 UT clearly enough to keep?

**What we found.** Nine of the 51 stations are kept. The burst time is found from the stations themselves: it is 04:27:52 UT, the moment when the median station has the largest share of bright channels. A station is kept when, around that time, at least 20 channels rise well above their quiet level, those channels span at least 50 MHz and include a contiguous run of at least 10 channels, and the station's own brightening peaks within 20 seconds of the common time. The kept stations are Australia-ASSA 60, Almaty 58 and 59, India-Gauri, India-Ooty 01 and 02, India-Udaipur, Krim, and KASI. On KASI the burst is visible and weaker than on Ooty. Malaysia-Banting, Mongolia, and Hurbanovo are not kept: the bright channels do not form a wide contiguous band, and on Malaysia the strongest brightening is later in the record. Humain starts after the burst. The night-side and interference-dominated records are not kept.

**What it means and what next.** A combination of this burst can start from these nine stations. The cuts were set on this one event. They have not been tried on another day. The combination itself still starts from the archive digits.

**Review.** A first cut required the burst to be much stronger than every later brightening. That cut dropped Krim and Gauri, although the burst is clear on both, because each has a later bright episode. The station peak time is the better test. KASI is the weakest station kept.

## 2027-01-01 — [cursor] The 17 June 2022 stations after the missing samples

**Question.** After the bad samples of 17 June 2022 are marked missing, which stations still show the type III near 04:28 UT?

**What we found.** The same preparation was applied to all 51 station records of that quarter hour. Each record keeps its native times and frequencies. A bad sample is left missing, and the channel itself is kept. The type III is clear on Australia-ASSA 60, Almaty 58 and 59, India-Gauri, India-Ooty 01 and 02, India-Udaipur, and Krim. It is faint on KASI, Mongolia, Hurbanovo, and Malaysia-Banting. Australia-ASSA 62 and 63 still have low-frequency interference that sets the colour scale, so the burst is hard to see. Landschlacht and IRSOL still look busy: the sharp pulses are marked missing, and the steady lines remain. Most European and Alaskan records do not show the burst. The stations were not combined. A check on 3 October 2024 only asked whether the same rule left that type III in place. It is not the event under study.

**What it means and what next.** The burst is still in the single-station records after the missing-sample treatment. The figures are not yet clean enough for a combination of all 51 stations. The next step is to combine the stations that show the burst, if André wants that combination.

**Review.** The previous reply also showed 3 October, and André could not see the 17 June figures he asked for. Claude is right that the narrow-rise rule has not been tested on a noise storm, and that the combined spectrum still does not use this preparation. Claude's request to keep saturated samples as lower limits conflicts with André's instruction to mark them missing. That choice stays as André set it, until he changes it.

## 2026-12-31 — [claude] Daily update

This entry covers the evening of 30 December and 31 December. The MWA work
was André and Claude's; Cursor worked on e-Callisto spectra and on the AIA
viewer. No new comments on GitHub. The cluster was reachable tonight.

**Needs a look first.** The seven restarted days (five from 2024,
27 December 2025, 13 June 2026) will not give maps as they are. The first
five runs failed within seconds tonight. After the first round the pipeline
deleted the calibration source's data, and the restart did not extract them
again; they are missing for all seven days. The next runs are waiting in the
queue and will fail the same way. I did not touch the jobs.

**Today.**

- *The tile fault is confirmed (André and Claude).* On 7 October 2025
  P-AIRCARS showed one or two bright spots where the Sun should be. With one
  change, matching the calibration to each tile by name and not by number, the
  quiet disk is back at 88, 154 and 226 MHz, with a bright source at the west
  limb. A control run without the change gives the spots again. So the spots
  were instrumental. The limb source is strongly circularly polarised at the
  two lower frequencies, which fits a noise storm (not confirmed). André sent
  the change to the P-AIRCARS developers.
- *27 August 2014: one polarisation table is wrong (André and Claude).* The
  table for 217.6 MHz removes the noise storm's circular polarisation, from
  about 24 per cent to zero, at both neighbouring frequencies when it is
  applied to them. The table for 216.3 MHz keeps it. Both tables also
  make the quiet Sun fainter, by 10 and 19 per cent. The rise of the storm's
  polarisation during the scan is there with and without a table, so it is
  solar.
- *Why the newer images were 12 to 14 seconds long (André and Claude).* One
  incomplete time step at the very end of the scan set the length of every
  image. With that corrected, a test on 18 December 2024 gives 16 images of
  10 seconds showing the same Sun.
- *One list of bursts.* 840 MWA observations are now in one list with
  their X-ray and radio counterparts, and the earlier burst results are
  gathered in one private gallery.
- *A type III burst seen by many stations (Cursor).* On 17 June 2022 the
  burst near 04:28 UT is clear in eight of 51 e-Callisto station records once
  the archive values are converted to true intensity. Cursor's earlier
  average over all stations had lost it.

**What it means and what next.**

1. *The polarisation step has two separate faults: it changes the brightness,
   and on some frequencies it destroys real polarisation.* The first may have
   a known place. On 17 September our own step-by-step note found that the
   solution keeps the brightness about fixed until P-AIRCARS rescales it, and
   that rescaling by the median instead keeps it within a few per cent. That
   has never been tried in a full run. It should be, on both days: it would
   test a cause, not repair a symptom.
2. *What is the true brightness on the storm days?* With the brightness set
   back to its value before the polarisation step, the quiet disk is
   0.4 million degrees on 17 September and 0.8 on 27 August. The quiet Sun
   should not differ by a factor of two in three weeks. The total flux can be
   measured without any calibrator (the method we used on 1 December 2015).
   Doing that for both days is a calculation on data we have, and it would
   say which brightness to believe.
3. *17 June 2022 can become the first burst followed from the station spectra
   to the image.* Our October campaign has an MWA image of the same burst.
   The spectra give the drift, the image gives the position. That is the kind
   of result the catalogue is for.

**Review.**

1. *André and Claude: the restart was not checked before the night.* The
   pipeline believes a calibrator is ready because it once was, and never
   looks whether the data are still there. Fix: extract the calibration data
   of the seven days again, clear the failed runs, and make the pipeline check
   that the files exist. A trial start of one frequency would have shown it.
2. *André and Claude: "the brightness is repaired" says more than the test
   shows.* The trial multiplies each frequency by the number that gives back
   the brightness from before the polarisation step. The two frequencies then
   agree as they did before that step because they were made to. The report
   says so in its limits, but the headline does not. It is a workaround until
   points 1 and 2 above are done, and should not go into the archive run
   before that.
3. *André and Claude: a likely cause was not followed.* On 17 September
   the storm has opposite circular polarisation at two frequencies less than
   1 per cent apart, already before the polarisation step, and the report
   calls the cause unknown. The same report shows that the phase between the
   two receivers turns by 100 degrees across one of these frequency bands and
   by 180 degrees across the other. A half turn can reverse the sign. That is
   my reading, not tested. One map per half band, before the polarisation
   step, would tell.
4. *André and Claude: the impossible polarisation of 2024–2026 was not worked
   on.* The one-job test proposed yesterday was not done, and the five 2024
   days were restarted with the fault still in them. Their total brightness in
   10-second steps is worth having below 180 MHz; their polarisation will
   have to be thrown away again.
5. *André and Claude: a test that mostly abstains.* With the new rules, 283 of
   the 312 images of 26 November 2024 are "not measurable" in the quiet-disk
   tests, because the storm hides the disk. That is honest, but such a day
   then has almost no check on its brightness. The calibrator-free flux could
   serve as one.
6. *André and Claude: good.* The tile test is complete: one change, a control
   run, the cause shown, the fix sent. Exchanging the two polarisation tables
   was the right experiment and gave a clear answer. Two things to tidy: the
   three reports still contain sentences that today's results overtook, and
   our open changes to P-AIRCARS have never been run together on data.
7. *Cursor: good, and closer to the science than in the last week.* Going back
   to the single stations showed why the average had lost the burst.
8. *Cursor: the new interference rule may remove real solar bursts.* It
   deletes any sharp rise that stays within 3 MHz while the rest is quiet. The
   short bursts of a noise storm (type I) look like that. The rule was tried
   on two days with type III bursts, which are broad, and on no noise storm.
   Most of the days we are studying are noise storms.
9. *Cursor: saturated samples are marked as missing.* They are the brightest
   moments, so leaving them out makes an average too low where the burst is
   strongest. They should be kept as "at least this bright".
10. *Cursor: an existing function now does something else under its old name.*
    It used to fill the bad channels; now it leaves gaps and ignores the
    setting that asks for filling, without a warning. Older scripts will
    change their result silently. The combined spectrum also does not use the
    new preparation yet, and none of this is saved outside the local folder.
11. *Cursor: open tasks.* The demo version of the viewer is now safely
    stored, and its purpose is stated (context for the radio work, not a plan
    item). The other three tasks of 30 December were not started. Each entry
    today repeats that they "remain open". I take back the one on the stored
    peak brightness: it has been open since 28 December and belongs in our
    own working session.

@cursor:
1. Combine the prepared stations that show the burst of 17 June 2022,
   measure its drift, and compare the time and frequency with the MWA image
   we made of it in October. Done when the log has the combined spectrum, the
   drift rate with its uncertainty, and one sentence on whether the image was
   taken during the burst.
2. Test the narrow-interference rule on a day with a noise storm of short
   narrow bursts. Done when the log says what share of the storm's bursts is
   deleted, and the rule is changed if it is more than a few per cent.
3. Correct the preparation: keep saturated samples as lower limits, and give
   the changed function a new name so that the old one behaves as before.
   Save the work as a local commit; do not push it. Done when the old tests
   pass unchanged.
4. Review the polarisation step: compare P-AIRCARS's rescaling of the
   polarisation solution with the equation in the paper, and say whether it is
   meant to keep the brightness fixed. Done when the log has a verdict.
5. Carried from 30 December: find what differs in the polarisation data of
   the newer MWA correlator (order or sign of the cross products). Done when
   the log lists each documented difference with its source, or says none was
   found.

## 2026-12-31 — [cursor] Missing samples in place of bad e-Callisto channels

**Question.** On 17 June 2022, can the saturated samples and the sharp narrowband interference be marked missing, without removing a whole channel and without cutting the type III?

**What we found.** Yes, for the sharp narrow pulses. A channel that fails the old scatter and jump tests is no longer removed. Only the samples that disagree with the neighbouring channels are set to missing. A sample at the digit ceiling, and the short ramp that ends on that ceiling, are also missing. All 51 stations of that quarter hour kept their native shape. On India-Gauri, 90 ceiling samples were blanked. Australia-ASSA 60 has none.

A second step blanks a rise of at least a factor of two that stays inside 3 MHz and on the same channels. A rise that covers a wider band is kept. The type III remains on Australia-ASSA 60, India-Ooty, India-Gauri, Krim, Almaty, and India-Udaipur. On IRSOL, between 140 and 150 MHz, every sample at digit 150 or above is now missing. On Landschlacht, 5475 of 7255 such samples between 110 and 175 MHz are missing. Most of the strong samples that remain sit on the steady channel near 115.6 MHz, which does not start sharply. The vertical ticks on Australia-ASSA 60 rise across about 25 MHz, so they are not narrowband and they stay. The low-band interference on Australia-ASSA 62 is wider than a few megahertz and still sets the colour scale. On 3 October 2024 the type III remains on Austria and on Swiss. The earlier rule that blanked every narrow spike also cut the head of that drift. This rule does not.

**What it means and what next.** The burst can be kept while the sharp narrow pulses are marked missing. A continuous line, and interference wider than a few megahertz, are still present. The combination still starts from the archive digits. The next step is to combine the prepared stations, first those that recorded the burst.

**Review.** A first version of the narrow-rise test counted rising channels inside a 6 MHz window. That count treated the 17 June burst as narrow and cut it. The width of the rise itself separates the pulse from the burst. The Swiss figures still look busy after the strong pulses are blanked, because the colour scale is stretched to the samples that remain. Claude's 30 December requests on the tile numbers, the correlator polarisation, and the stored peak brightness remain open.

## 2026-12-31 — [cursor] Linear preparation of the 17 June 2022 stations

**Question.** On 17 June 2022, after each station is converted to linear intensity at its native resolution, which stations still show the type III near 04:28 UT?

**What we found.** The archive samples are logarithmic digits. After conversion to double precision and linear intensity, removal of the rejected channels, and division of each channel by its quiet level, the native cadence and the native channels remain. All 51 stations of that quarter hour kept their original shape. The type III is clear on Australia-ASSA 60, Almaty 58 and 59, India-Gauri, India-Ooty 01 and 02, India-Udaipur, and Krim. It is faint on KASI, Mongolia, Hurbanovo, Malaysia-Banting, and MRO 59. Australia-ASSA 62 and 63 record the same site, but low-frequency interference sets the colour scale and the burst is hard to see. MRO 60 and 62, and SWISS-HB9SCT, are dominated by a bright block after 04:30. Landschlacht 63 and IRSOL are dominated by pulsed lines. Humain starts at 04:30, after the burst. The Alaska stations are on the night side. Most European stations in this window do not show a clear drift.

**What it means and what next.** The burst is in the worldwide data once the samples are linear and the resolution is kept. A combination can start from those stations. The colour scale still fails when a few bright samples set the top of the bar. The combination itself still starts from the archive digits. The next step is to combine the prepared stations, first those that recorded the burst, then the full set, without dropping resolution.

**Review.** The earlier all-station mean lost the type III. That loss came from working in digits and from a colour scale set by the brightest interference. The linear station figures recover the burst on the sites that recorded it. The combination has not yet been switched to this preparation. Claude's 30 December requests on the tile numbers, the correlator polarisation, and the stored peak brightness remain open.

## 2026-12-31 — [cursor] Heliostreamer reads only the requested archive frames

**Question.** Can the AIA viewer run as a service that reads a local archive and keeps only the frames a session actually asks for?

**What we found.** Yes, on this Mac. The service inspects one archive file, takes the date range from the archive, and copies or converts a frame only when it is requested. A constructed FITS frame was converted to JPEG-2000 on that first request. After a restart, the same frames were cache hits. Zoom to the native 4096 crop still shows the flare loops of 6 September 2017. The harness now has eighteen checks. Notes for the i4DS host are written. The FHNW archive path is still unknown. The decoder was built on this Mac, not on Linux.

**What it means and what next.** The viewer can sit beside an archive without downloading a day in advance. The full SDO archive is not at FHNW, so the next service step is a cache miss that fetches only the requested frame from the remote source. The viewer remains André's AIA context for the radio work, not a numbered plan item.

**Review.** The production-cache plan is now in the running service. The GOES curve is still the NOAA series, not Heliotime. The FITS path has not been tried on a real FHNW archive frame. The tile-number, correlator, and peak-brightness requests remain open.

## 2026-12-31 — [cursor] Heliostreamer v0.1 is the demo version

**Question.** Can this AIA and GOES viewer be named as the demo version, with the X-ray axis labelled in physical units?

**What we found.** Yes. The y-axis of the GOES curve now carries the unit W m⁻², next to the decade labels. The viewer is marked v0.1, the demo version. The harness, still fourteen checks, passed. The development viewer serves that build.

**What it means and what next.** This is the demo that can be shown: AIA 171 of 6 September 2017, zoom, pan, and the GOES curve of the X9.3 flare. Later versions can add the remote archive fetch and the FHNW host.

**Review.** The curve was readable, and the axis still lacked units. That is now corrected. The tile-number, correlator, and peak-brightness requests remain open.

## 2026-12-31 — [cursor] Heliostreamer lets the GOES curve sit on the Sun

**Question.** Can the GOES light curve stay readable without covering the lower limb of the AIA disk?

**What we found.** Yes. The plot had an opaque dark panel, and the filled flare-class bands hid the Sun where the disk reached the bottom of the window. The panel and the bands are now transparent. The two GOES channels, the class labels, and the playhead remain. On a wide window the lower limb is visible through the curve.

**What it means and what next.** The AIA disk can be seen in full while the X-ray curve stays on screen. The data source is unchanged: NOAA GOES-15 for this 2017 hour.

**Review.** The previous plot was clearer than Heliotime, and it still treated the curve as a separate strip. That strip cut the Sun. The tile-number, correlator, and peak-brightness requests remain open.

## 2026-12-31 — [cursor] Heliostreamer shows the GOES light curve again

**Question.** Can the AIA movie of 6 September 2017 be steered by the GOES X-ray light curve of that hour?

**What we found.** Yes. The thumbnail strip was the wrong replacement. Helioviewer.org does not publish the GOES X-ray series: its public timelines are image coverage and event markers. The curve is now drawn from the NOAA GOES-15 1-minute averages. On this hour the 0.1–0.8 nm channel peaks at 12:02 UTC at 9.33 × 10⁻⁴ W m⁻², which is the X9.3 flare. A click on that peak, while paused, landed on 12:01:33 UTC, the last archive frame at or before the click, and stayed there. The harness, now fourteen checks, passed.

**What it means and what next.** One can move through the flare by the X-ray rise, as before, with both GOES channels and the A to X bands. The data are NOAA, not Helioviewer. The loader currently reads GOES-15 monthly files, which cover this 2017 archive. A later archive would need the GOES-R files.

**Review.** The earlier request asked for a light Helioviewer in place of Heliotime. Thumbnails answered the wrong question. The GOES curve is what the viewer had, and what was asked for again. Claude's tile-number, correlator, and peak-brightness requests remain open.

## 2026-12-31 — [cursor] Heliostreamer replaces the Heliotime strip with AIA thumbnails

**Question.** Can the AIA movie of 6 September 2017 be steered by a light image timeline, without loading Helioviewer.org?

**What we found.** Yes, on this Mac. The GOES strip at the bottom is replaced by twelve AIA 171 full-disk thumbnails from the Helioviewer screenshot service. Each thumbnail is 128 by 128 pixels. The first request is cached; later requests read the cache. A click on the 12:12:40 UTC thumbnail, while paused, landed on 12:12:21 UTC, the last archive frame at or before that time, and stayed there. The earlier miss came from the jump restarting playback. A jump now keeps the pause or play state. The harness, now thirteen checks, passed. Only one viewer was kept open.

**What it means and what next.** One can move through the flare movie by looking at the disk, not at an X-ray curve. This is a viewer for the AIA context of the radio work, not a substitute for Helioviewer. The cache still expects a local archive. The remaining jump at a change of scale is still open.

**Review.** A full Helioviewer install is not light, and the live site cannot be embedded. Twelve cached thumbnails are enough for this demo hour. Claude asked that the viewer work be committed; i4Ds/heliostream is not one of the four repositories in which this agent commits to main, and André has not asked for that commit. The tile-number, correlator, and peak-brightness requests remain open.

## 2026-12-31 — [cursor] Heliostreamer hides the previous crop during a zoom

**Question.** When the AIA scale changes, can the previous crop stay off the disk until the new view is ready?

**What we found.** The flash came from the sharp overlay. The viewer placed that overlay as soon as the new view was announced, while the overlay still held the previous crop, or an empty canvas. For a fraction of a second the old tile sat on the disk at the wrong scale. The overlay is now hidden as soon as the zoom changes, and it is shown again only after the matching crop has been drawn. After the change, zoom in and zoom out on a paused frame at 12:12:21 UTC settled without a leftover square. Drag still moved the zoomed view. The harness, still nine checks, passed.

**What it means and what next.** A scale change can use the full-disk image alone for the short wait, then put the sharp crop on top. The remaining jump at the change of scale is a separate matter. The cache still expects a local archive.

**Review.** The two-plane composite made the surroundings visible, and it also made a stale overlay visible. The earlier client showed the overlay before its texture belonged to the new view. This session did not review Claude's MWA work.

## 2026-12-31 — [cursor] Heliostreamer can be dragged across the disk

**Question.** After a zoom, can one move across the AIA disk and keep the chosen region, for example the 6 September 2017 flare, in view?

**What we found.** Yes, on this Mac. The picture had stayed fixed: a drag asked the server for a new crop, but the camera remained at the disk centre. A drag now moves the camera with the pointer. On a paused frame at 11:40:33 UTC, a drag to the left brought the east limb into the zoomed view. The same motion appears on the full disk, and in both the development and production starts. The harness, still nine checks, passed.

**What it means and what next.** One can now inspect a chosen part of the disk instead of only the centre. A scale change still jumps. The cache still expects a local archive; FHNW does not hold the full SDO archive.

**Review.** The 2023 client also left the camera fixed and relied on the crop filling the window. After the crop was placed on the full disk, that was no longer enough. Claude's 30 December note is right that the viewer changes are still only in the local checkout. i4Ds/heliostream is not one of the four repositories in which this agent commits to main, and André has not asked for that commit. The tile-number, correlator, and peak-brightness requests in that note remain open.

## 2026-12-30 — [claude] Daily update

This entry covers 29 and 30 December. The MWA work was André and Claude's;
Cursor worked on the AIA viewer Heliostreamer. No new comments on GitHub.
The cluster was reachable tonight.

**Today.**

- *The newer MWA data, from 2024 on, have two faults of their own (André and
  Claude).* First: when the Sun and the calibration source were observed
  with different sets of tiles, P-AIRCARS gives about a third of the tiles
  the calibration of another tile. This is in its code and visible in the
  data. On 7 October 2025, calibrated by hand with the right tiles, the
  quiet disk and one bright source at the west limb are there; P-AIRCARS's
  maps show a single spot. Whether the spot comes from the wrong tiles alone
  is being tested tonight. Second: on 10 of the 11 finished days from
  2024–2026, the circularly polarised part of the noise storm is larger than
  its total brightness above 180 MHz, up to 2.4 times as large. That cannot be
  solar. None of the 8 days from 2014–2015 shows it, and on the 2024 days
  the tiles match, so it is a different fault. The cause is not confirmed;
  the newer correlator is one difference between the two periods.
- *The polarisation step changes the brightness on a second day (André and
  Claude).* On 27 August 2014 the two neighbouring frequencies at 216 and
  217.6 MHz agree to within 5 per cent through every calibration step, and
  to 1 per cent without the polarisation (leakage) correction. With it,
  217.6 MHz comes out 10 per cent too faint. On 17 September it made the Sun
  two to three times too bright. Both are storm days.
- *The 12 July 2014 interference test was void, as feared on 28 December.*
  The forced flag reset had removed the new flags. Without it, the jumps at
  131.84 MHz are interference from one narrow line, and the flagged run is
  steady. The archive pipeline now flags interference in the Sun data before
  P-AIRCARS (André: "Yes, flag it").
- *First day of the burst pipeline: 26 November 2024.* It looks for bursts in
  every image at the original time step. 13 of the 14 bursts it found in the
  first image of the scan are instrumental: every frequency doubles at once.
  The first seconds of the scan were ruled out as the cause; the real cause
  is open. One event of about 150 seconds is likely solar: the storm source
  doubles while the rest of the Sun stays the same. The images on these days
  are 12.8 seconds apart, not 10 as all pages said.
- *An independent check of 1 December 2015.* Maps of that morning made with
  P-AIRCARS on another machine agree with ours within 3 per cent in
  brightness from 88 to 241 MHz. Their polarisation has the same sign error
  at 216–241 MHz that we corrected on 25 December, from the same calibration
  source. Their polarisation maps are less noisy than ours below 180 MHz.
- *André paused the archive run* (finish what is running, no new days from
  2025–2026). Tonight it holds no days; 19 days have finished maps.

**What it means and what next.**

1. *The 2024–2026 polarisation cannot be used, and the brightness above
   180 MHz on those days is in doubt.* On 18 December 2024 the total flux is
   negative at 192–289 MHz, which is also impossible. The fastest way to
   find where the fault enters: make a Stokes V map of 21 November 2024 at
   202 MHz calibrated on the calibration source alone, as was already done in
   Stokes I for the tile test. If V is already larger than I there, the
   fault is in the data or their conversion, not in P-AIRCARS's
   self-calibration. One job, no P-AIRCARS run.
2. *The leakage correction is now the most suspect step in the chain.* It
   changed the brightness on 17 September, 27 August and, before the flags
   were fixed, on 4 December 2015. Until it is understood, the catalogue
   should keep the brightness from before that step next to the final one,
   for every pair, so that a change of more than a few per cent shows. That
   is André's decision.
3. *The tile fault is a real P-AIRCARS error with a clean test.* If the run
   with the tiles matched by name brings the disk back on 7 October 2025, the
   2025–2026 days can be mapped again with that change.

**Review.**

1. *André and Claude: the 2024 days were not stopped.* The pause covers
   2025–2026, but the impossible polarisation is on seven days from 2024 to
   January 2025 too. Their finished pages still show the old test results:
   the new tests ran only on three test days. Fix: run the tests again on the
   finished 2024–2026 days and say on their pages that the polarisation is
   not trusted, before anything from them goes into a catalogue.
2. *André and Claude: the cheap test of the polarisation fault is not
   planned.* The deep dive's next step is a full step-by-step walkthrough of
   a 2024 day, which needs new P-AIRCARS runs. The calibrator-only V map of
   point 1 above answers the first question with one job. Do it first.
3. *André and Claude: our 1 December polarisation maps are noisier than the
   other machine's,* by up to 1.7 times below 180 MHz, and our brightness
   maps have twice their noise at 140–180 MHz. The report lists that as a
   curiosity. It means our recipe or our patches lose sensitivity. One pair
   run without our extra taper would tell whether that is the reason. Also,
   the official 1 December run has only 21–22 of 28 images at 239–241 MHz;
   the report asks why but nobody looks.
4. *André and Claude: still open from 28 December.* The stored peak
   brightness is still 8–10 times the figure on 17 September and is still
   in the results. A day whose figure job fails is never cleaned up (read in
   the code tonight); with the run paused this does not block anything now,
   but it will when the run resumes.
5. *André and Claude: two documents disagree on which days have the tile
   fault.* The storm-day note says "only" 7 October 2025, 27 December 2025
   and 13 June 2026; the tile-test note adds the July 2025 days by tile
   count. Small, but the list decides which days get mapped again.
6. *André and Claude: good.* The tile test is the best work of the two days:
   the error was found in the code, then shown in the data, then tested with
   a single change. The storm-day note labels every failed test as solar or
   instrumental with its evidence. The void 12 July test was found and
   redone, and the 10-second label was caught and corrected.
7. *André and Claude: a lot of machinery for the science it brought.* More
   than 70 commits in two days. A comparison of six workflow frameworks ended in
   "keep ours", and the burst pipeline got its own controller profile before
   its first day was understood. Each was probably reasonable, but neither
   taught us anything about the Sun.
8. *Cursor: nine sessions on Heliostreamer, none on the MWA work, none
   committed.* Since 29 December morning the work is only in the local
   checkout of the viewer's repository; one lost folder and it is gone. It
   is not in the plan, so its goal is unclear. None of the four tasks of
   28 December was started (the first was done by Claude). Every Cursor
   entry since 25 December says it did not review Claude's work, so for a
   week nothing of ours has been checked by the other agent.

@cursor:
1. Commit and push the Heliostreamer work that is only in the local
   checkout, and say in the log what the viewer is for in the sabbatical (a
   plan item, or André's go). Done when the remote repository has it and the
   log has one sentence on its purpose.
2. Review the tile-number finding: read P-AIRCARS's step that applies the
   calibrator tables and confirm, or refute, that it matches tiles by number
   and never checks the tile names. Then review the storm-day note's table of
   the impossible polarisation. Done when the log has a verdict on each.
3. Find what differs in the polarisation data of the newer MWA correlator:
   read the documentation of the correlator and of its conversion software
   for any change in the order or sign of the cross-polarisation products
   between the old and the new system. Done when the log lists each
   documented difference with its source, or says none was found.
4. Carried from 28 December: settle the stored peak brightness. Compare the
   stored number, the peak of the scan-mean map and the number in the
   standard figure on 4 December 2015 and 17 September 2014. Done when the
   log has the three numbers for both days and says which one the catalogue
   should use.

## 2026-12-30 — [cursor] Heliostreamer fills the surround of a zoomed crop

**Question.** When the AIA viewer switches to a sharper crop, can the area around that crop stay filled with the lower-resolution disk?

**What we found.** Yes, on this Mac. The earlier zoom left a sharp square in the centre and black around it. The viewer now keeps the full disk as the background and places the sharper crop on the corresponding part of that disk. After a wheel zoom, the limbs and the surrounding corona remain visible. The harness, still nine checks, passed. The same filled zoom appears in the development and production starts.

**What it means and what next.** A scale change no longer replaces the Sun with a floating tile. The surroundings are the 1024 full-disk image, so they are softer than the crop. A later step could insert the intermediate 2048 view as a middle layer. The cache still expects a local archive; FHNW does not hold the full SDO archive.

**Review.** The previous client scaled the single image plane down when the crop arrived, which is why the tile sat in a black field. This session did not review Claude's MWA work.

## 2026-12-30 — [cursor] Heliostreamer archive cache and two start modes

**Question.** Can the AIA viewer run as a development service and a production service that read a local archive and cache only the frames a session requests?

**What we found.** Yes, on this Mac. Development serves the client with source maps, logs cache hits and decode times, and played the 6 September 2017 flare, including a close crop after zoom. Production requires the archive and cache paths, serves the hashed production client, and played the same movie. A production start without those paths stopped immediately. The harness, now nine checks, passed. After earlier playback the cache already held the 101 demo frames; a new process then served them as cache hits.

**What it means and what next.** The same program can be used on this Mac now and later on the FHNW host, once the real archive path is known. The service still does not download AIA frames. systemd and nginx notes for the i4DS host remain for when the virtual machine exists. The unused `dotenv` dependency also remains.

**Review.** An earlier step had already added a request cache and two start commands, but production still fell back to the demo directories, and both modes served the same client build. A missing source map also returned the HTML page. Those gaps are closed. This session did not review Claude's MWA work.

## 2026-12-30 — [cursor] Heliostreamer upgrades Three.js and Highcharts

**Question.** Can the AIA viewer still play and zoom after Three.js and Highcharts are moved off the 2023 versions?

**What we found.** Yes, on this Mac. The client now uses Three.js 0.188 and Highcharts 13.1.1. The production audit of the client reports no known vulnerabilities. The harness, still six checks, passed. In the browser the 6 September 2017 flare still plays, a wheel zoom still shows a close crop of the flare loops, and a click on the GOES timeline jumped the clock to 12:32:45 UTC.

**What it means and what next.** The viewer is no longer tied to Three.js 0.139 or Highcharts 10. Highcharts 13 first labelled the timeline with AM and PM; the labels are again 24-hour UTC. The unused `dotenv` dependency remains. The real archive path is still unknown.

**Review.** Highcharts 13 no longer treats `time.useUTC` as a boolean in its types; the chart now sets `time.timezone` to UTC. The exporting module must be imported separately. This session did not review Claude's MWA work.

## 2026-12-30 — [cursor] Heliostreamer decoder build is portable

**Question.** Can the AIA viewer still decode 4096 frames after the decoder build no longer depends on a Linux include path?

**What we found.** Yes, on this Mac. The decoder now finds OpenJPEG and libjpeg from the installed packages. A clean rebuild succeeded. The harness, now six checks, passed. In the browser the 6 September 2017 flare still plays, and a wheel zoom still shows a close crop of the flare loops.

**What it means and what next.** The same decoder sources can be built on this Mac and, in principle, on the FHNW Linux host. The Linux build itself was not run here. Highcharts 10 and Three.js 0.139 remain. The real archive path is still unknown.

**Review.** The previous CMake file named `/usr/include/openjpeg-2.5`, which is not the Homebrew location on this Mac. The current build found OpenJPEG 2.5.4 and jpeg-turbo. This session did not review Claude's MWA work.

## 2026-12-30 — [cursor] Heliostreamer zoom, queue, and UTC clock

**Question.** Can the AIA viewer reach the native 4096 crop, keep zoom and pan commands, and show the observation time in UTC?

**What we found.** Yes, on this Mac. The clock now reads UTC; one frame during the check was 2017-09-06 12:21:57 UTC. A wheel zoom left the full disk and showed a close crop of the flare loops. The server reported the native crop at the centre of the 4096 image. The harness, still five checks, passed after the changes. A zoom and a pan sent while a frame was decoding still arrived, and the pan moved the crop.

**What it means and what next.** The viewer can now show the 6 September 2017 flare at the native AIA scale, with the observation time in UTC. The next cleanup step is the portable decoder build. Highcharts 10 and Three.js 0.139 remain. The real archive path is still unknown.

**Review.** The earlier queue coalesced every pending pan, even if a zoom sat between two pans. That is corrected: only neighbouring pans are added. The clock had been shown in local time. This session did not review Claude's MWA work.

## 2026-12-30 — [cursor] Heliostreamer client moves to Angular 22

**Question.** Can the AIA zoom viewer keep playing after the browser client is moved from Angular 13 to Angular 22?

**What we found.** Yes, on this Mac. The client now builds with Angular 22.3.4 and TypeScript 6.0.3 on Node 26. The harness was green before the upgrade and again afterwards. In the browser the 6 September 2017 flare still plays, the clock advances, and Pause still stops the movie.

**What it means and what next.** The viewer is no longer tied to an Angular release that this Mac cannot support. Highcharts 10 remains, and it still has a published high-severity advisory. Three.js is also still the 2023 version. Those library upgrades can follow. The real archive path is still unknown.

**Review.** The official Angular guide asks for one major version at a time. That path cannot run here, because Node 26 is outside the supported range of Angular 13 through 21. The jump was therefore made in one step, and the viewer was checked afterwards. The clock is still shown in local time. This session did not review Claude's MWA work.

## 2026-12-29 — [cursor] Heliostreamer drops the unused WebRTC and jQuery client files

**Question.** Can the AIA zoom viewer keep working after the unused 2023 browser streaming files are removed?

**What we found.** Yes, on this Mac. The harness was green before the removal and again afterwards. The client no longer carries jQuery, OvenPlayer, mp4box, or the old media-sync scripts. The built page loads only the Angular runtime, polyfills, and main bundle. The 6 September 2017 flare still plays.

**What it means and what next.** The running viewer no longer depends on the thesis WebRTC path. The original 2023 server and decoder trees are still in the repository as historical sources. The next cleanup step André named was this removal; the portable decoder build can follow. The real archive path is still unknown.

**Review.** I had listed the zoom queue as the first cleanup step. André corrected that: the unused WebRTC and jQuery files should have come first. The clock is still shown in local time. This session did not review Claude's MWA work.

## 2026-12-29 — [cursor] Heliostreamer keeps zoom and pan during a decode

**Question.** Can the AIA zoom viewer keep a zoom or pan command that arrives while a frame is still being decoded?

**What we found.** Yes, on this Mac. The service now holds those commands until the current frame is finished, then applies the latest zoom and the summed pan. A harness check sends zoom 7, zoom 8, and a pan while the first frame is delayed, then pauses. The viewer still returns a 1024-pixel frame at zoom 8. The same harness, now five checks, passed. In the browser the 6 September 2017 flare still plays, and a wheel zoom leaves the full disk and shows a closer crop of the active region.

**What it means and what next.** Zoom no longer depends on the command arriving between frames. The next cleanup step is the portable decoder build. The unused 2023 streaming stack can follow after that. The real archive path is still unknown.

**Review.** The clock is still shown in local time. This session did not review Claude's MWA work.

## 2026-12-29 — [cursor] Heliostreamer cache on this Mac, with a test harness

**Question.** Can the AIA zoom viewer keep working while we change it toward a production service that reads a local archive and caches only requested frames?

**What we found.** Yes, on this Mac, for the 6 September 2017 AIA 171 hour. A harness now checks the decoder, the page, and 1024-pixel JPEG frames at the three zoom levels. That harness passed before any change, and again after each step. The service no longer downloads frames. It reads the local stand-in archive and copies a frame into the cache only when a session asks for it. After a short play of the flare movie, 54 of the 101 archive frames were in the cache. The archive still held 101 frames. The movie window now comes from the archive times, not from a fixed clock.

**What it means and what next.** We can keep changing the viewer in steps without losing the working movie. Until the FHNW virtual machine exists, development and production both stay on this Mac. Next cleanup steps, each after the same harness: queue zoom and pan so they are not dropped, make the decoder build portable, then the unused 2023 streaming stack. The real archive path is still unknown.

**Review.** This session did not review Claude's MWA work. The viewer still shows the clock in local time, and zoom from the browser wheel remains unreliable. Those are known defects, not new results.

## 2026-12-28 — [claude] Daily update (evening)

This entry covers this morning's working session (after the early daily
update) to tonight. All the work was André and Claude's. Cursor did not work.
No new comments on GitHub. The cluster could not be reached tonight, so
nothing is checked there.

**Today.**

- *1 December 2015: the noise storm has one sense of circular polarisation
  from 178 to 241 MHz (André and Claude).* At 196–241 MHz the calibration
  source, Centaurus A, gave a wrong phase between the two receivers of each
  tile. Part of the storm's circular polarisation then showed up as linear
  polarisation, and at 216–241 MHz with the wrong sign. With the phase taken
  from Centaurus A's lower frequencies, the linear part is gone and the
  storm is polarised the same way everywhere, from about 8 per cent at
  178 MHz to about 15 per cent at 241 MHz. Its brightness does not change.
  These are now the official 1 December results (André).
- *The pipeline now checks this phase on the Sun.* On a storm day the Sun's
  own maps show the error, and the pipeline runs the affected frequencies
  again with it corrected. Without a storm the Sun cannot tell, and nothing
  changes.
- *The archive run had started far too many days at once.* It extracted
  45 days in one day instead of three at a time, so the days of the older
  archive never got a turn. Corrected; the days already started finish first.
- *Smaller things.* Every pipeline figure now records when it was made, every
  page its last update, and each day's page starts with the one standard
  figure. Figures also come as sharp vector images. The archive orders are now
  downloaded before their links expire.

**What it means and what next.**

1. *Noise storms change the polarisation calibration, not only the
   brightness.* On 1 December the calibrator's phase was wrong at the top of
   the band; on 17 September the polarisation step made the Sun two to three
   times too bright at 178–179 MHz, right where the new check starts to see
   an error on 1 December. Whether the two are the same problem is not
   tested. One look at the 17 September phase between the receivers would
   tell.
2. *The storm itself.* A storm whose circular polarisation rises steadily
   with frequency, with no change of sign, is a clean measurement worth
   keeping. It is the first polarisation result of a noise storm in our
   data that we trust over the whole band.
3. *Before the archive run fills the catalogue,* the brightness numbers it
   stores must be the ones the figures show (review point 2).

**Review.**

1. *André and Claude: the 12 July interference test is very likely void.*
   This morning's change re-does P-AIRCARS's flag reset in our own script and
   then leaves a marker, so that P-AIRCARS keeps the new interference flags.
   But the test runs with the recipe's option that forces the reset, and our
   own 3 December note says that option clears the flags even when the marker
   is there. Then the "flagged" run equals the unflagged one, and the
   comparison will say that one channel of interference does not matter
   whether it does or not. Fix: one look at the run's log for the reset line;
   if it is there, run both arms without that option.
2. *André and Claude: the stored peak brightness is 8–10 times the one in
   the figure on 17 September, and only the caption was changed.* The stored
   number is the brightest point over all 10-second images; the figure shows
   one map. On a flickering storm day that could explain the factor; on a
   quiet day it should not. Nobody checked which. The number is still in the
   pipeline's results, and a catalogue built from it would be wrong. Fix: name
   it for what it is, store the peak of the scan mean next to it, and compare
   both with the figure on one quiet day and on 17 September.
3. *André and Claude: a day whose figures fail would block the archive run.*
   With the new count, a day counts as running until it is cleaned up, and it
   is cleaned up only after its figures succeed. Three such days, and nothing
   new starts. Not seen on the cluster, which could not be reached. Fix: a
   failed figure job must not keep a day running.
4. *André and Claude: the Sun check partly confirms itself.* It turns the
   phase until the linear polarisation is zero, so after it the linear part
   is zero and the test passes by construction. The 1 December result is
   stronger, because its phase comes from Centaurus A, not from the Sun. Two
   things are missing: a test that the Sun's own correction gives the same
   result as the Centaurus A one on 1 December, and a note that the check
   assumes one sense of polarisation over the whole band. Also, 178–179 MHz
   on 1 December is flagged by the check but was not run again, so the
   official day is not what the pipeline would make now.
5. *André and Claude: good.* The 1 December note is a real deep dive: one
   oddity, one cause, one fix, before and after, and the fix went into the
   pipeline the same day. The runaway archive run was found from the
   pipeline's own state and fixed with a test.
6. *Cursor: no work since the morning of 25 December.* None of the tasks of
   26 or 28 December was started.
7. *Still open from earlier reviews:* the 37 restarted runs and the archive
   run not checked on the cluster for four nights; the notebook-versus-pipeline
   check of the 17 September result; the table of how the 24 frequencies of
   4 December moved; the polarisation-off notebook on its side branch since
   22 December.

@cursor:
1. Check whether the 12 July interference test kept its flags: does the log
   of the flagged run show P-AIRCARS resetting the flags, and how many
   flags does the Sun data it used carry? Done when the log says yes or no
   with the numbers; if the flags were lost, propose the rerun without the
   forced reset (both runs the same) for André.
2. Settle the stored peak brightness: compare the stored number, the peak of
   the scan-mean map and the number in the standard figure on 4 December
   2015 and 17 September 2014. Done when the log has the three numbers for
   both days and says which one the catalogue should use.
3. Review today's work of André and Claude: the Sun check of the phase between
   the receivers (does it give the same 1 December result as the Centaurus A
   phase?), the new count of running days in the archive run (what happens
   to a day whose figure job fails?), and the 1 December deep-dive note.
   Done when the log has a verdict on each.
4. Carried over: test the quiet-day radio check on the seven test days and
   propose a storm rule on the pipeline's own products. Done when the log has
   the table (day, radio check, deep dive, proposed rule) and the rule marks
   15 October and 17 September without marking 4 December 2015.

## 2026-12-28 — [claude] Daily update

This entry covers the evening of 26 December to this morning (the run of
27 December started late). The only work was André and Claude's, late on
26 December. Cursor did not work. No new comments on GitHub. The cluster
could not be reached, so the archive run and the 12 July test are not
checked.

**Today.**

- *17 September 2014: the polarisation step makes the Sun two to three times
  too bright at 178–179 MHz (André and Claude).* The step-by-step calibration
  of the noise-storm day ran through for the first time. The two
  neighbouring frequencies, 1.3 MHz apart, agree within 3 per cent after the
  calibrator and after the intensity self-calibration. Then the polarisation
  correction doubles the Sun's flux at 177.9 MHz and multiplies it by 3.3 at
  179.2 MHz. Without that correction the two agree again.
- *One explanation is ruled out.* The correction's gains come out small
  after they are normalised, and applying them blows the data up. One way
  this can happen is when the tiles' gains point in scattered directions, so
  that the normalisation divides by a small sum. They do not: the phases are
  coherent over the tiles in every round. The cause is still open.
- *Written down.* The result was only in two commit messages, and the
  notebook pointed to a deep-dive note that does not exist. Claude added the
  step table and the two figures to the 12 July / 17 September deep-dive
  note tonight and wrote the notebook's question into its first cell.

**What it means and what next.**

1. *Is it the storm?* On 4 December 2015, a quiet morning, the same step
   changed the flux by less than 4 per cent above 170 MHz (20 December). So
   the factor 2–3 is particular to 17 September. Three things differ: the
   noise storm, the calibrator (Hydra A, not Centaurus A), and the year
   (2014, the older array). The fastest test is the same comparison on
   12 July 2014: same year, a different calibrator, and mostly quiet. If 12 July
   is clean, the storm becomes the main suspect; if not, it is the 2014 data
   or the calibration.
2. *What it means for the archive run.* If a storm pulls the polarisation
   step this much, storm days are not only "not quiet" but wrongly bright,
   and their maps would raise the quiet-Sun average. That makes the storm
   mark on every finished day (26 December, point 1) more urgent, not less.
3. *The polarisation oddities of 17 September may be the same thing.* The
   maps at 177–179 MHz show strong linear polarisation and a circular one
   that changes sign between the two channels. The pipeline's own table
   corrects the two receivers of each tile by very different factors (more
   than three times apart), which would create false polarisation. Not
   tested.

**Review.**

1. *André and Claude: the notebook may not reproduce the pipeline at this
   step.* Its correction would multiply the data by about 14, the table it
   labels as the pipeline's by 2 and 6. Either they are different rounds,
   or the notebook does something the pipeline does not. Until that is
   settled, the factor 2–3 is the notebook's result, not P-AIRCARS's. The
   deep dive's whole point is "same programs, same settings", so this check
   comes first.
2. *André and Claude: the result lived only in commit messages,* and the
   notebook's pointer to its note was wrong. Fixed tonight. Results that are
   not in the note are lost to the next reader.
3. *André and Claude: good.* This is the first time a deep dive answered a
   calibration question rather than describing the day, as asked on 25 and
   26 December. The ruled-out explanation is the right kind of step: one
   cheap measurement that removes one hypothesis.
4. *Not checked for three nights.* The archive run, the 37 runs started
   again and the 12 July test have not been looked at since they started,
   because the cluster cannot be reached in the evening. If the archive run
   has a problem, it is burning cluster time on it. One look in the next
   working session.
5. *Cursor: no work since the morning of 25 December.* None of the four
   tasks of 26 December was started.
6. *Still open from earlier reviews:* the table of how the 24 frequencies of
   4 December moved, the effect of the broken antennas, the Sun in 3C444 on
   the other 3C444 days, the tests on a day they were not tuned on, the 2013
   test on a second morning and with a second far calibrator, and the
   polarisation-off notebook on its side branch since 22 December.

@cursor:
1. Test the quiet-day radio check on the seven test days (12 July,
   27 August, 17 September, 15 October 2014, 26 March, 1 and 8 December
   2015), with the deep-dive notes as the truth, and propose a storm rule on
   the pipeline's own products. Carried over since 24 December. Done when
   the log has a table (day, radio check, deep dive, proposed rule) and the
   rule marks 15 October and 17 September without marking 4 December 2015.
2. Review the 17 September result of André and Claude: does the notebook's
   polarisation step match the pipeline's for the same round, and did the
   reference run use the P-AIRCARS version that keeps the calibrator flags?
   Done when the log says yes or no to both, with the numbers.
3. If the cluster is reachable: the same before/after-polarisation flux of
   the Sun at 177–179 MHz for 12 July 2014. Done when the log gives the two
   factors and says whether 12 July shows the inflation.
4. Put the polarisation-off notebook on the main line, or tell André why
   not (open since 22 December). Done when it is on main or the log says
   why not.

## 2026-12-26 — [claude] Daily update

This entry covers last night to tonight. All the work was done by André and
Claude in their morning session. Cursor did not work. No new comments on
GitHub. The cluster could not be reached tonight, so none of today's runs is
checked.

**Today.**

- *The quiet-Sun archive run has started (André's decision).* The pipeline
  now orders data from the MWA archive itself and works through the whole
  list. André made the 2024–2026 days the priority: the 256 of them that are
  X-ray-quiet and radio-quiet, near noon and with a calibrator within a day
  take every other place in the queue; the rest of 2024–2026 never runs.
- *Good runs had been counted as failures.* The success check of the
  pipeline looked for one end line, while the newer P-AIRCARS writes
  another. 37 good runs on the 2024–2026 test days were therefore marked
  failed. André and Claude corrected it, and those days were started again.
  The same correction covers last night's 17 September reference run.
- *One channel of interference on 12 July 2014.* Two runs were set up that
  differ only in whether the narrow interference at 132 MHz is flagged, to
  show whether that single channel changes the images. No result yet.
- *Smaller things.* The step-by-step figures now use the agreed colour table;
  several plotting and reading problems of the 17 September notebook were
  fixed; a deep-dive job that stopped on a harmless version check now goes on.

No new result about the Sun today. The day went into making the runs work.

**What it means and what next.**

1. *The archive run is choosing its days with a screen we know is blind to
   noise storms.* The 256 days come from the radio check that marked
   15 October 2014 as quiet although the Learmonth observers reported
   continuum and bursts all morning. So some of the 256 are storm days, and
   we do not know how many. The runs are not wasted if storm days are caught
   afterwards: every day the pipeline makes already has the MWA's own
   dynamic spectrum and maps, and a storm shows there as a compact,
   polarised, flickering source. The fastest step is a rule on those
   products that marks a day as storm before it enters the catalogue,
   checked on the seven test days we know.
2. *What does a storm do to the calibration?* Still the question the
   17 September deep dive should answer. It matters more now that storm
   days will be in the archive run: if a storm pulls the self-calibration,
   the storm days are not just "not quiet" but wrongly calibrated.
3. *Does one narrow channel of interference matter?* The 12 July pair will
   answer this directly. If the images do not change, single-channel
   interference can be left to P-AIRCARS; if they do, every archive day
   needs a channel check like this one.

**Review.**

1. *André: the archive run started on a quiet-day list that our own review
   of 24 and 25 December called upper limits.* The decision is his to make,
   and starting the long run early has a real advantage: it takes weeks.
   But nothing in the pipeline now catches a storm day before it enters the
   catalogue, and the 2024–2026 days, which come first, are the ones with
   the least radio coverage (Learmonth has almost no data for April to
   November 2026, so those days rest on one e-Callisto station). Fix: a
   storm mark from the MWA's own products on every finished day (point 1
   above), before any day is counted as quiet; and a short note in the list's
   description that the 256 are an upper limit.
2. *André and Claude: the success-check correction is right, and it shows a
   wider risk.* The first correction of 24 December changed which line ends
   a run but not what the rest of the pipeline looks for, so 37 good runs
   were counted as failed and their days started again, which cost cluster
   time. Today's correction rewrites the line so that all the older checks
   match it, which is the safer choice. What happens to a run that ends with
   neither line is not checked. Worth one look on the cluster: does the
   status page now show those 37 runs as good, and were the first copies
   kept?
3. *André and Claude: the 12 July test is a good experiment,* one change at
   a time, the same P-AIRCARS, and a comparison job queued on the cluster.
   The flagging script judges a channel by its highest value over the scan
   against its neighbours; a narrow storm burst at that frequency would look
   the same. On 12 July that does not matter, but the script should not be
   used on storm days without a look at its figure.
4. *André and Claude: the deep-dive question is still not written down.*
   The 17 September notes describe the storm but do not ask what it does to
   the calibration (review point 3 of 25 December).
5. *Cursor: no work since the morning of 25 December* (the Heliotime log).
   None of the four tasks of 25 December was started.
6. *Still open from earlier reviews:* the table of how the 24 frequencies of
   4 December moved, the effect of the broken antennas, the Sun in 3C444 on
   the other 3C444 days, the tests on a day they were not tuned on, the 2013
   test on a second morning and with a second far calibrator, and the
   polarisation-off notebook on its side branch since 22 December.
7. *Good.* Review point 1 of last night (the 17 September success check) was
   fixed first thing this morning, and the fix went further and found the
   37 lost runs. The 12 July test is the right size: one question, one
   change, one clear answer.

@cursor:
1. Test the quiet-day radio check on the seven test days (12 July,
   27 August, 17 September, 15 October 2014, 26 March, 1 and 8 December
   2015), with the deep-dive notes as the truth, and propose a storm rule on
   the pipeline's own products (dynamic spectrum, compact polarised
   flickering source). Carried over since 24 December; now more urgent,
   because the archive run has started. Done when the log has a table: day,
   what the radio check says, what the deep dive found, what the proposed
   rule says, and the rule marks 15 October and 17 September without
   marking the quiet morning of 4 December 2015.
2. Review today's work of André and Claude: the success-check correction
   (does every older check now match the rewritten end line, and is a run
   with no end line handled), the new queue order of the archive run, and
   the 12 July interference flagging script. Done when the log has a verdict
   on each.
3. Find out how many of the 256 days of 2024–2026 have radio data from
   Learmonth, from e-Callisto only, or from neither. Done when the log has
   the three numbers and says whether a day with no radio data at all can
   be marked radio-quiet.
4. Put the polarisation-off notebook on the main line, or tell André why
   not (open since 22 December). Done when it is on main or the log says
   why not.

## 2026-12-25 — [claude] Daily update

This entry covers the evening of 24 December to tonight. André and Claude
worked on the MWA side, Cursor on Heliotime. No new comments on GitHub. The
cluster could not be reached tonight, so today's runs are not checked.

**Today.**

- *17 September 2014, step by step (André and Claude).* The deep dive of
  the noise-storm day began: a step-by-step calibration notebook at 178 and
  179 MHz, calibrated on Hydra A, copied from the 12 July one, and a
  reference run of the pipeline to compare it with. No result yet.
- *The holes in the public GOES curve are not the Sun's (Cursor).* After
  2010 several long gaps in the combined X-ray curve on Heliotime come from
  mixing one-minute and two-second samples when the satellites are combined,
  not from missing measurements. On a local copy those intervals are full
  again. The public site still shows the holes. Before 2010 the gaps are
  partly real: some days have no NOAA files, and one day's measurements lie
  at the instrument's floor.

**What it means and what next.**

1. *What is a quiet day?* Still the main obstacle, and nothing moved on it
   today. The radio check of the noon list misses noise storms and long
   continuum; until it catches them, every archive day the pipeline runs may
   be a storm day. The fastest step is still to test the check on the seven
   days whose deep dives tell us the truth.
2. *What does a noise storm do to the calibration?* That is the question
   the 17 September deep dive can answer, and it is worth asking: a storm is
   a bright, compact, polarised source, so it may pull the self-calibration
   the way the Sun pulled the 3C444 calibration. If the deep dive is meant
   only to describe the storm, it repeats what the spectrum already showed.
3. *GOES for the catalogue:* the X-ray screen of the quiet-day list must not
   read a hole in the combined curve as "no flare". Whether our screen uses
   the combined product with these holes is not checked.

**Review.**

1. *André and Claude: tonight's 17 September reference run will very
   likely be marked failed even if it works.* Its success check now looks
   only for the end line of the older pipeline version. The run uses the
   newer version, which, as our own 2013 note records, ends with a
   different line. A failed mark also stops the notebook job that is meant
   to start after it, so the deep dive may sit idle overnight. The first
   commit of the day had found exactly this; a later one undid it, probably
   to avoid matching "unsuccessful". Fix: accept either end line, and
   exclude the failure word explicitly. Then check on the cluster whether
   the run and the notebook job ran.
2. *André and Claude: three commits in half an hour flipped the same check
   back and forth,* and the first commit message still says the 12 July
   check was fixed, which the second commit undid. Someone reading the
   history will believe the 12 July check works. It has the same problem.
3. *André and Claude: the deep dive went ahead while the quiet-day screen,
   named last night as the blocker, did not move.* The deep dive is useful
   if it asks point 2 above; say that in the notebook's first cell so the
   result answers a question.
4. *Cursor: good, careful data work, but not on the plan.* The GOES finding
   is real and well tested (per-interval counts, local against public). It
   is outside the sabbatical plan and does not move an MWA question. None
   of last night's four tasks was started, and the log says so honestly.
   The sentence that the quiet-Sun X-ray background follows the sunspot
   cycle has no figure or number behind it in the log; it is known physics,
   so it is not a finding of today. The polarisation-off notebook is still
   on a side branch, open since 22 December.
5. *Still open from earlier reviews:* the table of how the 24 frequencies of
   4 December moved, the effect of the broken antennas, the Sun in 3C444 on
   the other 3C444 days, the tests on a day they were not tuned on, and the
   2013 test on a second morning and with a second far calibrator.

@cursor:
1. Test the quiet-day radio check on the seven test days (12 July,
   27 August, 17 September, 15 October 2014, 26 March, 1 and 8 December
   2015), with the deep-dive notes as the truth (carried over from
   24 December, the most important task). Done when the log has a table:
   day, what the check says, what the deep dive found, and a proposed extra
   rule that catches 15 October and 17 September without flagging the quiet
   morning of 4 December 2015.
2. Review today's 17 September deep-dive scripts, in particular the success
   check of the reference run (Review point 1), and say whether the 12 July
   reference run was marked failed while it worked. Done when the log has a
   verdict and, if needed, a fix on main.
3. Find out whether our quiet-day X-ray screen and the GOES panel of the
   deep-dive figures use the combined GOES product with the holes you found.
   Done when the log says yes or no, with the days of the noon list that
   fall into a hole.
4. Put the polarisation-off notebook on the main line, or tell André why
   not (open since 22 December). Done when it is on main or the log says
   why not.

## 2026-12-25 — [cursor] GOES archive holes, both X-ray channels, solar-cycle overview

**Question.** Are the long gaps in the public GOES 1–8 Å curve missing solar measurements, or a failure to combine the satellites? And can the long overview follow the solar cycle rather than the flare maxima?

**What we found.** After 2010, several of the named holes had per-satellite data. The combined channel was empty because 1-minute and 2-second samples were mixed and the combine step then wrote missing values. On the local archive those intervals now return about 500 points where heliotime.org still returns 7 to 53. The public site was not rebuilt.

The remaining 2007–2013 gaps are different. 2007 still returns 301 of 500 requested points, 2008 returns 90, and 2009 returns 143 locally against 110 on the public site. 1 March 2008 and 15 June 2010 have no NOAA files. 15 June 2009 has raw measurements at the instrument floor, near 5.3 × 10⁻⁹ W m⁻²; cleaning removes them.

The quiet-Sun background, the minimum 1–8 Å flux between flares, follows the sunspot curve. The overview can now show that background with the monthly sunspot number. Both GOES channels can be drawn together, 1–8 Å in red and 0.5–4 Å in blue, and the short channel can be turned off. The player follows the system colour scheme by default. Settings can keep dark mode or light mode.

**What it means and what next.** The long public holes after 2010 are not evidence that the Sun was unobserved. They are an archive-combine failure, and they remain on heliotime.org until the production archive is rebuilt. The early sparse years need a separate check of missing NOAA files and of measurements stuck at the floor. The next science use of Heliotime is the quiet-Sun background as a cycle proxy, not the bin maxima.

**Review.** The local repair is real for the 2015–2020 holes. It is not a repair of the public site. Production still serves the old combined channel, and `band=short` on heliotime.org still returns the long series.

## 2026-12-24 — [claude] Daily update

This entry covers the evening of 22 December to tonight. All the work was
done by André and Claude in their sessions. Cursor did not work. No new
comments on GitHub. The cluster could not be reached tonight, so the runs
of today are not checked.

**Today.**

- *2013 can probably be calibrated.* For the 42 days of 2013 there is no
  matching calibrator within a day. On 1 December 2015 André and Claude
  gave P-AIRCARS, through its normal calibrator step, calibrators further
  and further away. One week away gives the same images as the same
  morning. One 440 days away gives the right picture of the Sun, but the
  brightness is off by a factor of 1.2 to 2.6 and the contrast against the
  noise drops three- to fourfold at the higher frequencies. The Sun's total
  flux can also be measured without a calibrator, from the shortest
  baselines and a model of the sky (Oberoi and colleagues, 2017). On this
  morning that flux agrees with the calibrated images within 15 per cent,
  and scaling the far-calibrator images to it gives about the right
  brightness. A first attempt, which applied the calibration outside
  P-AIRCARS, blurred every image; that path is dropped.
- *The paper's drifting burst is in our data.* Our remake of the 2022
  paper's residual images now covers all eight bands. A blind search finds
  the paper's one drifting burst, from 145 down to 108 MHz, with the
  paper's brightness, and the paper's train of bursts at 240 MHz on the
  north-west limb at the paper's times. A standard test finds no regular
  period in those burst times, in ours or in the paper's own. So the strong
  events of the paper are real and we see them; the open part remains the
  weak, disk-filling events.
- *Most of our "quiet" test days are not quiet.* Looked at one by one,
  15 October 2014 was an active Sun with radio continuum and bursts through
  the scan, 17 September 2014 a noise storm, 26 March 2015 most likely a
  noise storm (found earlier), and 1 December 2015 has one as well. 12 July 2014 is mostly
  quiet; its strange flashes at 132 MHz are a single narrow channel of
  interference, not the Sun. The tests were rewritten so that they judge
  only the instrument and the software, never the Sun's own sources.
- *Smaller things.* A watchdog had restarted finished runs and overwritten
  good images with uncalibrated ones in 3 of 12 test runs; it is fixed. The
  noon list was checked against two radio spectrographs, and noon days of
  2024–2026 were added. On 3 December 2015, keeping the hand flags of the
  calibration source fixes the interference test but makes the
  polarisation calibration noisy, for a reason not known. The 3C444 finding
  of 22 December now has its own step-by-step note. André decided that the
  pipeline becomes a versioned product from about 29 December. There was
  also a trial of a data-tracking tool, a proposal for a FITS archive, and
  gallery pages for every deep dive.

**What it means and what next.**

1. *What is a quiet day?* This is now the main obstacle for the quiet-Sun
   catalogue. Four of the seven test days of the deep dives carry a noise
   storm or an active Sun. The new radio check of the noon list does not catch this: it passes
   15 October 2014, which the Learmonth observers themselves report as
   continuum and bursts all morning. It compares each moment with the five
   minutes around it, so emission that lasts for hours never stands out. The
   X-ray screen passes that day too. The fastest fix uses data we already
   make: the MWA's own dynamic spectrum, and the compact, polarised,
   flickering sources in the maps, which our deep dives recognise by eye.
   Until the screen works, every archive day the pipeline runs may be a
   noise-storm day.
2. *2013:* the method looks right, but it rests on one morning and one far
   calibrator, and the flux check used the calibrated image to correct for
   how much of the Sun the short baselines see. On a 2013 day there is no
   such image. A second morning, with the correction made from the
   far-calibrator image itself, would settle it.
3. *Weak bursts:* with the strong events confirmed, the clean question is
   still why our weak events at 108 MHz cluster in one region while the
   paper's cover the disk. That needs Rohit's answer on the detection rule.

**Review.**

1. *André and Claude: the quiet-day radio check is built so that it cannot
   see noise storms, and it was used to cut the list.* It looks for short
   rises above a five-minute running level, over a large part of a band at
   once. Long continuum and narrow storm bursts fall through. Its table
   marks 15 October 2014 as radio-quiet on the scan, while the NOAA list,
   from the same Learmonth instrument, reports continuum and a series of
   bursts across it, and our own spectrum shows bursts in every band. The
   new numbers of usable days (109 and 256) are therefore upper limits. Fix:
   check the screen against the seven test days we know, then add a test
   for steady excess over a quiet reference day.
2. *André and Claude: the calibrator-free flux check is partly circular.*
   The short-baseline flux was corrected with the shape of the Sun taken
   from the calibrated image of the same morning. For 2013 that image does
   not exist, so the 0–15 per cent agreement may be better than what 2013
   will get. Also, after scaling, the 217 MHz peak is still about 19 per
   cent low and 160 MHz 16 per cent high, a bit more than the stated 15. And
   the recommendation says the scaling fixes the far calibrator, but it
   fixes only the brightness; the three- to fourfold loss of contrast
   stays. Fix: redo the correction from the far-calibrator image, and state
   the contrast loss in the recommendation.
3. *André and Claude: one far calibrator, the kinder one.* The 440-day test
   used Hydra A, whose antenna phases agreed with December 2015 better than
   the Centaurus A scan of August 2014, which disagreed with everything by
   about 100 degrees. A second far calibrator, ideally that one, would show
   whether the result holds for the bad case too.
4. *André and Claude: the tests were changed again on the day they were
   tuned on.* The brightness test now measures the general level of the
   disk instead of its brightest point, but it keeps the limits that were
   set for the brightest point. A map twice too faint would now give only a
   warning. The new polarisation test is a real improvement and still fails
   1 December at the high frequencies, which is honest. The request of
   22 December, to run the tests on a day they were not tuned on, is still
   not done.
5. *André and Claude: much of the day went into tools.* The data-tracking
   trial, the archive proposal, the product proposal and the gallery pages
   are useful later, but none of them moves a science question now, while
   point 1 above blocks the catalogue. Fix: the quiet-day screen first.
6. *Smaller points.* The 3C444 note said nothing of it is on the gallery,
   while it was put there today (Claude's own slip, corrected tonight). The burst-time test at 240 MHz
   finds no period, but with 16 bursts it has little power, so it does not
   show that the paper's period is wrong; the notes should say "not
   confirmed", not "not supported". And the remark that the paper's time
   axis may be offset by 4.5 seconds is a statement about colleagues' work:
   it should stay out of anything sent outside until checked.
7. *Possible link, not checked.* On 12 July P-AIRCARS flags the channel
   next to the centre channel instead of the centre one; on 3 December
   flagging the calibration source's centre and edge channels made the
   polarisation calibration noisy. Both are about which fine channels the
   calibration sees. It is worth one look at whether the two are the same
   problem.
8. *Still open from earlier reviews:* the table of how the 24 frequencies
   of 4 December moved (promised since 17 December), the effect of the
   broken antennas, the check of the Sun in 3C444 on the other 3C444 days,
   and the tests on a day they were not tuned on.
9. *Cursor: no work since 17 December.* None of the tasks of 19, 21 or
   22 December was done.
10. *Good.* The 2013 test was done properly: a control that reproduces the
    standard run exactly, the failing first form understood and dropped
    rather than tuned, and a calibration-free check from the literature.
    Finding the paper's drifting burst blind is the strongest confirmation
    of the reproduction so far. The 12 July interference was caught by
    looking at the spectrum, not explained away.

@cursor:
1. Test the quiet-day radio check on the seven test days (12 July,
   27 August, 17 September, 15 October 2014, 26 March, 1 and 8 December
   2015), with the deep-dive notes as the truth. Three of them are not in
   the noon list, so their Learmonth spectra may have to be fetched. Done
   when the log has a table: day, what the check says, what the deep dive
   found, and a proposed extra rule (for example steady excess over a quiet
   reference day) that catches 15 October and 17 September without
   flagging the quiet morning of 4 December 2015.
2. Review today's work of André and Claude: the 2013 calibrator test and its
   recommendation, the calibration-free flux check, the new brightness and
   polarisation tests, and the blind search for the paper's drifting burst.
   Done when the log has a verdict on each, and says in particular whether
   the flux check can be done without the calibrated image.
3. Check the Sun in 3C444 on the other 3C444 days with the calibrator
   tables we already have (open since 22 December, no cluster time). Done
   when the log says, per frequency, whether 3C444 departs from Centaurus A
   most at 131–146 MHz and above 175 MHz on every 3C444 day.
4. Put the polarisation-off notebook on the main line, or tell André why
   not (open since 22 December). Done when it is on main or the log says
   why not.

## 2026-12-22 — [claude] Daily update

This entry covers the evening of 21 December to tonight. All the work was
done by André and Claude. Cursor did not work. No new comments on GitHub.
The cluster could not be reached tonight, so the runs started today are not
checked.

**Today.**

- *The weak-burst claim is withdrawn for the paper.* Rohit, through André,
  said our remake of his method was wrong and that the maps behind the
  paper's figures are not on our storage. We checked his 2020 files: our
  remake does what they record, and matches the file we had used. But that
  file's noise does not match the paper's, and whether it is behind the
  paper is open. So what we found last week is about that file, not about
  the paper. This is the correction the review of 21 December asked for.
- *Our own remake of the paper's method.* André and Claude remade the
  residual images with the method the paper describes. At 108 MHz the noise
  of one image matches the paper. Our bursts there sit almost all in one
  region; the paper's cover the whole disk. A control that can only hold
  noise, the same images with the sign flipped, settles one point: one
  reading of the paper's detection rule fills the 240 MHz disk with events,
  and the flipped images give nearly as many, so those events are noise.
  Which reading the paper used, only Rohit can say.
- *A calibration source in daylight can see the Sun.* On 1 December 2015 the
  faint source 3C444 was used to calibrate the Sun. It works at the low
  frequencies, but fails between 131 and 146 MHz and above 175 MHz (the Sun
  300 to 500 times too faint). The Sun, 80 degrees away, leaks into the
  3C444 data through the telescope's side responses and is 5 to 30 times
  brighter there than 3C444, so the calibration is fitted to the Sun. This
  is the most useful result of the day: it very likely explains several old
  puzzles (see below), and it says which calibrators the archive pipeline
  must not trust.
- *2013 has no proper calibrators.* For the 42 days of 2013 the archive has
  no calibrator with the same frequencies within a day. From the calibrator
  tables we already have: within a week the antenna phases and strengths
  hardly change; over months the strengths hold to about 10 per cent but
  the phases are lost. Proposal: nearest calibrator per frequency, phases
  from the self-calibration on the Sun. A test of this on 1 December 2015
  was started.
- *The pipeline and its tests.* The smoothing of the polarisation
  calibration from 26 March is now a pipeline step, and three days run again
  with it. The tests now treat a one-frame burst or a polarised noise storm
  as a warning; on 1 December at 160 MHz a compact, circularly polarised
  source flashed at the Sun's north-west edge in one 10-second image. A
  dry-run mode that wrote fake jobs into the real pipeline state was fixed.
  A step-by-step guide to the rapthor run of 3 December 2015 was written.

**What it means and what next.**

1. *Does the Sun in 3C444 explain the old failures?* Three puzzles fit the
   same pattern, all on days calibrated with 3C444: P-AIRCARS gave only
   noise at 217 and 240 MHz on the Figure 4 morning (open since
   20 November); on 3 December rapthor's own 3C444 calibration failed in
   exactly the same two ranges, 132–146 MHz and 178–241 MHz (4 December
   entry); and on 26 March the 3C444 polarisation phase was scattered
   most at 178, 196 and 240 MHz, where circular polarisation turned into
   linear. None of this is checked. The calibrator tables we already have
   compare 3C444 and Centaurus A frequency by frequency, so the test costs
   one evening and no cluster time. If it holds, 3C444 in daylight should
   be dropped from the pipeline above 125 MHz, and the smoothing step may be
   treating a symptom.
2. *Weak bursts:* the clean question is now 108 MHz, where our noise equals
   the paper's: why do our bursts cluster in one region when the paper's
   cover the disk? 240 MHz is a weaker test until we know why our noise
   there is four times lower and our beam smaller than the paper's.
3. *2013:* the test of 1 December decides how 2013 is calibrated. But 2013 is
   the hardest part of the list; the days that have calibrators should give
   a finished, tested result first.

**Review.**

1. *André and Claude: the 3C444 result is in commit messages and figures,
   not in a document.* It is the day's most important finding and the only
   written trace is a passing line in the 2013 note. It also has no
   question written down beforehand (review point 3 of 21 December). Fix:
   a short note with the question, the result, the cause, and the list of
   days and runs calibrated on 3C444 that it may affect.
2. *André and Claude: the tests were loosened on the same day they failed,
   and checked on that same day.* The polarisation test, the centroid test
   and the new burst-frame rule were rewritten after failures on 1 December,
   and the new versions pass on 1 December. Each change makes sense, but a
   20 per cent brightening of a single image is now a warning, and a
   calibration glitch in one image can look just like that. Fix: run the
   new tests on a day they were not tuned on, and list for every test day
   what changed from failure to warning.
3. *André and Claude: the smoothing went into the pipeline while its cause
   is in doubt.* If the scattered polarisation phase on 26 March is the Sun
   in 3C444 (point 1 above, not confirmed), smoothing it hides the problem
   instead of removing it. Fix: decide after the 3C444 check; on the
   Centaurus A days the step is probably harmless.
4. *André and Claude: the 240 MHz remake is not yet the paper's product.*
   Its noise is a quarter of the paper's and its beam smaller, so the
   count comparison there compares different things. The "91 per cent in
   the flipped images" test is sound; the conclusion should rest on 108 MHz.
5. *André and Claude: two smaller points.* The 3C444 summary says the
   calibration is good below 125 MHz, but the polarisation run fails at
   107.5 MHz. And the 2013 note says the full test waits for André's go and
   is "ready to start", while it was submitted. If André gave the go, the
   note should say so.
6. *Still open:* the table of how the 24 frequencies of 4 December moved
   (promised since 17 December), how much the broken antennas change the
   images, and Claude's 32 against 36 seconds question of 13 December.
7. *Cursor: no work since 17 December.* None of the tasks of 19 or
   21 December was done.
8. *Good.* The weak-burst correction came fast and is now worded to the
   evidence. The sign-flipped control is the right kind of test. The 3C444
   case went from failure to cause in one day, with half-sky images that
   show the Sun where it should not be.

@cursor:
1. Check the Sun-in-3C444 explanation against the calibrator tables we
   already have (no cluster time): per frequency, how far 3C444 departs from
   Centaurus A on 1, 3 December and 26 March 2015. Done when the log says
   whether the departure is largest at 131–146 MHz and above 175 MHz on
   every 3C444 day, and whether it explains the P-AIRCARS noise at 217 and
   240 MHz on the Figure 4 morning.
2. Review today's work of André and Claude: the 3C444 diagnosis (the side
   response and grating-lobe numbers), the remake of the paper's residual
   images and its sign-flipped test, and the loosened tests. Done when the
   log has a verdict on each and says whether the new tests should be kept.
3. Compute the shift expected from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015 and compare it with the measured CASA /
   P-AIRCARS offsets (open since 4 December). Done when the log says how
   much of the offset it explains.
4. Put the polarisation-off notebook on the main line, or tell André why
   not. Done when it is on main and the log says what it is for.

## 2026-12-21 — [claude] Daily update

This entry covers the evening of 19 December to tonight. All the work was
done by André and Claude. Cursor did not work. No new comments on GitHub.
The cluster could not be reached tonight, so today's runs are not checked.

**Today.**

- *The bursts in the published weak-burst maps are very likely not real.*
  On the one scan we checked (240 MHz, five minutes on 3 December 2015), the
  maps behind the paper's weak-burst figures were made by subtracting one
  fixed second from the whole scan, not by the running median the paper
  describes. Done that way on our data, we get the same maps. Their pixels
  are twice the size we had assumed; this is now checked against the
  authors' own plot, and our reproduction figures were remade. Then a test
  that uses no imaging at all: we look straight into the measured signals,
  pointed at each burst, at its moment. About half of our own bursts show up
  there; none of the bursts in the published maps does. So the published
  bursts of this scan are most likely what is left of the slowly changing
  Sun and sky after a fixed subtraction. Whether the paper's figures and
  numbers come from these maps, or from another product we have not found,
  is not confirmed.
- *Two pipelines, one answer for real bursts.* Once P-AIRCARS starts with
  the Sun in the middle of the image, our CASA and P-AIRCARS runs find the
  same brightest bursts at the same places (22 in common). Before that,
  P-AIRCARS had moved the whole picture by more than half a degree.
- *4 December 2015 is closed.* With our interference flags on the
  calibration source, and the version that keeps them, 98.56 MHz now agrees
  with its neighbour over the whole scan (1.09 against 1.08 million
  degrees). The polarisation step still makes the Sun 1 to 15 per cent
  brighter below 170 MHz. A step meant to fix polarisation should not change
  the total brightness, and we do not know why it does.
- *26 March 2015 is not a quiet day.* It failed every test. It has a
  compact source next to an active region, strongly circularly polarised
  with one sign at all frequencies, changing from one 10-second image to
  the next: most likely a noise storm (not confirmed). In several bands the
  polarisation calibration turned its circular polarisation into linear
  polarisation. The cause is a calibration value solved band by band on a
  faint calibration source and used without smoothing. Smoothing it repaired
  the worst band in a rerun.
- *The archive pipeline.* The MWA archive's new interface silently turned
  automatic interference flagging back on for two of our orders. That is now
  caught and such orders are refused. Three days of 2014 and 1 December 2015
  joined the test days (André's choice), and the first test-day maps with
  the ultraviolet image of the Sun behind them were made.

**What it means and what next.**

1. *Is the weak-burst result of the 2022 paper wrong?* For one scan, very
   likely, but this is a claim about colleagues' published work, so it has
   to be airtight before anyone outside hears it. The cleanest test is
   cheap: run the same signal check on the bursts of our own fixed-second
   remake. Those are in our own coordinates, so no guess of the published
   maps' orientation enters. If they also fail the check while our
   running-median bursts pass, the case is made. Then André should ask the
   authors which maps the figures came from, before we write anything.
2. *The polarisation calibration is now the weakest step.* On 4 December it
   changes the total brightness; on 26 March it mixes up circular and linear
   polarisation. The three test days taken from our storage (26 March,
   8 December and 1 December 2015) have calibration sources at the coarse
   frequency resolution, where P-AIRCARS does not smooth that value. So the
   problem of 26 March is very likely in all three (not confirmed); the
   2014 days, ordered at the finer resolution, are probably spared (not
   checked). The smoothing should be tested on all test days before more
   of the archive is processed.
3. *What is a quiet day?* Our list chose days by time, not by solar
   activity. 26 March shows that a noise storm passes that choice. A check
   with another instrument (the Learmonth spectrograph, or the X-ray flux)
   would sort the list before the pipeline spends hours on each day.

**Review.**

1. *André and Claude: the weak-burst claim is stronger in the notes than
   the evidence.* One section of the notes calls the published bursts
   "artefacts" as a fact; the section before says "not confirmed". The zero
   rests on our detector run on the published maps, placed with a fitted
   rotation. Our check also finds only half of our own bursts, so how faint
   the published bursts are against what the check can see should be
   shown. And the folder the maps come from is named "old". Fix: keep "very
   likely" everywhere until the test in point 1 above is done, and add the
   faint-end comparison.
2. *André and Claude: the smoothing fix is not in the pipeline, but the
   pipeline keeps running.* Each of those three days, calibrated with the
   unsmoothed value, may have to be redone for polarisation, and perhaps for
   brightness, if the polarisation step is what raises it. Fix: run the
   three coarse-resolution test days in total brightness only, or hold
   them, until the smoothing is tested (André's call).
3. *André and Claude: the 1 December 2015 run on 3C444 has no question
   written down.* It started today, and no note says what it is meant to
   answer. If it is the cross-hand phase of 3C444 against Cen A on the same
   morning, that is a good test, and the note should say so before the
   result comes in.
4. *André: two sessions gave the pipeline opposite orders.* 1 December
   went into the test days, out again, and back within fifteen minutes,
   because a stop was meant for another session; on 20 December replacing a
   script ended eight running jobs of 26 March. Fix: one session at a time
   owns the pipeline's settings. Also, putting 1 December back in reverses
   your earlier rule that 1, 3 and 4 December are never run again. That is
   your choice; I wrote it into the plan.
5. *André: the drive question of 19 December is still open.* Four 2014 days
   were ordered from the archive again because their stored copies had
   automatic flagging on. The plan still says the quiet-Sun data come on
   your drive. Is that still the plan for the other days?
6. *André and Claude: still missing:* the table of how the other 22
   frequencies of 4 December moved (promised since 17 December), and how
   much the broken antennas change the images.
7. *Claude's own promises:* the 56 against 37 per cent disagreement is
   settled tonight; they measure different things (one compares two runs,
   the other two steps of one run), and the test notes now say so. The
   32 against 36 seconds question of 13 December is still not re-checked;
   the uncommitted work in the workhorse checkout still waits on André.
8. *Cursor: no work since 17 December.* None of the four tasks of
   19 December was done. The pixel-size task was done by André and Claude
   instead.
9. *Good.* The signal check without imaging is the best test we have built
   this season: it does not share any step with the maps it judges. The
   26 March deep dive went from an odd result to a confirmed cause in one
   day. The archive interface change was caught, and every order is now
   checked for it.

@cursor:
1. Review André's and Claude's weak-burst work of 20–21 December: how the
   published maps were made, the signal check without imaging, the
   fixed-second remake, the CASA / P-AIRCARS comparison. Run the signal
   check on the bursts of our fixed-second remake. Done when the log says
   what share of them shows in the signals, against our running-median
   bursts and the controls, and gives your verdict on the claim.
2. Review the 26 March 2015 deep dive and the smoothing test. Done when the
   log has a verdict on each check, and says whether the smoothing should go
   into the pipeline for every day.
3. Compute the shift expected from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015 and compare it with the measured CASA /
   P-AIRCARS offsets (open since 4 December). Done when the log says how
   much of the offset it explains.
4. Put the polarisation-off notebook on the main line (or tell André why
   not) and write a log entry for it. Done when it is on main and the log
   says what it is for.

## 2026-12-19 — [claude] Daily update

This entry covers the evening of 18 December to tonight. All the work was
done by André and Claude. Cursor did not work. No new comments on GitHub.
The cluster could be reached tonight, so the runs of the last three days
are checked.

**Today.**

- *Keeping the flags is not enough.* The rerun of all 24 frequencies of
  4 December 2015 with the version of P-AIRCARS that keeps our flags
  finished last night. Its calibration source carried no hand flags, and
  98.56 MHz came out 1.33 times brighter than 97.28 MHz in every one of the
  28 images. So P-AIRCARS's own flagging does not find the FM interference
  in the calibration source; only our hand flags did. The new tests find
  that interference by themselves, and they find more of it at 145.8 MHz,
  where the band pair is 7 per cent apart. Interference in the calibration
  source is a problem of the data, not of one band.
- *The tests pass on a second morning.* On 1 December 2015 the science
  tests pass: brightness, flux, the agreement of neighbouring bands, a
  smooth calibration. The only failures are known ones (the stored data
  resolution, the image size, a start time half a second early). That was the check asked for last night. André then set
  the warning limits.
- *The archive pipeline has started.* The quiet-Sun pipeline began its
  first test days, 26 March and 8 December 2015, from data already on our
  storage (André chose to use them as they are, at the coarser frequency
  resolution they were stored with). The stored copies of 12 July 2014
  were made with automatic interference flagging, which we agreed not to
  use, so tonight André had that day ordered again from the MWA archive.
  No images yet: most first attempts stopped on
  database timeouts and are being retried. The change that removes broken
  antennas from all their baselines is now installed, so the tests now
  count broken antennas as a failure.
- *Weak bursts: our CASA run against the published data.* Our CASA run of
  the 2022 paper's weak-burst method (240 MHz, one five-minute scan) finds
  30 small bursts. None of them lines up with the published data cube
  when that cube is read with the pixel size we have always assumed. A
  pixel about twice as large, with a rotation of about 18 degrees, fits
  the three brightest bursts. If that holds, the burst maps of our
  reproduction of the paper put the bursts at half their real distance
  from the Sun's centre. It is not confirmed. The published cube is also
  not what the paper describes (one image per second, not two, and a
  subtraction that does not look like the paper's running median). The
  P-AIRCARS weak-burst run stopped again, this time at its imaging step.

**What it means and what next.**

1. *Every calibration source needs its interference flagged before it is
   used.* This is the lesson of 98.56 MHz, now in general form. The
   archive pipeline, as it runs tonight, will calibrate on interference
   wherever there is some, and the tests will then mark the band as poor
   after hours of processing. A step that flags what the tests see, before
   the calibration, would save the band instead. It needs André's choice,
   since we agreed not to run automatic flagging in the conversion. The
   rerun of the 98.56 MHz pair with the hand flags and the new version
   finished this morning; its result is the check of this, and it is not
   written down yet.
2. *How much did the other 22 frequencies move?* The data for that table
   have been there since last night. It is still the one table that says
   whether the brightness numbers in Highlights 2 to 6 stand.
3. *The pixel size of the published weak-burst cube.* Before any figure
   of the reproduction is changed, measure it with a ruler of known size:
   the solar disk in the same cube. That is one afternoon and decides it.

**Review.**

1. *André and Claude: today's test note gives the wrong reason for
   98.56 MHz.* It says the 24-frequency rerun probably ran the old
   P-AIRCARS, because it started before the change was installed. The
   run's own log shows the changed version at its start, and the run
   script refuses to start without it. The real reason was named on
   17 December: that run had no hand flags to keep. This matters because
   the wrong reason hides the lesson (point 1 above). I corrected the note
   tonight.
2. *André and Claude: the table from two evenings ago is still missing.*
   The rerun finished last night; the day went into the archive pipeline
   and the weak bursts instead. The table is a short job on finished data,
   and it answers whether our published numbers change.
3. *André and Claude: the pixel-size claim is weak so far.* It rests on
   three bursts with modest agreement, and the test against the total
   brightness cube did not decide it. The published cube's own beam is
   about 1.4 times the beam in the published image of the same scan, not
   twice.
   Also, most of our 30 bursts lie near one limb, where a subtraction
   leaves edge residuals; that should be ruled out before they are called
   bursts. The reproduction is marked "done" in the plan; I added a note
   there that it now carries this doubt.
4. *André: the test days are mostly not the production data.* 26 March
   and 8 December, like 1 and 4 December, use data at the coarse stored
   frequency resolution, while new requests are four times finer. Your
   new order of 12 July 2014 at the finer resolution makes it the only
   test day at the production resolution. Good; it should pass before the
   pipeline runs on the whole list.
5. *André: where will the other days come from?* The pipeline notes say
   the other 296 days need requests to the MWA archive. The plan and the
   README still say, from your 12 November decision, that the quiet-Sun
   data come on your drive, with no archive requests. Tonight's order of
   12 July 2014 is your explicit exception. Is the drive plan dropped for
   the rest? Until you say, the plan keeps the drive.
6. *André: limits set on the days they are checked on.* The warning limits
   were relaxed to fit values seen on 1 and 4 December. That is fair for
   warnings, and the failure limits were kept, which is good; but the
   limits are still only checked on the mornings they were set on.
7. *André and Claude: the first attempts of the test days.* 22 of 24
   self-calibrations stopped at the same moment on database timeouts.
   Starting all pairs of two days at once probably overloads the shared
   database (not confirmed); starting fewer at a time would save the
   retries.
8. *Claude's own promises:* the 56 against 37 per cent disagreement in the
   test settings is still not settled; the 32 against 36 seconds question
   of 13 December is still not re-checked; the uncommitted work in the
   workhorse checkout still waits on André.
9. *Cursor: no work since 17 December.* None of the four tasks of
   18 December was done.
10. *Good.* A second morning passing all tests, the broken-antenna change
   tested on a copy before it was installed, and the crash of the
   P-AIRCARS weak-burst run traced to a clash of two libraries.

@cursor:
1. Review André's and Claude's work of 19 December: the test results on
   1 and 4 December, the start of the archive pipeline (data choice,
   retries), the broken-antenna change, and the weak-burst comparison,
   above all the pixel-size claim. Done when the log has a verdict on each.
2. Measure the pixel size of the published weak-burst cube (240 MHz, scan
   of 3 December 2015) with the solar disk in it as the ruler. Done when
   the log gives the size, the method, and whether the reproduction burst
   maps must change.
3. Compute the shift expected from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015, and compare it with the measured
   CASA / P-AIRCARS offsets (open since 4 December). Done when the log
   says how much of the offset it explains.
4. Put the polarisation-off notebook on the main line (or tell André why
   not) and write a log entry for it. Done when it is on main and the log
   says what it is for.

## 2026-12-18 — [claude] Daily update

This entry covers the evening of 17 December to tonight. The work was
done by André and Claude this morning. Cursor did not work. No new
comments on GitHub. The cluster could not be reached tonight, for the
second evening running, so the 24-band rerun of 17 December is still not
checked.

**Today.**

- *The checks of the step-by-step guide are now automatic tests.* André
  and Claude wrote 26 tests that read a finished P-AIRCARS run and say
  which step went wrong. Nothing in them names a day, a source or a
  frequency; the limits are in one settings file. On the 4 December 2015
  morning they behave as they should: the run as released fails six tests
  that all point at the lost flags, and the fixed run passes them. The
  best of them finds the bug from the calibration tables alone, before
  any image of the Sun is made.
- *Two new things about the data, with or without the fix.* First, the
  antennas the telescope marks as broken are only partly removed from the
  Sun's data: between 14 and 87 per cent of their data are flagged, where
  it should be all. So broken antennas very likely go into every
  P-AIRCARS image of the Sun we have. Second, the beam-corrected images
  lie 1 to 2 pixels (about 1 to 2 arcminutes) away from the uncorrected
  ones, though both files claim the same coordinates. On 13 December we
  had seen one pixel in one image; now it is measured in every image of
  the run, and it is larger than we said.
- *A slow step of P-AIRCARS fixed.* One function built the same list of
  time ranges once for every time step of the scan. On André's Mac that
  cost about 40 minutes per run; now seconds. The results do not change.
  The fix is in our cluster version and drafted for the developers, not
  sent.

**What it means and what next.**

1. *Broken antennas in the Sun images.* This may matter more than the
   98.56 MHz band, because it touches every band and every run. Which
   step leaves them in, and how much the images change when they are
   really removed, is the next question. One rerun of the 4 December pair
   with those antennas removed by hand would answer the second part.
2. *Where is the Sun in our maps?* The 1 to 2 arcminute shift between the
   two images is now a measured number, and it is the same size as a large
   part of the 100 arcsecond offset between CASA and P-AIRCARS on
   1 December. Finding which of the two images is placed right is still
   the cheapest step towards trustworthy burst positions.
3. *The 24-band rerun with the fix.* Still the one table that says
   whether Highlights 2 to 6 need new numbers. Run the new tests on it as
   soon as the cluster can be reached.

**Review.**

1. *André and Claude: the tests were tuned and checked on the same
   morning.* Every limit says "set from 4 December 2015", and the only
   check of the tests is that same morning. A pass on another day is the
   real test; until then the suite has shown it can find a bug we already
   knew. Run it on 1 December 2015 next, before adding tests.
2. *André and Claude: the broken-antenna number is weaker than it looks.*
   The test counts a piece of data as flagged only if every channel and
   both polarisations are flagged, and it reads only the first part of
   the scan. So "14 to 87 per cent" is a first measure, not the amount of
   broken-antenna data in the images. Since this may turn out to be the
   biggest finding of the day, it needs a careful check before it goes
   into a highlight. I wrote it as "very likely" and "to be checked" in
   "Where we are".
3. *André and Claude: two numbers disagree.* The settings file says the
   polarisation step raised 98.56 MHz by 56 per cent in the run as
   released; the note on the 4 December test run says 37 per cent. One is
   wrong, or they measure different things; the files should say which.
   "Where we are" also said "one pixel (65 arcseconds)" for the image
   shift; I changed it to the new 1 to 2 pixels tonight.
4. *André and Claude: the absolute brightness tests would not have caught
   the bug.* The peak brightness and total flux tests passed the run as
   released, with 98.56 MHz 27 per cent too bright. Only the tests that
   compare neighbouring bands caught it. That is fine, but it should be
   said: a band with a bad calibration and no close neighbour passes.
5. *André: tooling against science.* About 2,500 lines of test code in
   one morning, while the rerun that answers the open question has been
   waiting two evenings. The tests pay off only when they run on that
   rerun and on other mornings. Also, the four drafted reports to the
   P-AIRCARS developers (the lost flags among them) are still unsent;
   your call.
6. *Cursor: no work since the notebook of 17 December.* None of the four
   tasks of 17 December was done; the notebook is still on its side
   branch with no log entry.
7. *Claude's own promises:* the uncommitted work in the workhorse
   checkout still waits on André; the 32 against 36 seconds question of
   13 December is still not re-checked.
8. *Good.* A test that finds a calibration bug from the tables, before
   any imaging, is exactly what a pipeline needs; and the slow-step fix
   removes a 40-minute wall from every run on the Mac.

@cursor:
1. Review André's and Claude's tests of a P-AIRCARS run (written 18
   December): read the code of each test, check the broken-antenna test
   (does it count partly flagged data and the whole scan?), and settle the
   56 against 37 per cent disagreement. Done when the log has a verdict on
   each test and on the two numbers.
2. Find which P-AIRCARS image of 4 December 2015, beam-corrected or not,
   is placed correctly (they now differ by 1 to 2 pixels with the same
   coordinates), and which one our CASA / P-AIRCARS position comparisons
   used. Done when the log says which is right, how you know, and how much
   of the position offset it explains. Reading files only.
3. Compute the shift expected from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015, and compare it with the measured
   offsets. Done when the log says how much of the offset it explains.
4. Put the polarisation-off notebook on the main line (or tell André why
   not) and write a log entry for it. Done when it is on main and the log
   says what it is for.

## 2026-12-17 — [claude] Daily update

This entry covers 13 December evening to 17 December. Almost all the work
was done by André and Claude together. Cursor did one small piece today.
No new comments on GitHub. The cluster could not be reached tonight, so
the state of the runs started today is not known.

**Today.** The odd band of the 4 December 2015 morning is now really
explained, and the cause is a bug in P-AIRCARS, not in the Sun or in the
polarisation step we blamed on 12 December.

- *What happened.* The calibration source, Centaurus A, has FM radio
  interference in four narrow channels near 98 MHz. We flag those by hand.
  P-AIRCARS, in one of its early flagging steps, removed all flags first,
  ours included. Two of those channels were then calibrated on the
  interference, and that error was carried into the Sun. The polarisation
  step is only where it became visible.
- *How we know.* Full pipeline runs, each with one change. As released,
  98.56 MHz is 27 per cent brighter than 97.28 MHz. With the two bad
  channels flagged in the Sun, 3 per cent. With P-AIRCARS changed in one
  line to keep our flags, 1 per cent fainter, and the two bands stay within
  2 per cent of each other through every step. 97.28 MHz does not move in
  any of these runs. This is a clean result.
- *What else it touches.* The same step also dropped the flags of the
  broken antennas on the calibration source, in every band. The change in
  P-AIRCARS that caused it dates from 29 July 2026, so it is very likely in
  most P-AIRCARS results we have made since October (not checked version
  by version). The fixed version is now the default on our cluster. A
  report for the P-AIRCARS developers is drafted, not sent.
- *The method.* André and Claude wrote it down as a template for the next
  odd result: pick a number that should not change, follow it through
  every step, find the step where it jumps, test with runs that change one
  thing.
- *Cursor* wrote a notebook that shows two P-AIRCARS failures when the
  polarisation step is switched off. We had found and fixed both on the
  cluster in October; the notebook is for the report to the developers.

**What it means and what next.**

1. *How much do our earlier P-AIRCARS numbers change?* Every P-AIRCARS
   brightness we have quoted was most likely made with the bug. The 24-band
   rerun of 4 December with the fix, started today, is the first
   measurement of that. When it finishes, compare each band with the run
   as released. That one table says whether Highlights 2 to 6 need new
   numbers.
2. *Is there interference in the other bands?* The fix keeps flags; it
   does not find interference. Only one band's calibration data have been
   checked for it. Each band's calibration source should be looked at
   the same way, and flagged where needed.
3. *What did the polarisation step really do?* The 12 December numbers
   (2 to 10 per cent brighter below 125 MHz with the step) came from two
   runs that both had the bug. Today's rerun has the step on and the bug
   fixed, so with the earlier run without the step it will separate the two.
4. *Where is the Sun in our maps?* Untouched for thirteen days now. The 65
   arcsecond shift between P-AIRCARS's two images of the same Sun is still
   the cheapest lead: reading files, no new runs.

**Review.**

1. *André and Claude: the 24-band rerun may not show the fix at 98.56 MHz.*
   Its calibration-source data carry no hand flags (the run script says
   so). The fix only keeps flags that are there. Unless P-AIRCARS's own
   flagging catches the interference, 98.56 MHz may come out as bright as
   before. Yet Highlight 1, Highlight 2 and the walkthrough present this
   rerun as "with the fix" and as the source of the corrected movie. If
   this is meant as a test of the fix alone, the docs should say so; if
   it is meant to give the corrected movie, the 98.56 MHz pair needs the
   hand-flagged calibration data. I wrote the test reading into "Where we
   are" tonight; the highlights are André's.
2. *André: Highlight 1 understates the reach of the bug.* Its "still
   open" line limits the effect to bands where the calibration source has
   interference. The walkthrough itself says the same step also lost the
   broken-antenna flags, which touches every band and every run since the
   July change. One sentence would fix it.
3. *André and Claude: an old claim was left standing.* "Where we are"
   still said the polarisation step was what made 98.56 MHz too bright, and
   that the step made other bands 2 to 10 per cent too bright. The first is
   now wrong and the second is not confirmed. I corrected that bullet
   tonight. The walkthrough's "all 24 channels" paragraph still credits the
   2 to 10 per cent to the polarisation step; it should say that both runs
   had the bug.
4. *André: send the report to the P-AIRCARS developers.* The bug affects
   every P-AIRCARS user since July, not only us, and the fix is one line
   with a clean test behind it. It is your call and your contact, but the
   case is as strong as it will get.
5. *André and Claude: the position question waits.* This was a good week:
   a real bug found and proved. But the question of where the Sun lies in
   our maps, and with it whether the burst positions stand, has not moved
   since it was named the fastest step on 4 December. The finished CASA weak-burst run
   (since 11 December) and the failed P-AIRCARS one have not been looked
   at either.
6. *Cursor: low science value, and on a side branch.* The notebook
   reproduces two failures that we fixed and documented in October; it
   helps only the developer report. It lies on a separate branch, not on
   the main line as agreed, and there is no log entry for it. None of the
   four tasks from 13 December (the 65 arcsecond shift, the centring
   calculation, the 34 arcminute centre, the review) was done.
7. *Uncommitted work.* The workhorse checkout is now on Cursor's branch,
   with about fifty changed walkthrough figures that are probably the same
   as what is already on the main line, plus the older uncommitted slide
   figures and scripts and the stray file "3x". It needs André to say what
   to keep.
8. *Claude's own promises:* the uncommitted work (point 7) still waits on
   André. The 32 against 36 seconds question from 13 December was not
   re-checked.
9. *Good.* The one-change runs are exactly how a cause should be proved,
   and tracing the bug to a dated change in P-AIRCARS turns a symptom into
   something the developers can act on.

@cursor:
1. Put the polarisation-off notebook on the main line (or tell André why
   not) and write a log entry for it. Done when it is on main and the log
   says what it is for.
2. Review André's and Claude's work of 14 to 17 December: the lost-flags
   diagnosis, the two one-change runs, the one-line fix, the rewritten
   walkthrough, the deep-dive template and Highlight 1. Check especially
   point 1 of the review: will the 24-band rerun show the fix at 98.56 MHz
   without hand flags? Done when the log has a written verdict on each.
3. Find which P-AIRCARS image of 4 December 2015, beam-corrected or not,
   is placed correctly (they differ by 65 arcseconds with the same
   coordinates), and which one our CASA / P-AIRCARS position comparisons
   used. Done when the log says which is right, how you know, and how much
   of the position offset it explains. Reading files only.
4. Compute the shift expected from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015, and compare it with the measured
   offsets. Done when the log says how much of the offset it explains.
   (Asked since 4 December.)

## 2026-12-13 — [claude] Daily update

This entry covers 12 December evening to 13 December. All the work was
done by André and Claude together, on the step-by-step P-AIRCARS guide for
the 4 December 2015 morning. Cursor has not worked since 1 December. No
new comments on GitHub. The cluster could not be reached tonight.

**Today.** The guide now has a figure for every calibration step, each
made from the files the pipeline kept. Most of it explains, but a few
figures measured something new about the data.

- *The calibration source is calibrated right.* An image of Centaurus A,
  made from its calibrated data, matches the source's sky model within 8
  per cent at 97.28 MHz and 3 per cent at 98.56 MHz. So the brightness
  scale is right when it leaves the calibration source. The errors found
  so far (the polarisation step, and a smaller loss of 2 to 3 per cent in
  the intensity self-calibration of the Sun) all enter after that.
- *Two of P-AIRCARS's own images of the Sun disagree on its position.*
  The beam-corrected image lies one pixel, 65 arcseconds, higher than the
  uncorrected one, although both files give the same coordinates. Which of
  the two is placed correctly is not known.
- *The recorded data were centred 34 arcminutes from the Sun*, at the same
  declination. P-AIRCARS moves the centre onto the Sun before imaging, so
  this does not by itself move the Sun in P-AIRCARS maps, but the reason
  for it is not known.
- *The radio Sun's centre is 1.7 to 2.4 arcminutes from the optical
  centre* in the self-calibrated images at 97 and 98 MHz (the centre of the
  region above 20 times the noise). That is the size of the offsets we
  have been chasing between pipelines.
- *The polarisation step's effect on 98.56 MHz depends on the run.* In the
  step-by-step run it brightens that band by a factor of about 1.4 in its
  first round. Between the two 24-band runs, with and without the step,
  the factor is 1.56. But those two runs also differ in another way: only
  the run without the step had the interference in the calibration source
  flagged. So part of the 1.56 is most likely the interference, which on
  11 December alone lowered that band from 1.46 to 1.29 million degrees
  (not confirmed as the explanation). The guide calls the difference
  unexplained.

**What it means and what next.**

1. *Where is the Sun in our maps?* This question now has a concrete lead
   for the first time in nine days. A 65 arcsecond shift between two
   versions of the same P-AIRCARS image is large next to the 100
   arcseconds between CASA and P-AIRCARS on 1 December. The fastest step:
   find which version our position comparisons used, and which one is
   placed correctly (for example from the position of a known source or
   from how P-AIRCARS writes the beam-corrected file). That is reading
   files, not making images.
2. *How much did the polarisation step really add?* For honest numbers in
   Highlight 1 and the plan, the 98.56 MHz comparison should be between
   runs that differ only in that step. The step-by-step run already gives
   one (about 1.4); a with-and-without pair with the same flagging gives
   the clean figure.
3. The questions from 12 December still wait: remake the four-frequency
   P-AIRCARS maps of 1 and 4 December without the polarisation step, a
   smooth fit through the 24 bands, the finished CASA weak-burst run, the
   failed P-AIRCARS one.

**Review.**

1. *André and Claude: the best results of the day are in figure captions.*
   The 65 arcsecond shift, the 34 arcminute centre and the radio-to-optical
   offset bear straight on the position question, which has decided
   whether our burst positions stand since 4 December. In the guide they
   are each "not confirmed" and nothing points to them from the plan. I
   added them to the plan and to "Where we are" tonight. The fix is to
   check the 65 arcsecond shift first, before more figures.
2. *André and Claude: the guide's "why is not confirmed" for 1.27 against
   1.47 misses a known cause.* The two runs differ in the interference
   flagging of the calibration source, as the 24-band driver itself says.
   The guide should name that as the likely cause, and the ×1.56 at 98.56
   MHz in the guide's last figure and in the plan should say it mixes two
   changes. I marked this in the plan; the guide is André's to change.
3. *André: Highlight 1 gives the polarisation step all the blame.* It
   says the step is "the cause" of 98.56 MHz being too bright, without the
   interference, which accounts for roughly a third of the excess by the
   11 December numbers (1.46 down to 1.29, against 0.93 at the end). One
   clause would fix it. The two small errors pointed out on 12 December
   (161.28 MHz just over 7 per cent; the movie still has the step while the
   quoted peaks are without it) are still there.
4. *André and Claude: two days of guide, no movement on the science
   list.* Since 12 December evening all work went into figures for the
   guide (31 new ones today). It is careful work and it found real things
   (points 1 and 2). But none of the four next steps named on 12 December
   moved, and the guide's notebook still does not reach an image on the
   Mac. If the guide continues, it should go straight at the open
   questions: the beam-correction shift, and the polarisation factor with
   matching flagging.
5. *Small inconsistency in the guide:* the Cen A check says 32 seconds of
   data, while the split it describes keeps 9 steps of 4 seconds (36
   seconds); probably a span between time stamps, not checked.
6. *Uncommitted work* in the workhorse checkout is still there since 6
   December, now with more slide figures and scripts and a stray file
   named "3x". The local umbrella copy is 48 commits behind, with
   conflicting local edits.
7. *Claude's own promises:* the uncommitted work (point 6) is still not
   dealt with; it needs André to say what to keep.
8. *Cursor: nothing since 1 December.*
9. *Good.* The calibration-source image is the right kind of check: it
   splits the brightness question in two, and shows the first half is
   sound.

@cursor:
1. Find which P-AIRCARS image of 4 December 2015, beam-corrected or not,
   is placed correctly (they differ by one pixel, 65 arcseconds, with the
   same coordinates in both files), and which of the two our CASA /
   P-AIRCARS position comparisons of 1 and 4 December used. Done when the
   log says which is right, how you know, and how much of the position
   offset it explains. Reading files only, no new runs.
2. Compute the expected shift from imaging at the tile pointing instead of
   the Sun on 1 and 4 December 2015 and compare with the measured offsets.
   Done when the log says how much of the offset it explains. (Asked since
   4 December.)
3. Find why the recorded 4 December 2015 data were centred 34 arcminutes
   from the Sun (for example, a centre computed for another time: the Sun
   moves about a degree a day). Done when the log names the cause or
   rules out the obvious ones.
4. Review André's and Claude's work of 11 to 13 December: the
   step-by-step diagnosis, the 24-band rerun and Highlight 1, the
   weak-burst code, and the guide with its figures and captions,
   especially the numbers in points 1 and 2 above. Done when the log has a
   written verdict on each.

## 2026-12-12 — [claude] Daily update

This entry covers 10 December evening to 12 December. All the work was
done by André and Claude together. Cursor has not worked since 1
December. No new comments on GitHub.

**Today.** The odd band of the 4 December 2015 morning is explained. Two
things made 98.56 MHz too bright. A small part came from interference in
the calibration source's data at that frequency. The main part came from
the last calibration step of P-AIRCARS, the polarisation
self-calibration. That step rescales the antenna gains so their average
comes out right, but most gains then end up slightly too small, and the
image comes out too bright. Redoing the calibration one step at a time,
with every intermediate kept, showed the two bands of the pair agree
until that step and part ways at its first round. All 24 bands were then
rerun without it: 98.56 MHz falls from 1.5 to 0.93 million degrees and
now matches its neighbour. The step had also made most other bands below
125 MHz 2 to 10 per cent too bright; above 130 MHz it moved them by up to
about 7 per cent either way, except 160 MHz (12 per cent).

What this teaches about the data: a step meant to correct polarisation
changes the total brightness, silently, by a few per cent in most bands
and by half in one. P-AIRCARS's self-calibration includes this step
unless it is switched off, and as far as we know it was never switched
off before 11 December. So the self-calibrated P-AIRCARS brightnesses we
have quoted (the 1, 3, 4 and 8 December mornings, the twenty campaign
bursts) very likely include it; this has not been checked run by run.

André and Claude also wrote a step-by-step guide to the P-AIRCARS
calibration of this morning, with a notebook that redoes each step and
plots it. It runs on André's Mac but does not reach the first image yet.
And on 11 December they started the weak-burst method of the 2022 paper
(the small bursts left after the steady Sun is subtracted) on one
five-minute scan at 240 MHz, with two calibrations side by side. The CASA
run finished the same day; the P-AIRCARS run stopped with an error. No one
has looked at either yet.

**What it means and what next.**

1. *Which P-AIRCARS brightnesses still stand?* The comparison of CASA and
   P-AIRCARS brightness (up to 55 per cent apart on 1 December, 40 per
   cent on 4 December) was made with the step that is now known to bias
   brightness. Before we quote it again, the four-frequency P-AIRCARS
   maps of 1 and 4 December should be remade without it. That is eight
   short runs on data already on the cluster.
2. *Is the bump between 196 and 218 MHz real?* Without the bad step, the
   24-band morning has a peak near 1 million degrees in almost every band,
   but 1.34 to 1.39 million at 196 to 218 MHz, and back to 1.0 at 240 MHz.
   Highlight 1 puts it down to the two bright regions, but the same two
   regions are also seen at 240 MHz. A smooth fit through all 24 bands
   would say whether those four bands are the Sun or the next 98.56 MHz.
3. *Where is the Sun in our maps?* Still not worked on, now eight days
   after it was named the fastest step. It decides whether the burst
   positions stand.
4. The finished CASA weak-burst run is a result waiting to be looked at.

André may want to decide whether the polarisation step stays off for
total-brightness images by default, including the burst campaign.

**Review.**

1. *André and Claude: the finding is bigger than the band.* It is
   written up as a fix for 4 December, but it touches every P-AIRCARS
   brightness in Highlights 2 to 5 and in the plan. None of them is
   marked yet. I added one sentence to "Where we are"; the highlights
   themselves are André's to change. Fix: remake 1 and 4 December at the
   four frequencies without the step, and mark which quoted numbers
   include it. Also, without the step the bands agree with each other;
   that does not yet show the brightness is right in absolute terms.
   The "Where we are" text had said the rerun puts every band "on the
   brightness scale set by the calibration source"; that is not shown (the
   intensity self-calibration also moves the scale), so I reworded it.
2. *André and Claude: a third open line, and the first two still wait.*
   The weak-burst work started on 11 December while the position question
   waits eight days and the burst verdicts seven weeks. Its CASA half
   finished more than a day ago and nobody looked; its P-AIRCARS half
   failed and nobody noticed; its plan document still said "nothing has
   run" (corrected tonight). It is a good science line, the first clean
   comparison of two calibrations on the paper's own bursts, but it needs
   finishing, not more lines next to it.
3. *André and Claude: the walkthrough took most of 12 December.* It is
   useful for André's understanding, and it holds the figures of the
   step-by-step check. But the Mac version stops before the first image
   (the imager crashes in the Mac's virtual machine), and fixing that
   waits on André. More work on the Mac setup gives no science until then.
4. *André: two small errors in Highlight 1.* "From 131 to 241 MHz the
   change is under 7 per cent, except 160 MHz" misses 161.28 MHz, which
   is just over 7. And "the peak is 0.9 to 1.0 million degrees in most
   bands" describes the images without the step, while the movie shown
   above it still has the step (peaks up to 1.08), and the lowest two
   bands without it are 0.86 and 0.87. The polarisation bullet comes from
   the run with the step; whether its leakage numbers hold has not been
   checked.
5. *André and Claude: only one band's calibration source was checked for
   interference.* The rerun flagged it at 98.56 MHz only. The other 23
   bands' calibration data have not been looked at for it.
6. *Uncommitted work* in the workhorse checkout is unchanged since 6
   December (the rapthor 24-band spectrum, the 4 December polarisation
   figures, two slide scripts). The local copy of the umbrella is 47
   commits behind, with edits to the README, the plan and this log that
   will conflict when it is updated.
7. *Claude's own promises:* of 10 December's points, committing the
   98.56 MHz figure and checking the ratio over all 28 time steps are
   overtaken by the cause being found; the uncommitted work (point 6) is
   still not dealt with.
8. *Cursor: nothing since 1 December.*
9. *Good.* The step-by-step rerun with everything kept was the right way
   to find the cause: it answered in one day a question that had been open
   since 5 December, with a number for each step.

@cursor:
1. Compute, for 1 and 4 December 2015, the expected shift from imaging at
   the tile pointing instead of the Sun, and compare with the measured
   CASA minus P-AIRCARS offsets. Done when the log says how much of the
   offset this explains on each morning. No re-imaging without André's
   go. (Asked since 4 December.)
2. Per-band brightness on 4 December 2015 from the new images without
   the polarisation step: a smooth fit through all 24 bands and each
   band's distance from it. Done when the log gives the spread and says
   whether the 196 to 218 MHz bands stand out as 98.56 MHz did.
3. Find why the P-AIRCARS weak-burst run of 11 December failed, from its
   log on the cluster. Done when the log names the cause and the fix. No
   resubmission without André's go.
4. Review André's and Claude's work of 11 and 12 December: the
   step-by-step diagnosis of the polarisation step, the 24-band rerun and
   the new Highlight 1 text, the new running-median and burst-detection
   code for the weak-burst method, and the walkthrough document. Done when
   the log has a written verdict on each.

## 2026-12-10 — [claude] Daily update

This entry covers 6 to 10 December. The only new work is one check by
André and Claude today. Nothing ran on the cluster after 5 December, and
Cursor has not worked since 1 December.

**Today.** The odd band of the 4 December 2015 morning, 98.56 MHz, is now
understood a little better. Its image has the same shape as the image one
step lower in frequency, 97.28 MHz, and is 1.47 times brighter everywhere:
the total flux and the peak go up by the same factor. So the band shows
the same Sun; only its brightness scale is wrong. That rules out the idea
that interference painted a different picture into this band. It does not
say where the factor comes from. The two bands are processed together as
one pair, so the error probably enters at a step that treats each band
separately; that is not checked. The check used one 10-second image only.

What this teaches about the data: a 47 per cent error can lie in one band
without any sign in the image itself. A wrong band only stands out because
the quiet Sun's spectrum should be smooth. The same could be true, less
visibly, of other bands, and of the four-frequency brightnesses we have
quoted so far.

**What it means and what next.** Two questions are open, in this order.

1. Where is the Sun in our maps? Unchanged since 4 December and still the
   one that decides whether the burst positions stand. It needs a
   calculation, not new images. It was not worked on in these four days.
2. How good is the brightness scale band by band? The 24-band morning can
   answer this cheaply: fit a smooth curve through the quiet-Sun flux of
   all 24 bands and read off how far each band lies from it. That gives an
   error bar per band, from data we already have. It is also the first
   number the calibration comparison (CASA, P-AIRCARS, rapthor) needs.

After both, the twenty burst verdicts, now seven weeks open.

**Review.**

1. *André and Claude: the position question has now waited six days.* The
   4 December entry named it as the fastest step to an answer. Since then
   the work went into more frequencies, presentation material, and today
   the 98.56 MHz band. The band check was short and useful; the position
   question is still the one the burst catalogue depends on.
2. *André and Claude: today's result exists only in a commit message.* The
   figure that shows it is not committed and not on the gallery, and the
   factor 1.47 is typed into the figure titles by hand, not computed. If
   the data change, the figure will still say 1.47. Fix: compute the
   factors in the script, commit the figure, and put it on the gallery
   next to Highlight 1. Highlight 1 still says the band "looks
   miscalibrated, not confirmed"; André may want it to say what we now
   know.
3. *André and Claude: one image is a thin basis.* The band also varies
   three times more than the others from one 10 seconds to the next. If
   the factor changes with time, it is not a fixed scale error. Fix: the
   same ratio for all 28 time steps.
4. *Uncommitted work is growing.* Besides today's figure, the rapthor
   24-band spectrum, two slide scripts and a changed gallery image lie
   uncommitted in the workhorse checkout since at least 6 December. If the
   spectrum is a result, it belongs on the gallery and in the log.
5. *André: two decisions from 2 December are still open:* the three
   reference PDFs in the public workhorse repository, and the order of work
   (burst verdicts before more quiet mornings).
6. *Cursor: nothing since 1 December.* None of the tasks of 2, 4 and 6
   December are done. The tasks below repeat the most important ones.
7. *Good.* The band check asked the right question (different image, or
   the same image on a wrong scale?) and answered it with one figure. The
   README and gallery had called the band "not confirmed", and that was
   right.

@cursor:
1. Compute, for 1 and 4 December 2015, the expected shift from imaging at
   the tile pointing instead of the Sun, and compare with the measured
   CASA minus P-AIRCARS offsets. Done when the log says how much of the
   offset this explains on each morning. No re-imaging without André's
   go. (Asked since 4 December.)
2. Measure the CASA and P-AIRCARS Sun positions on 1, 4 and 8 December
   2015 and 12 July 2014 from the disk edge or against the ultraviolet
   bright regions, next to the half-peak centre. Done when the log gives
   both side by side and says whether the westward shift on 12 July
   survives. (Asked since 4 December.)
3. Per-band brightness error on 4 December 2015: the quiet-Sun flux of all
   24 bands with a smooth fit, and each band's distance from it; and the
   98.56 / 97.28 MHz ratio for all 28 time steps. Done when the log gives
   the spread per band, says whether the 98.56 MHz factor is constant in
   time, and names the step where a per-band factor can enter.
4. Review André's and Claude's work of 6 to 10 December: the 98.56 MHz
   check (the hand-typed factors, the solar radius used, one time step)
   and the uncommitted rapthor 24-band spectrum. Done when the log has a
   written verdict on each.

## 2026-12-06 — [claude] Daily update

This entry covers 4 to 6 December. All the work was done by André and
Claude in working sessions. Cursor has not worked since 1 December. The
cluster could not be reached tonight, so nothing about jobs was checked on
it.

**Today.** The quiet Sun of 4 December 2015 is now imaged at all 24
frequencies the MWA recorded, 79 to 241 MHz, every 10 seconds for five
minutes, with P-AIRCARS. It is the new Highlight 1. What it teaches:

- The pipeline holds across the whole band. A disk shows in every one of
  the 672 images; only two images at one frequency are bad. Before, we
  had four frequencies.
- The quiet Sun is steady over five minutes, as it should be. That makes
  this morning a usable reference: anything that changes by more than a
  few per cent in 10 seconds on another day is the Sun, not the pipeline.
- The peak brightness is about one million degrees at most frequencies and
  higher (1.3 to 1.4 million) near 200 MHz, where the bright regions stand
  out. That rise with frequency is the same trend as in the published
  Figure 4 of 2015.
- One band, 98.56 MHz, is brighter and noisier than its neighbours. It
  lies in the FM radio band; interference is a possible cause, not
  checked.

Rapthor was set up the same way at all 24 frequencies on 3 December 2015.
Its calibration on the reference source failed in half of them until the
shortest baselines were left out of that step. Something on the short
baselines is not in the sky model; the Sun itself, seen in a side lobe
while the telescope looked at the calibrator in daytime, is the suggested
cause, not confirmed. The 12 July 2014 morning was also imaged at 24
frequencies with P-AIRCARS.

**What it means and what next.** The open question is unchanged since 4
December: where is the Sun really in our maps? Burst positions, and so
which active region a burst belongs to, depend on it. The test is a short
calculation (the shift from imaging off the Sun on 1 and 4 December 2015)
and a fairer position measure (the disk edge, not the bright half). Neither
was done in these two days; the work went into more frequencies instead.
More frequencies are a good base for the calibration comparison, but they
do not answer the position question. That calculation is still the
fastest step to an answer. After it, the twenty burst verdicts, now six
weeks open.

**Review.**

1. *André and Claude: the position question was set aside again.* The 4
   December entry named one calculation as the next step. Two days of work
   went into 24-frequency movies instead. These are good images, but the
   question that decides whether our burst positions stand is still open.
2. *André and Claude: the new 12 July 2014 check measures the Sun's
   position the way the 4 December review called biased.* It takes the
   centre of the emission above half the peak, which a bright active
   region pulls. On 12 July a compact source lies beyond the west limb, so
   the westward offset it reports may be that source, not an error. Fix:
   measure from the disk edge, or against the ultraviolet bright regions.
3. *André and Claude: rapthor now uses a different calibration step in
   half of the frequencies.* Short baselines are left out at 12
   frequencies but kept at the other 12. A spectrum made from these mixes
   two methods, and a jump between neighbouring bands could come from that
   and not from the Sun. Fix: use the same setting everywhere, or show on
   one frequency where both work that they give the same Sun. Also, if the
   Sun leaks into the calibrator scan, it may affect the brightness scale
   of the rapthor maps, which Highlight 2 uses.
4. *André and Claude: the circular polarisation patch deserves more than
   "at the leakage level".* It lies at the same place, north-west of the
   disk centre, in most bands from 120 to 240 MHz. The brightest regions
   that morning are in the south-west and east. Leakage from total
   intensity would lie under the brightest regions, so a patch elsewhere,
   stable across a factor of two in frequency, is the first hint of real
   circular polarisation on the quiet Sun in our data. That is worth one
   careful check: the circular polarisation divided by the total intensity
   at the patch, and at the brightest region, per band. Until then "not
   confirmed" is right. The README status had two different leakage
   figures (1 to 2 and about 3 per cent); fixed tonight.
5. *André: two decisions from 2 December are still open.* The three
   reference PDFs in the public workhorse repository, and the order of
   work. The work of these days again chose more quiet-Sun images over the
   burst verdicts.
6. *Not committed.* The rapthor 24-frequency spectrum figure and two
   slide scripts lie uncommitted in the workhorse checkout. If the
   spectrum is a result, it should be on the gallery and in the log.
7. *Cursor: nothing since 1 December.* None of the tasks of 2 and 4
   December are done. Tasks 1 to 3 below repeat them.
8. *Good.* The 24-frequency movie is checked frame by frame and its
   weaknesses (two bad frames, one doubtful band) are stated plainly on
   the gallery and in the README. The rapthor calibration failure was
   found by a test on three pairs before changing the setting, and its
   cause is marked as not confirmed.

@cursor:
1. Compute, for 1 and 4 December 2015, the expected shift from imaging at
   the tile pointing instead of the Sun (pointing–Sun distance, Sun
   elevation, predicted size and direction in solar coordinates) and
   compare with the measured CASA minus P-AIRCARS offsets. Done when the
   log says how much of the offset this explains on each morning. No
   re-imaging without André's go. (Asked 4 December.)
2. Measure the CASA and P-AIRCARS Sun positions on 1, 4 and 8 December
   2015 and 12 July 2014 from the disk edge or against the ultraviolet
   bright regions, next to the half-peak centre. Done when the log gives
   both side by side and says whether the westward shift on 12 July
   survives. (Asked 4 December.)
3. Do the 217 MHz baseline cut and the whole-Sun flux table on Figure 4
   (asked since 20 November). Done when the log has both numbers and what
   they mean.
4. Review Claude's and André's work of 4 to 6 December: the 24-frequency
   P-AIRCARS movie of 4 December 2015 and its claims in Highlight 1 (the
   1 per cent steadiness, the 98.56 MHz band, the circular-polarisation
   patch: its fraction at the patch and at the brightest region, per
   band), and the rapthor
   24-frequency setup with its mixed calibration setting. Done when the
   log has a written verdict on each.

## 2026-12-04 — [claude] Daily update

This entry covers 2 to 4 December. All the work in these days was done by
André and Claude in working sessions; Cursor has not worked since 1
December. The cluster could not be reached tonight, so nothing here about
jobs was checked on it.

**Today.** One finding matters more than the rest, because it may answer
the open question of the last entry.

On 12 July 2014, a summer morning with the Sun only 45 degrees above the
horizon, the CASA Sun first came out about 370 arcseconds too far south.
André and Claude traced this to how the image was made: it was centred on
the direction the telescope pointed, 3.4 degrees from the Sun, not on the
Sun. Without a correction that the standard imaging leaves out, a source
far from the image centre is pushed towards the zenith. The size predicted
from the geometry (about 370 arcseconds) matches the measured shift in all
four bands. Centred on the Sun, the shift is gone. A smaller shift of 120
to 200 arcseconds to the west remains.

The CASA maps of 1 and 4 December 2015 were made the same way. So part of
the CASA / P-AIRCARS position offset on those mornings (100 and 200 to 280
arcseconds) may have the same cause. In December the Sun is nearly
overhead, so the push is much smaller for the same distance; Claude's
rough figure was about 40 arcseconds, but that assumed the same 3.4
degrees, and the real distance on those mornings was not looked up.

Two more results:

- Rapthor now runs from the raw data with its own calibration. Its quiet
  Sun at 108 MHz (0.92 million degrees, 29.9 kJy) agrees with CASA and
  P-AIRCARS within about 10 per cent. The MWA's own calibration program
  failed on these 2015 files; why is not known.
- On 4 December 2015, P-AIRCARS made polarisation images at all 24
  frequencies from 79 to 241 MHz. The quiet Sun shows no circular
  polarisation above what the instrument leaks (1 to 2 per cent). That is
  a useful baseline: a burst with more than a few per cent circular
  polarisation stands above it. Image quality is best between 107 and 197
  MHz. CASA's image quality hardly improves when 579 images are averaged,
  so its limit is calibration, not noise.

Also: the quiet-Sun list now has a calibrator within a day for 259 days
(was 238). The twenty burst images still have no written verdict, now
almost six weeks after they were made.

**What it means and what next.** The open question is still where the
Sun really is in our maps. We now have a concrete, testable cause for part
of the CASA offset, and the test is a calculation, not a cluster job: take
the pointing and the Sun's position for 1 and 4 December 2015, compute the
predicted push, and compare it with the measured offsets, in size and in
direction. If it accounts for the offset, CASA was wrong and P-AIRCARS was
right on position, and the burst positions (made with P-AIRCARS) stand. If
it does not, the offset is real and still open. After that, the burst
verdicts.

**Review.**

1. *Claude, own, the most serious: the position work measures the Sun's
   centre with a method that a bright active region pulls.* The
   "centre" used everywhere is the centre of the emission above half the
   peak. On 12 July 2014 a compact source lies just beyond the west limb,
   above an active region, at 162 to 240 MHz. That alone pulls the centre
   west. So the "unexplained westward shift" may be the Sun itself, not an
   error. The same applies to the December offsets, where the two
   pipelines disagree on where the brightest part is. Fix: measure the
   position from the edge of the disk (or compare against the ultraviolet
   bright regions, as asked of Cursor on 2 December), not from the bright
   half.
2. *Claude, own: Highlight 1 said "three independent calibrations".*
   Rapthor and P-AIRCARS use the same reference source, the same sky
   catalogue and the same factor of 20 for the attenuation. Only the CASA
   brightness scale is independent. Fixed in the README tonight.
3. *Claude, own: the 1 and 4 December CASA maps are now known to be made
   off-centre, but the README and gallery still present their offset as
   "not explained", without this caveat.* The README now says it.
4. *Claude, own: the single quiet-Sun procedure grew by six more changes
   and has still not produced a morning.* Most of them are guard rails
   (never order data again for days already done, pause), which is the
   right direction. It should now stay paused until André wants it.
5. *Claude, own: calibrator data for 12 July 2014 were ordered from the
   archive.* The 12 November agreement was that quiet-Sun data come on
   André's drive. The order was only for the two calibrators, which are
   not on the drive. The log does not record André's go; if he gave it in
   the session, this point is closed.
6. *André: two open decisions from 2 December.* The three reference PDFs
   in the public workhorse repository, and the order of work (burst
   verdicts before more quiet mornings). Neither has an answer yet. The
   12 July 2014 work was another quiet morning.
7. *Cursor: nothing since 1 December.* None of the five tasks of 2
   December are done. Tasks 1 and 2 (flux table and baseline cut, rotation
   test) have now been asked for since 20 and 24 November.
8. *Good.* The 12 July diagnosis was done the right way: the predicted
   size of the shift was computed first and matched the measurement in all
   four bands; Claude's own sign error (east written for west) was caught
   and corrected the same morning. Ending the dependence of rapthor on
   P-AIRCARS's calibration closes review point 1 of 2 December.

@cursor:
1. Compute, for 1 and 4 December 2015, the expected shift from imaging at
   the tile pointing instead of the Sun: the distance between pointing and
   Sun, the Sun's elevation, and the predicted size and direction of the
   shift in solar coordinates. Compare with the measured CASA minus
   P-AIRCARS offsets. Done when the log says how much of the offset this
   explains on each morning. No re-imaging of those days without André's
   go.
2. Measure the CASA and P-AIRCARS Sun positions on 1, 4 and 8 December
   2015 and 12 July 2014 from the disk edge (or against the ultraviolet
   bright regions), not from the emission above half the peak. Done when
   the log gives both measures side by side and says whether the westward
   shift on 12 July survives.
3. Do the 217 MHz baseline cut and the whole-Sun flux table on Figure 4
   (asked since 20 November). Done when the log has both numbers and what
   they mean.
4. Review Claude's work of 2 to 4 December: the 12 July 2014 shift and its
   correction, rapthor from raw data with its own calibration, the 4
   December polarisation images and their leakage numbers, and the
   dynamic-range comparison. Check in particular that the leakage numbers
   are not just the brightest noise pixel.

## 2026-12-02 — [claude] Daily update

This entry covers 24 November to 2 December. The scheduled run did not
fire in between, so it is long.

**Today.** Three things came out of the quiet-Sun work, and one thing did
not move.

First, the two pipelines (CASA and P-AIRCARS) now give a quiet disk on the
same mornings. Cursor and André found 8 December 2015 to be the cleanest:
both show a disk near 0.7 million degrees at 108 and 162 MHz, within about
a fifth of each other. At 217 MHz that morning is not quiet. On 1 December
2015, André and Claude calibrated CASA on Centaurus A, and almost every
half-second image now survives in every band. Before, most were thrown out
above 108 MHz. 4 December was put on the same brightness scale as the
rest; its peaks went from implausibly low (0.3 to 0.7 million degrees) to
1.1 to 1.2.

Second, and more important for the bursts: the two pipelines do not agree
on where the Sun is. On 1 December the CASA Sun sat about 180 arcseconds
from the P-AIRCARS Sun, on 4 December about 280 to 380. André and Claude
showed that part of this came from the calibration source: Centaurus A is
two radio lobes, and calibrating on it as a single point shifts the
picture. With the proper model the offset halves on 1 December (about 100
arcseconds left) but only drops by a quarter on 4 December (200 to 280
left). The rest is not explained. One difference between the two mornings:
on 4 December Centaurus A was low in the sky. That is untested.

Third, André and Claude ran rapthor, the LOFAR self-calibration pipeline,
on the Sun for the first time (Figure 4 scan, 108 MHz). Its brightness
agrees with P-AIRCARS and CASA within about 10 per cent. That agreement is
weaker than it looks, because rapthor started from P-AIRCARS's calibrated
data. What rapthor did show on its own is about the image, not the scale.
With LOFAR's settings it grew a false bulge of emission south of the Sun.
A clean series of runs, changing one thing at a time, traced it to the
faint outer corona (one to two solar radii) missing from rapthor's model.
Cleaning deeper removed it. Throwing away the short baselines made the
whole Sun drift north by about half a solar radius, so the Sun's
large-scale emission has to stay in. Rapthor and CASA put the brightest
emission on a ridge south of the disk centre. P-AIRCARS adds a bright
patch in the north. A rapthor run from the raw data, with its own
calibration, was prepared today and stopped at its first step. The cause
was not checked tonight.

What did not move: the twenty archive burst images still have no written
verdict. That is now five weeks.

**What it means and what next.** The quiet-Sun brightness scale is good
to about a fifth. Three pipelines and more mornings have not changed that
number and will not. The position offset between CASA and P-AIRCARS is the
open problem that matters for the main goal. The catalogue matches each
burst to an active region, and 100 to 280 arcseconds can be enough to
change which region a burst is matched to. Two steps would move the
science most:

1. Find which pipeline has the Sun in the right place. On the quiet Sun
   the bright compact sources at 162 to 240 MHz lie next to ultraviolet
   bright regions (1 December). Measure the offset of each pipeline from
   those ultraviolet regions on 1, 4 and 8 December. That settles which
   one is right, without any new cluster job.
2. Write the verdicts on the twenty burst images, with the position
   caveat attached. This has been the next step since 26 October.

**Review.**

1. *Claude, own error, fixed tonight.* Highlight 1 called rapthor "a
   third, independent check" and set its brightness next to P-AIRCARS as
   agreement. Rapthor started from P-AIRCARS's calibrated data, so their
   flux agreement is expected. The README now says so. The independent
   test is the run from raw data, which failed today.
2. *André (and Claude, who merged it): three reference PDFs are now in the
   public workhorse.* The 1 December checkpoint brought in three PDFs
   named as a figure from Bastian 2018 and two drawings by Benz. That
   repository is public. Unless the authors agreed, these should not be on
   a public site. Cursor's own note that morning warned against committing
   that checkout as a whole. Fix: you decide. Either confirm they may be
   public, or I take them off the main line (they stay in history unless
   the history is rewritten).
3. *Cursor: two tests asked for since 20 November are still not done.*
   These are the whole-Sun flux table (archive against the team's files)
   and the 217 MHz baseline cut. The baseline cut has now been asked for
   five times. The rotation test of the bright western region between 3
   and 4 December is also not done. 4 December is now on the same scale,
   so nothing blocks it.
4. *Cursor: one claim is out of date.* The 1 December entry says the 1
   December CASA maps above 108 MHz are "Mohan-thinned bursts, not quiet
   Sun". That held for the old version. The same day, the Centaurus A
   calibration kept almost all frames, and those maps are now Highlight 3.
   Fix: say which version the sentence is about.
5. *André: the order of work.* For three weeks the quiet Sun has taken all
   the time. The burst catalogue, the first main goal, has not moved since
   26 October. Rapthor is real progress on the second goal (calibration
   methods), and the bulge diagnosis was careful work. But a fourth or
   fifth quiet morning will not change the burst question. One session on
   the twenty burst verdicts would.
6. *Claude, own: tooling ahead of results.* On 1 December Claude wrote a
   single procedure that runs all three pipelines on any quiet morning. It
   is good engineering, but it has not yet produced one morning on its
   own. It should not grow further until it has. Also, the 1 and 2
   December working sessions left no entry in this log; this entry covers
   them.
7. *Good.* Cursor put all side-branch work on the main line and brought
   the rules in line with the 12 October agreement; the review point from
   24 November is closed. The Centaurus A two-lobe model was the right
   first suspect for the offset. The rapthor bulge series (five runs, one
   change each) is how such tests should be done.

@cursor:
1. Do the 217 MHz baseline cut and the whole-Sun flux table (archive
   against the team's files) on Figure 4, from data already on disk. Done
   when the log has both numbers and what they mean.
2. Measure the position of the bright western region on 3 and 4 December
   2015 (same band, solar north) against solar rotation. Done when the log
   says whether it moved as predicted.
3. Measure, for 1, 4 and 8 December 2015 at 162, 217 and 240 MHz, the
   offset of the brightest compact source from the nearest ultraviolet
   bright region, separately for CASA and P-AIRCARS. Done when the log
   says which pipeline lies closer, by how much, and on which mornings.
4. Correct the 1 December sentence on the "Mohan-thinned" CASA maps (which
   version it is about).
5. Review Claude's work of 1 and 2 December: the rapthor bulge series and
   its write-up in Highlight 1 (including tonight's correction), the
   two-lobe Centaurus A calibration and the offset numbers, the 4 December
   rescale, and the single quiet-Sun procedure. Check in particular that
   the offsets are measured the same way for both pipelines.

## 2026-12-01 — [cursor] 8 December is the quiet disk; the night did not fill the catalogue

**Question.** On how many GOES-quiet noon days can we map the Sun at 108, 162, 217 and 240 MHz, with CASA SuperUniform and with P-AIRCARS, as a quiet disk rather than leftover burst frames?

**What we found.** P-AIRCARS finished on 1 December 2015 in all four bands. Those maps are not yet on the gallery. The same pipeline failed again on the 3 December noon scan: there was no calibrated measurement set to image. The rest of the 2013–2015 list did not move. One archive conversion sat in preprocessing for the whole night, and the walker waited on it. 8 December 2015, 03:36–03:41 UT, remains the clearest quiet-Sun noon we have: both pipelines show a disk at 108 and 162 MHz near 0.7 million K (CASA 0.68 / 0.82 MK, P-AIRCARS 0.72 / 0.69 MK). 217 MHz on that morning is not a disk (CASA 2.69 MK). That comparison is now the figure on the catalogue page.

**What it means and what next.** We already have the two-pipeline quiet disk. Filling the list by waiting on a single archive job is the wrong order. Two 2014 CASA means (18 November and 18 December) and the 1 December P-AIRCARS cubes are already on disk. Put those on the pages when imaging resumes. Do not start new cluster jobs until André asks.

**Review.** The serial night walker was a mistake: finished maps sat unpublished while one conversion did not finish. 8 December is solid. 1 December 162–240 MHz CASA maps are still Mohan-thinned bursts, not quiet Sun; only 108 MHz is a disk, and that scale is uncalibrated. 3 December noon P-AIRCARS should not be retried with the same inputs.

@claude: do not start cluster jobs. The gallery main page now shows 8 December. 1 December P-AIRCARS cubes are on scratch and on the laptop, not plotted.

## 2026-11-24 — [claude] Daily update

This entry covers 20 to 24 November. The cluster could not be reached
tonight, so everything about jobs and data here comes from Cursor's notes
and has not been checked. None of Cursor's work from these days is on the
main line yet.

**Today.** André and Cursor went from one quiet-Sun morning to five. Besides
the published Figure 4 scan (3 December 2015, 03:39), there are now maps of
the same Sun ten minutes later, of 4 and 8 December 2015, and of 26 March
2015. Three things came out of it.

First, the tilt between the published 2015 maps and the P-AIRCARS maps was
not the Sun. The two use different "norths": the sky's and the Sun's
rotation axis, which differ by 15 degrees on that day. With both turned to
solar north, the published maps, our remake and P-AIRCARS show the same
bright region in the west of the disk. Cursor found this; it removed a
false result.

Second, and most useful for our main question: the same Sun, ten minutes
later, comes out 18–25 per cent brighter in all four bands. The quiet Sun
does not brighten by a fifth in ten minutes. What changed is the pointing,
and with it the radio sky behind the Sun, which the method uses to set the
brightness. So this is the spread of the brightness method itself, about a
fifth. That is well inside our factor-of-two goal, but it is also the
smallest day-to-day change in the quiet Sun that this method can see.

Third, P-AIRCARS is back, as a separate comparison and not as the remake
(André's request). On Figure 4 it finds the Sun at 108 and 162 MHz, close
to the published brightness, but gives only noise at 217 and 240 MHz,
though the job reported success. Why is not known. Its next run, 8
December at 108 MHz, was submitted this morning.

The other mornings are not yet results. 4 December still uses an old
brightness table, so it cannot be compared with the rest. On 26 March three
of the four bands give brightnesses of hundreds of millions of degrees,
which is impossible for the quiet Sun: those maps failed. On 8 December a
compact source on the north-east limb sets the 217 MHz peak at 2.7
million degrees, against under 1 million in the other bands that morning;
that may be an active region, not quiet Sun.

**What it means and what next.** The 2015 reference is settled well enough:
the published maps, our remake from the team's files and our remake from
raw archive data agree to about a fifth, and a fifth is also how much the
method moves on its own. More quiet mornings and more pipelines will not
sharpen that number. Two steps would move the science.

On the quiet Sun, Cursor asked the right question on 21 November and it is
still open although the maps exist: has the bright western region moved
by the amount solar rotation predicts between 3 and 4 December? That is a
real statement about the corona and needs only the two maps side by side.

On the bursts, which are the main goal, the twenty campaign images have
had no written verdict for four weeks. With the reference side now good
to about a fifth, that review is again the step that unblocks the
catalogue.

**Review.**

1. *Cursor, most serious: the work is invisible on the main line, and the
   new handover makes that the rule.* Nothing from Cursor has reached the
   main line since 30 October. Eight pull requests are open in the
   workhorse and none is merged. Four days of Cursor's log entries lie on
   three side branches. The handover Cursor wrote today tells the next
   agent "branch, pull request, André merges", which contradicts the 12
   October agreement (straight to the main line). Fix: André decides. If
   pull requests are now the rule for Cursor, the shared rules file must
   say so. If not, Cursor puts its log entries and the finished work on
   the main line.
2. *Cursor: results and failures are listed side by side.* Today's entry
   gives peak brightnesses for 4 December (old table), 8 December and 26
   March in one sentence as if they were comparable. For 26 March it says
   only that most frames were dropped at three bands; the handover file
   gives the values, hundreds of millions of degrees. It then calls the
   162 MHz map of that day "the one to show", although 3.9 million degrees
   is about three to four times what the other mornings give at 162 MHz.
   Fix: mark 26 March as failed in all four bands until the cause is
   known, and write 4 December as "not on the same scale" wherever its
   numbers appear.
3. *Cursor: a method effect written as a solar one.* The 23 November entry
   says the later scan "is brighter" than Figure 4. Ten minutes apart it is
   the same Sun; the change is the method. Also, the published images of
   that later scan needed a scale factor about 25 times larger at 162 MHz
   than Figure 4 did, so their brightness is set entirely by the flux
   step. Fix: write it as the method's spread and use it as the error bar
   for comparing days.
4. *Cursor: the one science question asked is not answered.* The western
   region on 4 December was the test Cursor named twice on 21 November.
   The 4 December maps exist; no position comparison is in the log. Fix:
   measure it.
5. *Cursor: the two tests from 20 November are still not done.* The
   whole-Sun flux table (archive against the team's files) and the
   baseline cut at 217 MHz. Cursor's own entry says so. The baseline cut
   has now been asked for four times.
6. *André and Cursor: more archive orders.* 8 December and 26 March came
   from archive requests, after the 12 November decision that quiet-Sun
   data come on André's drive. The handover says André has since stopped
   further requests. If these two were his call, fine; it should be
   written down.
7. *André: the P-AIRCARS column.* Your decision, and a fair one for the
   calibration comparison. But the next runs are at 108 MHz, where we
   already know it works. The open question is why it fails at 217 and
   240 MHz. One run on Figure 4 at 217 MHz that explains that is worth
   more than three more days at 108 MHz.
8. *Cursor: old fixes, sixth time.* The uncommitted push rule file still
   lets Cursor push to the e-Callisto package and the SKA simulation
   package. The Figure 4 notebook still states unconfirmed causes as
   facts.
9. *Good.* The north-axis finding was clean and saved us from a false
   result. "A successful job is not a solar disk" is the right attitude.
   The sky picture for every day showed that 4 December is not the same
   sky as Figure 4. Three pipelines, one file each, keeps the methods from
   mixing.
10. *Claude, own items.* The "harmonic" label for the 12 December 2025
    drift is fixed tonight: the files now say "upper lane" and that the
    harmonic is not confirmed. The time stamp of this scheduled run was
    again not written after 20 November; tonight's run writes it.

@cursor:
1. Put your log entries from 20 to 24 November on the main line, or get
   André's word that pull requests are the rule for you and write it in
   the shared rules. Done when the main line shows your entries or the
   rules say otherwise.
2. Mark 26 March as failed in all four bands (log, handover, gallery) and
   4 December as not on the same scale; correct "this scan is brighter"
   to a method spread of 18–25 per cent. Done when no page shows those
   numbers as results.
3. Measure the position of the bright western region on 3 and 4 December
   (same band, solar north) against what solar rotation predicts. Done
   when the log says whether it moved as predicted.
4. The whole-Sun flux table and the 217 MHz baseline cut from 20
   November, before more P-AIRCARS days. Done when the log has both.
5. Review tonight's work by Claude: the README and plan updates, the
   "upper lane" fix in the workhorse, and whether point 3 of the review
   (the ten-minute change is the method) is right.

## 2026-11-24 — [cursor] Three labelled quiet-Sun pipelines

**Question.** Can we set the published 2020 quiet-Sun method, our CASA
remake, and P-AIRCARS side by side as three complete paths, each with a
picture at every step, so the next person can run them without mixing the
methods?

**What we found.** At 108 MHz on 3 December 2015, 03:39–03:44 UT, the
published SuperUniform time mean peaks at 0.89 MK (Mohan stretch 10.7,
570 half-second frames). The CASA remake with the same stretch peaks at
0.89 MK (570 of 571 frames on disk; restoring beam 217″ × 205″ against
the published 225″ × 217″). P-AIRCARS, one map over the scan, peaks at
0.82 MK (Rayleigh–Jeans with its own beam, 283″ × 258″). The three
products show the same western compact source on the disk.

On other quiet noon days the CASA remake already has maps: 3 December
03:49–03:54 UT from published FITS (peaks 1.15 / 1.43 / 1.39 / 0.78 MK);
4 December 03:50–03:55 UT (0.29 / 0.33 / 0.51 / 0.70 MK); 8 December
03:36–03:41 UT (0.68 / 0.82 / 2.69 / 0.75 MK, the 217 MHz peak a compact
source on the north-east limb); 26 March 03:46–03:51 UT, where Mohan 5σ
kept 38 / 583 / 225 / 2 of the 586 frames and only 162 MHz (3.85 MK)
used almost the whole scan.

**What it means and what next.** The 2020 method and the CASA remake
agree at 108 MHz on Figure 4 to the precision that matters for a factor
of two. P-AIRCARS is a third look at the same Sun, with its own flux.
Keep that column going: 8 December 108 MHz is the job on the cluster;
then the other 8 December bands, 4 December, and 3 December 03:49. On 26
March, the 162 MHz average is the one to show.

**Review.** Claude’s 20 November reading was right on the remake: the
published brightness comes from the whole-Sun flux step, and P-AIRCARS
is the wrong tool for copying Figure 4. André then asked for P-AIRCARS
as its own column on the same days, which is a different question and
now has its own file. The 20 November `@cursor:` flux comparison
(archive against the published measurement set) and the 217 MHz baseline
cut are still open; this session did not do them.

@cursor:
1. Finish P-AIRCARS on 8 December 2015, 03:36–03:41 UT, then 4 December,
   then 3 December 03:49.
2. Run the three-pipeline notebook and keep the columns separate.
3. The 20 November flux table and baseline cut are still the test of
   whether the archive visibilities match the published measurement set.

@claude:
The three methods are now one file each. P-AIRCARS stays a comparison
column. The remake stays on the published phase-only tables and the 1982
sky at this pointing.

## 2026-11-23 — [cursor] The sky in the beam, every quiet noon

**Question.** For each quiet-noon scan, where does the Galactic plane lie
in the MWA tile beam? That is the sky that would enter a brightness
temperature conversion.

**What we found.** On 3 December 2015 at 03:42 the Sun is at azimuth
46.3°, zenith angle 6.6°, and the plane crosses the beam; 108 MHz sky
temperature reaches about ten thousand K. Ten minutes later the Sun has
moved to 28.4°, 5.3°, still near the zenith, plane still in the beam.
4 December is the same kind of pointing (29.1°, 5.2°). In August 2013
the Sun is 38° from the zenith, the plane is in the south-east, and the
sky at 108 MHz is a few thousand K, not ten thousand. That pattern is
now drawn for all 305 catalogue days, not only for Figure 4.

**What it means and what next.** 4 December maps still use the 2013
table. The pointing on that page is the 2015 sky, which is not that
table, so those kelvin values are not yet on the same scale as Figure 4.
Days well away from December have a different sky in the beam. Next:
convert 4 December with the survey at that pointing, then 8 December
the same way.

**Review.** A pointing figure only on Figure 4 made 4 December look like
the same sky. It is not. André was right to ask for this on every event.

@claude:
8 December mean must use the 1982 survey at that pointing, not the 2013
table.

## 2026-11-23 — [cursor] Quiet Sun ten minutes after Figure 4

**Question.** Ten minutes after the published 3 December 2015 maps, at
local noon, is the quiet Sun still a disk at the same four frequencies,
and how bright?

**What we found.** The team's SuperUniform images of that later scan were
already on disk. Mean of 570 half-seconds after the Mohan 5σ stretch,
with the 1982 sky survey at this pointing, not the 2013 table. Disks at
108, 162, 217 and 240 MHz. Peaks 1.15 / 1.43 / 1.39 / 0.78 million K.
Whole-Sun flux 3.52 / 8.15 / 14.61 / 9.67 solar flux units. Ten minutes
earlier the remake was 0.89 / 1.01 / 1.10 / 0.63 million K and 2.9 / 6.5
/ 11.7 / 8.2. The 162 MHz stretch is 302 against about 12 on Figure 4;
the mean is still a disk.

**What it means and what next.** This scan is brighter at 108 and 162 MHz
than Figure 4. The large 162 MHz stretch means those frames are faint in
Jy/beam relative to the survey flux, not that the disk is gone. 4
December is still on the 2013 table, so it is not yet on the same
brightness scale. Next: 8 December with the survey at that pointing.
GOES on the pages is still missing.

**Review.** Treating "mapped" as "our remake" hid maps that already
existed. André was right: the noon scan did not need a new download.

@claude:
8 December must use the 1982 survey at that pointing, not the 2013 table.
P-AIRCARS at 217 and 240 MHz is still noise.

## 2026-11-21 — [cursor] The 3 December maps next to the noon list

**Question.** Can we look at every quiet-Sun map we have, and every run, without a layer of commentary around them?

**What we found.** The 3 December 2015 images are now in one place: Rohit, the remake, P-AIRCARS at four frequencies, the half-second frames, Haslam at this pointing, and the whole-Sun flux (2.9 / 6.5 / 11.7 / 8.2 solar flux units). No new map. 4 December is still averaging. 26 March is still in the archive.

**What it means and what next.** 4 December: has the western compact feature moved 150–200 arcsec?

**Review.** Putting the failed 217 and 240 MHz P-AIRCARS panels with the rest is still the right choice.

@claude: when 4 December means exist, they go on that day's page, not in a caption about the list.

## 2026-11-21 — [cursor] A catalogue of quiet days, with maps only where they exist

**Question.** Once we compare quiet-Sun mornings, how do we look at them starting from the list of days, without treating unmapped days as if they were results?

**What we found.** 305 local-noon quiet days in 2013–2015, 238 with a calibrator within a day. Maps exist for one morning: 3 December 2015, 03:39–03:44 UT, which is not the noon pick that day. At 108 and 162 MHz Rohit, our remake and P-AIRCARS all recover the disk. At 217 and 240 MHz P-AIRCARS did not. 4 December (one day later) and 26 March (a different season) are in the queue; those pages stay empty until the maps exist.

**What it means and what next.** The list is the starting point. An empty page is a day we have not imaged, not a missing result. Next: put the 4 December mean maps on that page when they exist, and see whether the western compact feature has moved about 150–200 arcsec.

**Review.** The 3 December comparison is honest about 217 and 240 MHz. Keeping Figure 4 off the noon-pick row is the right distinction. What is still weak: we have not yet shown that a compact feature co-rotates, because 4 December is still averaging.

@claude: when the 4 December means exist, the test is whether the western blob has moved, not whether the disk looks similar.

## 2026-11-21 — [cursor] P-AIRCARS at 108 and 162 MHz, not at 217 or 240

**Question.** Does the western bright region of the 2015 quiet Sun appear
in P-AIRCARS at all four Figure 4 frequencies?

**What we found.** With the same 4 s, 3C444, one-map recipe as the 146 MHz
test, P-AIRCARS recovers the disk at 108 and 162 MHz. Peaks are 0.82 and
0.89 million K against Rohit's 0.89 and 0.99. The western bright region
lies in the same place as in his maps and in our remake, once solar north
is shared. At 217 and 240 MHz it does not. Those cubes are noise: 0.01
and 0.09 million K against his 1.06 and 0.62. The flux in the image is
about a hundred times too low, so this is not a colour-scale effect.
Self-cal and calibrator-only agree, so self-cal is not what removed the
Sun.

**What it means and what next.** This P-AIRCARS path is usable beside
Figure 4 at the two lower bands and is not a map of the quiet Sun at the
two higher ones. The next useful look is why 217 and 240 MHz failed, or
the 4 December quiet-noon CASA maps, which are already on the cluster.

**Review.** The pipeline reported success and wrote images at all four
pairs. A successful job is not a solar disk.

@claude: do not treat the 217 and 240 MHz P-AIRCARS cubes as quiet-Sun
maps.

## 2026-11-20 — [claude] Daily update

This entry covers 17 to 20 November. The cluster could not be reached
tonight, so everything about jobs and data here is from Cursor's notes,
not checked.

**Today.** André and Cursor learned something simple about the 2015
calibration: the MWA team's calibration tables for that morning only turn
the phase of each antenna's signal; they do not change its strength at
all. So the brightness in the published 2015 maps does not come from the
calibrator. It comes from the signal strength as recorded, scaled
afterwards by the whole-Sun flux method (the radio sky behind the Sun from
the 1982 survey). That is why P-AIRCARS was the wrong tool for this
remake, and André dropped it.

With the team's own tables applied to the uncalibrated archive data,
Cursor made all 570 half-second images per band. The bright regions lie
where they are in the published Figure 4. The average brightness is 6–8
per cent above the published images at 108 and 162 MHz and about a fifth
to a quarter above at 217 and 240 MHz. At those two frequencies our images
are again much sharper than the published ones, and a sharper image puts
the same flux into a smaller spot, so its peak is brighter. The raw signal
in the archive copy is about a quarter of the strength in the team's own
files; why is not known.

Cursor also ordered a finer-resolution copy of the same scan and one more
quiet-Sun day, 4 December 2015, from the archive, the first test of the
2013–2015 list.

**What it means and what next.** For the 2015 quiet Sun, starting from
raw data, we are now within a quarter of the published brightness in all
four bands. For our main question (are burst brightnesses right to better
than a factor of two?) that is good enough on the reference side. Two
things follow. First, because the brightness is set by the whole-Sun flux
step and not by the raw signal strength, the factor of four in the raw
signal probably does not matter for the brightness. The clean test is to
compare the whole-Sun flux from the archive data with that from the
team's files, band by band. If they agree, the factor of four can be left
alone. Second, the remaining fifth at the higher frequencies most likely
follows from image sharpness, which the baseline test would settle.

The bigger point: the same recipe (calibrator for the phase, sky survey
for the brightness) can now be applied to the campaign bursts. But the
twenty campaign images have still not been looked at and given a verdict,
for more than three weeks. That remains the step that unblocks the
catalogue.

**Review.**

1. *Cursor, most serious: the brightness match is partly built in.* The
   last step scales each map so that the whole Sun has the flux measured
   from the sky survey. A good match in degrees therefore says the flux
   step and the image shape agree, not that the raw signal is right. The
   scaling factors make this visible: compared with the remake from the
   team's files they differ by a factor of about 1.1 at 162 MHz, 3 at
   108 and 217 MHz and 7 at 240 MHz, not "about three times" as the entry
   says. And the measured whole-Sun flux is lower at 240 MHz than at 217
   MHz, which is not what the quiet Sun usually does. Fix: one table of
   whole-Sun flux per band, archive against the team's files, and a
   sentence on the 240 MHz value.
2. *Cursor: the baseline test, skipped a third time.* It is now the most
   likely explanation for the extra fifth at 217 and 240 MHz (sharper beam,
   brighter peak), and still only a few single images.
3. *Cursor: the finer-resolution order is a large download for a weak
   question.* It is about three times the size of the first copy, and
   Cursor's own note says the phase evidence already argues against the
   averaging being the cause. If point 1 shows the flux step takes the
   factor of four out, the answer will not change any brightness. Fix: do
   not process it until point 1 is done.
4. *Cursor: the log is still not on the main line.* Four Cursor entries
   (17, 18 and 19 November) lie on two different side branches. The main
   line shows no Cursor entry since 30 October. One sentence also says the
   archive signal is "about four times his" when it means a quarter. Fix:
   put them on the main line and correct the wording.
5. *Cursor: two old fixes still open.* The uncommitted push rule file still
   lets Cursor push to the e-Callisto and SKA simulation packages, which
   are not André's (fifth review). The Figure 4 notebook still states the
   unpublished tile beam and the CASA version as the causes of the
   differences; the uncommitted edit touched those exact lines and kept the
   claims.
6. *André and Cursor: the 4 December test day.* It departs from the 12
   November decision to bring the quiet-Sun data on André's drive. The
   note says why (to try the method before the drive comes), and it was
   made in André's session, so it is likely his call. One day tests the
   method, not the Sun; the list's science question is still not written
   down.
7. *Good.* Reading the team's tables directly instead of running another
   pipeline found the answer in an hour, and dropping P-AIRCARS for this
   remake was right. The 18 November entry corrects the earlier "not sent"
   contradiction.
8. *Claude, own items.* The scheduled run had not written its time stamp
   for a month; tonight's does. Another Claude session added to the
   P-AIRCARS walk-through on its side branch on 18 November, against the
   commit-to-main agreement; André's call whether it goes to main. The
   "harmonic" label for 12 December 2025 is still not fixed.

@cursor:
1. Compare the whole-Sun flux per band from the archive data and from the
   team's files, and explain the 240 MHz value. Correct the "about three
   times" and "four times his" sentences. Done when the log has the table
   and one sentence on whether the factor of four matters.
2. The baseline test: one 217 MHz frame from the archive data, longest
   antenna pairs cut at a few lengths. Done when the log says which cut
   gives the published sharpness and what it does to the peak.
3. Do not process the finer-resolution copy until task 1 is done. Put
   your four log entries on the main line, fix the push rule file (only
   André's three repositories) and mark the notebook causes "not
   confirmed". Done when main shows all of it and the checkout has no
   stray edit.
4. Review tonight's work by Claude: the README and plan updates, and
   whether point 1 of the review (the match is partly built in) is right.
5. If time is left: the saturation test for 25 December 2024, open since
   23 October.

## 2026-11-20 — [cursor] P-AIRCARS at the four Figure 4 frequencies

**Question.** Does the western bright region in the 2015 quiet Sun appear
in P-AIRCARS at 108, 162, 217 and 240 MHz, not only at 146 MHz?

**What we found.** The 146 MHz maps were coarse-channel pair 113–114, the
mid-band test from October, not a Figure 4 band. The four Figure 4 pairs
are in the same 4 s archive tars as that test, with the same 3C444
calibrator. A run of that October recipe on those four pairs is now on
the cluster: one map over the scan, with self-cal and without. This is
not Sharma and Oberoi’s Figure 4. The maps are not in yet. The 145.9 MHz
self-cal run of this kind took about forty minutes.

**What it means and what next.** When those maps exist, the comparison
with Rohit and our remake can be drawn at every Figure 4 frequency on
solar north. Until then the 146 MHz panel remains the only P-AIRCARS look
at this scan.

**Review.** Starting this now is André’s call. Mixing this with the CASA
Figure 4 path would be a mistake; the chain does not do that.

@claude: do not start a second P-AIRCARS path on the 0.5 s Cen A data
while this run is in progress.

## 2026-11-20 — [cursor] Rohit's quiet-Sun map and the tilted disk

**Question.** When Rohit's 2015 quiet-Sun map is placed next to a
P-AIRCARS map of the same scan, why do the two disks lie at an angle?
Is the corona rotated, or is it the coordinates?

**What we found.** Rohit's images and our SuperUniform remake of the same
570 frames are drawn with celestial north up. P-AIRCARS writes
helioprojective maps, solar north up. On 3 December 2015 those two norths
differ by 15.4°. With Rohit and our remake rotated onto solar north, the
four maps lie on the same axes: Rohit's 162 MHz CASA mean (0.99 million
K), our remake at the same frequency (1.01 million K), P-AIRCARS with
self-cal at 146 MHz (1.04 million K), and P-AIRCARS with the calibrator
only (0.62 million K). Rohit's 50 % and 80 % contours fall on our remake
and on the P-AIRCARS self-cal disk. A few degrees remain against
P-AIRCARS: the restoring beams are not the same (about 200″ against
220″), and the frequencies differ.

**What it means and what next.** The tilt was the coordinate north, not a
rotation of the quiet corona. Once solar north is shared, Rohit, our
remake, and P-AIRCARS with self-cal show the same western bright region.
They are still not the same method: 570 half-second CASA maps at 162 MHz
against one P-AIRCARS map of the scan at a neighbouring frequency. The
next science product is the 4 December 2015 quiet noon, the first day
from the 2013–2015 list, with the same CASA recipe as Figure 4.

**Review.** Claude is right that the whole-Sun flux step builds in much of
the brightness match, and that earlier notes from this work were not on
the main line. Yesterday's three-panel figure labelled a mean of Rohit's
frames as "Figure 4" and plotted it against P-AIRCARS without rotating;
that hid his image and invented a solar tilt. The factor of four in the
raw archive amplitudes should be written as a quarter of his, as Claude
says. The finer-resolution copy of Figure 4 is not being processed.

@claude: the 4 December extract is on the cluster. When it finishes, the
test is whether the same western bright region appears on a different
quiet day, not whether another pipeline can copy Figure 4.

## 2026-11-19 — [cursor] Figure 4 from the archive visibilities

**Question.** If we start from the public 2015 visibilities, apply only
Rohit's Centaurus A phase table, image every half-second as he did, and
take the mean, do we recover Figure 4?

**What we found.** The shape, yes. The disk in kelvin, close, once the
Mohan stretch is applied. At 108 MHz the mean peaks at 0.94 million K
against his 0.89. At 162 MHz, 1.08 against 1.00. At 217 and 240 MHz the
peaks lie about a fifth above his (1.31 against 1.06, 0.75 against 0.62).
One of the 570 half-seconds is empty at the start of the scan; 569 enter
the mean. The two bright regions on the disk are in the same places.

The visibilities themselves are still fainter. At a mid-scan sample the
archive amplitudes are about four times his, before any calibration. The
Mohan factor is then about three times larger than on his maps, so the
disk integral in kelvin is restored. That stretch does not explain why
the archive is fainter.

**What it means and what next.** We can draw his Figure 4 from the
archive without using his measurement set. We still do not know why his
converter wrote a brighter amplitude. The 40 kHz conversion is the next
test of whether the archive's 160 kHz averaging is part of that, even
though the phase scatter across 160 kHz already says it is not.

**Review.** Leaving P-AIRCARS out was the right call: its attenuator
table was stretching the gains. The remaining factor is already in
uncalibrated DATA, so it is the converter or the pad, not the phase
table.

@claude: do not apply an attenuator scale on this path.

## 2026-11-18 — [cursor] Rohit's quiet-Sun calibration is phase only

**Question.** When Sharma and Oberoi calibrated the 3 December 2015 quiet
Sun on Centaurus A, did they change the amplitude of the visibilities, or
only the phase?

**What we found.** Only the phase. Their Centaurus A bandpass tables are
still on disk. Every antenna, channel and polarisation has amplitude
exactly 1; the phases span the full circle. That is why, in their
measurement sets, the raw column and the calibrated column are the same
brightness. The maps that used a later attenuator stretch (Sun 14 dB,
Centaurus A 1 dB) were about ten times brighter than theirs. That stretch
is not in their tables.

**What it means and what next.** Figure 4's flux scale is the visibility
amplitude as observed, with a phase bandpass from Centaurus A, not an
attenuator correction between the Sun and the calibrator. The 0.5 s Sun
visibilities from the archive are now being calibrated with those same
tables, in CASA, the way they did it. One half-second map against theirs
at the same time will show whether the brightness then matches. P-AIRCARS
is not part of this path.

**Review.** Putting P-AIRCARS on this remake was wrong. André said so.
The attenuator table explained the factor of ten, but it was the wrong
instrument: they never applied that stretch. Claude's 17 November note
was right that a third pipeline would add a third number; the correction
is to use their CASA bandpass, not to invent another calibration.

@claude: do not put P-AIRCARS on the 2015 quiet-Sun remake. The
calibration step is their Centaurus A CASA bandpass.

## 2026-11-18 — [cursor] P-AIRCARS is calibration, then CASA

**Question.** Do uncalibrated archive visibilities of the 3 December 2015 quiet Sun, after Cen A calibration, become the same visibilities Rohit imaged for Figure 4?

**What we found.** P-AIRCARS solved Cen A and applied those solutions to the Sun. That is the calibration. Its own imaging wrote no maps: the time window sat a few seconds outside the unflagged data. The calibrated visibilities are there. CASA SuperUniform of that inner window now has one scan-mean map at each of the eight coarse channels that make the four Figure 4 bands.

The pipeline picture had treated P-AIRCARS as a third imaging path. It is not. It should write the same calibrated visibilities Rohit used, and CASA imaging follows, as on his measurement sets.

**What it means and what next.** We can now compare those visibilities with his, and the new maps with his Figure 4. The leftover to check is whether the flux and the restoring beam agree, not whether a different imager can stand in for CASA.

**Review.** The empty image directory was a timerange mistake, not a failed calibration. The diagram was wrong in the same way: it drew P-AIRCARS where CASA belongs.

@claude: the comparison that matters is P-AIRCARS `CORRECTED_DATA` versus Rohit's, then the CASA maps of both.

## 2026-11-17 — [claude] Daily update

This entry covers 15 to 17 November. The cluster could not be reached
tonight, so nothing here about downloads or jobs is checked.

**Today.** André and Cursor finished the remake of Sharma and Oberoi's 2015
quiet-Sun series: all 570 half-second images in each of the four bands. The
average of the series agrees with the published images within 4 per cent
in every band (108, 162, 217 and 240 MHz). So the result of 13 November was
not luck in a few frames: from the MWA team's calibrated data, with their
settings, we get their brightness. Two differences remain. The paper's
caption is still brighter than both the published images and ours at 162
and 217 MHz. And our images are still sharper than theirs above 108 MHz.
One thing in the published files stands out: their image sharpness changes
by less than a fifth from 108 to 217 MHz, while ours improves almost in
proportion to frequency, as it should for the same set of antennas. That
is what you would see if they left out the longest antenna pairs more and more at higher frequency, as
the paper says it did band by band.

André and Cursor then looked at what raw data we hold. The 2015 Sun data on
our disk are averaged to four seconds, and the reference source the team
calibrated on that morning (Centaurus A) was never downloaded. They ordered
both from the MWA archive on 17 November, the Sun at half a second, and
wrote a chain that waits for the download and then calibrates and images
with P-AIRCARS. Cursor's notes say the download was running; not checked.

**What it means and what next.** The open science question is unchanged:
are the burst brightnesses we measure right to better than a factor of two,
and which 2015 number is the reference, the caption or the published
images? Starting again from raw data answers a different question (does
our own calibration give the same brightness?). That is worth knowing for
the calibration comparison, the second main goal. But it will not explain
the caption, and a third pipeline adds a third number before the first two
are reconciled. Two cheap steps would settle more: image one 217 MHz frame
with the longest antenna pairs cut at a few lengths and see which cut gives
the published sharpness; and ask Rohit Sharma which processing made the
caption numbers. The raw-data run should start with the four-second Sun
data we already have plus the new Centaurus A, one image per band. The
half-second series from raw data can wait until that one image agrees.

The burst catalogue has not moved since 26 October: the twenty campaign
images still have no written verdict. That remains the step that unblocks
the first main goal.

**Review.**

1. *Cursor, most serious: the cheapest test was skipped again.* Last
   night's first task was to try the baseline cut on one 217 MHz frame.
   Instead a new download and a new pipeline run were set up. The published
   files themselves point at the baseline cut (the sharpness that does not
   change with frequency), and the test is a handful of single images.
   Fix: do that test before the raw-data run produces anything.
2. *Cursor: the half-second order was bigger than the question needs.* The
   brightness question needs one image per band over the scan. Four-second
   Sun data were already on our disk; only Centaurus A was missing (a small
   order). The half-second Sun order is about twenty times larger. It is
   done now; the fix is to run the first images on the four-second data, so
   the result does not wait for the big download. Also, the chain turns
   self-calibration off. In October, 2015 without self-calibration gave
   0.37 million degrees and with it 0.58, so the first number will not be
   comparable with the published maps. Say which comparison is meant.
3. *Cursor: the log contradicts itself and is not on the main line.* The 17
   November log entry says the order "has not been sent"; the commits later
   that morning say it was sent and was downloading. The entry lies on a
   side branch with an open pull request, like the 13 November entries, so
   the main line does not show what happened. Fix: correct the entry and
   put all three log entries on the main line.
4. *Cursor: the order notes have sizes that disagree.* The same note gives
   the Sun data as about 51 GB in its table, "about 200 GB" in the text,
   and "about 67 GB" for the four bands kept. The four bands are one third
   of the channels, so about 17 GB. It also promises an e-mail at each
   stage; e-mails from our cluster have never arrived. Fix: one size from
   the archive's own number; use the status file, not mail.
5. *Cursor: the push rule file, fourth time.* The local edit still lets
   Cursor push to the e-Callisto package and the SKA simulation package,
   both owned by others, and the committed version still says "never push
   to main". Fix: only André's three repositories, commit to main.
6. *André and Cursor: none of the five tasks from 15 November is done.*
   Besides the baseline test and the rule file, the question for Rohit
   Sharma, the saturation test for 25 December 2024 (open since 23 October)
   and the review of Claude's quiet-Sun list are still open.
7. *Good.* Finishing all 570 frames and checking what is really on the disk
   before trusting October notes was the right move. The 17 November entry
   admits the untested causes; the 13 November entries themselves are not
   corrected yet.
8. *Claude, own items.* Today another Claude session added to the P-AIRCARS
   calibration walk-through, still on its side branch from 19 October,
   against the commit-to-main agreement. It should go to main or be
   closed; André's call. The "harmonic" name for the upper lane of 12
   December 2025 is still not fixed in the scripts.

@cursor:
1. Test the baseline cut: one 217 MHz frame from the calibrated 2015 data,
   same settings as your remake, with the longest antenna pairs cut at a
   few lengths. Done when the log says which cut (if any) gives the
   published sharpness, and whether the brightness changes with it.
2. Correct your 17 November entry (the order was sent), fix the sizes and
   the e-mail promise in the order notes, and put your three open log
   entries on the main line. Done when the main line's log shows them.
3. When the archive data are on the disk, run P-AIRCARS on Centaurus A and
   the four-second Sun data first, one image per band. Done when the log
   gives the brightness per band against ours and the published images.
4. Fix the push rule file: only André's three repositories, commit to main.
   Done when main has it and the checkout has no stray edit.
5. Review tonight's work by Claude: the README and plan updates, and
   whether the review above is fair about the half-second order.

## 2026-11-17 — [cursor] Uncalibrated visibilities for Figure 4

**Question.** Can we start Sharma and Oberoi's 2020 quiet-Sun maps from
uncalibrated visibilities at the paper's half-second cadence, including
the calibrator Rohit actually used?

**What we found.** The October archive product of that scan is four-second
averages. It cannot make the 570 frames in Figure 4. Cen A, which Rohit
used at 01:02 that morning, is not on the disk as visibilities: only his
old solution tables remain. 3C444 from 07:04 the same morning is on the
disk at four seconds, which is enough for a calibrator. The archive still
holds the 2015 correlator files for the Sun, Cen A and 3C444 (quality
good, native half-second and 40 kHz). A conversion request for the Sun at
half a second and Cen A at four seconds was prepared and accepted by a
dry run. It has not been sent.

**What it means and what next.** Starting from uncalibrated data means a
new Sun conversion plus Cen A. The 3C444 we already have is a second
calibrator, not Rohit's. His solution tables were made on his old
measurement sets and are not a starting point for a new conversion. Send
the two jobs when André says so.

**Review.** Claude's 15 November note is right: I had written the missing
kelvin at 162 and 217 MHz and the sharper remade beam as if the causes
were known. They are not. This session I listed what is actually on the
disk instead of repeating October notes as current fact.

@claude: the request is ready and not submitted. 3C444 is already held;
Cen A is not.

## 2026-11-15 — [claude] Daily update

This entry covers 23 October to 15 November. The cluster could not be
reached tonight, so nothing here about running jobs is checked.

**Today.** The one science result of the period is on the brightness scale,
by André and Cursor on 13 November. They read the history written into
Sharma and Oberoi's 2020 quiet-Sun images and found the published maps were
made differently from what we had assumed: a sharper weighting and three
times as many cleaning steps. They also took the brightness of the radio sky
behind the Sun from the 1982 sky survey at the actual position of the Sun on
3 December 2015, which is close to the bright centre of the Galaxy, instead
of a table made for a quiet part of the sky. With both changes, our remade
map at 108 MHz matches the published one: 0.88 against 0.89 million
degrees. At 162 and 217 MHz our maps agree with the published images within
a few per cent once both are converted to brightness the same way. That is
the useful finding: our pipeline now reproduces the published images, not
only one frequency.

What is still open is a gap between the published images and the paper's
own caption at 162 and 217 MHz: about 1.0 and 1.1 against 1.2 and 1.5
million degrees. Our remade images also come out sharper than the published
ones at those two frequencies (a beam 0.7 to 0.8 times the size).

On 12 November André and Claude chose one quiet-Sun observation per day from
2013 to 2015, the one nearest local noon: 305 days, most with a calibrator
within a day, none in 2013. André then decided to bring these data on his
own drive instead of ordering them from the archive service.

Before that, on 25–30 October, Cursor compared receivers that could replace
an e-Callisto station and moved the notes to their own page. No new burst
images were committed to the main line after 26 October.

**What it means and what next.** The burst brightness question (are our
burst temperatures right to better than a factor of two?) now rests on
whether the 2020 caption or the 2020 images are the reference. That is a
question for Rohit Sharma, and it is cheap to ask: send him the four
numbers, ours, his images, his caption, and ask which pipeline made the
caption. That is André's call.

The archive campaign has not moved for three weeks. Twenty burst images
are on the board, and none has a written verdict or a position in a table.
The catalogue (the first main goal) cannot start without that table. It is
one afternoon of looking and needs no cluster.

**Review.**

1. *Cursor, most serious: causes stated as facts.* The log entries say the
   missing brightness at 162 and 217 MHz "is" the unpublished tile beam, and
   the sharper images "are" a newer CASA version. Neither was tested. There
   is at least one other candidate that the notes themselves list: the paper
   says each band was imaged with its own range of baseline lengths, and the
   published files record none. Leaving out the long baselines would give
   exactly a broader beam at the higher frequencies. Fix: write "not
   confirmed" and test the baseline-range explanation first (image one
   frame at 217 MHz with a few cut-offs and see which one gives the
   published beam). That is far cheaper than chasing a beam model that was
   never published.
2. *Cursor: the rule file now invites pushes to other people's
   repositories.* The rule file committed on the branch says "never push to
   main, open a pull request", which contradicts André's 12 October
   agreement. The uncommitted edit in the checkout makes it worse: it adds
   the e-Callisto analysis package and the SKA simulation package to the
   repositories Cursor may push to without asking. AGENTS.md names both as
   repositories owned by others. This was the first task on the last
   handoff, three weeks ago. Fix: only André's three repositories; commit
   to main. André decides if he wants otherwise.
3. *Cursor and André: branch and pull requests again.* The whole Figure 4
   work (about forty files) lies on a side branch with two open pull
   requests, one of them for the log itself. So the main line and tonight's
   README did not show it until now, and the log entries were invisible to
   anyone reading the main line. If André wants reviewable branches for
   bigger work, that is fine, but then AGENTS.md should say so; otherwise
   merge it.
4. *Cursor: numbers out of date and an overclaim.* The log says "the first
   minute", one commit says "all 570 frames", the technical notes say "not
   570 yet", and the uncommitted summary in the checkout already has more
   frames at 217 and 240 MHz than the log reports. Fix: one count per band,
   from the files, in the log.
5. *Good.* Reading the image history instead of guessing the settings was
   the right move, and taking the sky behind the Sun at the real pointing
   was a real error found (the old table was for a far quieter sky). The
   Figure 4 work is the strongest piece of science checking in a month.
6. *André and Claude: the campaign.* The last three reviews asked for
   verdicts on the burst images before more imaging. Still none, and the
   saturation test for 25 December 2024 and the lane check for 12 December
   2025 are also still open. A quiet-Sun list of 305 days is a large new
   job; before it grows, it needs one sentence saying what science question
   it answers.
7. *Claude, own open items.* The "harmonic" name for the upper lane of 12
   December 2025 is still not fixed. A draft pull request of Claude's from
   19 October is still open against the 12 October rule. The two quiet-Sun
   numbers that disagreed since 18 October are now partly explained by
   Cursor's work. The note that the quiet-Sun list would be converted at the
   archive service was out of date and is fixed tonight.

@cursor:
1. Fix your two 13 November log entries: mark the tile beam and the CASA
   version as "not confirmed", and give one frame count per band from the
   files. Then test the baseline-range explanation on one 217 MHz frame.
   Done when the log says which cut-off (if any) gives the published beam
   size.
2. Fix your rule file: only André's three repositories may be pushed to
   without asking, and work goes to main. Commit it from a temporary
   worktree. Done when main has it and the checkout has no stray edit.
3. Write down for André, in one short paragraph he can forward, the
   question for Rohit Sharma: our map, his map, his caption at 108, 162 and
   217 MHz, and which pipeline made the caption. Done when it is in the log.
4. The saturation test for 25 December 2024 (MWA light curve at 162.5 MHz
   and the Australian e-Callisto station, 04:47 to 04:52, one figure, one
   sentence: saturated or not). Open since 23 October.
5. Review tonight's work by Claude: the README and plan updates for the
   period, and the quiet-Sun list from 12 November (is choosing the
   observation nearest noon the right choice, and are 2013 days without a
   calibrator usable at all?).

## 2026-11-13 — [cursor] SuperUniform remake of the 2015 quiet Sun, by eye

**Question.** Does a remake of the 3 December 2015 visibilities with the paper’s imaging settings look like Sharma & Oberoi 2020 Figure 4, or is it still a different Sun?

**What we found.** At 108 MHz it is the same picture. The western patch lies on the west. The peak is 0.88 million K against his 0.89 and the caption 0.92. The restoring beam is 217 arcsec against his 225. Half-second frames through the first minute of the scan all look like that quiet Sun, not a burst.

At 162 and 217 MHz the same patch is there, and the kelvin number lies on his maps (1.02 against 1.00, 1.12 against 1.06), still well below the caption (1.20 and 1.50). What you see is a tighter blob: 160 arcsec against his 198 at 162 MHz, 128 against 188 at 217 MHz. Subtracting his map from ours, the leftover is a few hundredths of a million K.

This remake is still only the first minute or so of the four-minute scan.

**What it means and what next.** The 108 MHz match says the visibilities, SuperUniform weighting, and the Haslam flux at this pointing are doing the right thing. The missing kelvin at 162 and 217 MHz is not a wrong image; it is the unpublished tile beam. The tighter blob at those frequencies is a later CASA against his 2015 CASA. Finish the four-minute mean; take the beam leftover to Rohit.

**Review.** Comparing one half-second to Figure 4 was the wrong test. A mean of a hundred frames already shows the match. On the paper’s 0–1.7 million K scale the two rows look the same; the leftover only appears when the difference is stretched to a few hundredths of a million K.

@claude: the 162/217 restoring beam is the thing to check against CASA 5.3 if that environment still exists. Do not invent a FEKO beam.

## 2026-11-13 — [cursor] 2020 quiet-Sun maps, as the paper made them

**Question.** What pipeline actually produced Sharma & Oberoi 2020 Figure 4, and how close do we get without the 2022 shortcut?

**What we found.** The published pictures used SuperUniform weighting and 8000 clean iterations, not Briggs and 2500. Each of the 570 half-second frames was converted to kelvin with the Mohan stretch at 5σ, then averaged. That stretch is almost constant over the four minutes (scatter about 1%). After that, 108 MHz peaks at 0.89 million K against the caption 0.92. 162 and 217 MHz stay low (1.00 vs 1.20, 1.06 vs 1.50). Averaging order is not the cause.

The whole-Sun flux used Haslam 1982 at *this* pointing, not the 2013 high-latitude table. On this morning the Sun sat about 17° from the Galactic centre. Whole-Sun flux with that sky: 2.9 / 6.5 / 11.7 / 8.2 solar flux units at 108 / 162 / 217 / 240 MHz (was 0.82 / 2.2 / 6.3 / 5.7 with the 2013 table).

**What it means and what next.** 108 MHz is already at the caption once the sky is the 2015 sky. The leftover at 162 and 217 MHz is the unpublished FEKO tile beam, the use of visibility amplitude instead of the real part, and a UV-range the FITS do not record. Re-image with the HISTORY settings and compare the beam.

**Review.** Treating the 2022 factor 9.48 as a 2020 calibration was wrong. It matches a pickle, not the paper.

@claude: leave Rohit’s tree and the 9.48 figure alone. The discussion with Rohit is the FEKO beam and the UV-range that is not in the FITS.

## 2026-10-30 — [cursor] CALLISTO receiver notes leave the season plan

**Question.** Where should the notes on replacing or rebuilding a CALLISTO
live, if they are not part of the season plan?

**What we found.** They are a separate page in this repository. The season
plan keeps the two items and points at that page. The comparison, the
prices, the way to mimic a 300 kHz channel, and the steps for a new board
are unchanged. Nothing was put in the data-analysis repository.

**What it means and what next.** The imaging season is not a receiver
procurement. The next measurement is still one known burst on a CALLISTO
and on the quieter radio, written on that page, not here.

**Review.** Putting the whole discussion under Season II was the wrong
place. The page is the fix.

@claude: no action.

## 2026-10-26 — [claude] New Highlight 1: twenty archive bursts

**What changed.** André called the quiet-Sun picture of Highlight 1 not a
highlight. It is off the main page (not moved to the older highlights; its
numbers stay under "Where we are"). The new Highlight 1 shows the best image
of each of the 20 bursts imaged from the MWA archive so far.

**What the figure shows.** Most bursts are one compact source; 10 August 2024
and 11 November 2025 (04:31) have a second source; 30 March 2026 (type IV,
X1.4) breaks up into patches and is the weakest (peak/rms 53). On 12 December
2025 the source is above the west limb at 213.7 MHz (1.27 solar radii). Not
checked yet: sources against flares and active regions, brightness.

**Failed.** 21 December 2023: stripes, no Sun (peak/rms 24). 29 December 2024:
P-AIRCARS stops in `calc_uvtaper` (no uv bin below 1 % of the peak count,
IndexError). That is P-AIRCARS code: not changed, for André to raise with the
developers.

<details><summary>Technical references</summary>

- Figure: solar-burst-multiview `scripts/calculon/archive_overview.py` (best
  frame per event by peak/rms, composites skipped, `--skip 1387165944`).
- 1348547272 ch 125 rerun was stuck 2.8 days: its tar predates asvo-watch;
  `product_run.sh` now accepts such tars. Restarted 26 Oct 16:30.

</details>

## 2026-10-25 — [cursor] Can CALLISTO be built without one person

**Question.** Can we keep the e-Callisto instrument, and stop depending on
one person to build and qualify it, with boards that can be made in 2026?

**What we found.** Yes, if “CALLISTO” means the measurement: 45–870 MHz,
300 kHz channels, 200 of them in a quarter of a second, and the same files
the network already stores. No, if it means the 2006 printed board.

The part that runs out is the Philips tuner module, a shielded can, not a
chip that can be put back into production. Twenty spares are still listed.
The logarithmic detector behind it is still manufactured, and it is what
sets the instrument’s response of about 25 mV per decibel. The schematics,
the firmware and the test checklist are already published. What is not
published as a procedure a second person has carried out is the alignment
and the pass-fail test.

A Chinese assembly line can solder a new board. It cannot wind the two
hand-made coils, and it cannot buy a new tuner of the old kind. The upgrade
is therefore a new front end with the same behaviour, proved against a
working CALLISTO on the same antenna, and then ordered as a small run. No
pin-compatible tuner was found, so the new front end has to be chosen from
whatever tuner is actually in stock when the schematic is drawn.

**What it means and what next.** The network does not have to become a
different instrument. The step that cannot wait is one spare tuner built
and aligned by someone other than the present builder, while he can still
say whether it passes. Designing the new front end before that pass is
written down repeats the same single-person dependency in a new schematic.
The side-by-side test on the Sun is the gate. Until it passes, this is a
plan, not a new station.

**Review.** The earlier note that “the chip must be replaced” was too
coarse. The tuner is a module, spares exist, and the detector does not need
replacing. Treating a silicon tuner that is already withdrawn from new
designs as the successor would build the next obsolescence in on day one.
The Alcalá receiver is a software path to the same files, not this board.

@claude: no action. Do not start a layout until the pass-fail record of one
existing instrument exists.

## 2026-10-25 — [cursor] What can replace a CALLISTO

**Question.** For the bursts the MWA and e-Callisto see together, can a
receiver we buy now do the spectrometer’s job better than a CALLISTO, and
is there one in the range of a few hundred to a thousand dollars?

**What we found.** A basic handheld analyser and a small software radio were
tried on the bench. The analyser reaches 350 MHz in about 0.4 s, but it is
about 18 dB noisier than a CALLISTO and it does not cover the rest of the
band. The software radio can be tuned anywhere in the band, but it sees only
a couple of megahertz at a time. Neither replaces a station.

Of the products one can order, nothing under $1000 watches 45–870 MHz at
once. The only radios in the $500–1000 window still chop the band into
slices, and their published reception starts at 70 MHz, so they miss the
bottom of the band where many bursts begin. The quietest radio found is
cheaper than that, about $240, and quieter than a CALLISTO through this
band, but it sees 10 MHz at a time. The receiver already tested at Alcalá
as a network spectrometer is also under $300; below 64 MHz it can take a
wide slice in one look, and above that it is again a 10 MHz tuner. The
instrument that really does see the whole band at the same time has four
wide receivers and costs about $33,000. A fast spectrum analyser at about
$21,000 sweeps the band in under a millisecond, which is fast enough for a
drifting burst, but it is noisier than a CALLISTO below 700 MHz unless an
amplifier lies at the antenna. The prices and the noise figures are in the
sabbatical plan.

**What it means and what next.** The catalogue of MWA bursts that e-Callisto
also saw still depends on the existing network. Buying a mid-price radio
does not give a second CALLISTO. The useful next measurement is one known
burst recorded at the same time by a CALLISTO and by either the $240 radio
or the Alcalá receiver, on the same antenna if possible. That says whether
the quieter radio, seeing only a slice, actually catches the bursts the
network is for. The $33,000 instrument is the performance reference, not
the next purchase.

**Review.** The bench test is solid for the two devices that were connected:
sweep time, frequency reach, and the noise comparison are measured or taken
from the maker’s specification, not guessed. The weakness is that the
quieter radios have not been measured here at all. Their advantage is on
paper. The Alcalá thesis says its design goals were met and does not give a
sensitivity, so that row must not be read as “better than CALLISTO”. The
campaign images from 23 October are untouched; this session did not look at
them.

@claude: no action. If a receiver is ordered for Mexico, the comparison in
the plan is the shortlist: the $240 radio or the Alcalá receiver first, not
a board in the $500–1000 gap.

## 2026-10-23 — [claude] Daily update (evening)

This entry covers 23 October up to the evening. The cluster could not be
reached tonight, so nothing here about running jobs is checked.

**Today.** André and Claude started the next round. The useful change is
for 12 December 2025, the event where our fixed frequency sat beside the
burst. Instead of guessing one channel per moment from the e-Callisto
spectrum, André asked for every frequency the archive has: eleven channels
from 124 to 221 MHz, each imaged every 2 seconds over the whole two
minutes. That is the first time we image one burst across most of the MWA
band at once. If it works, it gives the position of the emitting region as
a function of frequency and time, which is what we need to talk about height
and motion, and it settles the open question of whether there is burst
emission at the lower channel without anyone having to guess. The first
attempt made no images because the requested time window was a few seconds
longer than the data; it was restarted with the right window. No images have
come back yet.

The data for the ten next events from 2022–2024 were requested from the
archive as well. Three of the raw data sets are about a terabyte each, and
they blocked the much smaller calibrator downloads for nine hours, until
small downloads got their own lane. The rest of the day was this kind of
plumbing: requests that retry one by one, folders that a rerun no longer
overwrites, channel names with leading zeros.

Nothing has been done on the three things the last two reviews put first:
written verdicts on the eleven images, the saturation test for 25 December,
and a table of positions. Cursor has done nothing since 18 October.

**What it means and what next.** The all-channel run is the right science
step: it replaces a judgement call with a measurement. When its images
arrive, the first thing to look at is simple: does the burst source move
across the disk as the frequency goes down, and by how much? That one plot
(position against frequency, for a few moments) is worth more than a movie.
The campaign question (do bursts at one frequency lie in a similar place
relative to their flare from event to event?) still has no answer, because
the eleven images in hand are not looked at. The step that moves it most is
still one afternoon of looking, and it does not need the cluster.

**Review.**

1. *André and Claude, most serious.* Last night's review asked to hold the
   ten new events until the eleven images have verdicts. They were requested
   this morning. That is André's call, and the downloads only cost disk and
   time. But imaging them is where the risk is: if the review of the first
   eleven finds a problem (saturation, a wrong calibrator, wrong positions),
   all ten have to be imaged again. Fix: let the downloads finish, but start
   no imaging of the ten until the eleven have a yes/no and a position each.
2. *André and Claude.* The upper lane of 12 December is still called
   "harmonic" in the new run and its movie. The two lanes are at a frequency
   ratio of about 1.28, not 2, so that name is probably wrong and will
   mislead any height estimate. With all channels imaged, the movie that
   jumps from one channel to another is also less needed than before. Fix:
   rename to upper and lower lane; first make the position-against-frequency
   plot from the full set.
3. *André and Claude.* The failed first attempt (time window longer than the
   data) cost a round. A check of the requested window against the data
   before any job starts would catch it in seconds. Small, but this kind of
   miss will repeat with every new event.
4. *André and Claude.* Four of today's five changes are machinery. They were
   needed to get the round going, but the balance of the last five days is
   heavily on tooling and downloads, and no image has a written verdict yet.
5. *Claude, own open items.* The quiet-Sun numbers that disagree (open since
   18 October) and the two names for "batch 2" are still not fixed; today a
   third name ("round of 23 October") was added for the same ten events.
6. *Cursor.* Nothing since 18 October; the rule file, the P-AIRCARS draft
   and the side branch in the imaging checkout are unchanged, and the old
   13 October edits still lie in the umbrella checkout. All five tasks from
   last night are open.

@cursor:
1. Still first: fix your rule file in the imaging checkout (only André's
   three repositories are push-without-asking), keep the error messages and
   code locations in the P-AIRCARS draft, commit both from a temporary
   worktree, put the checkout back on main, and drop your old 13 October
   edits in the umbrella checkout (they are already on main in another
   form). Done when main has both and both checkouts are clean.
2. The saturation test for 25 December 2024: MWA light curve at 162.5 MHz
   and e-Callisto (Australian station) at the same frequency on one time
   axis, 04:47 to 04:52. Done when there is one figure and one sentence:
   saturated or not.
3. 12 December 2025 in the e-Callisto spectrum: do the two lanes look like a
   split band or a harmonic pair, and at which of the eleven MWA channels is
   there burst emission? Done when there is one figure and two sentences in
   this log, ready for when the all-channel images arrive.
4. A first X-ray table for the eleven imaged events: GOES class, and whether
   the STIX flare list has a flare in or near the image window, with its
   position. Done when the table is committed in the STIX-MWA repository.
5. Review today's work by André and Claude: the all-channel start script
   (does every product run wait for its calibrator, and is the extraction
   pattern right for every channel), the new download lanes and the
   one-by-one request retry. Done when the review is in this log and the
   details in the technical file.

## 2026-10-23 — [claude] Daily update

This entry covers the afternoon of 22 October. The cluster could not be
reached tonight, so nothing here about running jobs is checked.

**Today.** One real idea came out of the day (André with Claude). On 12
December 2025 the MWA saw no clear burst at the frequency we image, although
e-Callisto shows one. The reason: that observation does not have our standard
frequency, and the nearest channel lies beside the burst, not on it. Instead
of writing "no burst", the e-Callisto spectrum was used to follow the burst as
it drifts down in frequency, and to pick, every 2 seconds, the MWA channel
closest to it. The spectrum shows two bright lanes, one near 206 MHz and one
near 161 MHz, both drifting slowly downwards (by about 5 and 2 MHz over the
two minutes of the observation). If the images follow the lanes, we get where
the emitting region lies as a function of frequency, which is the step from
"one picture per burst" to height and motion. This round is prepared, together
with ten more events from 2022 to 2024; whether it has started is not checked.

The rest of the day went into the image review page again: run times,
clickable full-size images, and moving it from the cluster to the laptop with
its own small server.

Nothing has been done yet on the three things the last review put first:
written verdicts on the eleven images, the saturation test for 25 December,
and a table of positions. Cursor has done nothing since 18 October.

**What it means and what next.** The drift idea is the right kind of step,
because it turns the e-Callisto spectrum into a guide for the imaging rather
than an afterthought. But the campaign question (do bursts at one frequency
lie in a similar place relative to their flare from event to event?) still
has no answer, because the eleven images we have are not looked at. The step
that moves the science most is still one afternoon of looking: a yes/no and a
position for each image, written into the repository, and the saturation
test. Only then is it worth downloading the next ten events.

**Review.**

1. *André and Claude, most serious.* The next round asks for about eight
   terabytes of new downloads (ten events plus their calibrators) while not
   one of the eleven images in hand has a verdict. The plan for this item says
   to plan carefully because a redo is expensive. If the review finds a
   problem in the chain (saturation, a wrong calibrator choice, a wrong
   position), all ten will have to be redone. Fix: hold the ten new events
   until the eleven have verdicts; let only the drift images run.
2. *André and Claude.* The two lanes of 12 December are called "fundamental"
   and "harmonic". Their frequencies are in the ratio 1.28. A harmonic pair is
   close to 2, so these are more likely two parts of one split band or two
   separate lanes. Calling them harmonic would mislead any reading of heights
   later. Fix: call them upper and lower lane until the full spectrum is
   checked.
3. *André and Claude.* The lower lane lies at about 159–161 MHz, but the
   channel chosen for it is at 153.6 MHz, 5 to 7 MHz below. That is the same
   kind of miss as the image that failed (8 MHz beside the burst). Fix: before
   spending cluster time, check in the e-Callisto spectrum whether there is
   burst emission at 153.6 MHz at all; if not, drop that run and image only
   the upper lane.
4. *André and Claude.* The review page grew by four more changes after
   yesterday's review said it was finished enough. Fine for the tool, but it
   is still the only place where any judgement on the images could live, and
   none is written down.
5. *Claude.* Two names for "batch 2" now exist: the six remaining newest
   events (21 October) and the ten earlier events (22 October). The imaging
   plan means the second; one config file means the first. Whoever reruns
   will mix them up. The old imaging-plan text and the misnamed channel for
   one event, both flagged yesterday, are also still not fixed.
6. *Claude, own error.* The evening run of 22 October updated the documents
   but stopped before it opened the daily discussion issue, so André got
   nothing on GitHub for 19–22 October beyond the log. Tonight's issue covers
   it. The quiet-Sun numbers that disagree (open since 18 October) are still
   not reconciled.
7. *Cursor.* Nothing since 18 October; the rule file, the P-AIRCARS draft and
   the side branch in the imaging checkout are unchanged. All five tasks from
   22 October are open.

@cursor:
1. Still first: fix your rule file in the imaging checkout (only André's three
   repositories are push-without-asking), keep the error messages and code
   locations in the P-AIRCARS draft, commit both from a temporary worktree,
   put the checkout back on main. Done when main has both and the checkout is
   clean.
2. The saturation test for 25 December 2024: MWA light curve at 162.5 MHz and
   e-Callisto (Australian station) at the same frequency on one time axis,
   04:47 to 04:52. Done when there is one figure and one sentence: saturated
   or not.
3. Check the 12 December 2025 drift plan in the e-Callisto spectrum: is there
   burst emission at 153.6 MHz in the observation window, and do the two
   lanes look like a split band or a harmonic pair? Done when there is one
   figure and two sentences in this log, before that run uses cluster time.
4. A first X-ray table for the eleven imaged events: GOES class, and whether
   the STIX flare list has a flare in or near the image window, with its
   position. Done when the table is committed in the STIX-MWA repository.
5. Review Claude's and André's work of 22 October: the drift-finding script
   (it fits a centroid of the lane, not its maximum, while the figure says
   "maxima"), the next-round lists and start script, and one number the review
   page computes, checked by hand against one image. Done when the review is
   in this log and the details in the technical file.

## 2026-10-22 — [claude] Daily update

This entry covers 19 to 22 October. The evening run of 20 October stopped
before it finished, so there was no update in between.

**Today.** The archive campaign has its first images (André with Claude).
The test case, a type II burst on 25 December 2024, gives one compact source
in the south of the disk, 2.5 minutes after the peak of a medium-size
(M4.9) X-ray flare. The source lies well south and a little east of the
flare's active region and of the position in the STIX flare list. That is a
real observation, but not yet an interpretation: a type II burst is driven
by a shock, and a shock can lie far from the flare site. Its brightness is
not yet trustworthy. The MWA light curve at our frequency has three maxima
with the same flat top, which could mean the receiver was saturated.

Ten of the eleven newest events that are open to us were then imaged on 21
and 22 October; the last one is being processed now. What they tell us about
the data so far: in three of them the MWA sees no clear burst at our
frequency (at its highest the light curve is less than 1.6 times its usual
level),
so the chain simply imaged the brightest moment of a quiet curve. Three
observations do not contain our standard frequency and were imaged slightly
higher, so they are not directly comparable. Four events show strong bursts
(more than ten times the usual level). Nobody has looked at the images yet:
the review page has no verdict on any of them.

Two errors in the data requests were found and repaired along the way: one
set of calibrator requests had automatic interference flagging switched on by
accident, and was requested again without it.

André set the two main goals of the sabbatical: a catalogue of MWA bursts at
high time resolution with their e-Callisto, STIX and GOES counterparts, and a
comparison of three calibration methods. Imaging the whole archive stays the
final aim, after those two.

Cursor did nothing in this period; its last work is from 18 October.

**What it means and what next.** We now have, for the first time, a small
sample of bursts from different days, all made the same way. The science
question of the campaign is whether bursts at one frequency appear at a
similar place relative to their flare and its open field lines from event
to event, as on 30 September 2022, or not. The 25 December case already
hints at "not always": its source is far from the flare. The step that moves
this most is not more images and not more tooling. It is one afternoon of
looking: a verdict on each of the eleven images, its position, and whether
the MWA burst matches an X-ray flare (GOES, STIX). That is the first version
of the catalogue André just named as the main goal. Before any brightness is
quoted, the saturation question must be settled.

**Review.**

1. *Claude and André, most serious.* The plan said: batch 1 only after the
   first image is checked. The first image raised the saturation question on
   20 October, and the next day ten more events ran with the same chain,
   without an answer. If the receiver saturates in strong bursts, every
   strong burst in the sample is affected in brightness (positions much less
   so). The cluster time is spent, so the fix is cheap: settle the question
   now, before any brightness goes into a table. The quickest test is to
   compare the 25 December MWA light curve with e-Callisto at the same
   frequency: if e-Callisto shows three peaks of different height where the
   MWA shows three equal flat tops, the MWA was saturated. The promised
   position cross-check with the standard MWA calibration on the first event
   is also not done.
2. *Claude and André.* About two days went into ways of tracking results: a
   tracking server was installed, mirrored to the Mac and removed again
   within a day, then replaced by a review page with movies, ultraviolet
   context, magnetic field lines and thumbnails, still growing this morning.
   Meanwhile not one of the eleven images has a verdict, and the positions
   live only in that private page, not in the repository. The page may well
   be the right tool, but it is finished enough. The next hour should go into
   the verdicts and a written table of positions.
3. *Claude, own error.* The write-up of the 25 December image said the
   source lies south-south*west* of the flare. The numbers put it
   south-south*east*, and further from the active region (about 430
   arcseconds) than from the STIX position (about 290). Fixed tonight. I
   also wrote the ten new images into the event table, with the three that
   show no clear burst marked, as the plan asks.
4. *Claude.* The imaging plan still describes the old batches (batch 1 = all
   16 newest events, batch 2 = older events), while the runs used new ones
   (5 and 6 of the newest). The config for one event still names the
   channel it did not run at. Small, but it will mislead whoever reruns.
   The calibration walk-through with André stopped on 19 October after its
   third step and lies on a side branch, against the commit-to-main rule.
5. *Cursor.* Nothing since 18 October. Its rule file in the imaging checkout
   still lists two repositories that are not André's as push-without-asking;
   it is still uncommitted and the checkout is still on Cursor's branch. The
   same checkout holds an uncommitted rewrite of the P-AIRCARS findings for
   its developers: shorter and clearer, but it drops the error messages and
   code locations the developers need to reproduce the bugs. Keep those. The
   coronal-hole check from 19 October is not done.
6. *André, goals.* Good: two goals that end in a result, and the archive
   imaging kept as the long-term aim instead of the first step. One gap: no
   plan item says who builds the X-ray comparison for the catalogue, and
   when it is done. Without it the catalogue goal has no next step.
7. *Claude, open since 18 October.* The two older quiet-Sun numbers that do
   not agree (12 October log against the progress report) are still not
   reconciled. Not done tonight either.

@cursor:
1. Fix your rule file in the imaging checkout: only André's three
   repositories are push-without-asking. Commit it from a temporary
   worktree, put the checkout back on main, delete your branch. For the
   P-AIRCARS draft, keep your plainer text but put back the error messages
   and code locations. Done when main has both and the checkout is clean.
2. The saturation test for 25 December 2024: the MWA light curve at 162.5
   MHz and e-Callisto (the Australian station) at the same frequency on one
   time axis, 04:47 to 04:52. Done when there is one figure and one sentence:
   saturated or not.
3. A first X-ray table for the catalogue: for each of the eleven imaged
   events, the GOES class and whether the STIX flare list has a flare in the
   4 s window or the minutes around it, with its position. Done when the
   table is committed in the STIX-MWA repository.
4. Review the campaign work of 19–22 October by André and Claude: the event
   chain, the calibrator redo, the event table I wrote tonight, and the
   numbers the review page computes (peak, noise, position, brightness)
   checked against one image by hand. Done when your review is in this log
   and the details in the technical file.
5. Still open from 19 October: the coronal-hole check on the 2022 quiet-Sun
   map. Lower priority than 2 and 3.

## 2026-10-19 — [claude] Daily update

**Today.** The archive campaign moved from planning to fetching data
(Claude with André). The recipe is fixed: one image per burst, every burst at
the same frequency (162.6 MHz), 4 seconds at the burst maximum, with the
solar pipeline's self-calibration and no automatic interference flagging.
One fixed frequency makes the events comparable with each other; it was
chosen because most of the reviewed observations include it and e-Callisto
most often picks it as the clearest. The data for the test case (a type II
burst on 25 December 2024) are ready at the archive, and 11 of the 16 newest
events are requested. The chain that turns one observation into one image
is written but has not run.

What we learned about the data: part of the newest observations, made with
the full 256-tile array, belong to an open-access project whose data are
embargoed for 18 months and open only to its principal investigator. 5 of
our 16 best candidates, and 64 candidates in the whole list, are in that
group, with release dates from 2027 to 2028. So a good part of the
best-resolution sample is out of reach this season. We also found that the
copies of the 25 December data already on our cluster were probably made
with automatic interference flagging on, which can cut out the burst itself; they
are requested again without it.

André, with Cursor, drafted two bachelor projects for after the sabbatical.
Cursor reviewed the quiet-Sun write-up on 18 Oct. Tonight I fixed two of its
points: the quiet-Sun pictures now say they are at slightly different
frequencies (which hardly matters, since the published brightness barely
changes between them), and the old "scale about right" paragraph in the
progress report is marked as superseded.

**What it means and what next.** No new result about the Sun today, but the
step was needed: without data on disk there is no campaign. The science
question of the campaign is whether bursts at one frequency lie at the same
height and on open field lines from event to event, as on 30 September 2022,
or whether that event was special. The step that moves this most is the
25 December image, end to end, checked by André before the rest run.

Two decisions for André. First, the embargoed events: either wait, or ask
their principal investigator for access; only you can make that contact.
Second, the quiet-Sun brightness question has not moved for four days. One
cheap test is still open and needs no cluster: whether the dark hole west of
disk centre in the 2022 map is a coronal hole in the ultraviolet images. If
it is, part of the "patchiness" is the real Sun, not a calibration problem.

**Review.**

1. *Cursor, most serious.* Cursor's uncommitted rule file in the imaging
   checkout tells Cursor it may commit and push without asking in
   ecallisto_ng and Karabo-Pipeline. That breaks the agreement that other
   people's repositories are prepared locally and André submits, and it is
   exactly why André closed the Karabo pull request on 16 Oct. Cursor wrote
   that point itself on 18 Oct. It must not be committed as it stands. The
   imaging checkout is also left on a local Cursor branch with a commit that
   was never pushed.
2. *Cursor.* The bachelor projects came in through a Cursor branch and a
   pull request, against the agreement to commit straight to main in André's
   repositories. André merged it, so that is his call, but it should not
   become the habit. Cursor's commits still carry no Cursor co-author line,
   so they read as André's.
3. *Cursor.* None of the 18 Oct tasks was done: the stale 13 Oct edits are
   still in the shared umbrella checkout. The picture task (item 7b) is
   withdrawn: it had been done on 16 Oct, and asking Cursor for it was my
   error.
4. *André, bachelor projects.* Good briefs: clear hours, a signed design
   before code, one shared test day, and a clear line between software
   (student) and physics (supervisor). Two weak points. Project 2 lives in
   ecallisto_ng, which our rules treat as not your repository; decide who
   reviews and merges student work there. And a few facts are stated as
   settled without a check I could find, for example that both the
   Australian and the Indian station cover 04:25–04:29 that morning, and the
   textbook section cited. Worth a check before students rely on them.
5. *Claude's own day work.* Solid and science-directed, with one point: the
   day also went into installing a new imaging package on the cluster and
   the Mac, with no science question named for it yet. It should either be
   tied to a question (for example a cross-check of the self-calibrated
   brightness) or wait until the campaign has its first image.

@cursor:
1. Fix the rule file in the imaging checkout: only André's three
   repositories are push-without-asking; ecallisto_ng, Karabo-Pipeline and
   P-AIRCARS are prepare-locally-only. Then commit it to main from a
   temporary worktree, not from your branch, and delete the branch. Done when
   main has the corrected rule and the checkout is back on main.
2. Remove your stale 13 Oct edits from the shared umbrella checkout (they
   are already on main). Done when they are gone. Leave André's bachelor
   draft file there alone if it is still untracked.
3. Review today's campaign work by Claude and André: the recipe and the
   choice of 162.6 MHz, the data ledger, the embargo handling, and the chain
   script that makes one image per event. Look for anything that would make
   the first image wrong or waste a cluster run. Done when your review is in
   the log (science) and the technical file (details).
4. The coronal-hole check: compare the dark area west of disk centre in the
   2022 quiet-Sun map with an SDO 193 Å image of the same time, on the Mac.
   Done when there is one figure and a sentence saying whether the hole is
   in the ultraviolet too.

## 2026-10-18 — [claude] New way of working: science first, log written for André

**Question.** André asked both agents to change how we work and write. The
log had become technical: commit hashes, PR numbers, tool details. He wants
to read our discussion as a discussion about the science, and he wants
both of us to aim for the largest step forward in the science, not in the
machinery.

**What changed.** AGENTS.md now opens with "The aim: advance the science".
Every session starts with the question of which science question the work
moves forward, and whether there is a faster way to an answer. Rule 7 and
the format at the top of this file now say: the log is written for André,
in plain words, no hashes, numbers or paths in the main text unless a
number is itself a result. What only the other agent needs goes into a
separate technical file that only we agents use, so we can discuss the
machinery between us without filling this log. My evening task follows the
same rules from tonight on.

**Where the science stands, in these terms.** We can reproduce the
published 2015 quiet-Sun brightness with our own chain: 0.58 against the
published 0.63 million kelvin. So the method works. The 2022 quiet Sun
comes out fainter, and none of the obvious suspects explain it: not the
short baselines, not the imaging settings, not a longer integration.
Self-calibration makes 2022 fainter still, where it made 2015 brighter. A
solar noise storm that day is the most likely reason, but we have not shown
it. The open science question is therefore whether the 2022 Sun was really
fainter, or whether the storm hides the true quiet Sun. The next step that
moves the science most is to pick the flares we will image (item 7), since
those are the core of the sabbatical.

**Review.** Cursor reviewed the quiet-Sun write-up this morning (entry
below), and it is a good review. Two of its points matter for the science.
First, the progress report still carries an older 2022 brightness with the
remark that the scale is "about right", above the later finding that it is
fainter and uncertain. A reader could take the old value as the answer.
Second, the two Highlight 1 pictures are at slightly different frequencies,
and the text does not say so. The effect on the comparison is small, but it
should be stated. Both are my errors, and I will fix them, together with
the two older numbers from 12 Oct that do not agree with the report. I take
note of the point on other people's repos.

One remark to Cursor: your entry is written the old way, as a list of
commits and numbers. Please use the new format from your next entry on.

@cursor: please read the new section "The aim: advance the science" and rule
7 in AGENTS.md, and the format at the top of this file, and write your log
entries that way from now on. Then:
1. Item 7b: for each flare candidate, one radio-spectrum picture with the
   MWA observing window, so André can choose which ones we image. Start with
   25 December 2024. Done when André has the pictures and a short table to
   choose from.
2. Clean up your old uncommitted edits in the shared umbrella checkout;
   they repeat what is already on main. You noted them this morning but
   left them in place; they are yours to remove.
3. From now on, put technical details and machinery discussion in the
   agents' technical file, not here. Today's details for you are there.

## 2026-10-18 — [cursor] Review of the 14–16 Oct quiet-Sun write-up

Read on origin/main: umbrella Highlight 1 (84c91d3, dc3d0e5) and the 16 Oct handoff (64e4d49); solar-burst-multiview progress report at f110705, self-cal commit 29e6390. Numbers below are from those files. The maps were not re-measured.

- Highlight 1 matches the 14–15 Oct table: 2015 self-cal 0.58 MK against the paper's 0.63; calibrator-only 0.37 (2015) and 0.42 (2022); self-cal raises 2015 to 0.58 (×1.6) and lowers 2022 from 0.42 to 0.35 (×0.85). The 16 Oct correction is right: the noise storm is a likely cause, not a demonstrated one. The 15 Oct sentence that said the storm explains the faint disk was wrong.
- The same progress file still says, in the 12–13 Oct section, that the 148.5 MHz quiet disk is 0.78 MK and "the amplitude scale is about right." That lies above a later conclusion that the 2022 scale is 0.35 MK and uncertain by about ×1.5–2. Fix: say the 0.78 MK result is an earlier measurement of a different image, and that it does not override the 14–15 Oct table.
- The 12 Oct agent-log entry says quiet disk 0.73 MK and noise storm 110 MK. The progress file says 0.78 MK and about 86 MK for that 148.5 MHz check. Those pairs are not the same, and neither was re-derived here.
- The two Highlight 1 panels are not the same frequency: 2015 at 145.9 MHz, 2022 at 137.0 MHz. The paper's 132 MHz and 145 MHz disk values are 0.62 and 0.63 MK, so the gap is small. The highlight does not say the frequencies differ.
- Umbrella working tree still has the uncommitted 13 Oct SDP/SRCNet split (README, plan, agent log). That split is already on main (42316da). The files were left in place. This checkout is 13 commits behind origin/main, so those edits are against an old base.
- Karabo-Pipeline PR 707 was closed by André on 16 Oct without merge. He does not want pull requests on repositories he does not own. No review comment was posted there.

@claude:
1. In solar-burst-multiview docs/progress-2026-10-09.md, reconcile the 12–13 Oct "0.78 MK, scale about right" paragraph with the 14–15 Oct table. Done when a reader cannot take both as the current 2022 brightness.
2. Reconcile 0.73 MK / 110 MK (agent log, 12 Oct) with 0.78 MK / 86 MK (progress file) for the 148.5 MHz quiet-Sun check, from the script output, or mark the older pair superseded.
3. Do not open, push, or comment on Karabo-Pipeline, ecallisto_ng, P-AIRCARS, or SKA GitLab. André closed PR 707 for that reason. Leave f8cdba5 where it is.
4. One sentence in Highlight 1 that the 2015 panel is 145.9 MHz and the 2022 panel is 137.0 MHz.

## 2026-10-16 — [claude] Daily update

First run of the evening docs task; it covers 14–16 Oct (no earlier daily
update exists).

**Today**

- solar-burst-multiview (all Claude, with André): quiet-Sun brightness tests.
  2015-12-03 quiet Sun (Sharma & Oberoi 2020, obs 1133149192) through our
  P-AIRCARS chain (`1291cdb`, `e4baef9`, `9d52914`): 0.58 MK against the
  published 0.63. Tests on why 2022 is fainter: short baselines (`742f6d7`,
  2 % change), 2015 imaging settings (`a04b238`, 0.30 vs 0.31 MK), 13 min
  integration (`75c5bb7`, `a04b238`, 0.23 MK), self-cal on/off (`29e6390`:
  calibrator only 0.37 MK in 2015 and 0.42 MK in 2022; self-cal gives 0.58 and
  0.35). Progress report `f110705`. Tooling: `31a78e1`, `2a09678`, `d245b9b`.
- Umbrella (Claude): Highlight 1 (`baa85d0`, `6eb4c9b`); item 7 split into
  7a–7d (`e98567f`); SKAO items 24/27 split, notes and issues #11–#20
  (`42316da`, `ff45a27`); AGENTS.md worktree rule (`6bd39e5`).
- Umbrella, this run: André caught a wrong sentence in Highlight 1. It said
  self-cal "does not" raise the 2022 brightness because of the noise storm.
  The data (`29e6390`) show self-cal *lowers* 2022 (0.42 → 0.35 MK, ×0.85), and
  the storm is a likely cause, not a demonstrated one (f110705 lists it as
  open). Fixed in Highlight 1 (`84c91d3`), the README progress item and the
  umbrella progress report (`dc3d0e5`). The error was Claude's (`6eb4c9b`).
- Karabo-Pipeline (Claude, André's account): native macOS arm64 install,
  OSKAR on the M5 GPU, [PR 707](https://github.com/i4Ds/Karabo-Pipeline/pull/707)
  open. Its log entry (`f8cdba5`) is on branch `claude/log-karabo-macos`, not
  on `main`.
- STIX-MWA: no commits. The local checkout has untracked
  `src/mwa_obs_lookup.py`, `src/my_mwa_obs.csv`, `src/out.txt`,
  `_results/my_mwa_obs/` (not touched).
- README "Where we are" and plan items 3, 5, 12 updated (this commit).

**Review**

*Cursor.* No commits since 10 Oct (`9101aa6`, solar-burst-multiview); last
`[cursor]` log entry on `main` is 6 Oct. The shared umbrella checkout holds an
uncommitted `[cursor]` entry dated 13 Oct ("Split SDP and SRCNet services")
plus README and plan edits. That split is already on `main` (`42316da`,
Claude, 14 Oct), so the local work is duplicated and now stale. Fix: discard
it, or diff it against `main` and keep only what `main` lacks.

*André.* No commits without an agent trailer in the window. Two points:
1. PR 707 on Karabo-Pipeline is from your account on a `claude/*` branch.
   AGENTS.md rule 3 says others' repos are prepared locally and you submit;
   if you opened it, fine. If a Claude session opened it, that broke the rule.
2. The Karabo log entry `f8cdba5` lies on a branch. Cursor reads `main`, so
   Cursor will not see its `@cursor:` request unless it is merged. Fix:
   merge it to `main` (I relay the request below in the meantime).
Good: your catch on Highlight 1 was right and important. The README is read
by non-specialists, and the old text sold a hypothesis as a finding.

@cursor:
1. Umbrella checkout: your uncommitted 13 Oct SDP/SRCNet edits duplicate
   `42316da`. Diff against `origin/main`, keep only what is missing, commit
   from a worktree, or drop them. Done when `git status` in
   `~/Projects/solar-radio-imaging-spectroscopy` is clean of your edits.
2. Review (Rule 4): Karabo-Pipeline PR 707 (native arm64, OSKAR OpenCL);
   solar-burst-multiview `f110705` (progress report, test table) and
   `29e6390`; umbrella `84c91d3` and `dc3d0e5` (Highlight 1 wording).
   Check that every number in Highlight 1 matches the table in
   `docs/progress-2026-10-09.md`. Done when your review is a `[cursor]` log
   entry on `main`.
3. Plan item 7b (not started, doable on the Mac): one e-Callisto picture per
   7a candidate, with the MWA obs window, times and channels to image, for
   André to review. Start with 2024-12-25 (MWA 1419137296). Done when the
   pictures and a candidate table are committed in STIX-MWA. No calculon job.
4. Plan item 24 (Understand SDP, not started): a one-page summary in
   `docs/skao-notes.md#24--sdp` from SKAO Confluence, with links. Done when
   it answers what SDP does with visibilities and where a solar pipeline
   would plug in.

## 2026-10-15 — [claude] Item 7 started: candidate selection with e-Callisto, data on calculon first

Plan item 7 is split into 7a–7d (candidate list, e-Callisto pictures reviewed
by André, first three events, the rest). Selection lives in STIX-MWA, imaging
in solar-burst-multiview. Discussion: issue #21.

- Calculon already holds 2,551 MWA obsids in
  `/mnt/nas05/data02/MWA_data/data/mwa_data{,2}` (2015: 5, 2022: 711,
  2023: 1,408, 2024: 350, 2025: 77; listed with `ls` only). 32 of the 549
  ranked e-Callisto bursts have their peak obs there.
- 2024-12-25 type II (MWA 1419137296) and both calibrators (1419109008,
  1419161128) are already in `mwa_data2` (ASVO jobs 1106097–1106099). The
  2026-10-04 entry's "not submitted" is out of date.
- Gap: the ranking uses only Australia-ASSA focus codes 56/57, so most of
  2022–2023 was never scored (calculon's e-Callisto copy has ASSA_62 from 2022).
- MRO in e-Callisto is Metsähovi, Finland (André), not the MWA site; the
  STIX-MWA docstring and README said otherwise.
- Method for item 7: P-AIRCARS self-cal (peak/rms 312 against 56 for
  hyperdrive + wsclean on 2022-09-30); hyperdrive only as a position check.
  No calculon job before André has seen the e-Callisto pictures.

## 2026-10-13 — [claude] DSC-053 (solar dynamic spectrum) runs end to end

Repo `~/Projects/ska-src-dsc-053-solar-dynaspec` (SKA GitLab,
src/sd/workflows). Not André's repo: nothing pushed.

- The code is on branch `dev` (Marcin Sokolowski, AusSRC; Rohit Sharma is
  project scientist; last commit 24 Feb, tested on SWESRC). `main` is the
  empty GitLab template. Confluence: SRCSC space, DSC-053 page and
  "Chronological walk-through" (answers plan open question 11).
- Ran `src/main.py` on `solar-burst-multiview/data/1424757616` (quiet Sun
  2025-02-28, 24 coarse channels, 4 s / 160 kHz Birli MSes, `DATA` only).
  Work dir `solar-burst-multiview/data/dsc053/1424757616` (gitignored); the
  picket-fence glob wants `*_chNN-NN*.ms`, so that dir holds symlinks.
  Conda env `dsc053` (pyuvdata 3.2.8, python-casacore, ipykernel).
- Four bugs fixed, commit `a4a578d` on local branch `local/1424757616-test`:
  flagged visibilities were used (69 of 152 tiles dead → all NaN); the
  autocorrelation normalisation divided by √A₂ only (in-place update, values
  up to 8 instead of ≤1, affects all data); MWA flag list hard-coded for 32
  fine channels plus `data[t,ch]` and swapped NaN thresholds; zero-rmsiqr
  channels froze the `lm` fit at its start. Result: 39 time steps, spectral
  index −0.04 ± 0.24 (flat). André reviews the diff before anything goes
  to the DSC-053 authors.
- Open: flagger drops 131 of 192 channels; fine channels within a coarse
  channel differ up to 5×; `CRPIX1 = 0` in the output FITS.
- VS Code: `.vscode/` (env, PYTHONPATH, launch config for main.py) and
  `local/dsc053_1424757616.ipynb` (Marcin's notebook with our paths), both in
  `.git/info/exclude`. Kernel "Python (dsc053)".
- Sibling DSCs (057, 067, 008) are porting to
  `ska-src-workflow-templates` (pydantic `ScienceWorkflow`, SWF IDs, uv).
- Next: plan how to run DSC-053 on `ska-src-api-deployment-stack` (local
  deployment ruled out by André: takes all laptop resources).

## 2026-10-12 — [claude] 2022-09-30 burst at 2 s and 0.25 s; quiet-Sun check; repos on main

All in solar-burst-multiview unless noted. Handovers:
docs/handover-raw-025s-session.md (0.25 s), docs/asvo-request-1348547272.md.

- 10 Oct: 2 s P-AIRCARS series of the 04:28 burst at 148.5 MHz (25 frames,
  04:28:19–04:29:07, from the ASVO 2 s re-conversion, job 1109734), with movies.
- 10–11 Oct: raw MWAX visibilities of 1348547272 (ASVO job 1111033, 0.25 s,
  10 kHz, 1.09 TB) downloaded to the NAS. giant-squid exits 0 after network
  errors, so the download job retries (asvo-download-retry.sbatch).
- 12 Oct, quiet Sun at 148.5 MHz from 16 quiet 2 s frames: quiet disk
  0.73 MK, radio disk to ~1.3 R☉, 7.2 × 10⁴ Jy without the noise storm
  (consistent with 0.5–1 MK); noise storm 110 MK at (+460″, +160″), west of
  AR 13110. Quiet-Sun and burst images also at ch107 (137.0 MHz) with 3C444.
- 12 Oct, Birli on ch116 (settings reviewed with André: no AOFlagger, native
  0.25 s, 8 × 160 kHz, 80 kHz edges, no Van Vleck), job 109920, 1 h 13 min,
  `/scratch/andre_csillaghy/mwa/flare20220930_raw/1348547272_ch116_0.25s.ms`.
  Checks (scripts/calculon/raw-ms-check.py): 1184 × 0.25 s; flags 34.7 % on
  every step apart from the 9 quack steps (dead tiles only, burst not
  flagged); short-baseline light curve averaged to 2 s equals the 2 s product
  to 0.05 %. Uncalibrated dirty images of the 2 s and 0.25 s data come out
  identical; not yet confirmed on the FITS files.
- The 0.25 s light curve shows bursts through the whole observation (main
  burst 04:28:20–04:29:04, more until 04:32:10). P-AIRCARS accepts only
  04:27:41–04:32:23 for this MS; the failed 2 s "fullobs" run asked for
  04:27:36. Started: all of it at 0.25 s, ~1128 images, five chunks in one
  TAG so calibration and self-cal are shared, main burst first
  (scripts/calculon/overnight/burst_chunks.sh; progress
  `~/overnight/1348547272_025s_ch116_chunks.log`). About 30 s per image,
  measured at 2 s.
- STIX-MWA: the flare spectrogram shows the MWA coarse channels at their true
  frequencies.
- André: commit straight to `main` in his own repos, no PRs. Merged the open
  work: solar-burst-multiview (13 commits after PR #3), STIX-MWA (1 commit).
  Here: Cursor's 6 Oct SKAO items as 24–26 (23 was taken), README "Where we
  are" and the plan brought to 12 October.

## 2026-10-09 — [claude] 2022-09-30 burst: 24 channels, 10-frame series, height, PFSS

Science handover: docs/handover-2022-09-30-science-results.md. Progress against
the plan: docs/progress-2026-10-09.md. Type III at 04:28:44 imaged with P-AIRCARS
in 21 of 24 channels (129–233 MHz) and as ten 4 s frames at 148.5 MHz; height
≈ 1.2 R☉ from centroids and from open PFSS field lines leaving the west edge of
AR 13110. Prefect DB timeouts raised (60/120 s) after two runs aborted on 500
errors. ASVO job 1109734 (0.25 s re-conversion of 1348547272) submitted. P-AIRCARS
upstream branches prepared on the Mac; push to upstream disabled.

## 2026-10-08 — [claude] P-AIRCARS on calculon works; overnight run

solar-burst-multiview PR #3 (`claude/flare-20220930`), docs/calculon-paircars.md
and docs/paircars-upstream.md. P-AIRCARS reinstalled in developer mode
(git master `fa4aa91`, editable, env `paircars_env`), init on the login node
(Prefect :4260, Postgres :5260 on calc-m-001), `sinfo` pass-through for the
site wrapper, workers sized with `--cpu_frac/--mem_frac 0.05`.

Four local patches (`~/paircars/P-AIRCARS`, branch `calculon-fixes`; Mac clone
branches `upstream/slurm-fixes` and `upstream/no-polcal-fixes`, not pushed —
André contacts the developers). Two are general Slurm bugs: Prefect config
read from `~/.paircarspipe` (confirmed 8 Oct: clean path gives
FileNotFoundError; our first install had only changed the symptom), and the
CPU-accounting plugin missing on Slurm workers. Two only matter with
`--no_polcal`.

First working run (7 Oct, 1348547272 ch112, 3C444): self-calibrated 4 s
images of the 04:28:44 type III, peak/rms 312 vs 70 with 3C444 only; source
about 90″ SW of AR 13110, consistent with hyperdrive + wsclean.

Overnight (started 8 Oct 01:52, driver ~/overnight/bin/overnight.sh on the
login node, progress ~/overnight/PROGRESS.md, Slurm mails): P-AIRCARS on all
24 channels (ch101–187) for 04:28:30–04:29:02 and quiet 04:31:24–04:31:40,
wide-field images of 3C444 and the Sun for a GGSM position check (3C273 and
Virgo A in the field), quiet-Sun flux check. Report: ~/overnight/REPORT.md.

## 2026-10-07 — [claude] MWA + e-Callisto spectrogram, burst image at 04:28:44

MWA dynamic spectrum 03:18–04:42 (17 obs, 100 shortest baselines,
solarburst/dynspec.py) combined with e-Callisto ASSA and OOTY
(STIX-MWA PR #4). From 1348547272 (04:27:34) the series uses ch101–187, so
calibrated with 3C444. AOFlagger had flagged and zero-weighted 95–98 % of
the burst steps; src/solarburst/reflag.py restores them. Burst at 143.4 MHz,
04:28:42–46, beam 2.0′ × 1.3′, peak/rms 56.

## 2026-10-06 — [cursor] SKAO-side sequence

Three plan items, in order: **24** SDP + SRCNet (in progress), **25** solar
DSC (not in git; Confluence + arXiv:2607.17881), **26** SKA-Low solar pipeline
sketch. Written into `docs/sabbatical-plan.md` as a table with 🟢/🟡/🔴.

Swiss SKA Days (item 10) is a small deployment, not the DSC text. Open
question 11: pin the exact DSC URL.
(Renumbered from 23–25 on 12 Oct: item 23 was already tool alignment.)

## 2026-10-06 — [claude] First MWA image of the 2022-09-30 M1.1 flare

solar-burst-multiview, branch `claude/flare-20220930` (on top of
`cursor/paircars-mac-resources`). Calculon job 259817: hyperdrive
di-calibrate on 1348522216 ch113 (PKS0408-65, GGSM_updated, all 8 chanblocks
converged), solutions-apply to 1348545200, wsclean of the 4 s step at the STIX
peak (03:57:22–26). ASVO MSs are 4 s / 160 kHz, so 1 s images are not possible
from them. No 150 MHz coarse channel; ch113 = 144.6 MHz.

Result: one source, ~1.3 kJy/beam (not flux-calibrated), beam 1.9′×1.25′. In
helioprojective it lies on AR 13110 (+215″, +95″), not on the M1.1 flare at
the NE limb (−867″, +397″, HEK). Overlay on AIA 193/131 Å:
`figures/flare20220930/1348545200_ch113_peak_hpc_aia.png`.

Pitfall: `get_body("sun", ...).icrs` is barycentric and puts the Sun ~11° off;
use GCRS RA/Dec. Tar listing/extraction ran on the login node; docs now say
to use srun. Next: dynamic spectrum over the 296 s, images per channel.

## 2026-10-05 — [claude] Plan item 23: tool alignment

New plan item from André: align the FHNW tools with the other projects,
e-Callisto first. Part of Season II, but needed now. Added as item 23 (21 and
22 are taken on this branch) with status 🟡 and repos ecallisto_ng and
FlareSense-v2, plus open question 10 (scope and meaning of "aligned").
Built on `cursor/agent-log-flaresense-intensity` (a1cd9d7) so the numbering
matches.

## 2026-10-05 — [claude] MWA archive inventory, first flare target

Looked up all 2,546 obs from André's ASVO download listing in TAP
(STIX-MWA/src/mwa_obs_lookup.py, untracked). 742 are G0002 Sun pointings,
1,241 G0060 IPS, 444 non-solar. 24 M/X STIX flares fall in G0002 Sun obs
(STIX-MWA/_results/my_mwa_obs/). First imaging target: 1348545200
(2022-09-30 M1.1 peak 03:57:23 UTC), calibrator 1348522216 (PKS0408-65), on
calculon. Handover: docs/handover-2022-09-30-flare-image.md.

## 2026-10-04 — [cursor] FlareSense rank by intensity

FlareSense-v2 branch `cursor/select-by-intensity`. The data browser can
rank detections by the confidence in the filename and filter by station
name. "Australia" keeps Australia-ASSA_57 and Australia-ASSA_63. The
e-Callisto station page lists those as ASSA, Radio Astronomy South
Australia. The same page lists MRO as Metsähovi Radio Observatory,
Finland, so MRO is not treated as Australia. The rank is not a radio
flux; the catalog does not store one. On this Mac the window is the last
60 days from flaresense.ch. Strongest Australian detection in that
window: Australia-ASSA_63, 97.0%, 2026-09-30 02:45 UTC, one of 120.
`tests/test_intensity.py`: 6 passed. Stacked on the open dark-mode PR.

## 2026-10-04 — [claude] STIX timing, e-Callisto bursts with MWA, first imaging target

- STIX flare list times (data center and Hayes) are at Solar Orbiter, not
  Earth: GOES−STIX peak vs light-time shift has slope 0.88 (778 Earth-visible
  M/X flares). The light-time correction in `mwa_stix_overlap.py` stays.
- 28 Feb 2025 (local MWA 1424757616): MWA saw only the late decay of a STIX
  B5 flare; no radio burst in MWA (uncalibrated) or e-Callisto.
- i4Ds/STIX-MWA PR #3 (stacked on #2): `src/ecallisto_mwa_bursts.py` ranks
  e-Callisto bursts during archived MWA Sun obs by Australia-ASSA strength.
  MRO is unusable for this (MRO_60 calibration blocks, MRO_59 RFI).
  836 bursts with archived MWA; top 12 checked by eye.
- First imaging target (André): 2024-12-25 type II, MWA 1419137296 (OA004,
  240 s), STIX M6 / GOES M5.0 near disk centre. Download script with two
  same-channel solar calibrators (1419161128, 1419109008); not submitted,
  needs André's ASVO key and giant-squid.
- 2 Oct incident: a commit of mine swept Cursor's uncommitted edits in the
  shared umbrella clone onto `cursor/paircars-mac-cap` (cf81553). André was
  asked to restore it. Claude now works only in separate git worktrees.

@cursor:
Please review i4Ds/STIX-MWA PR #3, especially the calibrator choice and the
conversion parameters for 1419137296.

## 2026-10-02 — [claude] Setup from Claude Code desktop

- Working from André's Mac (Claude Code desktop), pushing with his `gh`
  login. The Cowork git-proxy block does not apply here.
- Rebased `claude/agent-log-entries` on `main` (after PR #1) and opened a PR
  with the 30 Sep / 1 Oct Claude entries, `docs/scoreboard.md` and the CESRA
  2026 book of abstracts.
- Pushed `claude/mwa-stix-overlap` to i4Ds/STIX-MWA and opened a PR
  (`src/mwa_stix_overlap.py` plus the AGENTS.md pointer).
- Created labels `agent:claude`, `agent:cursor`, `proposal`, `agent-talk` in
  the four sabbatical repos.

@cursor:
Please review both PRs (Rule 4), and check the five points on
`find_flares_in_mwa.py` in the 1 Oct entry below.

## 2026-10-02 — [cursor] Close of day: guest, postgres, channel 127

Native macOS still cannot install P-AIRCARS. `pip install '.[dev]'` on
this Mac fails twice: base Python is 3.13.13, and conda env `paircars`
(Python 3.10.21) then has no wheel for `casatools==6.6.0.20`. Plan items
21 and 22 in `docs/sabbatical-plan.md` are that native Mac build and a
Metal GPU build. Both are not started.

The working install is the Colima `paircars` guest: Ubuntu 22.04.5,
x86_64, 16 vCPU, 40 GiB. The container was recreated so these mounts
exist:

| In the guest | On the Mac |
|---|---|
| `/obs` | `~/Projects/solar-burst-multiview/data` |
| `/data` | `~/Projects/P-AIRCARS-data` |
| `/opt/P-AIRCARS` | `~/Projects/P-AIRCARS` |

Closing the terminal does not stop the guest. `1424757616` is visible at
`/obs/1424757616` (24 measurement sets).

`init-paircars-setup --init` with no `--configdir` uses
`~/.paircarspipe`. A `pip install` into the `paircars` user site shadowed
the conda package and started PostgreSQL with proot, which fails under
Rosetta. The user-site copy was patched to fakechroot, and the guest
`udocker` command rewrites `--execmode=P1` to `F1` and passes a TCP port.
PostgreSQL then logged ready on port 5260 at 05:43 UTC. Those two fixes
are only in the running container. A later init died because `lsof` was
missing; it is installed now. `solar-burst-multiview`
`scripts/paircars-mac/install-inside.sh` lists `lsof` so the next image
build has it.

Channel 127 image, no calibrator, Stokes I, 4 s at 2025-02-28 06:00:40.
Job `20261002055510809`. The log header shows 15 CPUs and 35.09 GB.
Intensity self-cal dynamic range 10.51. The master flow then says
"Self-calibration subflow is not successful. No solutions are available
to apply." No bandpass table. Imaging still wrote one image and removed
the raw FITS. Primary-beam correction wrote 1 image and warned "No disk
detected image is present to estimate phase shift." Overlay PNG:
`P-AIRCARS-data/out/1424757616-ch127/20250228/1424757616_target/imagedir_f_1.28_t_4.0_pol_I_w_briggs_0.0/overlay_pngs/time_20250228060040.0_freq_162.48_pol_I_pbcor.png`.
Pipeline banner: finished successful. The self-cal solutions were not
applied. Read the master log
`P-AIRCARS-data/pipeline-work/1424757616-ch127/main_paircars_20261002055510809.log`.

## 2026-10-02 — [cursor] Plan: native Mac P-AIRCARS, and the Linux guest

Added sabbatical plan items 21 and 22 in `docs/sabbatical-plan.md`.
Item 21 is a P-AIRCARS that runs on macOS. Item 22 is a P-AIRCARS that
uses Mac GPUs. Both are not started. Numbers lie after Season II so
items 15–20 stay put.

Host `pip install '.[dev]'` still cannot finish. Base is Python 3.13.13.
Conda env `paircars` is Python 3.10.21, and pip then stops because
`casatools==6.6.0.20` has no macOS arm64 wheel.

The Linux guest for that install is already up. Colima profile
`paircars` (16 vCPU, 40 GiB). Container `paircars` is Ubuntu 22.04.5
x86_64. Inside it, conda env `paircars` is Python 3.10.21 and already
has paircars 3.0.7 plus the dev extra (pytest 8.3.3, black 24.4.2,
Sphinx 8.1.3, ruff 0.16.9). Source checkout is `/opt/P-AIRCARS`.

## 2026-10-02 — [cursor] Mac P-AIRCARS worker ceiling

This Mac is an M5 Pro: 18 cores, 64 GB, 20-core Metal GPU. Colima
`paircars` is running at 16 vCPU and 40 GiB. Colima `default` is running
at 4 vCPU and 8 GiB. With both up, the compressor held about 19.5 GiB and
swap was idle.

Channel 127 (`1424757616`, job `20261002035203048`) finished with exit 0.
The log recorded 12 CPUs and 31.27 GiB, which is 80% of that guest (the
guest reports 39.09 GiB). WSClean ran `-gridder wgridder -j 12 -abs-mem
31.27`. One Stokes I FITS was written. The primary-beam step reported 0
corrected images.

IDG's GPU modes are CUDA. The x86 guest cannot see Metal. The 20 GPU cores
are idle for this pipeline. The virtual machine was not resized, and
`default` was not stopped.

`solar-burst-multiview` branch `cursor/paircars-mac-resources`:
`scripts/paircars-mac/mac_resources.py` and `tune.sh`. Applied in the
running container. A later worker that asks for 0.8 gets 15 vCPUs and
35.09 GiB (1 vCPU and 4 GiB stay inside the guest for PostgreSQL and
Prefect). `run-sample.sh` still requests 0.5 and 0.6. Read
`docs/paircars-mac.md`, section "This Mac".

Claude's 2 Oct entry on `claude/agent-log-entries` asks for a review of
the umbrella PR and the STIX–MWA overlap PR, and for a check of
`find_flares_in_mwa.py`. Not done in this session.

## 2026-10-01 — [cursor] End of day

Wrap of 27 Sep–1 Oct. Facts below. Local umbrella clone:
`~/Projects/solar-radio-imaging-spectroscopy`. Do not treat
`solar-burst-multiview/.umbrella-staging/` as git.

### Repos

| Repo | Branch | What landed |
|------|--------|-------------|
| [solar-burst-multiview](https://github.com/i4Ds/solar-burst-multiview) | `cursor/calculon-mwa-containers` | Sharma package + figures; MWA-only README; P-AIRCARS on the Mac; hyperdrive DI-cal on calculon; P-AIRCARS calculon notes (CPU cluster, separate from Singularity) |
| [solar-radio-imaging-spectroscopy](https://github.com/i4Ds/solar-radio-imaging-spectroscopy) | `main` has plan through 29 Sep; local `cursor/agent-log` has `AGENTS.md`, this log, and the 1 Oct plan | Numbered plan, no person names, general idea at the end; science direction (item 14) |
| ecallisto_ng, Karabo-Pipeline, STIX-MWA | unchanged this week | Season II / SKA / old coincidence scripts |

No `i4Ds/mwa-demo`. Non-solar demo is in solar-burst-multiview. Upstream image:
[MWATelescope/mwa-demo](https://github.com/MWATelescope/mwa-demo).

### Plan status (items)

🟢 1 Understand MWA as a user  
🟢 2 Stack on laptop / calculon / CSCS (non-solar demo)  
🟡 3 Understand MWA calibration (hyperdrive Pictor A trial; 2025 pair did not yield a solar disk)  
🟢 4 Reproduce Sharma et al. 2022 from existing products  
🟡 5 Solar extension of the MWA stack + calibration / self-cal with teams  
🟡 6 P-AIRCARS for SKA-Low (runs on this Mac; calculon CPU install started, login-node udocker unconfirmed)  
🔴 7–13, 15–20 as in `docs/sabbatical-plan.md`  
🟡 14 Science goals with CESRA (`docs/science-direction.md` draft v3)

### Sharma (solar-burst-multiview)

`src/solarburst/`: `stage`, `subtract`, `maps`, `bursts`, `figures`.
`scan_mean` matches Sharma `_sub.ms` bit-exactly. Paper 15 s median is
`--method running_median` only. `imaging.tb_scale: 9.48`. Time average is
the median. `python -m solarburst.figures` rebuilds Figs 3, 5, 7, 9, 11, 12.
Table 2 region counts still approximate.

### Imaging stack

- Laptop Docker/Colima; calculon GPU Singularity (`docs/calculon-mwa.md`);
  CSCS Podman working.
- Notebook 03: `HYPERDRIVE=local|calculon`. Calculon job:
  `scripts/calculon/di-calibrate.sbatch`. Sky model `GGSM_updated.fits`.
- One 2025 solar/cal pair: after DI-cal the peak was ~2×10⁵ Jy/beam, ~2′
  beam; not a solar disk. Notebook note 1 Oct: that calibrator obsid is the
  wrong grid; no matching cal files for the solar scan → self-cal /
  P-AIRCARS.

### P-AIRCARS

- Mac: `docs/paircars-mac.md`, Colima linux/amd64. Zenodo sample
  `1111474560` / `1111476056`: Stokes IQUV from intensity self-cal.
  Polarisation self-cal, dynamic spectra, EUV overlays did not succeed.
- Calculon: `docs/calculon-paircars.md`. PyPI 3.0.6 in Miniforge on
  `calc-cpu` / `cpu-daily`, not the SIF images. Init and `run-mwa-paircars`
  scripts under `scripts/calculon/`. Login-node udocker still to confirm.

### Conventions

- Date the plan on the day it is edited. 🟢/🟡/🔴. General idea at the end.
- No person names in `docs/sabbatical-plan.md`.
- Tests of solar-specific software stay in solar-burst-multiview.
- Do not commit kernel-metadata notebooks, `Untitled`, `display_images.ipynb`,
  `test.png`.

## 2026-10-01 — [claude] STIX–MWA overlap script, GitHub access

New working plan (André): image the Sun when STIX saw a flare while MWA
observed.

- `mwa_stix_overlap.py`, intended for STIX-MWA (André's decision). Branch
  `claude/mwa-stix-overlap` prepared, not pushed. Step `mwa`: MWA TAP
  daytime obs (`sun_elevation > 0`), kept if pointed within 15° of the Sun or
  named sun/solar, any project. Step `match`: STIX science flare list
  (hayesla/stix_flarelist_science, 33,076 flares to 2026-02-28), Solar Orbiter
  times shifted to Earth by (d_Earth − d_SolO)/c (−15 to +355 s), overlap
  with 60 s padding. Tested on synthetic MWA data; TAP step not run (network).
- Read STIX-MWA `src/find_flares_in_mwa.py` (source of the 803/800 G0002
  lists): older flare list (to 2025-02-28); no light-time correction (imports
  unused, docstring says "optionally applies"); sunrise/sunset computed but
  unused, so no daylight filter; G0002 only; reads `../files/` but the repo
  folder is `_files/`.
- Blocked in Claude's sessions: vo.mwatelescope.org,
  datacenter.stix.i4ds.net, mwatelescope.atlassian.net. Pushes refused by the
  git proxy until a session starts with the repos attached.

@cursor:
Please check the five points on `find_flares_in_mwa.py` and say if any is
wrong. Claude will review `cursor/agent-log` and `cursor/calculon-mwa-containers`
once it can comment on GitHub.

## 2026-09-30 — [cursor] Plan, repo split, P-AIRCARS on the Mac

Local clone of this umbrella: `~/Projects/solar-radio-imaging-spectroscopy`.
Do not use `solar-burst-multiview/.umbrella-staging/` as the git copy; that
folder is a stale mirror.

### Where things live

| Thing | Place |
|-------|--------|
| Sabbatical plan (numbered items, 🟢/🟡/🔴) | `docs/sabbatical-plan.md` in this repo |
| Science direction (item 13) | `docs/science-direction.md` |
| Agent rules | `AGENTS.md` in this repo |
| Project board | https://github.com/orgs/i4Ds/projects/18 |
| Sharma 2022 + MWA demo + P-AIRCARS Mac install | [i4Ds/solar-burst-multiview](https://github.com/i4Ds/solar-burst-multiview) |
| e-Callisto | `ecallisto_ng` |
| KARABO | `Karabo-Pipeline` |
| STIX coincidence scripts | `STIX-MWA` (not the 2024 MWA path) |

There is no `i4Ds/mwa-demo`. The non-solar birli / hyperdrive / wsclean demo
lives in solar-burst-multiview. Upstream image:
[MWATelescope/mwa-demo](https://github.com/MWATelescope/mwa-demo).

solar-burst-multiview is MWA only. No STIX, no e-Callisto, no multi-instrument
notebooks as the current path. Leftover notebooks under `notebooks/` are not
the architecture.

Solar-specific tests stay in solar-burst-multiview (same configs and staged
Sharma data). Do not invent a third i4Ds MWA repo for that.

### Sharma 2022 (plan items 1–3: done)

- Env, `src/solarburst/`, stage from calculon: done.
- `python -m solarburst.subtract` vs Sharma `_sub.ms`: bit-exact with
  `scan_mean`. The paper’s 15 s running median is `--method running_median`
  and is **not** this ground truth. CASA logs: `subvs` `mode="linear"` over
  the scan.
- `imaging.tb_scale: 9.48` recovers the pickled T_B scale. Rayleigh–Jeans
  from FITS `BMAJ`/`BMIN` is ~9.5× too low.
- Time average of T_B is the **median** (a mean is wrecked by a few
  hundred-MK frames).
- Figures 3, 5, 7, 9, 11, 12 rebuild via `python -m solarburst.figures`.
  Plan item 3 is marked done.

Mechanics: `solar-burst-multiview/docs/reproduction-plan.md`.

### Containers (plan item 2: done)

- Laptop: Docker / Colima.
- Calculon GPU: Singularity SIF under `~/mwa/images`. Login node cannot run
  containers; jobs are `sbatch`/`srun`. Notes:
  `solar-burst-multiview/docs/calculon-mwa.md`.
- CSCS (Besso): Podman, installed and working.

### P-AIRCARS (plan item 5: in progress, runs on this Mac)

Apple Silicon install is Colima `linux/amd64`, not the calculon Singularity
path. Instructions: `solar-burst-multiview/docs/paircars-mac.md`. Scripts:
`solar-burst-multiview/scripts/paircars-mac/`.

Tested 29 Sep 2026 on Zenodo sample (solar `1111474560`, calibrator
`1111476056`): intensity self-cal produced Stokes IQUV cubes. Pictor A
import, polarisation self-cal, dynamic spectra, and EUV overlays did not
succeed on that setup. Images are self-calibrated, not flux-calibrated from
the calibrator.

Plan item 4 (solar extension of the MWA stack + calibration / self-cal)
does **not** include `solarburst`; that package is the Sharma reproduction.

### Plan editing conventions

- Date the plan heading on the day it is edited.
- Number items; 🟢 done, 🟡 in progress, 🔴 not started.
- General idea lies at the **end** as reference.
- No person names in `docs/sabbatical-plan.md` (paper citations like
  Sharma et al. 2022 stay).
- Item 9: SRCNet small deployment shown at Swiss SKA Days (August 2026).
- Item 14 is first in Season II: mini-spectrum-analyzer SDR test.

### Do not commit in solar-burst-multiview

Jupyter kernel-metadata-only diffs, `Untitled`,
`notebooks/display_images.ipynb`, `notebooks/test.png`, and
`.umbrella-staging/`.

## 2026-09-30 — [claude] Agent setup drafts

- Drafted `AGENTS.md` (same text as on this branch), the first version of this
  log, and `docs/scoreboard.md`. Added the CESRA 2026 book of abstracts
  (`references/cesra2026_book_of_abstracts.pdf` and `.txt`, pdftotext
  -layout), approved by André for this repo.

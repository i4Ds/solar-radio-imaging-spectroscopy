# Solar radio imaging spectroscopy

André Csillaghy's 2026 sabbatical (FHNW, Institute for Data Science): **how
AI-assisted ("agentic") software can help us make and understand radio images
of the Sun.** This page shows the main results so far. The code lives in the
repositories listed at the end.

**Latest status:** [Where we are](#where-we-are).

**Why radio images of the Sun?** When the Sun flares, it accelerates electrons
to high speeds. Some of them race out through the solar atmosphere along
magnetic field lines and make the gas there emit radio waves. The radio
frequency tells us how dense the gas is, and therefore roughly how high above
the surface the emission comes from. Radio telescopes such as the Murchison
Widefield Array (MWA) in Western Australia, and soon the SKA, can take pictures
of this emission many times per second. The data volumes are large and the
processing chains complex, which is where better software, and AI assistance,
can help.

---

## Highlight 1 — Following one number through every calibration step (4 December 2015)

![One brightness ratio followed through each step of the P-AIRCARS calibration, and what tracing it back found](docs/highlights/deep_dive_20151204.png)

*Top: two frequencies only 1.3 per cent apart, 97.28 and 98.56 MHz, should
show the same quiet Sun, so the ratio of their brightness should stay near 1.
It is followed through each step of the P-AIRCARS calibration of 4 December
2015 (B3 to B8 are sections of the walkthrough). Orange: the flags we set by
hand on the calibration source are cleared before P-AIRCARS flags it itself.
Green: those flags are kept. Bottom: where tracing the jump back led.
(a) The calibration source, Centaurus A, has FM radio interference in four
fine channels, which we flag by hand. (b) With those flags cleared, two of
the channels are calibrated on the interference; with them kept, they are
left out. (c) The Sun's final image at the two frequencies, in both cases.*

P-AIRCARS is the pipeline that calibrates our MWA images of the Sun. We
wrote a [step-by-step walkthrough](https://github.com/i4Ds/solar-burst-multiview/blob/main/docs/paircars-walkthrough-dec4.md)
of it: a document that explains every step in plain words, following the
paper that describes the pipeline (Kansabanik et al. 2023), and a
[notebook](https://github.com/i4Ds/solar-burst-multiview/blob/main/walkthrough/paircars_walkthrough.ipynb)
that redoes each step on one five-minute quiet-Sun observation and plots what
it changes, from the pipeline's own files. It has about 50 figures, from the
telescope and the raw data to the final image.

- **The method.** Pick one number that should not change, here the
  brightness ratio of two neighbouring frequencies, and follow it through
  every step. Where it jumps, look inside that step.
- **What it found.** With the hand flags on the calibration source cleared,
  98.56 MHz comes out 27 per cent brighter than 97.28 MHz. The ratio jumps
  in one step, the first round of the polarisation calibration, and within
  that step in two fine channels, 98.80 and 98.96 MHz. Their calibration on
  Centaurus A is computed from FM radio interference: P-AIRCARS clears
  earlier flags on the calibration source before its own flagging, and its
  own flagging does not catch these two channels.
- **The check.** Full pipeline runs, each with one change: with the flags
  cleared, the ratio is 1.27; with the two channels flagged in the Sun data,
  1.03; with the hand flags kept (a one-line setting in P-AIRCARS), 0.99.
  With the flags kept the ratio stays between 0.99 and 1.02 through every
  step. Our cluster runs P-AIRCARS with the flags kept, and the change is
  written up for the P-AIRCARS developers.
- **A template for the next oddity.** The same steps (reference run,
  walkthrough, find the step, one-change runs, update everything) are
  written down as a [deep-dive
  template](https://github.com/i4Ds/solar-burst-multiview/blob/main/docs/deep-dive-template.md),
  to use whenever a result looks odd.
- **Still open.** The other P-AIRCARS results (Highlights 2 to 6) were made
  with the flags cleared. How much they change, in bands where the
  calibration source has interference, has not been checked.

## Highlight 2 — The quiet Sun at 24 frequencies, every 10 seconds (4 December 2015)

![The quiet radio Sun at 24 frequencies between 79 and 241 MHz, in 10-second steps](docs/highlights/quiet_sun_24ch_20151204.gif)

*The radio Sun on 4 December 2015 (03:50–03:55 UTC), a quiet day, at all 24
frequency bands the MWA recorded, from 79 MHz (top left) to 241 MHz (bottom
right), each 1.28 MHz wide: 28 images of 10 seconds each, one after the
other. Colours: radio brightness temperature, 0 to 1.4 million kelvin, the
same scale in every panel; black lines at 50 and 80 per cent of each image's
peak. Brown circle: the visible Sun.*

Highlight 4 shows this observation at four frequencies, each as one
five-minute average. Here P-AIRCARS, calibrated on Centaurus A and then
self-calibrated on the Sun, images every band the telescope recorded, every
10 seconds. The calibration keeps the flags we set by hand on FM radio
interference in the Centaurus A data (Highlight 1).

- **The Sun is there everywhere.** A disk shows in all 24 bands and all 28
  time steps. The only bad images are the first two at 131.84 MHz, which are
  much noisier than the rest.
- **The brightness is steady over the five minutes**, as expected for the
  quiet Sun: from one 10-second image to the next the peak typically changes
  by less than 1 per cent, and by at most 2 per cent. The peak is 0.9 to 1.1
  million degrees in most bands and 1.3 to 1.4 million between 196 and
  218 MHz, where the bright regions in the south-west and east of
  Highlight 4 stand out.
- **Neighbouring bands agree.** 97.28 and 98.56 MHz, the pair followed
  step by step in Highlight 1, peak at 1.08 and 1.09 million degrees.
- **The same run also measures polarisation.** For one 10-second image per
  band, centred on the ultraviolet image used for comparison (03:52:30 UTC),
  we also made the polarisation maps (Stokes Q, U and V). Their instrumental
  leakage is at most about 3 per cent of the total brightness, except at 79
  and 98 MHz. A small patch of circular polarisation (1 to 2 per cent) lies at
  the same place in most bands from 120 to 240 MHz. It is at the level of the
  leakage, so whether it comes from the Sun is not confirmed.

Single-band movies, the polarisation maps and the comparison with the
ultraviolet image: [4 December 2015 on the quiet-Sun
gallery](https://jubilant-dollop-5y88y7y.pages.github.io/o/1133236216.html).

## Highlight 3 — A third pipeline on the quiet Sun: rapthor (3 December 2015)

![The quiet radio Sun at 108 MHz made with CASA, P-AIRCARS and rapthor, over an ultraviolet image](docs/highlights/rapthor_quiet_20151203.png)

*The radio Sun at 108 MHz on the morning of 3 December 2015 (03:40–03:44
UTC), the observation the MWA team published as their Figure 4 (Sharma &
Oberoi 2020). Top, from left: our CASA remake (the average of 570
half-second images); P-AIRCARS without and with self-calibration; rapthor
after its first and its third round of self-calibration. Colours: radio
brightness temperature in millions of kelvin, the same scale in every panel;
black lines at 70 to 95 per cent of the peak. Brown circles: the visible Sun
and twice its radius. Bottom: the Sun in extreme ultraviolet (SDO/AIA 193 Å)
with each radio map's 50 per cent (white, dashed) and 80 per cent (cyan)
contours.*

Rapthor is the self-calibration pipeline of the European LOFAR telescope;
a version adapted to the MWA now runs on our cluster. This is the first time
we ran it on the Sun, as a third check next to CASA and P-AIRCARS. Rapthor
started from the raw MWA data, independent of P-AIRCARS. We calibrated those
data ourselves with DP3, the calibration program rapthor itself uses. DP3
measured the antenna gains on the radio source 3C444, using a catalogue of
the 300 brightest sources around it and the MWA antenna pattern. The Sun
was observed with 13 dB more signal attenuation than 3C444, so the
calibrated data were multiplied by 20, as P-AIRCARS also does.

- **Brightness agrees.** After three rounds, rapthor gives a peak of 0.92
  million degrees and a total of 29.9 kJy within twice the Sun's radius.
  The CASA remake gives 0.89 and 29.4, P-AIRCARS with self-calibration 0.82
  and 27.5: all three within about 10 per cent. Rapthor and P-AIRCARS use
  the same reference source, the same sky catalogue and the same factor
  of 20, so only the CASA brightness scale is fully independent of
  them. An earlier rapthor run that started from P-AIRCARS's
  calibrated data gave 26.6 kJy, 11 per cent less; the cause of that
  difference is not confirmed.
- **The brightest part differs.** After three rounds, rapthor's brightest
  emission (cyan) lies on a ridge south of the disk centre, as in the CASA
  remake, with only a small island left in the north. P-AIRCARS has a
  second bright patch there. After its first round rapthor still shows
  that northern patch, so it shrinks during rapthor's self-calibration, not
  because of where rapthor started. Which picture is right is not known
  yet.
- **The Sun is not what rapthor was built for.** LOFAR's settings expect a
  sky of many small sources, not one bright source half a degree across.
  With them, rapthor's later rounds grew a false bulge of emission below the
  Sun's southern edge. Tests on 1 December 2026 traced it to the faint outer
  corona (between one and two solar radii) missing from rapthor's model of
  the Sun. Cleaning deeper, so that the model holds 92 per cent of the Sun's
  flux instead of 76, removed the bulge; the run shown here uses that
  setting.
- **Hyperdrive could not calibrate these data.** The MWA's own calibration
  program, which we use for the 2022 flare, converged only on the lowest
  0.3 MHz of each band of these 2015 files, whatever we changed. CASA and
  DP3 calibrate the same files. The cause is not confirmed.

So far this is one five-minute scan at one frequency. The same settings
still have to be tried at 160 MHz and on other mornings.

Maps, the bulge tests and all intermediate steps: [3 December 2015 on the
quiet-Sun gallery](https://jubilant-dollop-5y88y7y.pages.github.io/o/1133149192.html).

## Highlight 4 — A second quiet morning: what the calibration source does (4 December 2015)

![The quiet radio Sun at four frequencies on 4 December 2015, made with two pipelines, over an ultraviolet image](docs/highlights/quiet_sun_20151204.png)

*The radio Sun on another morning without flares, 4 December 2015 (03:49–03:54
UTC), at 108, 162, 217 and 240 MHz. Top: CASA, each map the average of 579
half-second images. Middle: P-AIRCARS, one 280-second image per frequency.
Colours: radio brightness temperature in millions of kelvin; each panel has its
own scale. Brown circles: the visible Sun and twice its radius. Bottom: the Sun
in extreme ultraviolet (SDO/AIA 193 Å, 03:52 UTC) with the brightest fifth of
each radio map: CASA in cyan, P-AIRCARS in magenta.*

Three days after the morning of Highlight 5, made the same way: both chains are
calibrated on the radio galaxy Centaurus A with the same model of the radio
sky.

- **The two chains again agree on the overall picture.** Both see a radio Sun
  larger than the visible one, with peaks of 0.9 to 1.4 million degrees. At
  217 and 240 MHz both show the same two bright regions: a large one in the
  south-west and a smaller one in the east.
- **Brightness agrees to within about 40 per cent.** CASA is higher at 108
  and 162 MHz (1.26 against 0.91 million degrees at 162 MHz), P-AIRCARS at
  217 MHz; at 240 MHz the two agree (0.94 and 0.99).
- **The position does not agree yet.** The CASA maps lie 200 to 280
  arcseconds (about two resolution elements) south-east of the P-AIRCARS
  maps. Using the proper model of Centaurus A (two radio lobes, not a single
  point) removed about a quarter of the offset on 4 December (it was 280 to
  380 arcseconds); on 1 December the same change removed about half. The
  cause of the rest is not known. One difference between the two mornings:
  on 4 December Centaurus A was observed low in the sky (46° above the
  horizon, against 76° on 1 December), and at 240 MHz almost half of the CASA
  calibration solutions failed, which is why that CASA map is patchy. Whether
  this explains the remaining offset has not been tested.

Maps and all intermediate steps: [4 December 2015 on the quiet-Sun gallery](https://jubilant-dollop-5y88y7y.pages.github.io/o/1133236216.html).

## Highlight 5 — The quiet Sun, two ways (1 December 2015)

![The quiet radio Sun at four frequencies, made with two pipelines, over an ultraviolet image](docs/highlights/quiet_sun_20151201.png)

*The radio Sun on a morning without flares, 1 December 2015 (03:48–03:53
UTC), at 108, 162, 217 and 240 MHz. Both rows are made from the same MWA
observation by two independent processing chains. Top: CASA, the standard
radio-astronomy package; each map is the average of 579 half-second images.
Middle: P-AIRCARS, the MWA team's solar pipeline; one 280-second image per
frequency. Colours: radio brightness temperature in millions of kelvin; each
panel has its own scale. Brown circles: the visible Sun and twice its radius.
Bottom: the Sun in extreme ultraviolet (SDO/AIA 193 Å, 03:51 UTC) with the
brightest fifth of each radio map: CASA in cyan, P-AIRCARS in magenta.*

Even without flares the Sun is bright in radio: the emission comes from its
hot outer atmosphere, the corona. 1 December 2015 is one of the quiet-Sun days
we picked from the MWA archive for 2013–2015. Such days set the brightness
scale against which the burst images are judged.

- **The two chains agree on the overall picture.** Both see a radio Sun
  larger than the visible one, with peak brightness temperatures of 0.8 to
  1.6 million degrees, as expected for the corona.
- **They see the same structures.** At the two lower frequencies the
  brightest emission lies south of the disk centre. At 162, 217 and 240 MHz
  both show a compact bright source at the north-west edge of the Sun, next
  to a bright region in the ultraviolet image, at the same place within
  about 90 arcseconds (less than one resolution element).
- **They differ in brightness.** The peak brightness differs by up to about
  55 per cent, in both directions: CASA is higher at 108 and 162 MHz,
  P-AIRCARS at 240 MHz (0.80 against 1.24 million degrees). Which chain is
  right on brightness is not yet known.

Both chains are calibrated on the same reference radio source, the galaxy
Centaurus A, observed 2.8 hours earlier, using the same model of the radio
sky. P-AIRCARS then refines the calibration on the Sun itself
(self-calibration). The model matters: Centaurus A is not a point but two
radio lobes on either side of the galaxy, and treating it as a point on the
galaxy shifts the whole radio image of the Sun by 150 to 200 arcseconds.

## Highlight 6 — Twenty radio bursts from the MWA archive (2022–2026)

![The best MWA image of each of 20 radio bursts, 2022 to 2026](docs/highlights/archive_overview_2026-10-26.png)

*The best image of each radio burst we have imaged so far from the MWA
archive, in date order. Each panel has its own colour scale. Cyan circle: the
visible Sun; cyan lines: where the burst reaches 50 % and 90 % of its peak;
white: a 15° grid of solar latitude and longitude. Above each panel: date and
time (UTC), the burst type seen by the e-Callisto stations, the X-ray flare
class (GOES) during the observation, the frequency, the length of the image
and how far the burst stands above the noise ("peak/rms"). Two images are
marked "weak" (peak/rms below 100).*

Since 19 October the pipeline has been running through the archive: e-Callisto
picks the observations with a clear burst, and for each one the solar
pipeline P-AIRCARS makes an image at the burst maximum on our cluster. The
recipe is the same every time: one frequency where possible (162.5 MHz, 15 of
the 20 events) and 4-second images, so the events can be compared.

What the 20 images show:

- **Most bursts are one compact source.** The bursts lie all over the disk,
  from the centre to the edge. The strongest stand more than 1000 times above
  the noise (16 September 2022: 2664).
- **Some do not.** 10 August 2024 and the third burst of 11 November 2025 show
  a second, weaker source. The type IV burst during the X1.4 flare of 30 March
  2026 breaks up into several patches, and it is also the weakest image (53).
- **One burst lies above the edge of the Sun.** On 12 December 2025, at 213.7
  MHz, the source is outside the west limb, 1.27 solar radii from the centre.
  For this event we made 2-second images over the whole observation at all
  eleven archived frequencies.

Not yet done: whether each source matches its flare and active region, and
whether the brightness is right (still open, see [Where we are](#where-we-are)). Two events are not in the
figure: on 21 December 2023 the image shows stripes instead of the Sun, and on
29 December 2024 P-AIRCARS stops with a programming error before the image.

Older highlights: [docs/older-highlights.md](docs/older-highlights.md).

---

<a id="where-we-are"></a>

## Where we are (2 January 2027)

**Season I — imaging (October–December).**

- **Done:** understanding the MWA and its data; the MWA processing software
  running on a laptop, on our cluster (calculon) and at the Swiss National
  Supercomputing Centre (CSCS); reproduction of Sharma et al. 2022; the first
  event from our own MWA archive (30 September 2022) imaged every 4 s, every
  2 s and, for the main burst, every quarter of a second ([older highlights](docs/older-highlights.md#four-images-per-second-the-burst-flickers-30-september-2022)).
- **The quarter-second burst (12–13 October):** 224 images over 56 seconds at
  148.5 MHz, made from the raw data (1.1 TB) with the solar pipeline P-AIRCARS
  on our cluster. The burst is a series of brightenings: 13 of them stand far
  above the noise, and all come from the same place within 10 arcseconds. A
  brightening just before the burst lies about 120 arcseconds further north.
- **In progress:** the brightness scale. Our pipeline
  reproduces the MWA team's published quiet Sun of 3 December 2015 (0.58
  against 0.63 million degrees). Our 2022 quiet Sun is fainter (about 0.35):
  calibrated on the reference source alone, both years agree, but
  self-calibration raises 2015 and lowers 2022. The noise storm is a likely
  reason, not yet confirmed. On 13 November André and Cursor remade the
  2015 images the way the published files say they were made. At 108 MHz
  our map now matches the published one (0.88 against 0.89 million degrees;
  the paper's caption says 0.92). At 162 and 217 MHz our maps agree with the
  published images, converted to brightness the same way, within a few per
  cent, but both stay below the caption (about 1.0 and 1.1 against 1.2 and
  1.5 million degrees). Why is not confirmed yet. By 17 November all 570
  half-second images in each of the four bands were remade; their average
  agrees with the published images within 4 per cent in every band. This
  work reached the main line on 1 December. Also in progress:
  combining MWA with e-Callisto, STIX and SDO.
- **Stopped:** quarter-second images of the rest of the flare (before and after
  the main burst). The first of these runs failed on 13 October; no such run
  since 19 October either (checked 22 October).
- **Since 19 October:** the archive campaign (plan item 7) has its first
  images. Recipe: one image per burst, all at the same frequency (162.6 MHz),
  4 seconds at the burst maximum, with the solar pipeline's self-calibration.
  The test case, a type II burst on 25 December 2024, gives one compact source
  in the south of the disk, during a medium-size (M-class) X-ray flare and
  well south of its active region; whether its brightness is trustworthy is
  still open (the burst light curve has flat tops that may mean the receiver
  was saturated). Ten of the eleven newest events that are open to us
  (observed with the full 256-tile array) were imaged on 21–22 October; the
  last one was still being processed on 22 October (not checked since: the
  cluster was not reachable on 23 October). Three of them lie at a slightly
  higher frequency because the observation lacks 162.6 MHz, and in three the
  MWA shows no clear burst at that frequency. None of these images has a
  written verdict at that time (written on 1 January, see "Since
  31 December"). Five more events are under embargo until 2027–2028.
  The round started on 23 October is done (checked 26 October). Nine of the
  ten events from 2022–2024 were imaged; on 29 December 2024 P-AIRCARS stops
  with a programming error, and on 21 December 2023 the image shows only
  stripes. For 12 December 2025 there are 2-second images over the whole
  two-minute observation at all eleven archived frequencies with a
  calibrator (124 to 221 MHz), as a movie with all frequencies side by side.
  The burst does not drift visibly within those two minutes. All images are
  on the image board on André's laptop (Highlight 6 shows the best of each).
  André set the two main goals of the sabbatical (see "Goals" below): a
  catalogue of MWA bursts with e-Callisto, STIX and GOES counterparts, and a
  comparison of calibration methods. Earlier in this period: the SKA
  simulation package Karabo runs natively on André's Mac (graphics processor
  about 5.6 times faster; the change stays local), and André drafted two
  bachelor projects for after the sabbatical.
- **Since 26 October:** no new campaign images in the main line (the
  cluster could not be checked on 15 November). On 12 November André and
  Claude chose one quiet-Sun observation per day from 2013 to 2015 (305
  days, each with the closest calibrator where there is one; none for 2013).
  The data will come on André's drive, not from the archive service. On
  25–30 October Cursor compared receivers that could replace an e-Callisto
  station (own page, below).
- **Since 15 November:** so far the 2015 remake started from the MWA team's
  already-calibrated data. On 17 November André and Cursor ordered the
  original, uncalibrated 2015 data from the MWA archive: the Sun at half a
  second and the reference source the team used that morning (Centaurus A),
  which we did not have. Both arrived on our cluster.
- **Since 17 November:** André and Cursor found that the MWA team's 2015
  calibration only corrected the phase of the signals, not their strength.
  So P-AIRCARS was dropped for this remake (André's decision); instead the
  team's own calibration tables were applied to the uncalibrated archive
  data. From those data all 570 half-second images per band were made
  (19 November). The bright regions lie in the same places as in the
  published Figure 4, and the average brightness comes out 6–8 per cent
  above the published images at 108 and 162 MHz and about a fifth above at
  217 and 240 MHz. Our images are again sharper than the published ones at
  the higher frequencies. The raw signal strength in the archive data is
  about a quarter of that in the team's files; the conversion to
  brightness takes that out, so the reason is open but may not matter for
  the brightness. A finer-resolution copy of the same data, and one
  quiet-Sun day (4 December 2015) as a first test of the 2013–2015 list,
  were ordered from the archive. All of this reached the main line on 1
  December. No new campaign images.
- **Since 20 November:** Cursor, with André, made quiet-Sun maps of four
  more mornings: 3 December 2015 ten minutes after Figure 4, 4 and 8
  December 2015, and 26 March 2015. The same Sun ten minutes later comes
  out 18–25 per cent brighter in every band. The Sun does not change that
  fast, so this is the spread of the brightness method itself (it depends
  on the radio sky behind the Sun, which moves with the pointing). On 26
  March three of the four bands failed (impossible brightnesses), and 4
  December is not yet on the same brightness scale. P-AIRCARS is back as a
  separate comparison, not as the remake: on Figure 4 it finds the Sun at
  108 and 162 MHz but only noise at 217 and 240 MHz, for reasons not yet
  known. The maps are in a private gallery. All of this reached the main
  line on 1 December. No new campaign images.
- **Since 24 November:** three quiet mornings now have maps from both CASA
  and P-AIRCARS at all four frequencies: 1, 4 and 8 December 2015
  (Highlights 3 and 4). On 8 December both show a quiet disk at 108 and
  162 MHz near 0.7 million degrees; at 217 MHz that morning is not a quiet
  disk. On 1 December, calibrating CASA on Centaurus A kept almost all
  half-second images in every band (before, most were thrown out above
  108 MHz). 4 December is now on the same brightness scale as the rest.
  The two pipelines still disagree on where the Sun is: by about 100
  arcseconds on 1 December and 200 to 280 on 4 December, after the better
  model of Centaurus A took out part of the offset. On 1 December the
  third pipeline, rapthor, ran on the Sun for the first time (Highlight
  3); a run from the raw data with its own calibration stopped at its
  first step on 2 December. A single procedure that runs all three
  pipelines on any quiet morning was written on 1 December; it has not
  yet produced a morning on its own. No new campaign images.
- **Since 2 December:** André and Claude ran rapthor from the raw data with
  its own calibration (Highlight 3); its brightness agrees with CASA and
  P-AIRCARS within about 10 per cent. They imaged a summer morning, 12 July
  2014, when the Sun stood lower in the sky. There the CASA Sun first sat
  about 370 arcseconds too far south. The cause is how the image was made:
  it was centred on the telescope's pointing, 3.4 degrees from the Sun, and
  that shifts a source far from the centre towards the zenith. Centred on
  the Sun, the shift is gone. A smaller shift of 120 to 200 arcseconds to
  the west remains, not explained. The CASA maps of 1 and 4 December 2015
  were made the same way, so part of their offset from P-AIRCARS may have
  the same cause; how much has not been computed yet. On 4 December 2015
  P-AIRCARS also made polarisation images at all 24 frequencies from 79 to
  241 MHz: the quiet Sun shows no circular polarisation above what the
  instrument itself leaks (up to about 3 per cent). The quiet-Sun list now
  has a calibrator within a day for 259 days (was 238); no new archive
  requests. No new campaign images.
- **Since 4 December:** André and Claude imaged the quiet Sun of 4 December
  2015 at all 24 frequencies the MWA recorded, every 10 seconds for five
  minutes (Highlight 2). The disk is there in every image; the brightness
  stays steady, as it should on a quiet morning; one band (98.56 MHz) looks
  miscalibrated, not confirmed. Rapthor, from the raw data of 3 December
  2015, was set up at all 24 frequencies too. Its calibration on the
  reference source failed in half of them until the shortest baselines
  were left out of that step; why is not confirmed. The 12 July 2014
  morning was imaged with P-AIRCARS at 24 frequencies as well. The position
  question (below) was not worked on, and Cursor has not worked since 1
  December. No new campaign images.
- **Since 6 December:** one check, by André and Claude on 10 December. The
  odd band of 4 December 2015, 98.56 MHz, gives the same picture of the Sun
  as its neighbour at 97.28 MHz, only 1.47 times brighter everywhere (checked
  on one 10-second image). So it is a brightness-scale error in that one
  band, not a different image; what causes it is not known yet. Nothing ran
  on the cluster since 5 December (checked 10 December). The position
  question was not worked on, and Cursor has not worked since 1 December.
  No new campaign images.
- **Since 11 December:** André and Claude first blamed the polarisation
  self-calibration step for 98.56 MHz being too bright on 4 December 2015;
  on 17 December the real cause turned out to be the lost interference
  flags (see "Since 13 December" and Highlight 1). All 24 frequencies were
  rerun without that step: 98.56 MHz then matched its neighbour, and most
  other bands below 125 MHz came out 2 to 10 per cent fainter. Both of those
  runs cleared the interference flags, so how much of that 2 to 10 per cent
  is the polarisation step is not confirmed. André and Claude also wrote a step-by-step
  guide, with a notebook, that redoes each P-AIRCARS calibration step on
  4 December 2015; trying the notebook on the cluster did not succeed, and it
  now runs on André's Mac, where it does not yet reach the imaging step.
  On 11 December they started the weak-burst method of the 2022 paper
  (small bursts found after subtracting the steady Sun) on one five-minute
  scan at 240 MHz, once with the MWA team's CASA calibration and once with
  P-AIRCARS: the CASA run finished on 11 December, the P-AIRCARS run
  stopped with an error, and neither has been looked at yet. No new
  campaign images. Cursor has not worked since 1 December.
- **Since 12 December:** André and Claude gave every step of the
  step-by-step P-AIRCARS guide (4 December 2015) a figure made from the
  pipeline's own files. Three things in it reach beyond the guide. An
  image of the calibration source, Centaurus A, made from its calibrated
  data, matches the source's sky model within 3 to 8 per cent: the
  brightness scale is right at that step, so the errors found so far enter
  later. Two findings bear on where the Sun is in our maps: P-AIRCARS's
  beam-corrected images lie one pixel (65 arcseconds) higher than its
  uncorrected images although both files give the same coordinates, and
  which of the two is placed correctly is not known; and the recorded data
  were centred 34 arcminutes from the Sun, for a reason not known. Finally,
  the factor by which the polarisation step brightened 98.56 MHz depends on
  the run: about 1.4 in the step-by-step run, where the interference in the
  calibration source was flagged, against 1.56 between the two 24-band
  runs, which also differ in that flagging. So part of the 1.56 is the
  interference, not the polarisation step (not confirmed). The cluster
  could not be checked (not reachable). No new campaign images. Cursor
  has not worked since 1 December.
- **Since 13 December:** André and Claude found why 98.56 MHz came out too
  bright on 4 December 2015, by following its brightness ratio to 97.28 MHz
  through every step of the step-by-step guide (Highlight 1): P-AIRCARS
  removed the flags we set on FM radio interference in the calibration
  source. With a one-line change that keeps those flags, the ratio is 0.99
  instead of 1.27 (confirmed by full runs); that version is now the default
  on the cluster, and the guide was rewritten for it. The way of working is kept
  as a template for the next odd result. A rerun of all 24 frequencies of
  that morning with that version was started on 17 December. In that
  rerun the calibration source's data carry no hand-set interference
  flags, so it tests whether keeping flags is enough on its own; the change
  only keeps flags that are already there. The same step also cleared the
  flags of broken antennas on the calibration source, and that step entered
  P-AIRCARS on 29 July 2026, so it is very likely in most P-AIRCARS results
  we have made (not checked version by version); how much each changes has
  not been checked. The report to
  the P-AIRCARS developers is drafted, not sent. No new campaign images.
  Cursor's only work since 1 December is a notebook that shows two
  P-AIRCARS problems we had already solved on the cluster in October.
- **Since 17 December:** André and Claude turned the checks of the
  step-by-step guide into 26 automatic tests that read a finished
  P-AIRCARS run and say which step went wrong. On 4 December 2015 they
  catch the lost flags from the calibration tables alone, before any image
  is made, and pass when the flags are kept. Two results are new and hold
  either way: the antennas the telescope marks as broken are only
  partly removed from the Sun's data (between 14 and 87 per cent of their
  data, a first measure still to be checked), so broken antennas very
  likely go into our Sun images; and the beam-corrected
  images lie 1 to 2 pixels (about 1 to 2 arcminutes) away from the
  uncorrected ones, with the same coordinates in both files. The broken
  antennas stay in because P-AIRCARS removes an antenna only from the
  baselines where it is listed first (confirmed on 18 December); a
  one-line change, tested on a copy of the data, removes it from all its
  baselines and is ready for André to review, not installed. The limits of the tests
  were set on this same morning, so they still need a second morning. A
  slow step of P-AIRCARS was also made faster (about 40 minutes down to
  seconds on André's Mac; results unchanged); this change is in the cluster
  version too, and is drafted for the developers, not sent. The
  24-frequency rerun of 17 December stalled after 7 of its 12 pairs; the
  other 5 were restarted on 18 December. No new campaign images. Cursor
  did not work.
- **Since 18 December:** the 24-frequency rerun of 4 December 2015 that
  keeps the flags finished on 18 December. Without hand flags on the
  calibration source, 98.56 MHz stays too bright (1.33 times 97.28 MHz in
  all 28 images): keeping flags is not enough, because P-AIRCARS's own
  flagging does not find the FM interference. The tests also find
  interference in the calibration source at 145.8 MHz, so this is not a
  one-band problem. A table of how much each band moved against the
  earlier run has not been made yet. The tests passed on a second morning,
  1 December 2015. André set the test limits. The change that removes
  broken antennas from all their baselines is now installed on the
  cluster. The quiet-Sun archive pipeline started on its first test days,
  26 March and 8 December 2015, from data already on our storage. The
  stored copies of 12 July 2014 were made with automatic interference
  flagging, so André had that day ordered again from the MWA archive, at
  the pipeline's own finer resolution. No images yet: most first attempts stopped on
  database timeouts and are being retried. The weak-burst comparison
  (2022 paper method, 240 MHz) found no burst in common between our CASA
  run and the published data cube; our reading of that cube's pixel size
  may be wrong by a factor of about 2, which would move the bursts in our
  reproduction figures (not confirmed). The P-AIRCARS weak-burst run
  stopped again, this time at the imaging step. No new campaign images.
  Cursor did not work.
- **Since 19 December:** André and Claude closed the 98.56 MHz case of
  4 December 2015: with our interference flags on the calibration source and
  the version of P-AIRCARS that keeps them, 98.56 MHz now matches 97.28 MHz
  (1.09 against 1.08 million degrees) over the whole scan; the new movie is
  Highlight 2. The polarisation step still raises the brightness by 1 to 15
  per cent below 170 MHz; why is not known. The weak bursts of the 2022 paper
  (240 MHz, one five-minute scan): the burst maps in the authors' files have
  pixels twice the size we had assumed (checked against the authors' own
  plot), and our reproduction figures were remade with it. Those maps were
  made by subtracting one fixed second from the whole scan, not with the
  running median the paper describes; done that way on our data, we get the
  same maps. A check directly in the measured signals, with no imaging, finds
  about half of our bursts there and none of the bursts of those maps. So the
  bursts in that file are very likely left over from the subtraction. On
  22 December Rohit Sharma told us that the maps behind the paper's figures
  are not on our storage, and whether this file is one of them is open
  (see "Since 21 December"), so this says nothing yet about the paper's
  result. Our CASA and
  P-AIRCARS runs find the same brightest bursts (22 in common) once
  P-AIRCARS starts with the Sun at the image centre. 26 March 2015, which
  failed all tests, was examined step by step: it holds a compact, strongly
  circularly polarised, flickering source next to an active region, most
  likely a noise storm (not confirmed), so it is not a quiet day; and the
  polarisation calibration from its calibration source is wrong in several
  bands. Smoothing that calibration across frequency repaired the worst band
  in a test. The archive pipeline: the MWA archive's new interface silently
  turned automatic interference flagging back on for two orders; such orders
  are now refused. Three days of 2014 and 1 December 2015 joined the test
  days (André), and the first test-day maps with the SDO ultraviolet image
  (AIA 193 Å) behind them were made. The cluster could not be
  reached tonight, so the runs started on 21 December are not checked. No
  new campaign images. Cursor did not work.
- **Since 21 December:** Rohit Sharma, through André, answered on the weak
  bursts: he said our remake of his method is wrong, and that the maps
  behind the paper's figures are not on our storage. André and Claude
  checked his 2020 files: our remake does what they record (one step after
  the subtraction is missing, a correction fixed in time that cannot
  remove the slowly changing disk), and it matches the file we had called
  his residual maps (correlation 0.94). But whether that file is the
  one behind the paper is open, and its noise does not match the paper's.
  Our earlier claim therefore holds only for that file; it says nothing yet
  about the paper. So André and Claude started to remake the paper's
  residual images themselves, with the method the paper describes, for all
  eight frequency bands and six scans. At 108 MHz the noise of a single image
  matches the paper's (about 1,100 against 1,400 degrees); at 240 MHz ours
  is four times lower, cause not known. Our bursts at 108 MHz cluster in one
  region, while the paper shows them over the whole disk. A test with the
  images turned upside down (negative), which can hold only noise, shows that
  one reading of the paper's detection rule gives a disk full of events at
  240 MHz, but nearly as many (91 per cent) in the negative images: those
  events are noise. Which reading the paper used is a question for Rohit;
  only one of six 240 MHz scans is done. Second, a test on 1 December 2015
  calibrated the Sun on the faint source 3C444 instead of Centaurus A. It
  works below 125 MHz and at 160 MHz, but at 131–146 MHz there is no Sun and
  above 175 MHz the Sun is 300 to 500 times too faint. The cause: the Sun
  itself, 80 degrees away, leaks into the 3C444 data through the telescope's
  side responses and is 5 to 30 times brighter there than 3C444, so the
  calibration is fitted to the Sun. This very likely affects every day
  calibrated on 3C444 at the higher frequencies (not checked day by day).
  Third, for the 42 quiet days of 2013, which have no calibrator with the
  same frequencies within a day: within a week the calibration changes by
  only a few per cent, but over months the antenna phases are lost, while
  the strengths stay within about 10 per cent. The proposal is to use the
  nearest calibrator for each frequency and let the self-calibration on the
  Sun find the phases; a test of this on 1 December 2015 was started (not
  checked: the cluster could not be reached tonight). The archive pipeline
  now smooths the polarisation calibration of the coarse-resolution days
  over frequency, and 26 March, 1 and 8 December 2015 run again with it; 3
  December 2015 joined the test days, calibrated on Centaurus A. The tests
  now report a one-frame burst or a polarised noise storm as a warning, not
  as a failure: on 1 December 2015 at 160 MHz a compact, circularly
  polarised source lit up at the north-west edge of the Sun for one
  10-second image. A step-by-step guide to the rapthor run of 3 December 2015
  was written. No new campaign images. Cursor did not work.
- **Since 22 December:** André and Claude tested how to calibrate the 42
  quiet days of 2013, which have no matching calibrator within a day, on
  1 December 2015. Given to P-AIRCARS the normal way, a calibrator 7 days
  away gives the same images as the one of the same morning. One 440 days
  away gives the right picture of the Sun, but 1.2 to 2.6 times too bright
  and with 3 to 4 times less contrast between the Sun and the noise at 160
  and 217 MHz. The Sun's total flux
  can also be measured without any calibrator, from the shortest baselines
  (the method of Oberoi et al. 2017); on that morning it agrees with the
  calibrated images within 15 per cent, and scaling the 440-day images to
  it gives about the right brightness. This is one morning and one far
  calibrator. The remake of the 2022 paper's residual images now covers all
  eight bands. A search with no prior knowledge finds the paper's drifting
  burst (145 to 108 MHz, about 60,000 degrees as in the paper) and, at
  240 MHz, the paper's train of bursts at the north-west limb at the same
  times; a standard test finds no regular period in the burst times, neither
  in ours nor in the paper's own. For the quiet-Sun archive pipeline, the
  test days were examined one by one: 15 October 2014 was an active Sun
  (radio continuum and bursts during the scan), 17 September 2014 a noise
  storm that the NOAA event lists do not report, and 12 July 2014 mostly
  quiet, with short spikes at 132 MHz that come from narrow-band
  interference. The tests now judge only instrument and software effects,
  never the Sun's own sources. A watchdog error that had overwritten
  finished images in 3 of 12 test runs was found and removed. The noon list
  was checked against the Learmonth and e-Callisto spectrographs (20 of 463
  days have a burst near the scan), and noon days of 2024–2026 were added
  (269 without X-ray flares). That check passes 15 October 2014, so it
  misses long-lasting radio emission such as noise storms (seen in its
  table tonight). The 3C444 finding of 22 December now has its own
  step-by-step note. André decided that the quiet-Sun pipeline becomes a
  versioned product, with releases from about 29 December. The cluster
  could not be reached tonight, so today's runs are not checked. No new
  campaign images. Cursor did not work.
- **Since 24 December:** André and Claude started the step-by-step
  calibration deep dive of 17 September 2014, the noise-storm day, at 178
  and 179 MHz; its runs on the cluster are not checked (the cluster could
  not be reached tonight). Cursor worked on Heliotime, the group's viewer
  for the GOES X-ray record: the long gaps in its public curve after 2010
  are a fault in combining the satellites' data, not missing observations.
  The fix works on a local copy; the public site is not rebuilt yet. No new
  campaign images.
- **Since 25 December:** André started the quiet-Sun archive run: the
  pipeline now orders data from the MWA archive and works through the whole
  list, with the 256 quiet days of 2024–2026 taking every other place. Those
  256 days were chosen with the radio check that misses noise storms (see
  "Since 22 December"), so some of them will be storm days. André and Claude
  also found that a success check had marked 37 good runs on test days of
  2024–2026 as failed; it is corrected, and those days were started again.
  For 12 July 2014, two runs that differ only in whether the narrow
  interference at 132 MHz is flagged were set up, to see whether that one
  channel changes the images. None of today's runs is checked (the cluster
  could not be reached tonight). No new campaign images. Cursor did not
  work.
- **Since 26 December:** the step-by-step calibration of 17 September 2014,
  the noise-storm day, ran through once at 178 and 179 MHz (André and
  Claude, evening of 26 December). The two neighbouring frequencies agree
  within 3 per cent until the polarisation step. That step then doubles the
  Sun's flux at 177.9 MHz and multiplies it by 3.3 at 179.2 MHz; without it
  the two agree again. One suspected cause, that the corrections of the
  tiles point in scattered directions, was ruled out. Whether the noise storm
  causes this is not confirmed. The cluster could not be reached on
  28 December, so the archive run and the 12 July test are not checked. No
  new campaign images. Cursor did not work.
- **Since the morning of 28 December:** André and Claude settled the
  polarisation of the noise storm of 1 December 2015 at 196–241 MHz. The
  calibration source gave a wrong phase between the two receivers at those
  frequencies, so part of the storm's circular polarisation showed up as
  linear, and at 216–241 MHz with the wrong sign. With the phase taken from
  the lower frequencies the storm has one sense of circular polarisation at
  all frequencies, rising from about 8 per cent at 178 MHz to about 15 per
  cent at 241 MHz, and its brightness does not change. The archive pipeline
  now checks this phase on the Sun itself on storm days. The archive run had
  started 45 days in one day instead of three at a time; that is corrected,
  and the days already started finish first. The pipeline's pages now show
  one standard figure per day with the date each figure was made. The cluster
  could not be reached tonight, so none of this is checked there. No new
  campaign images. Cursor did not work.
- **Since the evening of 28 December:** André paused the quiet-Sun archive
  run on 29 December (finish what is running, then stop, and no new days
  from 2025–2026). On 30 December it held no days; 19 days have finished
  maps. The reason is the newer data, from 2024 on. André and Claude found
  three problems there. First, when the Sun and the calibration source were
  observed with different sets of tiles (7 October 2025, 27 December 2025,
  13 June 2026, and by the tile count the July 2025 days), P-AIRCARS gives
  56 of 184 tiles the calibration of another tile. Calibrated by hand with
  the right tiles, 7 October 2025 shows the quiet disk and one bright
  source; P-AIRCARS's maps show only a spot. A run with the tiles matched by
  name brings the disk back (see "Since 30 December"). Second, on 10 of the 11 finished days from 2024–2026
  the circularly polarised part of the noise storm comes out larger than its
  total brightness above 180 MHz. That is impossible, so it is an instrument
  or software fault; it is seen on none of the 8 days from 2014–2015. The
  tiles match on the 2024 days, so this is a second fault, cause not
  confirmed. Third, on these days the images are about 12.8 seconds apart,
  not 10 as they were labelled. The tests now catch the impossible
  polarisation. On 27 August 2014 the polarisation (leakage) step makes
  217.6 MHz 10 per cent fainter than its neighbour; without it the two agree.
  With 17 September this is the second day where that step changes the
  brightness. On 12 July 2014 the brightness jumps at 131.84 MHz come from
  interference at 132.0 MHz; the archive pipeline now flags interference in
  the Sun data before P-AIRCARS. The new burst pipeline (bursts at the
  original time step) finished its first day, 26 November 2024: 13 of the
  14 bursts found in the first image are instrumental (every frequency
  doubles at once, cause not confirmed); one event of about 150 seconds is
  likely solar. P-AIRCARS maps of 1 December 2015 made on another machine
  agree with ours within 3 per cent in brightness from 88 to 241 MHz; their
  polarisation has the same sign error at 216–241 MHz that we corrected on
  25 December. Cursor worked on Heliostreamer, a viewer for zooming into
  AIA images. No new campaign images.
- **Since 30 December:** André and Claude confirmed the tile fault. With the
  calibration matched by tile name, P-AIRCARS shows the quiet disk of
  7 October 2025 again at 88, 154 and 226 MHz; the same run without that
  change shows the spots. André sent this change and two others to the
  P-AIRCARS developers on 31 December, who merged two earlier ones the same
  day. The images of the 2024–2026 days were 12 to 14 seconds long because
  one incomplete time step at the end of the scan set the length of all of
  them; the pipeline now makes 10-second images. Seven days (five of 2024,
  27 December 2025 and 13 June 2026) were restarted with both changes on
  31 December, but the first five runs failed at once: the calibration
  source's data had been deleted after the first round and were not
  extracted again. The same data are missing for all seven days, so no new
  maps will come until that is corrected (checked on the evening of
  31 December). On 27 August 2014 the polarisation (leakage) table of
  217.6 MHz is the wrong one: it also removes the circular polarisation of
  the noise storm, about 24 per cent without it. With the neighbouring
  frequency's table and the brightness set back to its value before that
  step, the two frequencies agree. Whether that brightness is the true one is
  not tested. The archive maps are unchanged. The burst work now has one list
  of 840 MWA observations and a private gallery that also shows the earlier
  results. Cursor began preparing the e-Callisto spectra of the type III
  burst of 17 June 2022: eight station records show it clearly. The impossible
  polarisation of 2024–2026 was not worked on. No new campaign images.
- **Since 31 December:** André and Claude reviewed all 36 image products of
  the October burst campaign: 17 can stay, 15 stay with a caveat, 4 must be
  made again. Where STIX saw the flare, the radio source lies within half a
  solar radius of it in 8 of 10 observations. On 12 December 2025 one of the
  eleven frequencies (177 MHz) puts the burst at the centre of the disk while
  its neighbours put it at the west limb; that is an instrumental error, cause
  not confirmed. The brightness of all October images is uncertain, because
  that version of P-AIRCARS removed interference flags from the calibration
  source. They also checked the polarisation (leakage) tables of eight quiet-Sun
  days: 34 of 169 change the brightness by more than 15 per cent or shift the
  circular polarisation by 10 points or more, 28 of them on the four days with
  a strongly polarised source. These tables make most of the brightness
  differences between neighbouring frequencies; why they go wrong is not
  confirmed. The maps now carry a label where this happens; the maps
  themselves are unchanged. State of the cluster on the evening of 1 January
  (not reachable on 2 January): the calibration data of four of the seven
  restarted days are back; 26 November 2024 has 10-second images at all
  24 frequencies and, for the bursts, quarter-second images at the three
  lowest (74, 78 and 83 MHz), not examined yet; a run of the 30 September
  2022 burst at 160 MHz, every quarter of a second over the whole
  five minutes, was started and had made no images yet. Cursor combined nine
  e-Callisto stations for the type III burst of 17 June 2022; the burst is
  clear from about 90 to 340 MHz. How the station clocks were aligned has to be
  checked before its drift is measured. The impossible polarisation of
  2024–2026 was not worked on.
- **Next:** find what in the 2024–2026 data makes the
  polarisation larger than the brightness (first on calibrator-only maps,
  without P-AIRCARS's self-calibration). Find why the polarisation step
  changes the Sun's brightness on 17 September and 27 August 2014, and check
  the brightness on both days with the calibrator-free method. Make the quiet-day screen catch noise storms and radio
  continuum (for example from the MWA's own dynamic spectrum). The archive
  run started without it on 26 December, so until then every day it makes
  must be checked for a storm before it enters the catalogue. Repeat the 2013 calibrator test on a second morning
  and with a second far calibrator, without using the calibrated image to
  correct the calibrator-free flux. Ask Rohit which form of the detection
  rule the paper used and
  whether its counts were tested on negative images (André); finish the
  other 240 MHz scans of our remake and find why its noise there is four
  times below the paper's. Check whether the Sun leaking into 3C444 also
  explains the failures we have seen on other days calibrated on it. Make
  the table of how each of the 24 frequencies of 4 December
  2015 moved with the flags kept; flag the calibration source's interference
  in every band before calibrating it. Find how much the broken antennas
  change the images. Find which P-AIRCARS image, beam-corrected or not, lies in
  the right place, and which one our position comparisons used (a shift
  of 1 to 2 arcminutes is a large part of the 100 arcsecond CASA / P-AIRCARS
  offset on 1 December). Check whether the centring explains the CASA / P-AIRCARS
  position offset on 1 and 4 December 2015 (a calculation, no new
  images). Find why the P-AIRCARS weak-burst run makes no image. Then make the four rejected
  campaign images again and measure how much the lost flags changed the October
  brightness (the two images of the 30 September 2022 burst, at 148 and
  160 MHz, differ 13 times in peak brightness, not explained); settle the
  possible saturation; then
  the catalogue comparison with X-rays (STIX, GOES). The position offset
  matters here: 100 to 280 arcseconds can be enough to change which active
  region a burst is matched to.

**SKAO side (plan items 24–27).** First the SKA Science Data Processor (SDP), then
the services of the SKA Regional Centre Network (SRCNet), then a sketch of a
SKA-Low solar pipeline. The solar Detailed Science Case
(DSC-053, dynamic spectra compared with other observatories) now runs end to
end on an MWA observation on the laptop; next is running it on the SRCNet
software stack.

**Season II — e-Callisto (January–March, Mexico)** starts now. First
step: preparing and combining the station spectra of one burst (17 June 2022),
begun on 31 December. MWA work from Season I is still open (above).

The detailed plan is in [docs/sabbatical-plan.md](docs/sabbatical-plan.md).
Notes on a replacement receiver are on their own page,
[docs/callisto-receiver.md](docs/callisto-receiver.md). The
latest progress report is in [docs/progress-2026-10-09.md](docs/progress-2026-10-09.md),
and the scientific write-up of the 30 September event is in
[docs/handover-2022-09-30-science-results.md](docs/handover-2022-09-30-science-results.md).
Work is tracked on the [GitHub Project](https://github.com/orgs/i4Ds/projects/18).

## Repositories

This repository is the map, not the code.

| Repository | What it is for |
|------|------|
| [solar-burst-multiview](https://github.com/i4Ds/solar-burst-multiview) | MWA solar imaging: the reproduction of Sharma et al. 2022, the 30 September 2022 event, P-AIRCARS on the laptop and the cluster, software setup on calculon and CSCS. |
| [STIX-MWA](https://github.com/i4Ds/STIX-MWA) | Combining STIX (X-rays) and e-Callisto with the MWA: STIX images, joint dynamic spectra. |
| [ecallisto_ng](https://github.com/i4Ds/ecallisto_ng) | e-Callisto data access and analysis (Season II). |
| [Karabo-Pipeline](https://github.com/i4Ds/Karabo-Pipeline) | Simulations for the SKA radio telescope. |

## Goals of the sabbatical

The two main goals:

- **A catalogue of solar radio bursts seen by the MWA at high time
  resolution that the e-Callisto network also saw.** Each event is compared
  with X-rays from STIX and GOES, to find which radio bursts have a
  high-energy counterpart (an X-ray flare) and which do not.
- **A comparison of calibration methods for solar radio imaging**: the
  standard MWA tool (hyperdrive), the solar pipeline P-AIRCARS, and Rapthor,
  on the same observations.

These two lead to the ultimate goal: images of all events in the MWA solar
archive. That is very difficult and needs a robust calibration pipeline
first, so we start with the selected events of the catalogue.

Further goals:

- A basis for a doctoral or continuation project (2027–2030)
- An updated e-Callisto analysis package
- A basis for an SNSF and/or EU proposal on e-Callisto data analysis

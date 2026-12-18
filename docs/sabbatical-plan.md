# Sabbatical plan (6 December 2026)

**Theme:** agentic software aspects of solar radio indirect imaging and
spectroscopy.

## Season I — Imaging (October Perth – November/December Kanpur)

Based on science (Kansabanik et al. 2022, Sharma et al. 2022) and SKAO / SRCNet
engineering in Switzerland.

🟢 done · 🟡 in progress · 🔴 not started

| # | Item | Repo | Status |
|---|------|------|--------|
| 1 | Understand MWA as a user | [solar-burst-multiview](https://github.com/i4Ds/solar-burst-multiview) | 🟢 done |
| 2 | MWA stack on the laptop, calculon, and CSCS (non-solar demo) | solar-burst-multiview `docs/calculon-mwa.md` | 🟢 done |
| 3 | Understand MWA calibration | solar-burst-multiview | 🟡 in progress (15 Oct: calibrator-only flux scales agree, 2015 0.37 MK and 2022 0.42 MK; amplitude self-cal sets the final scale. 12 Nov: quiet-Sun list 2013–2015, one obs per day near noon, 305 days, calibrator within 24 h for 238; data to come on André's drive, no ASVO jobs. 21–24 Nov, side branches, per Cursor's notes (calculon not checked): maps of four more quiet mornings, 3 Dec 2015 03:49 (published FITS), 4 Dec, 8 Dec and 26 Mar 2015 (CASA remake); 8 Dec and 26 Mar visibilities came from ASVO requests, not the drive; 4 Dec still on the old flux table; 26 Mar fails at 108/217/240 MHz (peaks of hundreds of MK); same Sun 10 min after Figure 4 gives 18–25 % more whole-Sun flux in every band, a measure of the method's own spread; private gallery i4Ds/mwa-quiet-sun. 1 Dec: all side-branch work on main. CASA and P-AIRCARS maps at all four bands for 1, 4 and 8 Dec 2015; 8 Dec both a disk at 108/162 MHz (CASA 0.68/0.82, P-AIRCARS 0.72/0.69 MK), 217 MHz not a disk; 1 Dec CASA with the Cen A bandpass keeps 579 of 582 frames in every band; 4 Dec rescaled to Haslam 1982 at its pointing (peaks 0.29–0.70 → 1.1–1.2 MK). One quiet-Sun recipe for CASA, P-AIRCARS and Rapthor written, not yet run end to end on a morning. 3 Dec: catalogue calibrators re-picked from the archive plus the G0002 calibrator list, 259 days with a calibrator within 24 h (was 238); 3C392 dropped (extended); the recipe's controller paused, no new ASVO requests, 1/3/4 Dec 2015 never re-run. 3–4 Dec: 12 July 2014 calibrated on 3C444 and on Vir A (both 5.4 h away, two ASVO calibrator jobs), same Sun with both, 24 of 24 frames kept in every band, peaks 0.41/0.54/0.81/0.57 MK; a ~370″ southward shift was the w-term of imaging at the tile pointing 3.4° from the Sun, gone when imaged at the Sun; a 120–200″ westward centroid offset remains, not explained. 4–5 Dec: 12 July 2014 P-AIRCARS run on Vir A, 24 coarse channels, Stokes I, 10 s, 04:20–04:24 UT, with a per-frame flux and centroid check; the centroid is again the emission above 50 % of the peak) |
| 4 | Reproduce Sharma et al. 2022 from existing MWA packages | solar-burst-multiview | 🟢 done |
| 5 | Solar extension of the MWA stack, and calibration / self-cal (MWA and SKA-Low teams) | solar-burst-multiview | 🟡 in progress (15 Oct: our P-AIRCARS run reproduces the Sharma & Oberoi 2020 quiet Sun, 0.58 vs 0.63 MK; self-cal lowers 2022 from 0.42 to 0.35 MK; burst T_B uncertain by ×1.5–2. 13 Nov, side branch, not merged: CASA remake of 3 Dec 2015 with the published files' settings (SuperUniform, 8000 iterations) and Haslam sky at the 2015 pointing matches the published maps at 108 MHz, 0.88 vs 0.89 MK, caption 0.92; at 162/217 MHz within ~5 % of the published maps, both below the caption, 1.0/1.1 vs 1.2/1.5 MK; cause unconfirmed; only part of the 570 frames remade. 17 Nov, side branch: all 570 frames per band remade, mean within 4 % of the published maps in all four bands; our beam axes still 0.64–0.88× his at 162/217/240 MHz; uncalibrated 2015 Sun (0.5 s) and Cen A ordered from ASVO and downloading per Cursor's notes (calculon not checked); P-AIRCARS run from raw prepared, not started as far as checked. 19 Nov, side branches, per Cursor's notes (calculon not checked): Rohit's Cen A tables are phase only; P-AIRCARS dropped from this remake (André); archive 0.5 s visibilities + his tables in CASA give 570 frames per band, mean peaks 0.94/1.08/1.31/0.75 vs his 0.89/1.00/1.06/0.62 MK, same structure; raw amplitudes ~¼ of his MS, absorbed by the flux step; beam still sharper than his above 108 MHz; 40 kHz conversion and a 4 Dec 2015 control day ordered from ASVO. 20–24 Nov, side branches, per Cursor's notes: P-AIRCARS back as a separate comparison column at André's request; on Figure 4 it recovers the disk at 108/162 MHz (0.82/0.89 vs his 0.89/0.99 MK) but gives noise at 217/240 MHz, cause unknown; disk tilt between his maps and P-AIRCARS is the solar P-angle (15.4°), not the corona; 8 Dec 108 MHz P-AIRCARS run submitted 24 Nov; the 20 Nov flux table and baseline-cut test still not done. 2 Dec: CASA Cen A bandpass solved against the two-lobe sky model instead of a point; Sun position CASA minus P-AIRCARS drops from 172–197″ to 83–104″ on 1 Dec and from 276–380″ to 205–280″ on 4 Dec; the rest is not explained; flux table and baseline cut still not done. 3–4 Dec: the 1 and 4 Dec 2015 CASA maps were imaged at the tile pointing, not at the Sun, so part of that offset may be the same w-term shift found on 12 July 2014; its size on those mornings is not yet computed. CASA imaging now centres on the Sun by default. 4 Dec 2015 dynamic range: CASA 247/229/85/12, P-AIRCARS 347/373/309/250 at 108/162/217/240 MHz; averaging 579 CASA frames barely helps, so calibration errors limit it, not noise. 4 Dec 2015 full Stokes with P-AIRCARS, 24 channels 79–241 MHz, 10 s at the AIA time: Stokes I peaks 0.9–1.1 MK in most channels; Q/U/V leakage 0.4–2.8 %; a +1–2 % Stokes V patch is at the leakage level, not confirmed as real. 5 Dec: the same morning in Stokes I at all 24 channels, 28 frames of 10 s (03:50–03:55 UT); a disk in every frame, only the first two frames at 131.84 MHz much noisier; 98.56 MHz brighter (1.5 MK) and looks miscalibrated, not confirmed; on the gallery and as README Highlight 1 (6 Dec). The 1 and 4 Dec 2015 w-term size is still not computed. 10 Dec: 98.56 MHz (coarse channel 77) has the same shape as its pair partner 97.28 MHz and 1.47× its flux within 2 R☉ (1.48× its peak), one 10 s image at 03:52:26.5 UT: a flux-scale error in that channel, cause not known; the figure is not committed. w-term size still not computed. 11–12 Dec: cause found. Interference in the Cen A scan at 98.0–98.2 and 98.8–99.0 MHz; flagging it lowers 98.56 MHz from 1.46 to 1.29 MK, still 1.23× 97.28 MHz. A step-by-step rerun of pair 76–77 shows the two channels agree after Cen A calibration and intensity self-cal (ratio 0.99); the polarisation self-cal (QuartiCal, gains with median |g| < 1 after normalisation) raises the flux ×1.09 at 97.28 and ×1.39 at 98.56 MHz in its first round. All 24 channels rerun without polarisation self-cal: 98.56 MHz 0.93 MK, flux ratio to 97.28 MHz 1.01; polcal/no-polcal flux ratio 1.02–1.10 below 121 MHz (1.56 at 98.56), 0.94–1.12 from 131 MHz on. On the gallery and in Highlight 1. Earlier self-calibrated P-AIRCARS brightnesses very likely include polarisation self-cal (`run-mwa-selfcal` always runs it); not checked run by run, their change not checked. Step-by-step P-AIRCARS walkthrough (document and notebook) for this morning written; notebook runs on the Mac, not yet to the imaging step. w-term size still not computed. 13 Dec: walkthrough has a figure for every step, from the kept pipeline files. Cen A imaged from its calibrated data matches the GLEAM-X model within 3–8 % on 36–973 λ, so the flux scale is right at the calibrator step. The 1.56 polcal/no-polcal ratio at 98.56 MHz compares two 24-channel runs that also differ in the Cen A interference flagging (only the no-polcal run flags it); in the kept run, with the flagging, the first polcal round raises 98.56 MHz ×1.39, so part of the 1.56 is likely the interference (not confirmed). Position: P-AIRCARS's pbcor image sits one pixel (65″) higher in the image than the non-pbcor image (at 97.28 MHz also one pixel to the side) with identical headers, which one is right not confirmed; the raw MS phase centre (metafits RAPHASE) is 34′ from the astropy Sun, cause not confirmed; the 20σ region of the round-9 image is 1.7–2.4′ from the optical centre. Intensity self-cal's median normalisation also lowers 97.28 MHz by 2.7 % and the last fine channel at 98.56 MHz by 20 %. w-term size still not computed. 14–17 Dec: real cause of the bright 98.56 MHz found. P-AIRCARS's post-calibration flagging of Cen A (first bandpass round) removes all existing flags (upstream change of 29 Jul 2026), so the hand flags on four interference fine channels and the broken-tile flags are lost; 98.80 and 98.96 MHz are then solved on FM interference and the first polcal round carries the error into the Sun. One-change full runs on pair 76–77: as released 1.27, with those two channels flagged in the Sun 1.03, with P-AIRCARS keeping the flags (one-line patch) 0.99; with the fix the ratio stays 0.99–1.02 through every step. The patched version is the calculon default since 17 Dec; upstream report drafted, not sent. The 12 Dec polcal/no-polcal ratios (2–10 % below 125 MHz) were measured with the bug in both runs, so their attribution to polcal is not confirmed. 24-channel full-scan rerun with the fix and polcal on started 17 Dec, with Cen A copies that carry no hand flags (tests the fix alone; calculon not reachable 17 Dec evening, state not checked). Walkthrough rewritten for the fixed pipeline; deep-dive template written. w-term size still not computed. 18 Dec: walkthrough checks turned into 26 generic tests of a finished P-AIRCARS run (`solarburst.qa`), run on calculon on the as-released and fixed pair 76–77: C02 (calibrator flags kept) finds the bug from the round tables alone; as released fails C02/C05/C06/S02/S03/I05, fixed passes them (I05 1.267 → 0.990). Both runs fail D04 (the 10 metafits-broken tiles flagged in only 14–87 % of the calibrated Sun data; responsible step not confirmed) and I10 (pbcor map shifted 1.0–2.2 px, about 1–2′, from the map with the same grid; cause not confirmed). Limits set on this same morning, not yet tried on another. P-AIRCARS `get_timeranges` fix (snapshot list built once; ~40 min → 2.3 s in the Mac container, results unchanged) is the 5th calculon patch; upstream draft, not sent. 24-channel rerun of 17 Dec not checked (calculon not reachable 17 and 18 Dec evenings). w-term size still not computed) |
| 6 | P-AIRCARS for MWA | P-AIRCARS | 🟡 in progress (runs on calculon since 8 Oct, 4 local patches; see solar-burst-multiview `docs/calculon-paircars.md`) |
| 28 | Compare calibration methods for solar imaging: hyperdrive, P-AIRCARS, Rapthor, on the same observations. Needed for a robust pipeline before item 7 is scaled up | solar-burst-multiview | 🟡 started (hyperdrive and P-AIRCARS compared on the 2022-09-30 burst; 19 Oct: Rapthor installed as a container on the Mac and on calculon, not yet run. 1 Dec: first Rapthor runs on the Sun, 3 Dec 2015 Figure 4 scan, starting from the P-AIRCARS 3C444-calibrated data (so the flux scale is shared, not independent); at 108 MHz 26.6 kJy within 2 R_sun against P-AIRCARS 27.5 and CASA 29.4, peak 0.83 MK; a false southern bulge traced to the 1–2 R_sun halo missing from the self-cal model and removed by deeper cleaning; solving without baselines under 100 λ moves the Sun ~500″ north. 2 Dec: Rapthor from raw data with its own 3C444 calibration prepared, stopped at its first step, cause not checked. 3 Dec: Rapthor from raw data runs: DP3 calibration on 3C444 (GGSM, MWA beam), ×19.95 for the 13 dB attenuation difference; 108 MHz after three rounds peak 0.92 MK, 29.9 kJy within 2 R_sun (CASA 29.4, P-AIRCARS 27.5); DP3 and P-AIRCARS share calibrator, sky model and attenuation factor, so only CASA's flux scale is independent. Hyperdrive converged only on the lowest 0.3 MHz of each band of these 2015 files, cause not confirmed. 4–5 Dec: Rapthor from raw data set up at all 24 coarse channels; the DP3 3C444 solve with baselines above 50 λ diverged at 103–114 and 139–188 (12 of 24 channels); above 300 λ it converged in the three pairs tested; whether all 24 channels then ran was not checked (calculon not reachable 6 Dec). A direction-dependent parset (8 directions) postponed: rapthor put 7 of them on the Sun. 11 Dec: weak-burst method of Sharma et al. 2022 §4 (15 s running-median subtraction, 0.5 s images, beam-sized detections) set up on Rohit's calibrated 240 MHz MS of scan 1133148288, André's choice of option b: route B (CASA) against route C (P-AIRCARS intensity self-cal only), no ASVO request. Route B completed on 11 Dec; route C failed after 2 h, cause not checked; no result examined yet (12 Dec)) |
| 7 | Ultimate goal: image all events in the MWA solar archive. First the selection (7a–7d), the catalogue with e-Callisto, STIX and GOES, and a robust calibration (item 28) | STIX-MWA (selection) + solar-burst-multiview (imaging) | 🟡 in progress. Plan carefully first: it can use huge resources if it has to be redone. Start with a few test cases (strong bursts and quiet Sun); see [#21](https://github.com/i4Ds/solar-radio-imaging-spectroscopy/issues/21) |
| 7a | Candidate list: MWA Sun obs with e-Callisto-confirmed bursts, data already on calculon first | STIX-MWA `src/ecallisto_mwa_bursts.py` | 🟡 in progress (15 Oct: 32 ranked bursts already on calculon; the ranking misses 2022–2023 because it uses only ASSA_56/57) |
| 7b | e-Callisto picture per candidate, with the times and channels to image; reviewed before any calculon job | STIX-MWA | 🟢 done (16 Oct: [pictures and candidate table](https://github.com/i4Ds/STIX-MWA/tree/main/_results/ecallisto_mwa_bursts), [gallery](https://claude.ai/artifact/AK68oh8tXW15ZL1zSxU17d) (private), Phase IIIb first; 19 Oct: embargoed observations removed from the candidates) |
| 7c | One image per burst at a fixed frequency (ch 127, 162.6 MHz), 4 s at the maximum, P-AIRCARS self-cal, no AOFlagger. Batch 0: 2024-12-25 type II (1419137296); batch 1: 16 Phase IIIb events | solar-burst-multiview `docs/burst-imaging-plan.md` | 🟡 in progress (19 Oct: ASVO requests submitted. Batch 0: raw data ready, calibrator being prepared. Batch 1: 11 of 16 targets and 4 calibrators submitted; 5 targets are under embargo until 2027–2028 (open-access project, PI only), their 5 calibrators on hold. Chain script for one image per event written; nothing imaged yet. 20 Oct: first image, 2024-12-25 type II, compact source in the south during a GOES M4.9 flare; brightness open (flat-topped light curve, possible saturation). 21–22 Oct: 10 of the 11 open Phase IIIb events imaged, the 11th in processing; 3 at channel 128/129/132 (no ch 127 in the obs), 3 with no clear burst at the imaged channel; none reviewed yet; results in solar-burst-multiview `docs/archive-events.md` and on the image board. 22 Oct: for 2025-12-12, where the fixed channel missed the burst, 2 s images along the burst drift (channel picked from the e-Callisto spectrum) prepared. 23 Oct: replaced, on André's request, by 2 s images over the whole obs at all 11 archived channels that have a calibrator (ch 97–173, 124–221 MHz; ch 220 has none); two more calibrators requested; runs restarted after a first try with a time window outside the data; no images reported yet, progress unverified (calculon not reachable on the evening of 23 Oct). Still no written verdicts, and the saturation question is still open) |
| 7d | Rest of the reviewed candidates | solar-burst-multiview | 🟡 in progress (22 Oct: next 10 tier-A events of 2022–2024, including 2022-09-30 as a check, listed with their calibrators. 23 Oct: requested at ASVO, 9 raw targets and 10 calibrators; downloads under way, three raw tars of 0.9–1.1 TB held up the calibrators for 9 h until small downloads got their own slots; nothing imaged yet) |
| 8 | Design a system for seamless solar radio images (MCP later) | umbrella + solar-burst-multiview | 🔴 not started |
| 9 | SRCNet solar Detailed Science Cases | same work as item 25 | 🟡 in progress (DSC-053, see item 25) |
| 10 | Work with the SRCNet small deployment shown at Swiss SKA Days (August 2026) | SRCNet (hands-on for item 27) | 🔴 not started |
| 11 | Instrument-agnostic parts (SKA-MID / MeerKAT / ALMA / eOVSA) | — | 🔴 not started |
| 12 | KARABO | [Karabo-Pipeline](https://github.com/i4Ds/Karabo-Pipeline) | 🟡 in progress (16 Oct: native macOS arm64 install, OSKAR on the M5 GPU; 16 Oct: [PR 707](https://github.com/i4Ds/Karabo-Pipeline/pull/707) closed by André without merge, the change stays local) |
| 13 | Scalability: CSCS, SKA-SDP, SKA software stack, data-flow hardware, calibration on new hardware | Karabo-Pipeline, CSCS (after items 24 and 27) | 🔴 not started |
| 14 | Science goals with CESRA | [docs/science-direction.md](science-direction.md) | 🟡 in progress (draft v3) |
| 21 | A P-AIRCARS version that runs on a Mac | P-AIRCARS | 🔴 not started (no macOS wheel for `casatools`; runs in an Ubuntu container) |
| 22 | A P-AIRCARS version optimised for Mac GPUs | P-AIRCARS | 🔴 not started |
| 24 | Understand SDP | SKAO Confluence; [notes](skao-notes.md#24--sdp) | 🔴 not started |
| 27 | Understand SRCNet services | SKAO Confluence; items 10 and 12; [notes](skao-notes.md#27--srcnet-services) | 🔴 not started |
| 25 | Understand the solar DSC | DSC-053 on SKA GitLab; [notes](skao-notes.md#25--solar-dsc) | 🟡 in progress (13 Oct: runs end to end on an MWA scan, four local fixes) |
| 26 | Sketch a SKA-Low solar pipeline | this umbrella `docs/`; [notes](skao-notes.md#26--ska-low-solar-pipeline-sketch-one-page) | 🔴 not started |

Items 21 and 22 are numbered after Season II so items 15–20 stay as they are.

## SKAO side (items 24–27)

Order: SDP (24), SRCNet services (27), then the SKA-Low pipeline sketch (26).
The solar DSC (25) is already running and does not wait for 24 or 27.
Notes and findings: [skao-notes.md](skao-notes.md).

## Season II — e-Callisto (January–March, Mexico)

| # | Item | Repo | Status |
|---|------|------|--------|
| 15 | Test the SDR solution with the mini-spectrum analyzer | [docs/callisto-receiver.md](callisto-receiver.md) | 🟡 in progress |
| 16 | e-Callisto as context / alarm / interval selection | [ecallisto_ng](https://github.com/i4Ds/ecallisto_ng) | 🔴 not started |
| 17 | Dynamic range of Mexican stations | — | 🔴 not started |
| 18 | AI burst classification, paper, Mexican stations | ecallisto_ng | 🔴 not started |
| 19 | Compare e-Callisto and imagers; network calibration | ecallisto_ng + solar-burst-multiview | 🔴 not started (the e-Callisto confirmation from items 7a and 7b is reused here) |
| 20 | SDR tests (Spain / Udaipur / Mexico) as a long-term replacement | [docs/callisto-receiver.md](callisto-receiver.md) | 🟡 started |
| 23 | Align the FHNW tools with the other projects, e-Callisto first | [ecallisto_ng](https://github.com/i4Ds/ecallisto_ng), [FlareSense-v2](https://github.com/i4Ds/FlareSense-v2) | 🟡 started early (needed now, not only in January) |

Item 23 belongs to Season II but starts now, in parallel with Season I.

## Open questions

Discussed as GitHub issues with the label `question`:
[open questions](https://github.com/i4Ds/solar-radio-imaging-spectroscopy/issues?q=is%3Aissue+label%3Aquestion).

## Outcomes

Main outcomes (21 Oct):

- Catalogue of MWA solar observations at high time resolution that have an
  e-Callisto counterpart, each compared with STIX and GOES: which have a
  high-energy counterpart and which do not
- Comparison of calibration methods for solar imaging: hyperdrive,
  P-AIRCARS, Rapthor (item 28)

Ultimate goal: images of all events in the MWA solar archive (item 7). It
needs the robust calibration first, so the catalogue's selection comes first.

Further outcomes:

- Continuation student works 2027–2030
- Updated e-Callisto analysis package
- Publication and/or documentation
- Dummy proposal for an e-Callisto EU future (FASR-style)
- Basis for SNSF and/or EU data-analysis proposal

## What this umbrella is not

It is not a rename of solar-burst-multiview. That repo stays the MWA imaging
workhorse (Sharma reproduction and the non-solar MWA demo). e-Callisto,
Karabo, and STIX stay in their own repositories.

## General idea (reference)

Software development and data analysis are shifting from “pure” engineering
toward designing functions (sometimes called a rebirth of requirements
engineering). New observatories are starting (SKA, SMILE), while MWA, Solar
Orbiter, and e-Callisto already work. Current software may not scale; the
largest models cannot run in-house; agentic AI changes how scientists touch
data.

The six-month goal is to see how those pieces fit, accelerate heliophysics
tooling, and open Swiss collaborations on solar radio imaging. The ultimate
goal is to go into the large volume of MWA solar observations and make images
of all events. That is very difficult and needs a robust calibration pipeline
first (item 28), so we work down a selection first: the catalogue of events
with e-Callisto, STIX and GOES counterparts (item 7a–7d).

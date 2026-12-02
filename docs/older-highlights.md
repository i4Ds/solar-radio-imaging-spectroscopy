# Older highlights

Earlier results of the sabbatical, newest first. The latest five are on the
[main page](../README.md).

## Watching a solar radio burst take off (30 September 2022)

![A radio burst at 148.5 MHz over an ultraviolet image of the Sun](highlights/burst10_ch116_aia.gif)

*Cyan contours: a radio burst seen by the MWA at 148.5 MHz, in 4-second steps
over 40 seconds, on top of an extreme-ultraviolet image of the Sun from NASA's
Solar Dynamics Observatory. Left: the whole Sun. Right: a zoom on the active
region (the bright area, marked AR 13110). Bottom: brightness of the burst
over time. The burst switches on within a few seconds, peaks, and fades within
half a minute.*

This was the first solar event we took from the institute's own archive of MWA
observations and processed end to end on our computing cluster (calculon),
from the archived data to calibrated images.

![The burst at 21 radio frequencies](highlights/paircars_burst_24ch_042844.png)

*The same moment at 24 frequencies between 129 and 239 MHz. The burst is clearly
visible in 21 of them, always at the same place, just west of the active
region. (The three noisy panels at the top end of the band did not calibrate
well.)*

## How high above the Sun? Following the magnetic field

![Magnetic field lines from the active region and the radio source positions](highlights/pfss_ar13110.png)

*Lines: a model of the Sun's magnetic field, computed from a magnetic map of the
solar surface taken 25 minutes earlier. Green lines are "open": they reach out
into interplanetary space, so fast electrons can escape along them. White lines
are closed loops. Dots: where the radio burst is seen at each frequency. The
radio sources sit right on the bundle of open field lines leaving the active
region.*

![Radio source position versus frequency](highlights/burst_height_vs_freq.png)

*Left: distance of the radio source from the centre of the Sun's disk at each
frequency, compared with what standard models of the solar atmosphere predict.
Right: the same positions on the ultraviolet image.*

Two independent methods give the same answer: the burst comes from about
**1.2 solar radii from the Sun's centre, roughly 140,000 km above the visible
surface** (about eleven times the diameter of the Earth). One method uses the
radio frequency and models of how the gas density falls with height; the other
uses where the open magnetic field lines cross the observed positions.

## Better images with self-calibration (P-AIRCARS on our cluster)

![Three ways of calibrating the same radio image](highlights/paircars_vs_hyperdrive_042844.png)

*The same 4-second radio image produced three ways, on an ultraviolet image of
the active region. Left: standard calibration on a reference radio source.
Middle and right: with P-AIRCARS, a pipeline built specifically for solar MWA
data, without and with self-calibration. Self-calibration refines the
calibration using the Sun itself, which makes the image about 4.5 times
cleaner. All three agree on where the burst is.*

Getting P-AIRCARS to run on our cluster uncovered several software problems in
the pipeline's cluster mode, which we fixed and documented; we plan to offer
the fixes to its developers.

## Combining a large radio telescope with a citizen-science network

![Radio spectrum over one hour: MWA and e-Callisto](highlights/flare_20220930_spectrogram_mwa.png)

*Radio "dynamic spectra": frequency (vertical) against time (horizontal) over
about an hour. Bright vertical streaks are bursts of fast electrons. The top
panel combines all instruments; below are stations of e-Callisto, a worldwide
network of small radio spectrometers coordinated at FHNW (Australia and India
here), and the MWA (bottom, twice: each MWA frequency channel at its true
frequency, with gaps where the MWA does not observe, and one row per channel).*

e-Callisto stations observe the Sun around the clock with simple receivers; the
MWA observes only at certain times, but with far higher sensitivity and with
images. Put together, they show which events the small stations catch and
which only the large telescope sees.

## Three instruments, one picture: radio, X-rays and ultraviolet

![MWA, STIX and AIA images of the same morning](highlights/flare20220930_mwa_stix_aia.png)

*Top: the whole Sun in radio (MWA, left) and ultraviolet (SDO/AIA). Bottom: zoom
on the large flare of that morning at the north-east edge of the Sun, seen in
X-rays by STIX on the European Solar Orbiter spacecraft (magenta contours).*

A larger flare (class M1.1) happened the same morning at the edge of the Sun.
Solar Orbiter was almost exactly behind the Sun as seen from Earth, so its
X-ray telescope STIX saw the flare from the other side. After converting its
image to our point of view, the X-ray source lands within 15 arcseconds
(about 1.5 % of the Sun's radius) of where the flare is seen in ultraviolet.
Interestingly, this large flare was quiet in radio at these frequencies; the
radio activity came from the other, smaller active region near the centre.

## Reproducing a published study

![Quiet-Sun radio images at eight frequencies](highlights/sharma2022_fig3.png)

*The radio Sun at eight frequencies between 108 and 240 MHz, rebuilt from the
data of Sharma et al. (2022, Astrophysical Journal 937, 99). Colours show the
radio brightness temperature in millions of kelvin.*

![Radio and ultraviolet overlay from the reproduction](highlights/sharma2022_fig9.png)

*Radio emission at 240 MHz (colours) over the ultraviolet Sun, with the regions
studied in the paper (circles).*

As a first step we rebuilt the figures of a published MWA study from its
original data products. This is how we learned the instrument, its data and its
processing tools.

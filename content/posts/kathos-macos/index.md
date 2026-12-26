+++
title = "Kathos: six audio analyzers for macOS"
date = 2026-12-26T07:00:00+01:00
description = "A free, open-source suite of audio analyzers for macOS: spectrum, vectorscope, spectrogram, level meter, tuner and compass, as CLAP, VST3 and Audio Unit plugins and standalone apps."
[taxonomies]
tags = ["kathos", "macos", "audio"]
+++

The visualisers I wrote for the macOS version of the foobar2000 audio player (the spectrum analyzer, vectorscope, spectrogram and the [Level Meter](@/posts/foobar2000-level-meter/index.md)) only ever saw music on its way out of a player. I wanted them in my DAW too, so I ported them to plugins. Along the way they picked up a tuner and a chord compass, and became **[Kathos](https://scannou.github.io/kathos/)**.

That's six analyzers. Use them together in one window as **Kathos Suite**, or one at a time. They come as CLAP, VST3 and Audio Unit plugins, and as standalone apps. It took four months of intensive development, counting from the first foobar2000 visualiser, and I'm glad to finally announce it here.

Kathos is free and open source (MIT). The current version is 0.3.2.
<br/>
<br/>
A short demo. The track is Tipper - Homage Sliders:

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/TRax4PbpRt8" title="Kathos with sound" loading="lazy" allow="clipboard-write; encrypted-media; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Kathos Suite

![Kathos Suite, Vertical All Panels preset in P3 amber: spectrogram, analyzer, vectorscope and meter above, tuner and compass below](suite-all.webp)

The suite puts every analyzer in one window, all on the same audio. Each panel is the full plugin of that name, with its own settings and presets.

- **Move the panels.** Drag a panel by its handle to any side of another, or drag the line between two to resize them. A hidden panel does no work.
- **Save the whole setup.** A suite preset keeps the layout, the window size and every panel's settings. Six come with it, from a full window to a thin strip along the top of the screen, above your DAW.
- **Line things up.** An analyzer stacked under a spectrogram ends its plot at the same x. A tuner under a spectrogram scrolls at the same speed, so each note sits under its own trace.
- **Use it without a DAW.** The standalone apps show whatever your Mac is playing (macOS 14.2 or later), or an audio input. They can stay on top of other windows.

![Kathos Suite, Thin Strip preset in Solarized, along the top of the screen](suite-thin.webp)

## The six plugins

Each one is also its own plugin, so you can install only the ones you want. Audio passes through untouched, with zero latency.

**Analyzer.** A live curve with peak hold, or LED bars with an afterglow, in 1/3-octave bands if you like. Hover over it for the frequency, the nearest note with its cents, and the true level. Auto gain keeps quiet material in view without changing the reading.

![Kathos Analyzer, 1/3-octave LED bars with afterglow and held peaks](analyzer-rta.webp)

**Vectorscope.** The stereo image as a phosphor trace, mid/side or left/right, in one colour or split into low, mid and high bands. A correlation meter per band shows what will suffer in mono.

**Spectrogram.** Frequency over time, with level as colour. Reassigned analysis keeps held notes thin, bass included, while kicks stay narrow in time. Nine colormaps, or four colours of your own.

<div class="shots">
  <img src="scope.webp" alt="Kathos Vectorscope, three-band trace and correlation meters">
  <img src="spectrogram.webp" alt="Kathos Spectrogram, music in the Inferno colormap">
</div>

**Meter.** Peak, RMS and true peak, beside momentary, short-term and integrated loudness after EBU R128. The loudness bars turn amber above your target, and red only ever means clipping. It keeps measuring while its window is closed. Prefer needles? Switch to analog VU, with vintage or dark faces and VU or PPM ballistics.

<div class="shots">
  <img src="meter.webp" style="flex: none; width: calc(26.57% + 0.094rem)" alt="Kathos Meter, vertical, Studio theme: peak and loudness bars with integrated loudness, LRA, TP MAX and PLR">
  <div>
    <img src="meter-vu.webp" alt="Kathos Meter as two analog VU faces, Vintage">
    <img src="meter-vu-dark.webp" alt="Kathos Meter as two analog VU faces, Dark">
  </div>
</div>

![Kathos Meter, horizontal: the peak and loudness bars on the left, the figures on the right](meter-h.webp)

**Tuner.** A plucked string starts sharp and falls back. The tuner skips the attack and shows where each note settled, which is the value to tune to. The history draws vibrato, drift and every note's cents over the last 5 to 30 seconds. It reads from A0 to C7 within a cent, 808s and sub bass included.

**Compass.** The twelve notes on a wheel, each spoke as long as its note is loud, with the chord named in the middle (C/E, Am7, G7…). Play a riff or a whole mix and see which notes are in it. In circle-of-fifths order, a chord or a key makes one compact shape.

<div class="shots">
  <img src="tuner.webp" alt="Kathos Tuner, needle and pitch history">
  <img src="compass.webp" alt="Kathos Compass naming an Am7 chord">
</div>

Demo #2, the doom drones are none other than Sunn O))) - Ron G. Warrior, drawing some nice Lissajous curves on the Vectorscope:

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/wQFlvIio0tE" title="Kathos, a second video" loading="lazy" allow="clipboard-write; encrypted-media; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Under the hood

I was curious how far an analysis-only toolkit for macOS could go with the tools we have today. I wanted it as optimized as I could make it, with as few third-party libraries as possible.

- The analysis is plain C++, shared by all the plugins. The interface is AppKit and Core Graphics; the Vectorscope's trace and, since 0.3.1, the Analyzer's curves and bars are drawn on the GPU with Metal. That, and redrawing the grid only when it changes, halved the Analyzer's processor use.
- The audio thread only copies samples into a ring buffer: no allocation, no locks, no I/O. The analysis runs elsewhere.
- The Meter's loudness is tested against EBU Tech 3341 and 3342, the official reference signals for loudness meters, as the foobar2000 Level Meter was.
- The Tuner uses McLeod's pitch method. A bass note is measured again without what sounds above it, so it reads right inside a whole mix.
- Every build passes the CLAP, VST3 and Audio Unit validators. I've tested it in Ableton Live and Bitwig.
- For 0.3.2 I audited every plugin. All 29 findings, on the UI thread, in the Audio Unit wrapper and in the standalone apps, are fixed. The [audit](https://github.com/Scannou/kathos/blob/main/AUDIT.md) is in the repository.

The name comes from the cathode-ray tube, the screen of old oscilloscopes. Four of the colour themes are named after its phosphors: P31 green, P3 amber, P7 blue and P4 white.

## Performance

I spent a lot of time optimizing every plugin. On my Apple M2 Pro, Kathos Suite typically uses 150–200 MB of RAM and about 35% of one CPU core. That's with the large Vertical (P3 amber) preset, which you can see at the top of this blog post.

## Install

You'll need **macOS 12 Monterey or newer**, on Apple Silicon or Intel.

  1. Download the `.pkg` installer from the [latest release](https://github.com/Scannou/kathos/releases/latest).
  2. Open it and pick what you want: there's a box for each plugin and each format. It's signed and notarized, so a double-click is enough.
  3. Rescan plugins in your DAW if Kathos doesn't show up, or open a standalone app from Applications.

Every plugin, setting and preset is described on the [Kathos website](https://scannou.github.io/kathos/) and in the [README](https://github.com/Scannou/kathos).

## Feedback

Your host has trouble with it, or you have an idea? [Open an issue](https://github.com/Scannou/kathos/issues). Kathos is also listed [on KVR](https://www.kvraudio.com/product/kathos-suite-by-scannou), where a review helps others find it.

Kathos is free. If it's useful to you, you can [support it on Ko-fi](https://ko-fi.com/scannou).

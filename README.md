# EuroCollider

![EuroCollider logo](logo.png)

A SuperCollider Quark which allows to communicate with Eurorack modules when used with a DC coupled audio interface.

## Installation

Please install [sc3-plugins](https://supercollider.github.io/sc3-plugins/) before because we rely on the *Tartini* pitch tracker for the tuning process.

```supercollider
// install from git repository
Quarks.install("https://github.com/capital-G/EuroCollider.git");
// restart sclang so EuroCollider is available
thisProcess.recompile;
// view help guide for a quick start
HelpBrowser.openHelpFor("Guides/EuroCollider");
```

## Quickstart

For precise instructions please check out the provided documents via the SuperCollider documentation.

### Playing a eurorack module via a Pbind

```supercollider
// assuming server is booted
e = EuroSynth(soundIn: 6, cvOut: 4, gateOut: 5).tune;

(
Pdef(\myEuroPattern, Pbind(
    \type, \euro,
    \euro, e,
    \dur, 0.25,
    \scale, Scale.chromatic,
    \degree, Pxrand((0..12), inf),
    \octave, Pseq([5, 4], inf),
)).play;
)
```

### Sync SuperCollider via eurorack clock

```supercollider
c = EuroClockIn(trigIn: 6);

// play a pattern according to the clock
(
Pdef(\euroClockSync, Pbind(
    \instrument, \default,
    \dur, 1.0,
    \degree, Pxrand((0..6), inf),
)).clock_(c.clock).play;
)
```

### Use a eurorack oscillator inside a SynthDef

When your oscillator lives in the rack but you want SuperCollider to handle envelopes, CV processing, and audio post-processing, build a server-side tuning buffer after calibration and reference it directly in your SynthDef.

```supercollider
// tune, build the server-side buffer, and save in one call
e = EuroSynth(soundIn: 0, cvOut: 2, gateOut: 3);
e.tune(buildBuffer: true, save: true);

// on a later session, skip tuning and restore immediately
e = EuroSynth(soundIn: 0, cvOut: 2, gateOut: 3);
e.loadTuning;

// use the tuning buffer inside any SynthDef
SynthDef(\euroVoice, {
    |cvOut=0, gateOut=1, audioIn=0, audioOut=0,
     freq=440, gate=0,
     attack=0.01, decay=0.1, sustain=0.8, release=0.3,
     tuningBuf=0, minFreq=55, maxFreq=880|

    var bufIndex = LinLin.kr(freq, minFreq, maxFreq, 0, BufFrames.kr(tuningBuf) - 1);
    var pitchCV = BufRd.kr(1, tuningBuf, bufIndex, interpolation: 2);

    Out.ar(cvOut, DC.ar(pitchCV));
    Out.ar(gateOut, EnvGen.ar(Env.asr(0.001, 1.0, 0.001), gate: gate));

    var sig = SoundIn.ar(audioIn);
    sig = sig * EnvGen.ar(Env.adsr(attack, decay, sustain, release), gate: gate);
    sig = FreeVerb.ar(sig, 0.3, 0.8);

    Out.ar(audioOut, [sig, sig]);
}).add;

~synth = Synth(\euroVoice, [
    \cvOut,     e.cvOut,
    \gateOut,   e.gateOut,
    \audioIn,   e.soundIn,
    \audioOut,  0,
    \tuningBuf, e.tuningBuf,
    \minFreq,   e.bufMinFreq,
    \maxFreq,   e.bufMaxFreq,
    \freq,      440,
    \gate,      1,
]);
```

Multiple oscillators can be tuned independently by creating separate instances with different IO:

```supercollider
~osc1 = EuroSynth(soundIn: 0, cvOut: 2, gateOut: 3);
~osc2 = EuroSynth(soundIn: 1, cvOut: 4, gateOut: 5);
~osc3 = EuroSynth(soundIn: 2, cvOut: 6, gateOut: 7);
```

### Sync eurorack with SuperCollider TempoClock

```supercollider
c = TempoClock(1.5);
e = EuroClockOut(clock: c, trigOut: 5);
```

## License

GPL-2.0

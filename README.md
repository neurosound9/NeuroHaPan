
# NeuroHaPan
<img width="861" height="702" alt="NeuroHaPan-screenshot" src="https://github.com/user-attachments/assets/d67e3314-0c0d-4c75-bab3-01e02a4be721" />
An auto-pan that moves sound around the listener instead of just left and right (VST3, Windows 64-bit). The sound circles around you, coming closer and moving away. Moving away follows a physical level drop: 1 m = 0 dB, 2 m = -6 dB, 4 m = -12 dB, 8 m = -18 dB (up to 25 m), with optional air absorption and Doppler. Part of the Neuro plugin suite. Free, non-commercial.

## How it works
One revolution is one LFO cycle, locked to the host tempo and timeline (same bar, same position). When the transport is stopped it keeps turning at the host tempo.

## Controls
| Control | What it does |
|---|---|
| SYNC / FREE | Follow the host tempo or run at a free rate in Hz |
| RATE | Length of one revolution: 8 bars down to 1/32, straight, triplet or dotted |
| RATE (Hz) | Speed in revolutions per second (0.02-20 Hz) in FREE mode |
| METER | Bar size: HOST or set manually (4/4, 3/4, 2/4, 5/4, 7/4, 6/8, 7/8, 9/8, 12/8) |
| PHASE | Shift the starting point (0-360 degrees) |
| WIDTH | How far the sound goes left and right |
| DISTANCE | How far away the sound gets at the far point, 1-25 m (1 m = no attenuation) |
| TILT | Shifts depth against pan: 0 = circle, +/-90 = slanted line, 180 = circle in the other direction |
| ROLLOFF | dB lost per doubling of distance. 6 dB is the free-field law, about 3 dB feels like a room, 0 = no level change |
| NARROW | In Stereo mode the image narrows toward the center as it moves away |
| ROOM / SIZE | Constant-level room reverb: the farther the sound, the more it sinks into it. Size sets decay, 0.4-3.2 s |
| AIR | The farther the sound, the duller it gets |
| DOPPLER | Pitch change from movement (0 = off) |
| CW / CCW | Direction of rotation |
| SINE / TRIANGLE | Smooth or even movement |
| STEREO / MONO | Stereo keeps the stereo image (pan works like balance). Mono sums to mono and moves like a point source |
| MIX, OUTPUT | Dry/wet balance, output up to +6 dB |

The left display is a top-down view with the listener at the top and distance going down on a log scale. Below it is one revolution: the orange curve is pan, the grey curve is level. The window resizes from the corner (75-200%).

Inputs: stereo or mono (a mono track becomes a stereo output). No latency, except for Doppler, whose effect is the delay.

## Download
Get the latest build from the [Releases](../../releases) page. Unzip it and copy `NeuroHaPan.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status
- Windows 64-bit, VST3
- Native AAX for Pro Tools is planned (needs Avid developer signing)
- Early release (v0.1.0): feedback is welcome in [Issues](../../issues)

## License
Free to use, no warranty. See `LICENSE.txt` in the download. Built with JUCE and the VST3 SDK.

More plugins: [neurosound9](https://github.com/neurosound9)

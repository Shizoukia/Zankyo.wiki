# Microphone

[Wiki](https://github.com/Shizoukia/Zankyo/wiki/Home) · [简体中文](https://github.com/Shizoukia/Zankyo/wiki/ZH-Microphone)

## Hear yourself

Wear headphones. Select your input under **Mic**, enable **Microphone capture**, then turn on **Monitor my voice**. Speak and compare the input and processed meters.

| Symptom | Check |
| --- | --- |
| No input | Select a working mic, allow capture, disable global mic mute and enable a destination. |
| Input moves but processed audio stays silent | Disable the noise gate. If your voice returns, lower the threshold in the effects chain. Then check other effects one at a time. |
| Processed audio moves but you hear nothing | Check the monitor device and the left faders on Mic and Master. |
| OBS has music but no voice | Turn on the mic’s paper plane and check the right fader. |

## Quiet voice in calls

1. In the call app’s microphone test, compare the physical mic with `Zankyo - Microphone` at the same speaking distance. On Windows, use the assigned cable’s recording endpoint.
2. If both are quiet, check the physical input level. On macOS, open **System Settings → Sound → Input** and select the hardware mic. A 100% fader in Zankyo applies no extra gain.
3. If only the virtual mic is quiet, check **Mix into virtual microphone** and temporarily bypass the gate. Check whether the call app applies additional noise suppression.
4. If you need more level, add **Gain** before the limiter. Start at 60% (about +2.4 dB) and test for clipping. This affects every destination receiving the mic.

The headphone and Stream faders do not control the virtual microphone.

## Noise and echo

- **RNNoise** reduces background noise while you speak. Lower its strength if speech sounds distorted.
- **Noise gate** attenuates sounds below a threshold. A quiet voice at −34 dB falls below a −30 dB gate. Try −40 dB and listen again.
- **AEC3** reduces speaker echo on a Mac using the built-in microphone and built-in speakers. It runs before the effects chain and defaults to on.

EQ, compression, limiting, gain and VST3 effects can also change the signal. Bypass them individually when troubleshooting.

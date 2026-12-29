# Three-band analog audio equalizer

**Purdue University · ECE 20007 · Fall 2024**  
[Project page](https://jingboyue.com/projects/#ece-20007) · [Circuit schematic](figures/schematic.png) · [All 17 original images](figures/)

A breadboard prototype splits an audio signal into bass, midrange and treble paths. Each path has a separate level control. A summing amplifier combines the three signals, and a master control sets the level sent to an LM386 speaker amplifier.

| Breadboard and probes | Loudspeaker test setup |
|:---:|:---:|
| [![Breadboard with potentiometers and test probes](figures/breadboard.png)](figures/breadboard.png) | [![Speaker assembly connected at the bench](figures/speaker-test.png)](figures/speaker-test.png) |

## Filter measurements

The target band edges were 320 Hz and 3.2 kHz. The Keysight MSO-X 3014G sweeps show gain in cyan and phase in orange. Each value below is a reading at the marked frequency. The markers do not locate an exact −3 dB crossing.

| Low-pass · Fig. 3 | Band-pass · Fig. 4 | High-pass · Fig. 2 |
|:---:|:---:|:---:|
| [![Low-pass response](figures/low-pass.png)](figures/low-pass.png) | [![Midrange response](figures/band-pass.png)](figures/band-pass.png) | [![High-pass response](figures/high-pass.png)](figures/high-pass.png) |
| −2.85 dB at 316.2 Hz | −2.97 dB at 316.2 Hz<br>−3.24 dB at 3.162 kHz | −3.23 dB at 3.162 kHz |

The high-pass sweep brackets the −3 dB level between 3.162 kHz and 3.415 kHz (−2.89 dB). The midrange path uses a buffer between its high-pass and low-pass sections.

## Oscilloscope waveforms

### Individual band controls

| Bass · Fig. 6 | Treble · Fig. 5 |
|:---:|:---:|
| [![Low-band control](figures/low-control.png)](figures/low-control.png) | [![High-band control](figures/high-control.png)](figures/high-control.png) |
| **Midrange · Fig. 7** | **Midrange · Fig. 8** |
| [![Midrange control, first capture](figures/mid-control-a.png)](figures/mid-control-a.png) | [![Midrange control, second capture](figures/mid-control-b.png)](figures/mid-control-b.png) |

### Maximum and minimum settings

Each row pairs captures at the same nominal test frequency. The generator amplitude, time base and voltage scales vary. The readouts below preserve the instrument's peak-to-peak and AC RMS units.

| Test tone | Maximum · CH1 / CH2 | Minimum · CH1 / CH2 |
|:---|:---:|:---:|
| 100 Hz | [![100 Hz maximum](figures/max-100-hz.png)](figures/max-100-hz.png)<br>Fig. 9 · 326 / 109 mV pp | [![100 Hz minimum](figures/min-100-hz.png)](figures/min-100-hz.png)<br>Fig. 12 · 142.83 / 2.82 mV RMS |
| 1 kHz | [![1 kHz maximum](figures/max-1-khz.png)](figures/max-1-khz.png)<br>Fig. 10 · 322 / 100 mV pp | [![1 kHz minimum](figures/min-1-khz.png)](figures/min-1-khz.png)<br>Fig. 13 · 139.75 / 1.763 mV RMS |
| 10 kHz | [![10 kHz maximum](figures/max-10-khz.png)](figures/max-10-khz.png)<br>Fig. 11 · 137.29 / 107.84 mV RMS | [![10 kHz minimum](figures/min-10-khz.png)](figures/min-10-khz.png)<br>Fig. 14 · 137.21 / 2.000 mV RMS |

### 500 Hz check · Fig. 15

[![500 Hz check with simultaneous AC RMS measurements](figures/rms-500-hz.png)](figures/rms-500-hz.png)

CH1 reads 1.7486 V RMS and CH2 reads 1.7482 V RMS.

## Circuit drawing

[![Original circuit drawing with three parallel filters, summing stage and speaker amplifier](figures/schematic.png)](figures/schematic.png)

All 14 instrument captures, both photographs and the schematic were extracted directly from the December 2024 report. Figure numbers follow the report.

# ECE Numericals - 20 Hinglish animated videos (FCEC0106)

Each `content/NN-*.yml` renders to its own short video on GitHub Actions (one parallel job per video).
Voice: Microsoft neural Hindi voice via `edge-tts` (hi-IN-SwaraNeural, set VOICE=hi-IN-MadhurNeural for male).

Run: Actions tab -> Render videos -> Run workflow (optional `only` = 01,02). Finished mp4s land in Releases.

## Roadmap (from your 5 papers)
01 Periodicity | 02 Fourier series | 03 Fourier transform | 04 Signal operations + Fourier of pulses
05 AM basics (read s(t)) | 06 AM power, efficiency, DSB-SC | 07 FM deviation + Carson BW | 08 SSB + AM modulator output
09 Diode series DC | 10 Rectifiers | 11 Zener regulator | 12 BJT alpha-beta + CE load line
13 CE amplifier gain | 14 MOSFET DC bias | 15 Op-amp inverting/non-inverting | 16 Summing amp
17 Difference amp + CMRR | 18 Integrator/differentiator | 19 Op-amp design problems | 20 Final mixed test + cheat sheet

## Unit 5 (VLSI) - added
21 VLSI full unit in one video: IC fabrication, design flow (synthesis, floorplan, placement, routing), verification (simulation, formal, timing, power), CAD tools + 2 numericals (fmax, dynamic power). File: content/21-vlsi-unit5.yml

Engine viz kinds: sine, am, spectrum, flow (set `viz: flow` + `steps: [..]`, max ~9 short steps, 26 chars each).
Run only this one: Actions -> Render videos -> only = 21

# Audio assets

## Real Roma Termini & Metro PA excerpts

`terminal.wav`, `metroA.wav`, and `metroB.wav` are short PA excerpts from public archival station/metro recordings:

- **`terminal.wav`** (`6.70 s`, `295,514 bytes`): Roma Termini RFI station bell chime + *"Attenzione, treno in arrivo al binario 18, allontanarsi dalla linea gialla."* — Source: `https://www.youtube.com/watch?v=ZbUmi_g9HUQ` (channel **Budapest Keleti Station Voices**, `283.80–290.50 s`).
- **`metroA.wav`** (`8.25 s`, `363,870 bytes`): Rome Metro Line A CAF onboard announcement *"Siamo in arrivo a Anagnina. Le porte si apriranno sul lato sinistro."* — Source: `https://www.youtube.com/watch?v=tK8FUWVIw4E` (channel **Euro Transportation**, `260.15–268.40 s`).
- **`metroB.wav`** (`6.60 s`, `291,104 bytes`): Rome Metro Line B platform announcement *"Attenzione, treno per Laurentina in arrivo. Allontanarsi dalla linea gialla."* — Source: `https://www.youtube.com/watch?v=NlRdcuJeNr0` (channel **Metro e Ferrovie Romane**, `23.40–30.00 s`).

All three files are normalized (`-18 LUFS` target), faded (`25–45 ms`), and encoded as mono, 22,050 Hz, 16-bit PCM WAV. No license is claimed for these third-party excerpts; review rights before public distribution. This is an unofficial fan project, not affiliated with or endorsed by ATAC, RFI, Trenitalia, Roma Metropolitane, or any rail operator.

## Procedural game audio

`collect`, `jump`, `slide`, `hit`, `start`, `nearmiss`, `trainhorn`, `powerup`, and `shield` are synthesized at runtime in `src/audio.js` with Web Audio oscillators, compressor/limiter, and filtered noise. Surface-aware footsteps, station ambience, and the electrical hum are synthesized the same way. PA announcements are routed through public-address horn EQ and station slapback without blocking gameplay cues.

The legacy `gameover` call is mapped to the `hit` cue so existing call sites keep working without a separate voice line.

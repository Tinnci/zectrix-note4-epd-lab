# Controlled experiment protocol

## Safety

- Use the black-and-white Zectrix Note 4 only.
- Do not burn eFuses.
- Do not change analog panel voltages during baseline experiments.
- Stop the experiment if the panel, power circuit or battery becomes hot.
- Keep a verified factory backup outside this public repository.

## Fixed setup

1. Fix the device, camera or optical sensor, and light source in place.
2. Disable automatic exposure, automatic white balance and automatic gain.
3. Record ambient temperature, panel temperature when available, and battery
   voltage.
4. Identify the firmware commit, waveform ID and waveform SHA-256.
5. Establish the specified previous display state.
6. Run one refresh operation.
7. Capture every requested pass and the final state.
8. Store metadata using the experiment manifest schema.

## Baseline patterns

- `gray-16-uniform`
- `gray-16-bars`
- `black-white-checkerboard`
- `fine-lines`
- `text-small`
- `edge-transition`
- `partial-update-grid`
- `ghosting-pattern`

## Baseline rule

Measure the upstream waveform before modifying it. Change one parameter family
per experiment series. Do not mix production and experimental waveform IDs.

## Publication rule

Raw captures remain outside Git by default. Publish derived, anonymized data
only after checking it for device identifiers, location data and credentials.

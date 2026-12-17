# AcousticLab

Download the HTML file with GitHub’s **Download raw file** button and open it locally in a browser. Each version includes its own source, styles and scripts. No build or server is required.

| Application | Latest beta | Purpose |
| --- | --- | --- |
| Venue Lab | [v2.2](VenueLab/VenueLab-v2.2.html) | Predict PA coverage, audience effects and room reflections in plan, elevation and 3D. |
| Room Lab | [v1.2](RoomLab/RoomLab-v1.2.html) | Analyze impulse recordings and sweeps, estimate decay by band and monitor live sound levels. |

For live capture, grant microphone access and verify the selected input, output and channels before playback. Device routing depends on the browser and operating system.

## Connecting the applications

Export an empty-room decay profile from Room Lab. In Venue Lab, select **Reverb → Room Lab** and load the profile. Save the Venue Lab project JSON separately to preserve the speaker layout and room settings.

## Release history

- [Venue Lab](VenueLab/) includes the original simulator, v1.1 and v2.0–2.2. Version 2.2 sums third-octave energy for broadband coverage and adds first-order reflections with a statistical late field.
- [Room Lab](RoomLab/) includes v1.0–1.2. Version 1.1 introduced SPL monitoring. Version 1.2 reuses generated sweep references in memory and makes WAV export explicit.

## Validation limits

The acoustic models are experimental. Imported OBJ geometry provides a visual reference and room bounds. Reflections use rectangular room surfaces. Specification-based SPL estimates depend on the microphone, gain and converter assumptions. Physical validation against reference measurements and multichannel hardware remains pending.

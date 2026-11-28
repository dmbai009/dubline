# Dubline 1.4.0

Dubline 1.4 brings the features and fixes from the two public 1.4 betas to the stable channel.

## Projects and recording

- Create a Single Player project, record every role yourself, and switch the same project to Multiplayer when you want to bring others in.
- Save and reopen portable `.dubline` projects with scene media, subtitles, takes, take history, effects, presets, and the shared mix. Choose a different drive for project storage. Large local videos can use a 720p working copy while keeping the original for final export.
- Preview, compare, restore, and pin previous takes in the inspector. Request retakes with a comment and jump to the next line you own that needs recording.
- Fixed recording alignment when the microphone or video starts late. Audio captured before the first video frame is preserved.

## Audio and timeline

- Build ordered effects chains for roles and individual lines, with Pitch, a graphic equalizer, shared presets, and private audition before applying changes. RNNoise cleans recordings without overwriting the original takes.
- Mix clips with volume, pan, and effect amount. Personal monitoring stays separate from the shared export mix. Preview original audio around a line and use smoother automatic background ducking.
- Resize the role column, filter by multiple roles, and select a private time range in Dub Mode. Improved group editing, timeline zoom, and recovery of shared edits after reconnecting.

## Export and downloads

- Export selected ranges, subtitles, and character WAV stems. Stem export uses less memory on long scenes. Multiline captions and special characters in the exported timeline table are preserved.
- **Windows x64:** [Setup](https://github.com/dmbai009/dubline/releases/download/v1.4.0/Dubline-1.4.0-win-x64-Setup.exe) or [Portable ZIP](https://github.com/dmbai009/dubline/releases/download/v1.4.0/Dubline-1.4.0-win-x64-Portable.zip). For Portable, extract the whole archive and run `Dubline.exe`.
- If you use the old standalone Portable EXE, switch manually to Setup or the Portable ZIP.

[Full changes since 1.3.1](https://github.com/dmbai009/dubline/compare/v1.3.1...v1.4.0)

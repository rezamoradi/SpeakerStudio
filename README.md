# SpeakerStudio: Offline Speaker Diarization, Speech Separation & Transcription

A Windows desktop app for meetings and interviews: see who spoke when, separate overlapping voices and transcribe, including Persian, on your own computer.

**[Website](https://rezamoradi.github.io/SpeakerStudio/)** · **[فارسی](https://rezamoradi.github.io/SpeakerStudio/fa/)** · **[Request a license](mailto:moradi2reza89@gmail.com)**

## Demo

https://github.com/user-attachments/assets/496b2d42-f56e-4f74-a363-31ba59ecf211

## Features

- **Speaker diarization:** a separate timeline lane for each speaker.
- **Overlapping speech separation:** separates two or three simultaneous voices where it can.
- **Transcription:** multilingual, including Persian, Arabic, English, French and Turkish. You choose the local model, and load or unload it as needed.
- **Unresolved track:** uncertain audio is kept for review, not silently assigned.
- **Review tools:** waveform zoom and playback while transcribing.
- **Offline:** recordings are not uploaded, and there is no subscription.

## Supported files

WAV and FLAC directly. MP3, M4A, AAC, OGG, OPUS, MP4 and MKV require ffmpeg.

## Performance

About 7 s per audio minute for diarization and separation on an RTX 4080 SUPER. Details in [BENCHMARKS.md](BENCHMARKS.md).

## Limitations

Up to 8 speakers. Heavy overlap, noise and very similar voices may need manual review. Transcription model weights are not included.

## فارسی

<p dir="rtl" align="right">
  <strong><span dir="ltr">SpeakerStudio</span></strong>
  نرم‌افزار آفلاین تشخیص گوینده، جداسازی صدا و تبدیل صوت فارسی به متن برای ویندوز است.
</p>

## License

Proprietary, all rights reserved ([LICENSE](LICENSE)). Third-party models and tools keep their own licenses.

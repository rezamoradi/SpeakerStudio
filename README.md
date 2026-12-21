# SpeakerStudio: Offline Speaker Diarization & Transcription

A Windows desktop app that shows who spoke when in meetings and interviews, and transcribes them on your own computer.

**[Website](https://rezamoradi.github.io/SpeakerStudio/)** · **[Request a license](mailto:moradi2reza89@gmail.com)**

## Demo

https://github.com/user-attachments/assets/496b2d42-f56e-4f74-a363-31ba59ecf211

## Features

- **Speaker timeline:** a separate lane for each speaker, with horizontal waveform zoom.
- **Nothing silently dropped:** uncertain parts go to an "unresolved" track for you to review.
- **Play while transcribing:** keep reviewing during transcription.
- **Your choice of model:** load a local transcription model when needed and unload it afterwards.
- **Private by design:** your recordings are processed on your computer and are not uploaded.

## Performance

Seconds of processing per minute of audio:

| Hardware | No transcription | Fast transcription | Heavy transcription |
|---|---:|---:|---:|
| RTX 4080 SUPER 16 GB | ~7 | ~18 | ~73 |
| CPU only (i9-14900K) | ~40 | - | - |

Peak GPU memory with fast transcription: about 4.2 GB. See [BENCHMARKS.md](BENCHMARKS.md).

## Limitations

Heavy overlapping speech and very similar voices may need manual review. Transcription needs a local model and GPU.

## License

Proprietary, all rights reserved ([LICENSE](LICENSE)). For licensing and team deployment: **moradi2reza89@gmail.com**

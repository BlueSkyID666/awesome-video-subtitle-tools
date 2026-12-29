# Awesome Video & Subtitle Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of practical open-source utilities, FFmpeg recipes, browser tools, and AI video inpainting apps for subtitle editing, localization, and removing hardcoded captions.

## Contents

- [Check Soft vs. Hardcoded Subtitles](#check-soft-vs-hardcoded-subtitles)
- [Open-Source Subtitle Editors & CLI](#open-source-subtitle-editors--cli)
- [Browser-Side Free Utilities (Zero Upload)](#browser-side-free-utilities-zero-upload)
- [AI Hardcoded Subtitle & Text Removers](#ai-hardcoded-subtitle--text-removers)
- [Speech-to-Text & Auto Captioning](#speech-to-text--auto-captioning)
- [Essential FFmpeg Subtitle Recipes](#essential-ffmpeg-subtitle-recipes)

---

## Check Soft vs. Hardcoded Subtitles

- **[subclean-cli](https://github.com/lisiyuan2027/subclean-cli)** — Zero-dependency Node.js CLI to inspect MP4/MOV tracks for soft vs. hardcoded subtitles, shift timestamps, and convert SRT/VTT.
- **[Puriora Soft vs. Hardsub Inspector](https://puriora.com/tools/video-subtitle-checker)** — 100% local browser MP4/MOV track inspector that prints a lossless FFmpeg strip command when soft subtitles exist.
- **[MediaInfo](https://mediaarea.net/en/MediaInfo)** — Detailed technical metadata reader for video, audio, and text streams.

## Open-Source Subtitle Editors & CLI

- **[Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit)** — Feature-rich open-source editor for SRT, ASS, VTT, and timing sync.
- **[Aegisub](https://github.com/Aegisub/Aegisub)** — Industry-standard typesetter and ASS subtitle editor for anime and localization.
- **[FFsubsync](https://github.com/smacke/ffsubsync)** — Automatically synchronize subtitles with speech audio tracks.
- **[Autosubsync](https://github.com/oseiskar/autosubsync)** — Automated subtitle synchronization using trained speech detection.
- **[OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio)** — CLI/MCP video editor for coding agents that delivers a captioned MP4 and can provide a separate SRT for further editing.

## Browser-Side Free Utilities (Zero Upload)

- **[Puriora Free SRT / VTT Editor & Time Shifter](https://puriora.com/tools/srt-subtitle-editor)** — Edit cues, shift timing (+/- ms), strip HTML/ASS/SDH tags, and convert SRT ↔ WebVTT ↔ TXT locally in browser.
- **[Puriora TikTok / Reels / Shorts Safe Zone Checker](https://puriora.com/tools/subtitle-safe-zone-checker)** — Preview 9:16 vertical videos behind accurate platform UI overlays so captions never get covered.
- **[Puriora Video Frame Extractor](https://puriora.com/tools/video-frame-extractor)** — Extract native-resolution PNG/JPG stills and 6-frame storyboards locally in HTML5 Canvas.

## AI Hardcoded Subtitle & Text Removers

- **[Puriora Video Subtitle Remover](https://puriora.com/video-subtitle-remover)** — Browser-based temporal AI video inpainting studio (Auto detection + Manual Box, MP4/MOV/MKV up to 1 hr / 4 GiB, preserves 16:9 & 9:16 framing and original audio, 40 free credits with watermark-free MP4 export).
- **[Video-Subtitle-Remover (VSR)](https://github.com/YaoFANGUK/video-subtitle-remover)** — Open-source local Python/PyTorch tool for removing hardcoded video subtitles on local GPUs.
- **[ProPainter](https://github.com/sczhou/ProPainter)** — Research-grade propagation and transformer-based video inpainting framework.

## Speech-to-Text & Auto Captioning

- **[OpenAI Whisper](https://github.com/openai/whisper)** — Robust multilingual speech recognition and SRT generation.
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — CTranslate2-powered fast Whisper inference.
- **[WhisperX](https://github.com/m-bain/whisperX)** — Word-level timestamp alignment and speaker diarization.

## Essential FFmpeg Subtitle Recipes

```bash
# 1. Check if a file contains soft subtitle tracks
ffprobe -v error -select_streams s -show_entries stream=index,codec_name:stream_tags=language -of csv=p=0 input.mkv

# 2. Strip all soft subtitle tracks losslessly (zero re-encoding)
ffmpeg -i input.mp4 -c copy -sn output-clean.mp4

# 3. Extract the first soft subtitle track to SRT
ffmpeg -i input.mkv -map 0:s:0 subtitles.srt

# 4. Burn an SRT file into video pixels (hardsub)
ffmpeg -i input.mp4 -vf "subtitles=subtitles.srt" -c:a copy output-hardsub.mp4
```

## Contributing

Pull requests adding genuinely useful open-source or creator subtitle tools are welcome!

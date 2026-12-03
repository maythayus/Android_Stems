<div align="center">

<img src="fastlane/metadata/android/en-US/images/icon.png" width=160 height=160 align="center">

# Android Stems

### Download a track, then split the vocals from the beat — right on your phone

[Français](translations/README-fr.md)

</div>

**Android Stems** is a version of [Seal](https://github.com/JunkFood02/Seal) (the audio/video downloader built on [yt-dlp](https://github.com/yt-dlp/yt-dlp)) with an added **AI stem separator**: from any song, the app creates two files, **Vocals** and **Instrumental**.

- 🎤 **Vocals / Instrumental**: great for karaoke, remixes, samples, or practicing over a beat.
- 📴 **100% on your phone**: nothing is sent over the Internet. The AI model (67 MB) is downloaded only once, the first time you use it.
- 📂 **Any file**: MP3, M4A, Opus, WebM, MP4, WAV… from your download history (**Separate** button) or any file on your phone (**Separate tracks** menu).
- 🎧 **Tuned for separation**: by default the app downloads audio only, in the best quality and without re-encoding.
- 💾 Stems are saved as WAV in `Music/Android Stems/<title>/`.
- 🆓 Free, no ads, open source (GPL-3.0).

## Download

APKs are available on the [Releases](https://github.com/maythayus/Android_Stems/releases) page.

## How it works

The separator uses the **UVR-MDX-NET-Inst_HQ_3** model from the [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) team (MIT license), run with [ONNX Runtime](https://onnxruntime.ai/). The song is split into chunks of about 6 seconds, each chunk is turned into a spectrogram (STFT), the model predicts the instrumental, and the vocals are obtained by subtraction. The code lives in `app/src/main/java/com/junkfood/seal/stems/`.

## The creator

Made by **maythayus** — you can also find me here:

- 🎬 YouTube: [@maythayus1](https://www.youtube.com/@maythayus1)
- 🎵 SoundCloud: [maythayus](https://soundcloud.com/user-807863479-448305626)
- 💻 My other free apps: [github.com/maythayus](https://github.com/maythayus)

## Credits

- **[JunkFood02](https://github.com/JunkFood02) and all the contributors to [Seal](https://github.com/JunkFood02/Seal)**: the whole download side and the interface come from their work. Seal's Git history is kept in this repository. Original README: [README-Seal.md](README-Seal.md).
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [youtubedl-android](https://github.com/yausername/youtubedl-android).
- The [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) team (Anjok07, aufr33) for the separation model.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) and [JTransforms](https://github.com/wendykierp/JTransforms).

## License

[GPL-3.0](LICENSE), same as Seal.

> Only download content you have the right to download.

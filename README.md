# 🎬 Local Video Tools for LM Studio

**Inspect, trim and convert videos with your local AI.**

An open-source, native LM Studio plugin powered by FFmpeg. Process videos on your own machine, use hardware acceleration when available, and run long conversions in the background without blocking a model's tool call.

**[View on GitHub ↗](https://github.com/sahansera/lmstudio-local-video-tools)** · [LM Studio Hub](https://lmstudio.ai/sahansera/local-video-tools) · [Report an issue](https://github.com/sahansera/lmstudio-local-video-tools/issues)

Native LM Studio plugin · Local processing · MIT licence · Early preview

[v0.1.3 (early preview)](https://github.com/sahansera/lmstudio-local-video-tools/releases/tag/v0.1.3) · [All releases](https://github.com/sahansera/lmstudio-local-video-tools/releases) · [Build status](https://github.com/sahansera/lmstudio-local-video-tools/actions/workflows/test.yml) · [Changelog](https://github.com/sahansera/lmstudio-local-video-tools/blob/main/CHANGELOG.md)

## Try it in LM Studio

Attach a video to your conversation, enable Local Video Tools, and ask your model:

- **Inspect:** "Tell me the codec, resolution, duration and frame rate of this video."
- **Trim:** "Cut seconds 2 to 10 without re-encoding, if possible."
- **Precise clip:** "Create an accurate clip from exactly 2.0 to 10.0 seconds."
- **Convert:** "Convert this video to a 1920px-wide H.264 MP4 using hardware acceleration if available."
- **Track progress:** "Check the status of that video conversion."
- **Cancel:** "Cancel that video conversion."

The model chooses the operation; FFmpeg processes the media locally. No FFmpeg command memorisation or separate MCP configuration needed.

## 🚀 What it can do

- 🎬 **Inspect video** — codec, resolution, duration, frame rate, bitrate, audio metadata, and encoder capabilities.
- ✂️ **Fast lossless trimming** — stream copy with `-c copy` preserves source quality, but cut boundaries may be affected by source keyframes.
- 🎯 **Accurate clipping** — background re-encoding for more precise cut boundaries.
- 🔄 **Convert & resize** — H.264 or HEVC with optional aspect-ratio-preserving resize.
- ⚡ **Use hardware encoders** — Apple VideoToolbox, NVIDIA NVENC, and Intel Quick Sync when available.
- 📎 **Use LM Studio attachments** — attached videos are staged safely into the plugin working directory.
- 📈 **Track long jobs** — progress, processed time, speed, output path, and completion state.
- 🛑 **Cancel processing** — stop a running FFmpeg job cleanly.
- 💾 **Recover job state** — persisted jobs are visible after a plugin restart.
- 🧯 **Avoid accidental overwrites** — generated outputs fail safely when the target filename already exists.
- 🔒 **Stay local-first** — Local Video Tools itself does not upload your video to a remote processing service.

---

## 🎯 Why this exists

A local model can understand what you want to do with a video, but synchronous AI tool calls are a poor fit for real media-processing workloads.

A short metadata lookup or stream-copy trim can finish quickly. A 4K HEVC transcode can take much longer than the tool call is allowed to stay open, even though FFmpeg itself is still doing perfectly valid work on the local machine.

**Local Video Tools is built around that concrete execution problem.** Short operations run directly; expensive operations become background FFmpeg jobs that return a job ID immediately so the model can check progress, cancel work, and retrieve the result later.

```text
Short / cheap operation
        ↓
run immediately
        ↓
return the output path

Long / expensive operation
        ↓
start background FFmpeg job
        ↓
return a job ID immediately
        ↓
model checks progress later
```

The result is a video tool surface designed for **local models**, not just a thin FFmpeg wrapper.

---

## ✅ Tested on a real 4K HEVC workflow

The v0.1 release series was exercised against real **3840×2160 HEVC/H.265 MOV media on Apple Silicon**.

| Workflow | Result |
| --- | --- |
| Inspect 4K HEVC metadata with ffprobe | ✅ Validated |
| Lossless stream-copy clip | ✅ Validated |
| Accurate background clip | ✅ Validated |
| 4K HEVC → 1080p H.264 | ✅ Validated |
| Apple `h264_videotoolbox` acceleration | ✅ Validated |
| Background job progress/status | ✅ Validated |
| Job cancellation and process cleanup | ✅ Validated |

One of the key tests was simply asking:

> Convert this video to a 1920px-wide H.264 MP4 using hardware acceleration if available.

Local Video Tools detected `h264_videotoolbox`, started FFmpeg as a background job, returned control to the model immediately, and let the model check the conversion until it completed.

That workflow is the core reason this project exists.

---

## ⚡ Quick start

### Install from LM Studio Hub

Already viewing this plugin in LM Studio? Make sure FFmpeg is installed, add the plugin if needed, and enable it under Integrations.

1. Install FFmpeg and ffprobe locally. On macOS:

   ```bash
   brew install ffmpeg
   ```

   Verify both executables are available (on macOS, Windows or Linux):

   ```bash
   ffmpeg -version
   ffprobe -version
   ```

   If LM Studio cannot find them, set the executable paths in the plugin configuration.

2. Open [Local Video Tools on LM Studio Hub](https://lmstudio.ai/sahansera/local-video-tools) and select **Run in LM Studio**.
3. Enable **Local Video Tools** under LM Studio **Integrations**.
4. Load a model that supports tool calling, attach a video and ask it to inspect or convert the file using the examples above.
5. For a conversion or accurate clip, ask the model to check the returned job ID until the job completes. The status result includes the output path. By default, generated files are saved in `local-video-tools/outputs` inside LM Studio's working directory.

> Local Video Tools is a **native LM Studio plugin**. You do **not** need to clone the repository, install Node.js, or add it to `mcp.json` when installing from the Hub.

---

## 🧰 Model-visible tools

The tool surface is deliberately small so local models have fewer overlapping choices.

| Tool | Purpose | Execution |
| --- | --- | --- |
| `inspect_video` | Read video/audio metadata and FFmpeg capabilities | Foreground |
| `clip_video` | Fast stream-copy (keyframe-limited) or accurate re-encoded clipping | Foreground or background |
| `convert_video` | Convert to H.264/HEVC and optionally resize | Background |
| `video_job_status` | Read progress, speed, result, and errors | Foreground |
| `cancel_video_job` | Cancel a running FFmpeg job | Foreground |

---

## 🧠 How it works

```text
LM Studio conversation
        │
        ├── attached video
        │       ↓
        │  prompt preprocessor
        │       ↓
        │  safe local staging
        │
        └── native tool call
                ↓
        Local Video Tools
                ↓
          ffprobe / FFmpeg
                ↓
      local CPU / GPU / media engine
                ↓
          local output file
```

The language model does not encode the video itself. **The model decides what operation to request; FFmpeg does the actual media processing locally.**

---

## ⚡ Hardware acceleration

When hardware acceleration is enabled, Local Video Tools probes the local FFmpeg build and prefers a supported hardware encoder.

| Platform / hardware | Preferred path |
| --- | --- |
| Apple Silicon / macOS | VideoToolbox |
| NVIDIA GPU | NVENC |
| Intel | Quick Sync Video |
| Other / unsupported | CPU fallback |

Supported encoder detection includes `h264_videotoolbox`, `hevc_videotoolbox`, `h264_nvenc`, `hevc_nvenc`, `h264_qsv`, and `hevc_qsv`.

Software encoding is selected when the FFmpeg build does not advertise a suitable hardware encoder. If an advertised encoder fails at runtime because the hardware or driver is unavailable, the job reports the FFmpeg error; automatic software retry is planned.

---

## 🔒 Local-first by design

Local Video Tools is designed for local media workflows:

- FFmpeg and ffprobe run on your machine.
- The plugin itself does not upload videos to a remote video-processing service.
- Attached videos are staged inside the LM Studio working directory.
- Arbitrary external filesystem paths are disabled by default.
- Input paths are canonicalized, and symlinks cannot escape the working-directory boundary.
- Runtime input, output, and job directories reject symlinked path segments.
- FFmpeg will not overwrite an existing output file or follow an existing output symlink.
- External path access must be explicitly enabled.
- FFmpeg is spawned with argument arrays instead of shell command strings.
- Subprocess output is bounded.
- Long-running processes support timeout cleanup and cancellation.

Your chosen language model, LM Studio configuration, and other integrations can have their own privacy characteristics. These guarantees apply specifically to **Local Video Tools' video-processing behavior**.

---

## ⚙️ Configuration

| Setting | Default | Purpose |
| --- | --- | --- |
| FFmpeg path | Auto-detect | Override the `ffmpeg` executable |
| ffprobe path | Auto-detect | Override the `ffprobe` executable |
| Output directory | `local-video-tools/outputs` | Working-directory-relative output location |
| Hardware acceleration | `auto` | Prefer supported hardware encoders |
| External paths | Disabled | Allow files outside the LM Studio working directory |
| Maximum job duration | 2 hours | Upper bound for long-running FFmpeg work |

---

## 🖥️ Platform status

**macOS / Apple Silicon** is the best-tested environment for the v0.1 release series.

Windows/Linux discovery and NVIDIA/Intel hardware encoder support are implemented, but they need broader real-world testing across different FFmpeg builds and hardware configurations.

If you test Local Video Tools on another platform, bug reports and validation feedback are very welcome.

---

## 🗺️ What's next

Potential next steps include:

- batch video inspection
- frame extraction
- audio extraction
- dedicated resize workflows
- video concatenation
- overlays and subtitles
- better keyframe-aware clipping guidance
- broader acceleration testing
- expanded integration coverage

See the full [roadmap](https://github.com/sahansera/lmstudio-local-video-tools/blob/main/docs/roadmap.md).

---

## Develop from source

### Requirements

- LM Studio with native TypeScript plugin support
- Node.js 22 or newer
- The LM Studio `lms` CLI available on your `PATH`
- FFmpeg and ffprobe installed locally

Clone and test:

```bash
git clone https://github.com/sahansera/lmstudio-local-video-tools.git
cd lmstudio-local-video-tools
npm ci
npm run typecheck
npm test
```

Install/run the development build in LM Studio:

```bash
lms dev --install
```

Then enable **Local Video Tools** under LM Studio **Integrations**.

---

## Related resources

- [Discover LM Studio plugins and MCP servers](https://aitools.sahansera.dev/) — explore the independent Local AI Tools directory.
- [How to find LM Studio plugins and MCP servers](https://sahansera.dev/finding-lm-studio-plugins/) — a practical guide, including a Local Video Tools example.
- [Explore my other open-source projects](https://sahansera.dev/projects/).

---

## 🤝 Contributing

Contributions, focused feature proposals, and reproducible bug reports are welcome.

Please read [CONTRIBUTING.md](https://github.com/sahansera/lmstudio-local-video-tools/blob/main/CONTRIBUTING.md) before opening a pull request. Security-sensitive issues should follow [SECURITY.md](https://github.com/sahansera/lmstudio-local-video-tools/blob/main/SECURITY.md) rather than being reported publicly.

---

**Open source under the [MIT licence](https://github.com/sahansera/lmstudio-local-video-tools/blob/main/LICENSE).** If you find the plugin useful, consider [starring the repository](https://github.com/sahansera/lmstudio-local-video-tools) or sharing feedback.

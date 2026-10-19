# Case studies

Three shipped, working tools — not just source code — that show the same architecture discipline as the enterprise starter kits, applied to smaller standalone problems.

## car-maintenance — oil-change tracking on iOS/Android

A .NET MAUI reference app for tracking vehicle maintenance history. Demonstrates a real cross-platform build (not a web wrapper), a working data model, and troubleshooting docs written from actual build issues encountered along the way.

Repo: [github.com/qmmughal/car-maintenance](https://github.com/qmmughal/car-maintenance)

*Screenshots: coming soon.*

## Internet Monitor — local-first internet & Wi-Fi monitor (formerly wifi-monitor)

Started as a browser Wi-Fi dashboard that was honest about simulating most of its data. It was
rebuilt around one rule: every number is tagged *measured*, *estimated* or *simulated*, and a
missing reading is shown as missing — never invented. The project was renamed when it grew
beyond Wi-Fi.

What it does today:

- **Any connection** — live upload/download per interface (Wi-Fi, Ethernet, VPN, mobile).
- **Which app is using the internet** — data per app, over minutes or days, and live
  connections per app. On Windows this needs no admin rights: it reads the OS's own usage records.
  A 20 MB test download was attributed to the right process within ~1%.
- **Why it's slow** — a staged troubleshooter (link → router → DNS → HTTPS → latency). Each
  finding comes with evidence, a likely cause, a next step and a confidence level. It also says
  when another app was saturating the link.
- **Wi-Fi** — live signal, channel, band, generation, nearby networks, channel advice and a
  room-by-room signal survey.
- **History** — explainable anomaly alerts. Device discovery is passive by default.
- **Optional extras** — AI explanations (Claude or a local model; off by default; redacted; output
  schema-validated), a token-authenticated multi-machine hub, Prometheus, and Home Assistant via MQTT.

Testing on real hardware drove real fixes. A failed internal Wi-Fi adapter is now reported with its
Device Manager code instead of "no Wi-Fi". A USB adapter's stale scan list led to requesting
fresh scans through the Windows WLAN API. Channel advice learned to recognise the user's own
access points instead of suggesting a move onto one of their channels.

Maturity, labelled honestly: CI-tested on Windows, Linux and macOS. Verified on real Windows 11
hardware over Ethernet and Wi-Fi. Linux and macOS are not yet tested on real hardware.

Repo: [github.com/qmmughal/internet-monitor](https://github.com/qmmughal/internet-monitor) ·
[Usage guide](https://github.com/qmmughal/internet-monitor/blob/main/docs/USAGE.md)

*Screenshots: coming soon.*

---

*This page will get real screenshots as they're captured. Until then, treat the "coming soon" notes as accurate status, not filler.*

## Frame — local AI video studio

Turns an idea, a script, or a folder of photos into a narrated, captioned video for Shorts, Reels, or YouTube without a cloud account. The design rule: every step must run on an ordinary laptop, and the app must say plainly what it cannot do.

What it does today:

- **Writes the story locally** — an Ollama model drafts a scene-by-scene storyboard, or a vision model narrates the user's photos. A setup check reads memory and graphics card and installs models that fit (from `qwen3:1.7b` on small machines to 8B models).
- **Draws without a GPU** — OpenVINO runs an int8 latent consistency model on the CPU: about 15 s per 512×768 image on a laptop, measured. The 1.2 GB safety-checker weights the runtime never loads are skipped, halving the download.
- **Speaks English and Urdu offline** — Piper voices run in-process via sherpa-onnx; only voices with commercially usable licences are offered. Windows narration falls back to the Urdu voice automatically.
- **Captions follow the voice** — exact word timings from Windows speech events, or Whisper alignment that keeps the script's spelling. Urdu phrases are shaped right-to-left and never split mid-word.
- **Ships like a product** — single-process server, Windows installer (per user, installs Python if missing), Linux/macOS scripts, Docker, and CI that builds and smoke-tests each of them.

Bugs found by running it for real, not by reading it: a 1B model leaving captions empty, Urdu translations coming back in Roman script, PyAV 19 breaking faster-whisper, an em dash that stopped Windows PowerShell 5.1 parsing the start script, and the installer missing an installed Python because PowerShell 5.1 strips quotes from native arguments. Each now has a guard or a test.

Repo: [github.com/qmmughal/texttovideo](https://github.com/qmmughal/texttovideo) · [Download v1.2.0](https://github.com/qmmughal/texttovideo/releases/tag/v1.2.0)


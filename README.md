# DeCadre Showcase — AI Video Reference Analyzer, Prompts & Remote MCP

**English** | [Русский](i18n/README_ru.md) | [中文](i18n/README_zh.md) | [日本語](i18n/README_ja.md) | [한국어](i18n/README_ko.md) | [Português (BR)](i18n/README_pt.md) | [العربية (RTL)](i18n/README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre) <a href="https://www.saashub.com/decadre-by-ais-flows"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" height="20" alt="DeCadre by AIS FLOWS — Approved on SaaSHub" /></a> [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/aisflows/decadre-showcase)

<p align="center">
  <img src="assets/decadre-live-preview.webp" width="960" alt="DeCadre live preview: AI video reference analyzer outputting Image/Video/Audio prompts, color LUT, LUFS/BPM & ready timelines" />
</p>

| Overview — Metrics & Moodboard (Live UI) | Prompts & Scene AI ZIP (Live UI) |
| :---: | :---: |
| [<img src="assets/01-decadre-overview-live-1920x1080.png" alt="Live DeCadre Overview screenshot" />](assets/01-decadre-overview-live-1920x1080.png) | [<img src="assets/04-decadre-prompts-live-1920x1080.png" alt="Live DeCadre Prompts screenshot" />](assets/04-decadre-prompts-live-1920x1080.png) |

| Color Palette & 33³ .cube LUT (Live UI) | Export Hub — Standard & Pro Packs (Live UI) |
| :---: | :---: |
| [<img src="assets/02-decadre-color-lut-live-1920x1080.png" alt="Live DeCadre Color and 3D LUT screenshot" />](assets/02-decadre-color-lut-live-1920x1080.png) | [<img src="assets/03-decadre-export-hub-live-1920x1080.png" alt="Live DeCadre Export Hub screenshot" />](assets/03-decadre-export-hub-live-1920x1080.png) |

<sub>*Real, unedited live PNG screenshots captured from DeCadre Web Studio (`aisflows.com/decadre/`, Pro Deep mode on a public Geely EX2 commercial).*</sub>

Closed-source SaaS. This repo showcases real UI captures, a compact CC0 sample preview, and Remote MCP connection docs.

- **Web Studio:** https://aisflows.com/decadre/
- **1-Command Agent Skill:** https://github.com/aisflows/decadre-mcp-skill
- **Structured Pricing:** https://aisflows.com/pricing.md
- **Remote MCP Endpoint:** `https://aisflows.com/api/decadre/mcp` *(requires Studio $49 lifetime unlock)*
- **License:** MIT applies **only** to the preview files in this repository (not to the DeCadre SaaS platform).

---

## Official Launch Trailer

[![DeCadre — Official Launch Trailer](https://img.youtube.com/vi/h0Jw_3C1sXI/maxresdefault.jpg)](https://youtu.be/h0Jw_3C1sXI)

DeCadre is a video analyzer I've spent several months building. It breaks any clip down into clear pieces for AI creators, scriptwriters, cinematographers, colorists, sound designers, and editors. For Blender, it provides the data you need to rebuild scenes in 3D and adapt them to your own idea.

You can use it the traditional way—open the finished report right in your browser, online or offline. Or hand separate task- and role-specific packs to your own AI agent so it can help you put a video together based on the reference and your concept.

At its core, it's a universal outlet for any editing app and any AI chat that can edit on your behalf—and a steady source of ideas for your videos.

Watch on YouTube: https://youtu.be/h0Jw_3C1sXI

---

## What DeCadre Does

Drop any reference video up to **3.5 minutes (210s) / 200 MB** (`MP4`, `MOV`, `WEBM`, or public Google Drive / Dropbox / direct HTTPS link). In **~1–2 minutes**, DeCadre breaks it down across **11 languages** (including full Arabic RTL):

- **Flagship `Pro Deep` — 1-Click `Frames + Prompts (.zip)` AI Remake Pack:**
  - One ready archive for ChatGPT or any AI agent: all scene keyframes (`frames/B01…Bnn.jpg`) + a unified `PROMPTS.md` with all 4 prompt types per scene (`Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap @image1+@image2`, `Video Motion B02+`) + batch generation instructions.
  - Inside the full `workspace_bundle.zip` (`Pro`), a lightweight `01_FOR_AGENTS/PROMPTS.md` links straight to `story_frames/` with no duplicate images.
- **AI prompts (Image, Video, Music & Sound):**
  - **Image:** `Nano Banana / Seedream`, `Midjourney V9`, plus **Ref Swap (`Pro`)** for replacing a character, product, brand, or location inside a frame.
  - **Video:** `Seedance`, `Kling`, `Wan` (incl. `Video Motion B02+` in `Pro Deep`).
  - **Music, voice & SFX:** `Suno`, `Seed Audio 1.5`, `ElevenLabs`.
- **Color, sound, rhythm & storyboard:**
  - Timed storyboard frames (no ripped MP4 clips redistributed in cloud archives; uploaded raw videos are deleted after analysis).
  - Rec.709 `33×33×33` `.cube` 3D LUT + unified 5-color palette.
  - Loudness (`LUFS`), tempo (`BPM`), beat grid, clean subtitles, and silent-video support.
- **Clean 2-tab `Export` Hub (8 ready timelines & packs):**
  - **`Standard · Base` (1 cr, 0 locks):** `CapCut` *(project, `.cube`, `.srt`, audio passport — JPG frames download separately via `Scene Frames JPG` or the full archive)*, `HyperFrames`, `Remotion`, `FFmpeg`, `Scene Frames JPG`, `LUT .cube`, original audio `.mp3`, script/markers/subtitles, and lightweight AI-agent context.
  - **`Pro · Remake & Studio` (2 cr, +1 cr upgrade):** `Frames + Prompts (.zip)` AI Remake Pack + 4 pro studio packs (`DaVinci Resolve`, `Adobe Premiere Pro`, `Apple Final Cut Pro`, `Blender` 3D Previs).

---

## Included Sample Preview (*Sintel HD Trailer*, CC0)

- **Source:** *Sintel HD Trailer* (CC0 / Blender Open Movie, `52.2s`, `1920×1080`, `24 fps`)
- **Mode:** `Pro Deep` · **Language:** `ar` (full RTL)
- **Measured metrics:** `9` story scenes (`1` end slate excluded) · `10` cuts · `-12.8 LUFS` · `111.1 BPM` · `96` beat markers
- **Master palette (Warm amber):** `#3B2E23` · `#696967` · `#0D0805` · `#845F3C` · `#B8825D`

```text
samples/sintel-hd-pro-ar/
├── README.md
├── 01_FOR_AGENTS/
│   └── PROMPTS_TEASER.txt   # 1-shot excerpt
├── 02_FOR_EDITORS/
│   ├── SUBTITLES.srt
│   └── story_frames/        # B01–B03 preview frames
└── assets/
    ├── master_palette.png
    └── moodboard_01.jpg
```

Full export packs are generated directly inside [DeCadre Web Studio](https://aisflows.com/decadre/).

---

## Remote MCP Setup (Studio `$49` lifetime unlock)

Works with **Antigravity, Cursor, Claude Code, and Codex**:

```json
{
  "mcpServers": {
    "decadre": {
      "url": "https://aisflows.com/api/decadre/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_DECADRE_MCP_TOKEN"
      }
    }
  }
}
```

---

## Pricing (No Subscription)

- **Free Trial — `$0`:** `1` Standard credit (no card)
- **Quick Top-up — `$3`:** `2` credits
- **Starter — `$9`:** `10` credits
- **Creator — `$19` (`-30%`):** `30` credits
- **Studio + MCP — `$49` (`-46%`):** `100` credits + lifetime Remote MCP & Fast-Lane queue

Failed runs and videos over `210s` refund automatically. Raw uploaded videos are deleted after analysis and never used for AI training.

> **GitHub bonus:** Use code **`SHOWCASE2`** at checkout for **+2 bonus credits** on any pack (limited to 50 uses · valid through Feb 21, 2027).

---

## Request a Public CC0 Breakdown

Want to see a specific **CC0 / Creative Commons / your own original video** (`<= 210s`) previewed here? Open a [Breakdown Request issue](https://github.com/aisflows/decadre-showcase/issues/new?template=request_breakdown.yml).

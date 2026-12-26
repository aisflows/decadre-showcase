# DeCadre Showcase — AI-анализатор видео, промпты и документация Remote MCP

[English](../README.md) | **Русский** | [中文](README_zh.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Português (BR)](README_pt.md) | [العربية (RTL)](README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre) <a href="https://www.saashub.com/decadre-by-ais-flows"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" height="20" alt="DeCadre by AIS FLOWS — Approved on SaaSHub" /></a>

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="Превью DeCadre: AI-анализатор видео-референсов — промпты, цвет, ритм и экспорт" />
</p>

Закрытый веб-сервис (SaaS). В этом репозитории — живые скриншоты интерфейса, компактное CC0-превью и документация подключения Remote MCP.

- **Веб-студия (1 бесплатный разбор `Standard`, без карты):** https://aisflows.com/decadre/
- **Тарифы:** https://aisflows.com/pricing.md
- **Remote MCP:** `https://aisflows.com/api/decadre/mcp` *(открывается навсегда в пакете Studio $49)*

## Что делает DeCadre

Загрузите любой ролик до **3,5 мин (210 с) / 200 МБ** (`MP4`, `MOV`, `WEBM` или публичная ссылка Google Drive / Dropbox / HTTPS). За **~1–2 минуты** DeCadre раскладывает его на **11 языках** (включая русский и полный арабский RTL):

1. **Главный козырь `Pro Deep` — 1-клик архив `Frames + Prompts (.zip)`:** все стоп-кадры сцен (`frames/B01…Bnn.jpg`) + сводный `PROMPTS.md` со всеми 4 типами промптов на каждую сцену (`Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap @image1+@image2`, `Video Motion B02+`) и инструкцией для пакетной генерации в ChatGPT / AI-агенте. Внутри полного архива `workspace_bundle.zip` (`Pro`) лежит лёгкий `01_FOR_AGENTS/PROMPTS.md` со ссылками на `story_frames/` без дублирования картинок.
2. **Промпты для Image / Video / Audio AI:** `Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap` (`Pro`), `Seedance`, `Kling`, `Wan`, `Suno`, `Seed Audio 1.5`, `ElevenLabs`.
3. **Цвет, звук, ритм и раскадровка:** покадровые заглушки с точным таймингом (без раздачи чужих MP4; исходник удаляется после анализа), Rec.709 `33×33×33` `.cube` 3D LUT и единая палитра, `LUFS`, `BPM`, бит-сетка и чистые субтитры.
4. **2-вкладочный `Export` (8 готовых таймлайнов):**
   - **`Standard · База` (1 кр., без замков):** `CapCut` *(проект, `.cube`, `.srt` и паспорт звука; кадры `JPG` скачиваются отдельно через «Кадры сцен JPG» или «Весь разбор .zip»)*, `HyperFrames`, `Remotion`, `FFmpeg`, кадры, LUT, `.mp3`, субтитры и лёгкий контекст для AI-агента.
   - **`Pro · Ремейк и Студия` (2 кр., доплата `+1 кр.`):** `Frames + Prompts (.zip)` + 4 проф. пакета (`DaVinci Resolve`, `Adobe Premiere Pro`, `Final Cut Pro`, `Blender` 3D-превиз).

## Превью (*Sintel HD Trailer*, CC0)

- `52.2 с`, `1920×1080`, `24 fps` · `9` сюжетных сцен (`1` заставка исключена) · `10` склеек · `-12.8 LUFS` · `111.1 BPM` · `96` битов
- Палитра: `#3B2E23` · `#696967` · `#0D0805` · `#845F3C` · `#B8825D`
- В папке [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/) лежат мудборд, палитра, 3 кадра, субтитры и тизер промпта по первой сцене. Полные архивы формируются в веб-студии.

## Подключение Remote MCP

```json
{
  "mcpServers": {
    "decadre": {
      "url": "https://aisflows.com/api/decadre/mcp",
      "headers": { "Authorization": "Bearer YOUR_DECADRE_MCP_TOKEN" }
    }
  }
}
```

## Тарифы (без подписок)

`Free $0` (`1` Standard) · `$3` (`2` кр.) · `$9` (`10` кр.) · `$19` (`30` кр.) · `Studio + MCP $49` (`100` кр.). Автовозврат при сбоях. Бонус GitHub: промокод **`SHOWCASE2`** (+2 бонусных кредита, до 50 использований).

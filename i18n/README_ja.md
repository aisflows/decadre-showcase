# DeCadre Showcase — AI 動画リファレンス解析・プロンプト・Remote MCP ドキュメント

[English](../README.md) | [Русский](README_ru.md) | [中文](README_zh.md) | **日本語** | [한국어](README_ko.md) | [Português (BR)](README_pt.md) | [العربية (RTL)](README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre)

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="DeCadre プレビュー：画像/動画/音声 AI プロンプト、絵コンテ、LUT、各種書き出し" />
</p>

本リポジトリは **DeCadre**（クローズドソース SaaS）の実画面スクリーンショット、CC0 サンプルプレビュー、Remote MCP 接続ドキュメントです。

- **Web スタジオ（カード不要・初回 `Standard` 1回無料）：** https://aisflows.com/decadre/
- **料金表（買い切り・サブスクなし）：** https://aisflows.com/pricing.md
- **Remote HTTP MCP：** `https://aisflows.com/api/decadre/mcp` *（Studio $49 で永久アンロック）*

## 主な出力（最大 3.5分 / 210秒 / 200 MB · 11言語）

1. **画像・動画・音声 AI プロンプト：** `Nano Banana / Seedream`、`Midjourney`、`Ref Swap`（`Pro`）、`Seedance`、`Kling`、`Wan`、`Suno`、`Seed Audio 1.5`、`ElevenLabs`、シーン別 AI チャット用パック。
2. **色・音・リズム・絵コンテ：** タイムコード同期の静止画フレーム（元動画の MP4 再配布なし・解析後に自動削除）、Rec.709 `33×33×33` `.cube` 3D LUT と 5 色パレット、`LUFS` / `BPM` / ビートグリッド、クリーン字幕。
3. **8 形式のタイムライン書き出し：** `CapCut`、`HyperFrames`、`Remotion`、`FFmpeg`（`Standard + Pro`）、`DaVinci Resolve`、`Premiere Pro`、`Final Cut Pro`、`Blender`（`Pro`）。

## サンプルプレビュー（*Sintel HD Trailer*, CC0）

- `52.2秒` · `1920×1080` · `24 fps` · `9` シーン · `10` カット · `-12.8 LUFS` · `111.1 BPM` · `96` ビート
- [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/) にムードボード、パレット、プレビューフレーム 3 枚、字幕、1 シーン分のプロンプト抜粋を収録。完全な書き出しパックは Web スタジオで生成されます。

## Remote MCP 設定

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

> GitHub 特典：決済時に **`SHOWCASE2`** を入力すると **+2 ボーナスクレジット**（先着 50 回）。

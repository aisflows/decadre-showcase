# DeCadre Showcase — Analisador de Vídeo por IA, Prompts e Docs do Remote MCP

[English](../README.md) | [Русский](README_ru.md) | [中文](README_zh.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | **Português (BR)** | [العربية (RTL)](README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre) <a href="https://www.saashub.com/decadre-by-ais-flows"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" height="20" alt="DeCadre by AIS FLOWS — Approved on SaaSHub" /></a>

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="Prévia do DeCadre: prompts de IA para imagem, vídeo e áudio, LUT 3D e linhas do tempo" />
</p>

SaaS de código fechado. Este repositório reúne capturas reais da interface, uma prévia compacta em CC0 e a documentação de conexão do Remote MCP.

- **Web Studio (1 análise `Standard` grátis, sem cartão):** https://aisflows.com/decadre/
- **Preços (pacotes avulsos, sem assinatura · PIX disponível no Brasil):** https://aisflows.com/pricing.md
- **Remote HTTP MCP:** `https://aisflows.com/api/decadre/mcp` *(desbloqueio vitalício no pacote Studio $49)*

## O que o DeCadre entrega (até 3,5 min / 210s / 200 MB · 11 idiomas)

1. **Destaque `Pro Deep` — `Frames + Prompts (.zip)` em 1 clique:** todos os frames-chave das cenas (`frames/B01…Bnn.jpg`) + `PROMPTS.md` unificado com os 4 tipos de prompt por cena (`Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap @image1+@image2`, `Video Motion B02+`) e instruções de geração em lote para ChatGPT ou agente de IA. No `workspace_bundle.zip` completo, o `01_FOR_AGENTS/PROMPTS.md` aponta para `story_frames/` sem duplicar imagens.
2. **Prompts de IA (imagem, vídeo e áudio):** `Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap` (`Pro`), `Seedance`, `Kling`, `Wan`, `Suno`, `Seed Audio 1.5`, `ElevenLabs`.
3. **Cor, áudio, ritmo e storyboard:** frames sincronizados por timecode (sem redistribuir MP4 original; vídeo excluído após análise), LUT 3D `.cube` Rec.709 `33×33×33` + paleta de 5 cores, `LUFS`, `BPM`, grade de batidas e legendas limpas.
4. **Exportação em 2 abas (8 linhas do tempo):** `Standard · Base` (sem bloqueios: `CapCut` *[projeto, `.cube`, `.srt` e passaporte de áudio; os JPGs ficam no pacote de frames ou no ZIP completo]*, `HyperFrames`, `Remotion`, `FFmpeg`) e `Pro · Remake & Studio` (`Frames + Prompts (.zip)` + `DaVinci Resolve`, `Premiere Pro`, `Final Cut Pro`, `Blender`).

## Prévia de amostra (*Sintel HD Trailer*, CC0)

- `52,2s` · `1920×1080` · `24 fps` · `9` cenas · `10` cortes · `-12.8 LUFS` · `111.1 BPM` · `96` batidas
- Em [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/): moodboard, paleta, 3 frames, legendas e trecho de prompt da cena 1. Os pacotes completos são gerados no Web Studio.

## Configuração Remote MCP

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

> Bônus GitHub: use o código **`SHOWCASE2`** para **+2 créditos bônus** (limite de 50 usos).

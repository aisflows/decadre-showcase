# DeCadre Showcase — AI 영상 레퍼런스 분석, 프롬프트 & Remote MCP 문서

[English](../README.md) | [Русский](README_ru.md) | [中文](README_zh.md) | [日本語](README_ja.md) | **한국어** | [Português (BR)](README_pt.md) | [العربية (RTL)](README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre) <a href="https://www.saashub.com/decadre-by-ais-flows"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" height="20" alt="DeCadre by AIS FLOWS — Approved on SaaSHub" /></a>

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="DeCadre 미리보기: 이미지/영상/오디오 AI 프롬프트, 스토리보드, LUT 및 타임라인" />
</p>

이 저장소는 클로즈드 소스 SaaS **DeCadre**의 실제 UI 스크린샷, CC0 미리보기 샘플, Remote MCP 연결 문서를 제공합니다.

- **웹 스튜디오(카드 없이 `Standard` 1회 무료):** https://aisflows.com/decadre/
- **요금제(구독 없음 · 영구 크레딧):** https://aisflows.com/pricing.md
- **Remote HTTP MCP:** `https://aisflows.com/api/decadre/mcp` *(Studio $49 1회 구매 시 평생 잠금 해제)*

## 주요 출력 (최대 3.5분 / 210초 / 200 MB · 11개 언어)

1. **`Pro Deep` 핵심 — 원클릭 `Frames + Prompts (.zip)` AI 리메이크 팩:** 모든 씬 키프레임(`frames/B01…Bnn.jpg`)과 통합 `PROMPTS.md`(씬별 `Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap @image1+@image2`, `Video Motion B02+` + 일괄 생성 안내)를 하나의 ZIP으로 묶어 ChatGPT/AI 에이전트에 바로 전달합니다. 전체 `workspace_bundle.zip`에는 이미지 중복 없는 경량 `01_FOR_AGENTS/PROMPTS.md`가 포함됩니다.
2. **이미지·영상·오디오 AI 프롬프트:** `Nano Banana / Seedream`, `Midjourney V9`, `Ref Swap`(`Pro`), `Seedance`, `Kling`, `Wan`, `Suno`, `Seed Audio 1.5`, `ElevenLabs`.
3. **색·오디오·리듬·스토리보드:** 타임코드 동기 정지 프레임(원본 MP4 재배포 없음 · 분석 후 자동 삭제), Rec.709 `33×33×33` `.cube` 3D LUT 및 5색 팔레트, `LUFS` / `BPM` / 비트 그리드, 깔끔한 자막.
4. **2탭 `Export`(8종 타임라인):** `Standard · Base`(잠금 없음: `CapCut`[프로젝트·`.cube`·`.srt`·오디오 정보, JPG 프레임은 별도 다운로드 또는 전체 ZIP], `HyperFrames`, `Remotion`, `FFmpeg`) / `Pro · Remake & Studio`(`Frames + Prompts (.zip)` + `DaVinci Resolve`, `Premiere Pro`, `Final Cut Pro`, `Blender`).

## 샘플 미리보기 (*Sintel HD Trailer*, CC0)

- `52.2초` · `1920×1080` · `24 fps` · `9` 씬 · `10` 컷 · `-12.8 LUFS` · `111.1 BPM` · `96` 비트
- [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/)에 무드보드, 팔레트, 미리보기 프레임 3장, 자막, 첫 장면 프롬프트 발췌본이 포함되어 있습니다. 전체 내보내기 팩은 웹 스튜디오에서 생성됩니다.

## Remote MCP 설정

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

> GitHub 혜택: 결제 시 코드 **`SHOWCASE2`** 입력 시 **+2 보너스 크레딧**(선착순 50회).

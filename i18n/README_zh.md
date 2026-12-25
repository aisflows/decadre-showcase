# DeCadre Showcase — AI 视频参考分析、多模型提示词与 Remote MCP 文档

[English](../README.md) | [Русский](README_ru.md) | **中文** | [日本語](README_ja.md) | [한국어](README_ko.md) | [Português (BR)](README_pt.md) | [العربية (RTL)](README_ar.md)

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre)

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="DeCadre 演示：AI 视频参考分析器，输出画面/视频/音频提示词、LUT、节拍表与 8 套工程包" />
</p>

本仓库展示闭源在线工具 **DeCadre** 的真实界面截图、CC0 精简预览样本与 Remote MCP 接入说明。

- **在线工作台（注册即送 1 次免费 `Standard` 拆解，无需绑卡）：** https://aisflows.com/decadre/
- **登录方式：** **支持邮箱验证码登录（无需 Google 账号）**，也支持 Google 登录。
- **价格说明（一次性积分，无订阅）：** https://aisflows.com/pricing.md
- **Remote MCP 端点：** `https://aisflows.com/api/decadre/mcp` *（Studio $49 永久解锁）*

## DeCadre 能做什么

上传 **3.5 分钟（210 秒）/ 200 MB** 以内的参考视频，约 **1–2 分钟** 输出 **11 种语言**（含简体中文与阿拉伯语 RTL）的结构化结果：

1. **画面 / 视频 / 音频 AI 提示词：** `Nano Banana / Seedream`、`Midjourney`、`Ref Swap`（`Pro`）、`Seedance`、`Kling`、`Wan`、`Suno`、`Seed Audio 1.5`、`ElevenLabs` 与单场 AI 对话打包。
2. **调色、音频、节拍与分镜：** 精确时间轴分镜帧（云端不重分发原片 MP4，原视频解析后自动删除）、Rec.709 `33×33×33` `.cube` 3D LUT 与主色板、`LUFS` / `BPM` / 节拍表与干净字幕。
3. **8 套时间线导出：** `CapCut`、`HyperFrames`、`Remotion`、`FFmpeg`（`Standard + Pro`）以及 `DaVinci Resolve`、`Premiere Pro`、`Final Cut Pro`、`Blender`（`Pro`）。

## 精简样本预览（*Sintel HD Trailer*, CC0）

- `52.2s` · `1920×1080` · `24 fps` · `9` 场剧情镜头 · `10` 处剪辑点 · `-12.8 LUFS` · `111.1 BPM` · `96` 个节拍点
- [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/) 内含情绪板、主色板、3 张预览帧、字幕与第 1 场提示词节选。完整工程包在工作台内生成。

## Remote MCP 配置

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

> GitHub 专属福利：结账输入 **`SHOWCASE2`** 额外赠送 **+2 积分**（限 50 次）。

# mcp-image-editor-plugins

A curated collection of the top 20 GitHub results for **"mcp server image editor"**
(GitHub search, best-match order, collected 2026-12-03 by Bobbi for Robert Pelloni).
This corner of GitHub is young — most results are 0-star experiments; they are
collected as-is, per the brief.

## Layout
- `base/` — the base module: **lucamarien/rawtherapee-mcp-server** (vendored copy;
  upstream https://github.com/lucamarien/rawtherapee-mcp-server). Chosen as base:
  a clean, tested Python MCP server that drives a real open-source editor —
  RawTherapee — through its CLI: develop RAW/JPEG photos with real adjustments
  and export, all local.
- `reference/<name>/` — the other 19 results as **git submodules**, for
  inspiration and reference (self-hosted editors, ImageMagick compositing,
  hosted-API editors, and search noise, kept for completeness).

## The 20 (best-match order)
| # | Repo | Stars | What it is |
|---|------|-------|-----------|
| 1 | satomic/Azure-AI-Image-Editor-MCP | 1 | Azure AI Foundry image gen/edit MCP |
| 2 | naieum/wix-editor-mcp | 1 | MCP for the Wix classic editor |
| 3 | ofekfell/media-mcp-editor | 3 | MCP for video/audio/image editing (FFmpeg/PIL) |
| 4 | **lucamarien/rawtherapee-mcp-server** | **6** | **BASE — MCP server driving RawTherapee CLI** |
| 5 | kentakki416/image-editor-mcp-server | 1 | Image editing MCP server (TypeScript) |
| 6 | IslePrince/image-editor | 0 | ImageMagick-backed MCP: layered compositing, overlays |
| 7 | noisefactorllc/layers-mcp | 0 | MCP for the Layers image/video editor |
| 8 | Superset-UCSD/Image-Generator-MCP | 0 | Placeholder image generator/editor MCP |
| 9 | antonstroberg/apiai-mcp-server | 0 | apiai.me image processing via MCP (Go) |
| 10 | Ojasmitha/Image-RAG | 0 | ML vision service with MCP integrations |
| 11 | wangneo276-lgtm/omnicreator-mcp | 0 | Remote MCP for Omni Creator |
| 12 | AfterRealm/picasso-studio | 0 | Self-hosted image editor + MCP, 80 ops |
| 13 | TypeDreamMoon/dream-mcp | 2 | MCP for DreamFX/DreamShader Unreal plugins |
| 14 | Maetschl/PixelForge | 0 | PixelForge editor (JavaScript) |
| 15 | ukanwat/catbox-mcp | 0 | Catbox MCP (JavaScript) |
| 16 | vibeDN/NeuroPaint-X | 0 | NeuroPaint-X (Python) |
| 17 | RXDG2908/google-sites-mcp | 0 | Google Sites MCP (search noise) |
| 18 | chase-bratt/pdf-engineer | 2 | Native macOS PDF editor (search noise) |
| 19 | UpstandPlatform/kavero | 10 | AI catalog/presentation builder (search noise) |
| 20 | adivadigital/prism | 0 | Prism (HTML) |

## Notes
- Submodule pins are the HEAD commits as of 2026-12-03 (shallow clones).
- `base/` is a vendored working copy (not a submodule) so it can be patched and
  extended directly; its upstream is recorded in `.gitmodules` for provenance.

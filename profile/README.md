# Geodata Labs — [EarthBrowser](https://earthbrowser.com/)

**Geodata Labs** (founded in 1997 by Matt Giger) builds **[EarthBrowser](https://earthbrowser.com/)**, a live 3D planetary instrument that co-registers real-time weather, geophysics, ocean, aviation, space, and topographic data onto one synchronized globe.

- **Web (live today):** Runs directly in any modern desktop or mobile browser at [earthbrowser.com](https://earthbrowser.com/) with zero install.
- **Native apps (in development):** Swift/Metal apps for iPhone, iPad, Mac, and Apple Watch Horizon, and a Kotlin/Vulkan app for Android, are in development and will be included under the same account when they launch.

## Capabilities & Institutional Feeds

- **~35 live Earth-observation feeds on one clock:** Global weather radar, US NEXRAD 3D volumes, NOAA RRFS 3 km future radar, GOES/Meteosat satellite lightning, hurricanes and forecast cones, earthquakes and USGS ShakeMaps, volcanoes, wildfires and NOAA HMS smoke aloft, airport METAR/TAF and US FAA delays, aviation SIGMETs, ocean waves, buoys, global harmonic tides, currents, SST, aurora, Bortle light pollution, satellites (ISS, Starlink), Moon and Sun ephemeris, and 10 m 3D terrain.
- **4 interactive 3D physical cutouts:** Earthquake Cross-Section (Slab2 subduction, Omori/b-value, nodal planes, bathymetry), Hurricane Storm Column (wind model, IR cloud tops, GLM lightning), Volcano Section (subduction slab, seismicity, 3D ash SIGMETs), and Buoy Sea-State Block (16-component synthesized swell and wind sea).
- **Publishable outputs:** Unlimited 300–600 dpi georeferenced UTM/MGRS GeoPDF topographic maps (Relief, Classic USGS, Outdoor, and Slope Angle styles, up to A0 / Arch D poster sizes, Avenza-ready) and clean, UI-free 1080p MP4 video exports and Story Tours.
- **Private & ad-free:** Third-party advertising, ad SDKs, and location-data brokering are permanently disabled on both Free and paid plans.

*EarthBrowser data is strictly informational and must not be used for operational flight planning, marine navigation, or life-safety decisions. See [Data Sources & Attribution](https://earthbrowser.com/attribution).*

## Plans & Pricing

| Plan | Price | Devices | Highlights |
| --- | --- | --- | --- |
| **Free** | $0 (permanent, no card, ad-free) | Up to 2 | All ~35 live 3D layers, all 4 interactive 3D cutouts, 3-day forecasts, 2-hour radar loop, 1 location alert, 3 watermarked 720p clips/mo, 3 Letter/A4 150 dpi topo sheets/mo |
| **EarthBrowser Monthly** | $5.99/mo (USD) | Up to 5 synced | Everything in Free, plus 10-day forecasts, 48-hour history and historical Time Windows (up to 72 h), NOAA RRFS 3 km future radar, unlimited clean 1080p MP4 exports, unlimited 300–600 dpi georeferenced UTM/MGRS topo PDFs (up to A0 / Arch D), unlimited location alerts, and specialist layers (slope shading, 250/850 hPa wind & jet stream, swell vs. wind-sea split, synoptic fronts, 500 hPa heights) |
| **EarthBrowser Yearly** | $39.99/yr (USD, save 44%) | Up to 5 synced | Identical feature set to Monthly; Web live today and carries over to native apps as they launch |

Full details: [earthbrowser.com/pricing](https://earthbrowser.com/pricing) · [Markdown spec](https://earthbrowser.com/pricing.md) · [Honest comparisons (`/vs`)](https://earthbrowser.com/vs)

## Machine, AI Agent & Embed Interfaces

- **Remote MCP Server:** `https://earthbrowser.com/mcp` — public, unauthenticated, read-only Streamable HTTP JSON-RPC 2.0 server (13 tools, 14 resources, 6 prompts) returning decoded live Earth data with interactive 3D globe handoff links.
- **Official MCP Registry:** `com.earthbrowser/earth` (`v1.2.0` · [server.json](https://earthbrowser.com/.well-known/mcp/server.json)) · [Glama Connector](https://glama.ai/mcp/connectors/com.earthbrowser/earth)
- **AI Agents & MCP Setup Guide:** [earthbrowser.com/agents](https://earthbrowser.com/agents)
- **OpenAPI 3.1 Specification:** [earthbrowser.com/openapi.json](https://earthbrowser.com/openapi.json)
- **AI Catalog Manifest:** [earthbrowser.com/.well-known/ai-catalog.json](https://earthbrowser.com/.well-known/ai-catalog.json)
- **Agent Discovery Map (`llms.txt`):** [earthbrowser.com/llms.txt](https://earthbrowser.com/llms.txt)
- **Embeddable 3D Globe Widgets:** [earthbrowser.com/widgets](https://earthbrowser.com/widgets) — free, no-API-key interactive 3D embeds for newsrooms, weather blogs, and classrooms.

## Open-Source Libraries & SDKs

- **[vp8l-ts](https://github.com/GeodataLabs/vp8l-ts)** — Zero-dependency pure-TypeScript WebP Lossless (VP8L, RFC 9649) decoder with Terrarium DEM elevation sampling ([earthbrowser.com/elevation](https://earthbrowser.com/elevation)).
- **[meeus-solar-ts](https://github.com/GeodataLabs/meeus-solar-ts)** — Zero-dependency pure-TypeScript Meeus solar ephemeris for solar position, sunrise/sunset, twilight, golden hour, and polar day/night ([earthbrowser.com/sunrise-sunset](https://earthbrowser.com/sunrise-sunset)).
- **[earthbrowser-embed](https://github.com/GeodataLabs/earthbrowser-embed)** — Zero-dependency TypeScript helper and `<earthbrowser-globe>` Web Component for embedding EarthBrowser's live interactive 3D globe ([earthbrowser.com/widgets](https://earthbrowser.com/widgets)).
- **[earthbrowser-plugin-sdk](https://github.com/GeodataLabs/earthbrowser-plugin-sdk)** — SDK for building EarthBrowser plugins.
- **[plugin-moon](https://github.com/GeodataLabs/plugin-moon)** — Lunar features and landing sites plugin for EarthBrowser.

## Official Links

- **Website:** https://earthbrowser.com/
- **GitHub:** https://github.com/GeodataLabs
- **YouTube:** https://www.youtube.com/@earthbrowser
- **X (Twitter):** https://x.com/earthbrowser
- **Bluesky:** https://bsky.app/profile/earthbrowser.com
- **Instagram:** https://www.instagram.com/earthbrowser
- **Facebook:** https://www.facebook.com/earthbrowser
- **TikTok:** https://www.tiktok.com/@earthbrowser
- **Threads:** https://www.threads.net/@earthbrowser
- **Glama MCP Connector:** https://glama.ai/mcp/connectors/com.earthbrowser/earth
- **Support & Contact:** support@earthbrowser.com · https://earthbrowser.com/contact

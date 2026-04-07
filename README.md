<div align="center">
    <strong>Merged collection of DESIGN.md files from the two related repositories on this account.</strong>
    <br />
    <br />

</div>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![DESIGN.md Count](https://img.shields.io/badge/DESIGN.md%20count-83-10b981?style=classic)

</div>
</div>

# DESIGN.md Merged Collection

Copy a `DESIGN.md` into your project, tell your AI agent "build me a page that looks like this", and get UI that matches the source design system.

This repository merges the content from:

- `SommaK/awesome-design-md`
- `SommaK/design-ai`

Merge rules used here:

- unique site folders from both repos are preserved
- `preview.html` and `preview-dark.html` files from `awesome-design-md` are kept where available
- overlapping site names were deduplicated by keeping the richer `DESIGN.md` from `design-ai` for `supabase` and `vercel`


## What is DESIGN.md?

[DESIGN.md](https://stitch.withgoogle.com/docs/design-md/overview/) is a new concept introduced by Google Stitch. A plain-text design system document that AI agents read to generate consistent UI.

It's just a markdown file. No Figma exports, no JSON schemas, no special tooling. Drop it into your project root and any AI coding agent or Google Stitch instantly understands how your UI should look. Markdown is the format LLMs read best, so there's nothing to parse or configure.

| File | Who reads it | What it defines |
|------|-------------|-----------------|
| `AGENTS.md` | Coding agents | How to build the project |
| `DESIGN.md` | Design agents | How the project should look and feel |

**This repo provides ready-to-use DESIGN.md files** extracted from real websites. 



## What's Inside Each DESIGN.md

Every file follows the [Stitch DESIGN.md format](https://stitch.withgoogle.com/docs/design-md/format/) with extended sections:

| # | Section | What it captures |
|---|---------|-----------------|
| 1 | Visual Theme & Atmosphere | Mood, density, design philosophy |
| 2 | Color Palette & Roles | Semantic name + hex + functional role |
| 3 | Typography Rules | Font families, full hierarchy table |
| 4 | Component Stylings | Buttons, cards, inputs, navigation with states |
| 5 | Layout Principles | Spacing scale, grid, whitespace philosophy |
| 6 | Depth & Elevation | Shadow system, surface hierarchy |
| 7 | Do's and Don'ts | Design guardrails and anti-patterns |
| 8 | Responsive Behavior | Breakpoints, touch targets, collapsing strategy |
| 9 | Agent Prompt Guide | Quick color reference, ready-to-use prompts |

Each site includes:

| File | Purpose |
|------|---------|
| `DESIGN.md` | The design system (what agents read) |
| `preview.html` | Visual catalog showing color swatches, type scale, buttons, cards |
| `preview-dark.html` | Same catalog with dark surfaces |

### How to Use


1. Copy a site's `DESIGN.md` into your project root
2. Tell your AI agent to use it.


## Request a DESIGN.md

Open a GitHub issue in this repository to request a new `DESIGN.md`.


## Collection

### AI & Machine Learning

- [**Claude**](design-md/claude/) - Anthropic's AI assistant. Warm terracotta accent, clean editorial layout
- [**Cohere**](design-md/cohere/) - Enterprise AI platform. Vibrant gradients, data-rich dashboard aesthetic
- [**ElevenLabs**](design-md/elevenlabs/) - AI voice platform. Dark cinematic UI, audio-waveform aesthetics
- [**Minimax**](design-md/minimax/) - AI model provider. Bold dark interface with neon accents
- [**Mistral AI**](design-md/mistral.ai/) - Open-weight LLM provider. French-engineered minimalism, purple-toned
- [**Ollama**](design-md/ollama/) - Run LLMs locally. Terminal-first, monochrome simplicity
- [**OpenCode AI**](design-md/opencode.ai/) - AI coding platform. Developer-centric dark theme
- [**Replicate**](design-md/replicate/) - Run ML models via API. Clean white canvas, code-forward
- [**RunwayML**](design-md/runwayml/) - AI video generation. Cinematic dark UI, media-rich layout
- [**Together AI**](design-md/together.ai/) - Open-source AI infrastructure. Technical, blueprint-style design
- [**VoltAgent**](design-md/voltagent/) - AI agent framework. Void-black canvas, emerald accent, terminal-native
- [**xAI**](design-md/x.ai/) - Elon Musk's AI lab. Stark monochrome, futuristic minimalism

### Developer Tools & Platforms

- [**Cursor**](design-md/cursor/) - AI-first code editor. Sleek dark interface, gradient accents
- [**Expo**](design-md/expo/) - React Native platform. Dark theme, tight letter-spacing, code-centric
- [**Linear**](design-md/linear.app/) - Project management for engineers. Ultra-minimal, precise, purple accent
- [**Lovable**](design-md/lovable/) - AI full-stack builder. Playful gradients, friendly dev aesthetic
- [**Mintlify**](design-md/mintlify/) - Documentation platform. Clean, green-accented, reading-optimized
- [**PostHog**](design-md/posthog/) - Product analytics. Playful hedgehog branding, developer-friendly dark UI
- [**Raycast**](design-md/raycast/) - Productivity launcher. Sleek dark chrome, vibrant gradient accents
- [**Resend**](design-md/resend/) - Email API for developers. Minimal dark theme, monospace accents
- [**Sentry**](design-md/sentry/) - Error monitoring. Dark dashboard, data-dense, pink-purple accent
- [**Supabase**](design-md/supabase/) - Open-source Firebase alternative. Dark emerald theme, code-first
- [**Superhuman**](design-md/superhuman/) - Fast email client. Premium dark UI, keyboard-first, purple glow
- [**Vercel**](design-md/vercel/) - Frontend deployment platform. Black and white precision, Geist font
- [**Warp**](design-md/warp/) - Modern terminal. Dark IDE-like interface, block-based command UI
- [**Zapier**](design-md/zapier/) - Automation platform. Warm orange, friendly illustration-driven

### Infrastructure & Cloud

- [**ClickHouse**](design-md/clickhouse/) - Fast analytics database. Yellow-accented, technical documentation style
- [**Composio**](design-md/composio/) - Tool integration platform. Modern dark with colorful integration icons
- [**HashiCorp**](design-md/hashicorp/) - Infrastructure automation. Enterprise-clean, black and white
- [**MongoDB**](design-md/mongodb/) - Document database. Green leaf branding, developer documentation focus
- [**Sanity**](design-md/sanity/) - Headless CMS. Red accent, content-first editorial layout
- [**Stripe**](design-md/stripe/) - Payment infrastructure. Signature purple gradients, weight-300 elegance

### Design & Productivity

- [**Airtable**](design-md/airtable/) - Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic
- [**Cal.com**](design-md/cal/) - Open-source scheduling. Clean neutral UI, developer-oriented simplicity
- [**Clay**](design-md/clay/) - Creative agency. Organic shapes, soft gradients, art-directed layout
- [**Figma**](design-md/figma/) - Collaborative design tool. Vibrant multi-color, playful yet professional
- [**Framer**](design-md/framer/) - Website builder. Bold black and blue, motion-first, design-forward
- [**Intercom**](design-md/intercom/) - Customer messaging. Friendly blue palette, conversational UI patterns
- [**Miro**](design-md/miro/) - Visual collaboration. Bright yellow accent, infinite canvas aesthetic
- [**Notion**](design-md/notion/) - All-in-one workspace. Warm minimalism, serif headings, soft surfaces
- [**Pinterest**](design-md/pinterest/) - Visual discovery platform. Red accent, masonry grid, image-first
- [**Webflow**](design-md/webflow/) - Visual web builder. Blue-accented, polished marketing site aesthetic

### Fintech & Crypto

- [**Coinbase**](design-md/coinbase/) - Crypto exchange. Clean blue identity, trust-focused, institutional feel
- [**Kraken**](design-md/kraken/) - Crypto trading platform. Purple-accented dark UI, data-dense dashboards
- [**Revolut**](design-md/revolut/) - Digital banking. Sleek dark interface, gradient cards, fintech precision
- [**Wise**](design-md/wise/) - International money transfer. Bright green accent, friendly and clear

### Enterprise & Consumer

- [**Airbnb**](design-md/airbnb/) - Travel marketplace. Warm coral accent, photography-driven, rounded UI
- [**Apple**](design-md/apple/) - Consumer electronics. Premium white space, SF Pro, cinematic imagery
- [**IBM**](design-md/ibm/) - Enterprise technology. Carbon design system, structured blue palette
- [**NVIDIA**](design-md/nvidia/) - GPU computing. Green-black energy, technical power aesthetic
- [**SpaceX**](design-md/spacex/) - Space technology. Stark black and white, full-bleed imagery, futuristic
- [**Spotify**](design-md/spotify/) - Music streaming. Vibrant green on dark, bold type, album-art-driven
- [**Uber**](design-md/uber/) - Mobility platform. Bold black and white, tight type, urban energy

### Car Brands

- [**BMW**](design-md/bmw/) - Luxury automotive. Dark premium surfaces, precise German engineering aesthetic
- [**Ferrari**](design-md/ferrari/) - Luxury automotive. Chiaroscuro black-white editorial, Ferrari Red with extreme sparseness
- [**Lamborghini**](design-md/lamborghini/) - Luxury automotive. True black cathedral, gold accent, LamboType custom Neo-Grotesk
- [**Renault**](design-md/renault/) - French automotive. Vivid aurora gradients, NouvelR proprietary typeface, zero-radius buttons
- [**Tesla**](design-md/tesla/) - Electric vehicles. Radical subtraction, cinematic full-viewport photography, Universal Sans

## Added From design-ai

These site folders were added from `SommaK/design-ai` because they were not already present in `awesome-design-md`:

- [**Amazon**](design-md/amazon/)
- [**Anthropic**](design-md/anthropic/)
- [**Booking**](design-md/booking/)
- [**Discord**](design-md/discord/)
- [**DoorDash**](design-md/doordash/)
- [**eBay**](design-md/ebay/)
- [**Epic Games**](design-md/epicgames/)
- [**Etsy**](design-md/etsy/)
- [**GitHub**](design-md/github/)
- [**LinkedIn**](design-md/linkedin/)
- [**Mastodon**](design-md/mastodon/)
- [**OpenAI**](design-md/openai/)
- [**PlayStation**](design-md/playstation/)
- [**Reddit**](design-md/reddit/)
- [**Shopify**](design-md/shopify/)
- [**Snapchat**](design-md/snapchat/)
- [**Starbucks**](design-md/starbucks/)
- [**Steam**](design-md/steam/)
- [**Target**](design-md/target/)
- [**Threads**](design-md/threads/)
- [**TikTok**](design-md/tiktok/)
- [**Twitch**](design-md/twitch/)
- [**Walmart**](design-md/walmart/)
- [**X**](design-md/x/)
- [**Xbox**](design-md/xbox/)


## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- **Improve existing files**: Fix wrong colors, missing tokens, weak descriptions
- **Report issues**: Let us know if something looks off

Open an issue first if you want to discuss additions or structural changes before sending a PR.


## License

MIT License - see [LICENSE](LICENSE)

This repository is a curated collection of design system documents extracted from public websites. All DESIGN.md files are provided "as is" without warranty. The extracted design tokens represent publicly visible CSS values. We do not claim ownership of any site's visual identity. These documents exist to help AI agents generate consistent UI.

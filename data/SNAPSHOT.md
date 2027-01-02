# Model data snapshot

Written by `fetch.py` on 2027-01-02. Do not edit by hand. Newest LMArena score: 2026-12-29. Newest Epoch result: 2026-12-29.

How to read it:
- LMArena scores are human preference (Elo). They do not measure correctness.
- Epoch scores are correctness on benchmarks (%). ECI is Epoch's own index that combines many of them.
- Price = median listed price on models.dev, 3 input tokens per output token, per token only. Reasoning modes (High, Max) use more tokens, so real costs can be higher.
- Each model appears once, with its best variant. A model released in the last days can be missing from LMArena for a while, and the LMArena website marks very new models as 'Preliminary' (few votes), a flag this data lacks.
- Not covered: agentic coding, speed, latency, long-context accuracy, image and video generation prices.

## Strongest models overall: Epoch Capabilities Index (ECI), top 15

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-Ada | 177.7 ECI +/-5.0 | OpenAI | n/a | Epoch: Limited access |
| 2 | Claude Opus 5.6 | 176.5 ECI +/-5.0 | Anthropic | 8.00 |  |
| 3 | GPT-6.3 Astra | 174.5 ECI +/-4.1 | OpenAI | 16.00 |  |
| 4 | Claude Fable 5.2 | 172.6 ECI +/-3.6 | Anthropic | 16.00 |  |
| 5 | GPT-6.2 Astra | 171.5 ECI +/-3.5 | OpenAI | 16.00 |  |
| 6 | Gemini 4 Neon | 171.2 ECI +/-3.4 | Google DeepMind | 6.00 |  |
| 7 | Gemini 4 Carbon | 169.8 ECI +/-3.3 | Google DeepMind | 8.00 |  |
| 8 | GPT-6 Astra | 169.7 ECI +/-3.2 | OpenAI | 20.00 |  |
| 9 | Claude Sonnet 5.6 | 169.7 ECI +/-3.6 | Anthropic | 4.00 |  |
| 10 | GPT-6.2 Sol | 169.6 ECI +/-3.4 | OpenAI | 4.00 |  |
| 11 | Claude Opus 5.5 | 168.6 ECI +/-3.1 | Anthropic | 8.00 |  |
| 12 | GPT-6.1 Sol | 168.3 ECI +/-3.0 | OpenAI | 4.00 |  |
| 13 | GPT-6.1 Terra | 167.6 ECI +/-3.0 | OpenAI | 2.00 |  |
| 14 | Gemini Helium | 167.0 ECI +/-3.2 | Google DeepMind | 3.00 |  |
| 15 | Gemini 4 Argon | 166.6 ECI +/-2.9 | Google DeepMind | 8.00 |  |

## Newest models (released in the last 60 days, date from models.dev)

30 models qualify, the 20 newest are shown.

| Released | Model | Lab | Price $/M | On LMArena | In ECI | Note |
|---|---|---|---|---|---|---|
| 2026-12-24 | Hy4.1 Flash (High) | Tencent | 0.12 | yes | no |  |
| 2026-12-22 | Kimi K3.2 Flash (Max) | Moonshot | 0.52 | yes | no |  |
| 2026-12-21 | Claude Sonnet 5.6 | Anthropic | 4.00 | yes | yes |  |
| 2026-12-21 | Claude Opus 5.6 | Anthropic | 8.00 | yes | yes |  |
| 2026-12-18 | Muse Glimmer 1.5 | Meta AI | 0.52 | yes | yes |  |
| 2026-12-18 | Gemini Helium | Google DeepMind | 3.00 | yes | yes |  |
| 2026-12-17 | Mistral 5 Nano (max) | Mistral AI | 0.15 | yes | no |  |
| 2026-12-17 | Mistral 5 Flash (max) | Mistral AI | 0.31 | yes | no |  |
| 2026-12-14 | DeepSeek V4.1 Flash 1214 | DeepSeek | 0.30 | no | yes |  |
| 2026-12-11 | GPT-6.3 Astra | OpenAI | 16.00 | yes | yes |  |
| 2026-12-08 | Muse Ember 1.1 | Meta AI | 0.14 | yes | yes |  |
| 2026-12-04 | Qwen4-35B-A3B | Alibaba | 0.14 | yes | yes |  |
| 2026-12-03 | MiniMax-M4 | MiniMax | 1.38 | yes | no |  |
| 2026-12-01 | Ergo | Amazon | 1.50 | yes | no |  |
| 2026-12-01 | Amazon Ergo | Amazon | 1.51 | no | yes |  |
| 2026-11-23 | GLM-5.4 | Z.ai (Zhipu AI) | 2.15 | yes | yes |  |
| 2026-11-20 | Inkling 2 Mini | Thinking Machines | 0.13 | yes | yes |  |
| 2026-11-18 | Gemini 4 Neon | Google DeepMind | 6.00 | yes | yes |  |
| 2026-11-17 | GPT-6.2 Sol | OpenAI | 4.00 | yes | yes |  |
| 2026-11-17 | GPT-6.2 Astra | OpenAI | 16.00 | yes | yes |  |

## Best model of each lab (by ECI, top 12 labs)

| Lab | Model | ECI | Price $/M |
|---|---|---|---|
| OpenAI | GPT-Ada | 177.7 ECI +/-5.0 | n/a |
| Anthropic | Claude Opus 5.6 | 176.5 ECI +/-5.0 | 8.00 |
| Google DeepMind | Gemini 4 Neon | 171.2 ECI +/-3.4 | 6.00 |
| Meta AI | Muse Wonder | 161.7 ECI +/-2.4 | 8.00 |
| Moonshot | Kimi K3.1 Pro | 161.2 ECI +/-2.3 | 4.00 |
| Tencent | Tencent Hy4 | 160.4 ECI +/-2.4 | n/a |
| DeepSeek | DeepSeek V4.1 Flash 1214 | 160.3 ECI +/-3.0 | 0.30 |
| Mistral AI | Mistral 5 Flash Preview | 160.1 ECI +/-2.5 | n/a |
| Alibaba | Qwen4-Max | 159.6 ECI +/-2.3 | 2.25 |
| Thinking Machines | Inkling 2 Small | 158.3 ECI +/-2.6 | 0.47 |
| Xiaomi Corp | MiMo-V2.6 Pro | 158.2 ECI +/-3.0 | 0.54 |
| xAI | Grok 4.6 | 157.8 ECI +/-2.0 | 3.00 |

## Key benchmarks, top 5 each

### Writing and chat (human preference): `text_style_control/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1551 Elo +/-10 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Carbon (High) | 1531 Elo +/-6 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Argon (High) | 1523 Elo +/-5 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1519 Elo +/-6 | Google DeepMind | 6.00 |  |
| 5 | Muse Wonder (Max) | 1514 Elo +/-5 | Meta AI | 8.00 |  |

### Coding (human preference): `text_style_control/coding`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1584 Elo +/-22 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Carbon (High) | 1559 Elo +/-12 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Argon (High) | 1558 Elo +/-8 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1552 Elo +/-11 | Google DeepMind | 6.00 |  |
| 5 | Muse Wonder (Max) | 1552 Elo +/-9 | Meta AI | 8.00 |  |

### Hard prompts (human preference): `text_style_control/hard_prompts`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1571 Elo +/-12 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Carbon (High) | 1556 Elo +/-7 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Argon (High) | 1549 Elo +/-5 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1543 Elo +/-7 | Google DeepMind | 6.00 |  |
| 5 | Muse Wonder (Max) | 1534 Elo +/-6 | Meta AI | 8.00 |  |

### Following instructions (human preference): `text_style_control/instruction_following`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Gemini 4 Carbon (High) | 1539 Elo +/-9 | Google DeepMind | 8.00 |  |
| 2 | GPT-6.3 Astra (Max) | 1534 Elo +/-16 | OpenAI | 16.00 |  |
| 3 | Gemini 4 Argon (High) | 1530 Elo +/-7 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1521 Elo +/-9 | Google DeepMind | 6.00 |  |
| 5 | Claude Opus 5.5 (High) | 1511 Elo +/-8 | Anthropic | 8.00 |  |

### Web UI (human preference): `webdev/webdev-react`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1969 Elo +/-21 | OpenAI | 16.00 |  |
| 2 | Claude Opus 5.6 (Max) | 1966 Elo +/-25 | Anthropic | 8.00 |  |
| 3 | Claude Fable 5.2 (xHigh) | 1876 Elo +/-15 | Anthropic | 16.00 |  |
| 4 | Claude Opus 5.5 (Max) | 1874 Elo +/-11 | Anthropic | 8.00 |  |
| 5 | Claude Sonnet 5.5 (xHigh) | 1819 Elo +/-10 | Anthropic | 4.00 |  |

### Reading images (human preference): `vision_style_control/ocr`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1382 Elo +/-26 | OpenAI | 16.00 |  |
| 2 | Claude Fable 5 (High) | 1326 Elo +/-7 | Anthropic | 20.00 |  |
| 3 | Muse Wonder (Max) | 1319 Elo +/-9 | Meta AI | 8.00 |  |
| 4 | Claude Fable 5.2 (Max) | 1317 Elo +/-12 | Anthropic | 16.00 |  |
| 5 | Gemini 3.8 Flash (High) | 1315 Elo +/-7 | Google DeepMind | 2.10 |  |

### Web search answers (human preference): `search/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Amazon-Web-Search-Agent | 1266 Elo +/-15 | Amazon | n/a |  |
| 2 | Qwen3.8-Max | 1261 Elo +/-11 | Alibaba | 3.00 |  |
| 3 | GPT-5.6 Sol (xHigh) | 1256 Elo +/-6 | OpenAI | 11.25 |  |
| 4 | Claude Opus 4.6 (Search) | 1252 Elo +/-5 | Anthropic | 10.00 |  |
| 5 | GPT-5.5 (Search) | 1246 Elo +/-5 | OpenAI | 11.25 |  |

### Document questions (human preference): `document/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1578 Elo +/-28 | OpenAI | 16.00 |  |
| 2 | Claude Fable 5.1 (Max) | 1513 Elo +/-15 | Anthropic | 20.00 |  |
| 3 | Claude Opus 5 (High) | 1509 Elo +/-6 | Anthropic | 10.00 |  |
| 4 | Claude Opus 4.6 (High) | 1507 Elo +/-7 | Anthropic | 10.00 |  |
| 5 | Claude Fable 5 (High) | 1496 Elo +/-7 | Anthropic | 20.00 |  |

### Science questions (correctness): `gpqa_diamond`

Near the ceiling: the top models are hard to tell apart on this benchmark.

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.2 Astra (max) | 96.8% +/-2.4 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Hydrogen (xhigh) | 96.8% +/-2.3 | Google DeepMind | 3.00 |  |
| 3 | Gemini 4 Carbon (high) | 96.5% +/-2.4 | Google DeepMind | 8.00 |  |
| 4 | GPT-6.3 Astra (max) | 96.5% +/-2.4 | OpenAI | 16.00 |  |
| 5 | Gemini 4 Argon (high) | 96.4% +/-2.3 | Google DeepMind | 8.00 |  |

### Maths (correctness): `frontiermath_tiers_1_3_v2`

Near the ceiling: the top models are hard to tell apart on this benchmark.

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 (max) | 95.1% +/-2.5 | Anthropic | 16.00 |  |
| 2 | GPT-6.3 Astra (max) | 94.4% +/-2.7 | OpenAI | 16.00 |  |
| 3 | GPT-Ada (max) | 94.4% +/-2.7 | OpenAI | n/a | Epoch: Limited access |
| 4 | GPT-6 Astra (max) | 93.7% +/-2.8 | OpenAI | 20.00 |  |
| 5 | GPT-6.1 Sol (max) | 93.7% +/-2.8 | OpenAI | 4.00 |  |

### Competition maths (correctness): `otis_mock_aime_2024_2025`

Near the ceiling: the top models are hard to tell apart on this benchmark.

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5.1 (max) | 100.0% | Anthropic | 20.00 |  |
| 2 | Claude Fable 5 (high) | 100.0% | Anthropic | 20.00 |  |
| 3 | Claude Opus 5.5 (max) | 100.0% | Anthropic | 8.00 |  |
| 4 | Claude Opus 5.6 (max) | 100.0% | Anthropic | 8.00 |  |
| 5 | Claude Sonnet 5.5 (max) | 100.0% | Anthropic | 4.00 |  |

### Factual accuracy (correctness): `simpleqa_verified`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 (max) | 94.0% +/-1.5 | Anthropic | 16.00 |  |
| 2 | Claude Opus 5.6 (max) | 89.1% +/-1.9 | Anthropic | 8.00 |  |
| 3 | GPT-Ada (max) | 78.9% +/-2.5 | OpenAI | n/a | Epoch: Limited access |
| 4 | GPT-6.2 Astra (max) | 78.5% +/-2.5 | OpenAI | 16.00 |  |
| 5 | Gemini 4 Carbon (high) | 77.7% +/-2.6 | Google DeepMind | 8.00 |  |

## All benchmarks (ask `python recommend.py <name> --top 20` for any of them)

- **arena:** document/overall, search/overall, text_style_control/chinese, text_style_control/coding, text_style_control/creative_writing, text_style_control/english, text_style_control/exclude_ties, text_style_control/expert, text_style_control/french, text_style_control/german, text_style_control/hard_prompts, text_style_control/hard_prompts_english, text_style_control/industry_business_and_management_and_financial_operations, text_style_control/industry_entertainment_and_sports_and_media, text_style_control/industry_legal_and_government, text_style_control/industry_life_and_physical_and_social_science, text_style_control/industry_mathematical, text_style_control/industry_medicine_and_healthcare, text_style_control/industry_software_and_it_services, text_style_control/industry_writing_and_literature_and_language, text_style_control/instruction_following, text_style_control/japanese, text_style_control/korean, text_style_control/longer_query, text_style_control/math, text_style_control/multi_turn, text_style_control/non_english, text_style_control/overall, text_style_control/polish, text_style_control/russian, text_style_control/spanish, vision_style_control/captioning, vision_style_control/chinese, vision_style_control/creative_writing_vision, vision_style_control/diagram, vision_style_control/english, vision_style_control/entity_recognition, vision_style_control/homework, vision_style_control/humor, vision_style_control/ocr, vision_style_control/overall, webdev/image_to_webdev, webdev/overall, webdev/webdev, webdev/webdev-html, webdev/webdev-react
- **epoch:** chess_puzzles, ebr_bench, eci, frontiermath_tier_4_v2, frontiermath_tiers_1_3_v2, furniture_assembly, gpqa_diamond, mirrorcode, mystery_game_puzzles, otis_mock_aime_2024_2025, simpleqa_verified, spireclimb

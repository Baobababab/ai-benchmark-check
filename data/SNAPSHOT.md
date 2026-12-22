# Model data snapshot

Written by `fetch.py` on 2026-12-22. Do not edit by hand. Newest LMArena score: 2026-12-21. Newest Epoch result: 2026-12-21.

How to read it:
- LMArena scores are human preference (Elo). They do not measure correctness.
- Epoch scores are correctness on benchmarks (%). ECI is Epoch's own index that combines many of them.
- Price = median listed price on models.dev, 3 input tokens per output token, per token only. Reasoning modes (High, Max) use more tokens, so real costs can be higher.
- Each model appears once, with its best variant. A model released in the last days can be missing from LMArena for a while, and the LMArena website marks very new models as 'Preliminary' (few votes), a flag this data lacks.
- Not covered: agentic coding, speed, latency, long-context accuracy, image and video generation prices.

## Strongest models overall: Epoch Capabilities Index (ECI), top 15

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-Ada | 177.4 ECI +/-5.0 | OpenAI | n/a | Epoch: Limited access |
| 2 | GPT-6.3 Astra | 174.8 ECI +/-4.3 | OpenAI | 16.00 |  |
| 3 | Claude Fable 5.2 | 172.1 ECI +/-3.5 | Anthropic | 16.00 |  |
| 4 | GPT-6.2 Astra | 171.1 ECI +/-3.5 | OpenAI | 16.00 |  |
| 5 | Gemini 4 Neon | 170.9 ECI +/-3.3 | Google DeepMind | 6.00 |  |
| 6 | Gemini 4 Carbon | 169.6 ECI +/-3.2 | Google DeepMind | 8.00 |  |
| 7 | GPT-6 Astra | 169.4 ECI +/-3.1 | OpenAI | 20.00 |  |
| 8 | GPT-6.2 Sol | 169.4 ECI +/-3.2 | OpenAI | 4.00 |  |
| 9 | Claude Opus 5.5 | 168.3 ECI +/-3.0 | Anthropic | 8.00 |  |
| 10 | GPT-6.1 Sol | 168.0 ECI +/-3.0 | OpenAI | 4.00 |  |
| 11 | GPT-6.1 Terra | 167.5 ECI +/-3.0 | OpenAI | 2.00 |  |
| 12 | Gemini 4 Argon | 166.5 ECI +/-2.8 | Google DeepMind | 8.00 |  |
| 13 | Claude Fable 5.1 | 166.2 ECI +/-2.8 | Anthropic | 20.00 |  |
| 14 | Claude Sonnet 5.5 | 165.9 ECI +/-2.7 | Anthropic | 4.00 |  |
| 15 | Gemini 4 Hydrogen | 165.6 ECI +/-2.7 | Google DeepMind | 3.00 |  |

## Newest models (released in the last 60 days, date from models.dev)

27 models qualify, the 20 newest are shown.

| Released | Model | Lab | Price $/M | On LMArena | In ECI | Note |
|---|---|---|---|---|---|---|
| 2026-12-18 | Muse Glimmer 1.5 | Meta AI | 0.52 | no | yes |  |
| 2026-12-18 | Gemini Helium (xHigh) | Google DeepMind | 3.00 | yes | no |  |
| 2026-12-17 | Mistral 5 Nano (max) | Mistral AI | 0.15 | yes | no |  |
| 2026-12-17 | Mistral 5 Flash (max) | Mistral AI | 0.31 | yes | no |  |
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
| 2026-11-16 | Qwen4-Max | Alibaba | 2.25 | yes | yes |  |
| 2026-11-16 | Hy4 Flash | Tencent | 0.12 | yes | no |  |
| 2026-11-12 | Gemini 4 Hydrogen | Google DeepMind | 3.00 | yes | yes |  |
| 2026-11-10 | Gemini 4 Carbon | Google DeepMind | 8.00 | yes | yes |  |
| 2026-11-10 | Ernie 5.5 Flash Preview | Baidu | 0.49 | yes | no |  |

## Best model of each lab (by ECI, top 12 labs)

| Lab | Model | ECI | Price $/M |
|---|---|---|---|
| OpenAI | GPT-Ada | 177.4 ECI +/-5.0 | n/a |
| Anthropic | Claude Fable 5.2 | 172.1 ECI +/-3.5 | 16.00 |
| Google DeepMind | Gemini 4 Neon | 170.9 ECI +/-3.3 | 6.00 |
| Meta AI | Muse Wonder | 161.7 ECI +/-2.3 | 8.00 |
| Moonshot | Kimi K3.1 Pro | 161.1 ECI +/-2.3 | 4.00 |
| Tencent | Tencent Hy4 | 160.3 ECI +/-2.4 | n/a |
| Mistral AI | Mistral 5 Flash Preview | 160.2 ECI +/-2.6 | n/a |
| Alibaba | Qwen4-Max | 159.6 ECI +/-2.3 | 2.25 |
| DeepSeek | DeepSeek V4.1 Flash 1017 | 158.8 ECI +/-2.2 | 0.47 |
| Thinking Machines | Inkling 2 Small | 158.4 ECI +/-2.6 | 0.47 |
| xAI | Grok 4.6 | 157.6 ECI +/-2.0 | 3.00 |
| Z.ai (Zhipu AI) | GLM-5.4 | 157.5 ECI +/-2.2 | 2.15 |

## Key benchmarks, top 5 each

### Writing and chat (human preference): `text_style_control/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1552 Elo +/-10 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Carbon (High) | 1528 Elo +/-6 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Argon (High) | 1523 Elo +/-5 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1514 Elo +/-6 | Google DeepMind | 6.00 |  |
| 5 | Muse Wonder (Max) | 1514 Elo +/-5 | Meta AI | 8.00 |  |

### Coding (human preference): `text_style_control/coding`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1582 Elo +/-22 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Argon (High) | 1558 Elo +/-8 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Carbon (High) | 1557 Elo +/-12 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1553 Elo +/-12 | Google DeepMind | 6.00 |  |
| 5 | Claude Opus 4.7 (High) | 1551 Elo +/-6 | Anthropic | 10.00 |  |

### Hard prompts (human preference): `text_style_control/hard_prompts`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1571 Elo +/-13 | OpenAI | 16.00 |  |
| 2 | Gemini 4 Carbon (High) | 1554 Elo +/-8 | Google DeepMind | 8.00 |  |
| 3 | Gemini 4 Argon (High) | 1548 Elo +/-5 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1541 Elo +/-7 | Google DeepMind | 6.00 |  |
| 5 | Muse Wonder (Max) | 1533 Elo +/-6 | Meta AI | 8.00 |  |

### Following instructions (human preference): `text_style_control/instruction_following`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Gemini 4 Carbon (High) | 1537 Elo +/-10 | Google DeepMind | 8.00 |  |
| 2 | GPT-6.3 Astra (Max) | 1532 Elo +/-17 | OpenAI | 16.00 |  |
| 3 | Gemini 4 Argon (High) | 1529 Elo +/-7 | Google DeepMind | 8.00 |  |
| 4 | Gemini 4 Neon (xHigh) | 1517 Elo +/-9 | Google DeepMind | 6.00 |  |
| 5 | Claude Opus 5.5 (High) | 1512 Elo +/-8 | Anthropic | 8.00 |  |

### Web UI (human preference): `webdev/webdev-react`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | 1975 Elo +/-22 | OpenAI | 16.00 |  |
| 2 | Claude Fable 5.2 (xHigh) | 1878 Elo +/-16 | Anthropic | 16.00 |  |
| 3 | Claude Opus 5.5 (Max) | 1872 Elo +/-12 | Anthropic | 8.00 |  |
| 4 | Claude Sonnet 5.5 (xHigh) | 1822 Elo +/-10 | Anthropic | 4.00 |  |
| 5 | Kimi K3.2 Flash (Max) | 1816 Elo +/-23 | Moonshot | n/a |  |

### Reading images (human preference): `vision_style_control/ocr`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5 (High) | 1327 Elo +/-7 | Anthropic | 20.00 |  |
| 2 | Gemini 3.8 Flash (High) | 1314 Elo +/-7 | Google DeepMind | 1.50 |  |
| 3 | Claude Opus 4.7 | 1313 Elo +/-6 | Anthropic | 10.00 |  |
| 4 | Claude Opus 4.6 (High) | 1313 Elo +/-7 | Anthropic | 10.00 |  |
| 5 | Qwen3.8-Max | 1312 Elo +/-7 | Alibaba | 3.00 |  |

### Web search answers (human preference): `search/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Amazon-Web-Search-Agent | 1266 Elo +/-15 | Amazon | n/a |  |
| 2 | Qwen3.8-Max | 1261 Elo +/-11 | Alibaba | 3.00 |  |
| 3 | GPT-5.6 Sol (xHigh) | 1256 Elo +/-6 | OpenAI | 9.56 |  |
| 4 | Claude Opus 4.6 (Search) | 1252 Elo +/-5 | Anthropic | 10.00 |  |
| 5 | GPT-5.5 (Search) | 1246 Elo +/-5 | OpenAI | 11.25 |  |

### Document questions (human preference): `document/overall`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5.1 (Max) | 1513 Elo +/-15 | Anthropic | 20.00 |  |
| 2 | Claude Opus 5 (High) | 1509 Elo +/-6 | Anthropic | 10.00 |  |
| 3 | Claude Opus 4.6 (High) | 1507 Elo +/-6 | Anthropic | 10.00 |  |
| 4 | Claude Fable 5 (High) | 1496 Elo +/-7 | Anthropic | 20.00 |  |
| 5 | Claude Opus 4.7 (High) | 1495 Elo +/-7 | Anthropic | 10.00 |  |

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
| 4 | claude-opus-5-6_max | 100.0% | Anthropic | 8.00 |  |
| 5 | Claude Sonnet 5.5 (max) | 100.0% | Anthropic | 4.00 |  |

### Factual accuracy (correctness): `simpleqa_verified`

| # | Model | Score | Lab | Price $/M | Note |
|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 (max) | 94.0% +/-1.5 | Anthropic | 16.00 |  |
| 2 | claude-opus-5-6_max | 89.1% +/-1.9 | Anthropic | 8.00 |  |
| 3 | GPT-Ada (max) | 78.9% +/-2.5 | OpenAI | n/a | Epoch: Limited access |
| 4 | GPT-6.2 Astra (max) | 78.5% +/-2.5 | OpenAI | 16.00 |  |
| 5 | Gemini 4 Carbon (high) | 77.7% +/-2.6 | Google DeepMind | 8.00 |  |

## All benchmarks (ask `python recommend.py <name> --top 20` for any of them)

- **arena:** document/overall, search/overall, text_style_control/chinese, text_style_control/coding, text_style_control/creative_writing, text_style_control/english, text_style_control/exclude_ties, text_style_control/expert, text_style_control/french, text_style_control/german, text_style_control/hard_prompts, text_style_control/hard_prompts_english, text_style_control/industry_business_and_management_and_financial_operations, text_style_control/industry_entertainment_and_sports_and_media, text_style_control/industry_legal_and_government, text_style_control/industry_life_and_physical_and_social_science, text_style_control/industry_mathematical, text_style_control/industry_medicine_and_healthcare, text_style_control/industry_software_and_it_services, text_style_control/industry_writing_and_literature_and_language, text_style_control/instruction_following, text_style_control/japanese, text_style_control/korean, text_style_control/longer_query, text_style_control/math, text_style_control/multi_turn, text_style_control/non_english, text_style_control/overall, text_style_control/polish, text_style_control/russian, text_style_control/spanish, vision_style_control/captioning, vision_style_control/chinese, vision_style_control/creative_writing_vision, vision_style_control/diagram, vision_style_control/english, vision_style_control/entity_recognition, vision_style_control/homework, vision_style_control/humor, vision_style_control/ocr, vision_style_control/overall, webdev/image_to_webdev, webdev/overall, webdev/webdev, webdev/webdev-html, webdev/webdev-react
- **epoch:** chess_puzzles, ebr_bench, eci, frontiermath_tier_4_v2, frontiermath_tiers_1_3_v2, furniture_assembly, gpqa_diamond, mirrorcode, mystery_game_puzzles, otis_mock_aime_2024_2025, simpleqa_verified, spireclimb

# Robot-Failure-Detector

Prototype for testing whether a vision-language model can monitor short robot
manipulation clips and decide whether an atomic operation is on track,
successful, risky, or failed.

## Data

The current `data/` directory contains episode zip files. Each zip includes:

- `episode.mcap`
- `frames/manifest.json`
- `frames/head_right/*.jpg`
- `frames/left_wrist_left/*.jpg`
- `frames/right_wrist_right/*.jpg`

Each current episode has 3 camera lanes and 8 sampled frames per lane.

Supported operation folders can use either codes, English names, or local
aliases. Examples: `A_001`, `Pick`, and `pickup` are all normalized to `pick`.

| Code | Operation | Chinese |
| --- | --- | --- |
| `A_001` | `pick` | 拿起 |
| `A_002` | `place` | 放下 |
| `A_003` | `carry` | 搬运 |
| `A_004` | `pull` | 拉 |
| `A_005` | `push` | 推 |
| `A_006` | `hang` | 挂 |
| `A_007` | `pour` | 倒液体 |
| `A_008` | `press_button` | 按按钮 |
| `A_009` | `wipe` | 擦拭 |
| `A_010` | `insert` | 插入 |
| `A_011` | `rotate` | 旋转 |
| `A_012` | `scoop` | 舀 |
| `A_013` | `stir` | 搅拌 |
| `A_014` | `cut` | 切 |
| `A_015` | `turn` | 翻转 |
| `A_016` | `swipe` | 刷卡 |
| `A_017` | `stamp` | 盖章 |
| `A_018` | `sweep` | 清扫 |

Inspect the dataset:

```powershell
python scripts/inspect_dataset.py --data-dir data
```

Generate a contact sheet for visual inspection:

```powershell
python scripts/inspect_dataset.py --contact-sheet --zip data/18715953aecf4ce50e14b44bd7f913a5.zip --output artifacts/sample_contact_sheet.jpg
```

## Detector Prompt

The first prompt and output contract live in:

```text
prompts/atomic_pick_detector.md
```

The detector returns one JSON object with:

- `status`: `needs_more_observation`, `in_progress`, `at_risk`, `failed`, or `succeeded`
- `success_probability`
- `failure_probability`
- `progress`
- `should_intervene`
- `intervention_level`
- visual `evidence`
- `risk_factors`
- `next_check`
- `confidence`

## OpenRouter Test

Set your key outside the repo:

```powershell
$env:OPENROUTER_API_KEY="sk-or-..."
```

Or paste it into local `local_config.py`:

```python
OPENROUTER_API_KEY = "sk-or-..."
```

The scripts also read `OPENROUTER_API_KEY=...` from a local `.env` file, which is
ignored by git.

Dry run the payload without sending:

```powershell
python scripts/run_openrouter_detection.py --zip data/18715953aecf4ce50e14b44bd7f913a5.zip --strategy timeline_sheet --current-index 7 --dry-run
```

Call OpenRouter:

```powershell
python scripts/run_openrouter_detection.py --zip data/18715953aecf4ce50e14b44bd7f913a5.zip --strategy timeline_sheet --current-index 7 --output artifacts/result.json
```

Run a per-frame/model sweep:

```powershell
python scripts/run_openrouter_sweep.py --data-dir data --models qwen/qwen3-vl-32b-instruct --indices all --strategies current,start_current,timeline_sheet --output-dir artifacts/qwen_all_ops
```

The sweep prints a progress bar with elapsed time, ETA, and per-request latency.

If a model does not support strict JSON schema output, add:

```powershell
--no-json-schema
```

Sampling strategies:

- `current`: current frame from all camera lanes
- `start_current`: first frame plus current frame from all camera lanes
- `history_sparse`: sparse history frames from all camera lanes
- `timeline_sheet`: sparse history compressed into one labeled image

Analyze a sweep:

```powershell
python scripts/analyze_sweep.py --input-dir artifacts/qwen_all_ops
```

The report includes `overall_score`, `final_success_rate`, final
`success_probability`, final `progress`, `no_false_intervention_rate`,
`smoothness_score`, and `avg_elapsed_seconds`. Request latency is reported as an
average but is not included in `overall_score`.

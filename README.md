# Hermes Agent: OpenRouter Free-Tier & Custom Model Catalog Setup

A reproducible configuration and automation setup for running **Hermes Agent** (CLI, Telegram gateway, and Desktop app) on Windows using **OpenRouter's free-tier API** with full access to tool-calling free models—without modifying upstream application code.

---

## Overview

By default, Hermes Agent's `/model` picker uses a curated remote manifest that excludes most free OpenRouter models (including the `openrouter/free` auto-router) and caches model lists across multiple disk layers. Additionally, OpenRouter accounts with strict Zero Data Retention (ZDR) privacy guardrails reject free-tier endpoints with `HTTP 404` policy errors.

This project documents and automates:
1. Configuring Hermes Agent with an OpenRouter API key (`chat_completions` mode).
2. Resolving OpenRouter `HTTP 404` ZDR guardrail blocks for `:free` endpoints.
3. Querying OpenRouter's live `/api/v1/models` API to filter models with zero prompt/completion pricing (`"0"`) and `"tools"` support in `supported_parameters`.
4. Generating a schema-version-1 local model catalog override (`model-catalog.local.json`) via `file://` URL without disabling Hermes's tool-calling safety filter.
5. Clearing both disk caches (`provider_models_cache.json` and `cache/openrouter_curated_catalog.json`) and verifying the expanded model list via Hermes's internal provider API.

---

## Results

| Metric | Before | After |
| :--- | :---: | :---: |
| Total OpenRouter models in `/model` picker | 65 | **74** |
| Free tool-calling models available | 2 | **11** |
| `openrouter/free` router available | No | **Yes** |
| Free models excluded (no `"tools"` support) | — | **2** |

---

## Architecture & Configuration

### Key Files (Windows)
- **Config:** `%LOCALAPPDATA%\hermes\config.yaml`
- **Secrets:** `%LOCALAPPDATA%\hermes\.env` (`OPENROUTER_API_KEY`)
- **Local Catalog Override:** `%LOCALAPPDATA%\hermes\model-catalog.local.json`
- **Picker Caches:**
  - `%LOCALAPPDATA%\hermes\provider_models_cache.json`
  - `%LOCALAPPDATA%\hermes\cache\openrouter_curated_catalog.json`

### 1. Back Up Configuration
```powershell
Copy-Item "$env:LOCALAPPDATA\hermes\config.yaml" "$env:LOCALAPPDATA\hermes\config.yaml.bak" -Force
```

### 2. Configure OpenRouter Privacy Settings
If OpenRouter returns `HTTP 404: ZDR violation (account settings)`, open **https://openrouter.ai/settings/privacy** and allow free-tier endpoints (disable ZDR-only enforcement for free models).

### 3. Generate the Local Model Catalog Manifest
Query `https://openrouter.ai/api/v1/models`, keep every model already in `%LOCALAPPDATA%\hermes\cache\model_catalog.json`, and append models where:
- `pricing.prompt == "0"` and `pricing.completion == "0"`
- `"tools"` is present in `supported_parameters`

```python
import json
import pathlib
import urllib.request

HERMES_HOME = pathlib.Path.home() / "AppData" / "Local" / "hermes"
CACHED_CATALOG = HERMES_HOME / "cache" / "model_catalog.json"
LOCAL_CATALOG = HERMES_HOME / "model-catalog.local.json"


def is_zero_price(val) -> bool:
    if val is None:
        return False
    s = str(val).strip()
    if s == "0":
        return True
    try:
        return float(s) == 0.0
    except ValueError:
        return False


req = urllib.request.Request(
    "https://openrouter.ai/api/v1/models",
    headers={"User-Agent": "hermes-catalog-builder/1.0"},
)
with urllib.request.urlopen(req, timeout=30) as resp:
    all_models = json.loads(resp.read().decode("utf-8")).get("data", [])

free_with_tools = [
    m for m in all_models
    if is_zero_price((m.get("pricing") or {}).get("prompt"))
    and is_zero_price((m.get("pricing") or {}).get("completion"))
    and "tools" in (m.get("supported_parameters") or [])
]

catalog = json.loads(CACHED_CATALOG.read_text(encoding="utf-8"))
or_models = catalog["providers"]["openrouter"]["models"]
existing_ids = {m["id"] for m in or_models if isinstance(m, dict) and m.get("id")}

for m in free_with_tools:
    mid = str(m.get("id") or "").strip()
    if mid and mid not in existing_ids:
        or_models.append({"id": mid, "description": m.get("description") or ""})
        existing_ids.add(mid)

LOCAL_CATALOG.write_text(json.dumps(catalog, indent=2), encoding="utf-8")
```

### 4. Point Hermes at the Local Catalog
```powershell
hermes config set model_catalog.providers.openrouter.url "file:///C:/Users/<YOUR_USER>/AppData/Local/hermes/model-catalog.local.json"
```

### 5. Clear Both Caches & Verify
```python
import pathlib
import hermes_cli.models as m
import hermes_cli.model_switch as ms

(pathlib.Path.home() / "AppData" / "Local" / "hermes" / "cache" / "openrouter_curated_catalog.json").unlink(missing_ok=True)
m.clear_provider_models_cache()

providers = ms.list_authenticated_providers(max_models=200)
openrouter = next(p for p in providers if p.get("slug") == "openrouter")
assert len(openrouter["models"]) > 65
assert "openrouter/free" in openrouter["models"]
```

### 6. Smoke Test
```powershell
hermes -z "Reply with just: OK" chat
```

---

## Troubleshooting Notes
- **Stale `/model` list after clearing `provider_models_cache.json`:** Hermes also caches the filtered OpenRouter list in `cache/openrouter_curated_catalog.json`. Remove both files and restart `hermes` (or run `/model --refresh`).
- **Silent fallback to remote catalog:** Ensure `version` in `model-catalog.local.json` is the integer `1` (not `"1"`), `providers` is a JSON object, and every model entry has a non-empty string `id`.
- **Desktop app launching first-run setup:** Check `%LOCALAPPDATA%\hermes\logs\desktop.log` to confirm the runtime resolves instead of falling back to bootstrap mode.

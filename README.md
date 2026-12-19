Aşağıdaki İngilizce `README.md` içeriğini doğrudan VS Code'daki `README.md` dosyanın içine yapıştırıp kaydedebilirsin.

```markdown
# FM Weather Telemetry — Offline Turkish STT & Extraction Engine

A modular, fully offline (`HF_HUB_OFFLINE=1`) real-time speech-to-text (STT) and weather telemetry extraction service engineered for **Raspberry Pi 5**. It continuously monitors incoming FM radio audio segments, detects weather bulletins, and converts unstructured Turkish broadcasts into schema-validated JSON telemetry.

## Architecture & Directory Structure

```text
.
├── src/
│   ├── __init__.py
│   ├── stt_engine.py          # Offline Turkish STT engine (sherpa-onnx) & job contract runner
│   ├── weather_parser.py      # Lexicon-based city, temperature & condition extractor (R3/R8)
│   └── telemetry_worker.py    # /dev/shm RAM queue watcher & local REST API dispatcher
├── db/
│   ├── cities_tr.json         # 81 Turkish provinces & phonetic STT variations
│   ├── weather_lexicon.json   # Meteorological terminology & condition mappings
│   ├── noise_filters.json     # Non-bulletin content (music, news, ads) filters
│   └── number_words.json      # Turkish written-number to integer conversion maps
├── systemd/
│   └── fm-telemetri.service   # Automated startup & recovery service unit (R5)
├── tests/
│   └── test_acceptance.py     # Automated R1–R6 validation & performance benchmark suite
├── requirements.txt           # Python dependencies
└── .gitignore

```

## Key Features

* **100% Offline Edge Inference:** Runs entirely on Raspberry Pi 5 without cloud dependencies using `sherpa-onnx` for Turkish STT and a local `qwen3.5:0.8b` fallback via Ollama for complex maritime/storm warnings.
* **Deterministic Lexicon Extraction:** Extracts cities, temperatures (including negative-value STT corrections), and weather conditions in **4–7 ms** per bulletin with segment-level deduplication.
* **Real-Time Efficiency:** Processes 90-second FM broadcast segments in **~3.7 seconds** (`RTF ≈ 0.04x`), leaving CPU and memory headroom for concurrent capture and backend services.
* **Production Service Ready:** Deployed as a `systemd` background daemon watching `/dev/shm` for zero-disk-wear audio segment ingestion and automatic restart on failure.

## Validation Summary (R1–R6)

Tested and validated against **60 minutes of real FM radio broadcasts** alongside the automated acceptance suite (`tests/test_acceptance.py`):

| Requirement | Target | Measured Result |
| --- | --- | --- |
| **R1 — Bulletin Detection** | ≥ 80% | **100.0% (20/20)** |
| **R2 — City-Temperature Accuracy** | ≥ 80% | **95.1% (39/41)** |
| **R3 — Schema Compliance** | 100% | **100% (20/20)** |
| **R6 — Peak RAM Usage** | < 4096 MB | **~200 MB** |
| **R6 — Processing Time** | Real-time (< 90s / segment) | **~3.7s / 90s audio** *(0.14s short test)* |

## Quick Start

1. **Install dependencies:**
```bash
pip install -r requirements.txt

```


2. **Run acceptance tests:**
```bash
python tests/test_acceptance.py

```


3. **Run the telemetry worker:**
```bash
export HF_HUB_OFFLINE=1
export FM_WATCH_DIR=/dev/shm/gelen_sesler
export BACKEND_API_URL=[http://127.0.0.1:5000/api/telemetri](http://127.0.0.1:5000/api/telemetri)
python -m src.telemetry_worker

```



## Systemd Deployment

Copy `systemd/fm-telemetri.service` to `/etc/systemd/system/`, update environment paths if needed, and enable the service:

```bash
sudo cp systemd/fm-telemetri.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now fm-telemetri.service

```

```

Kaydettikten sonra VS Code terminalinden GitHub'a göndermek için:

```powershell
git add README.md
git commit -m "Update README.md in English"
git push

```

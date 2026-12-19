# FM Weather Telemetry — Offline Turkish STT & Extraction Engine

A modular, fully offline (`HF_HUB_OFFLINE=1`) real-time Speech-to-Text (STT) and weather telemetry extraction service engineered for **Raspberry Pi 5**.

The system continuously monitors incoming FM radio audio segments, detects weather bulletins, and converts unstructured Turkish broadcasts into schema-validated JSON telemetry.

---

## Architecture & Directory Structure

The project follows a modular architecture that separates speech recognition, weather data extraction, telemetry processing, and automated testing.

```mermaid
flowchart TD
    A["FM Radio Audio Input"] --> B["Audio Segment Monitoring"]
    B --> C["STT Engine<br/>sherpa-onnx"]
    C --> D["Turkish Speech-to-Text"]
    D --> E["Weather Parser"]
    E --> F["City Extraction"]
    E --> G["Temperature Extraction"]
    E --> H["Weather Condition Extraction"]
    F --> I["Schema Validation"]
    G --> I
    H --> I
    I --> J["JSON Telemetry"]
    J --> K["Telemetry Worker"]
    K --> L["Local REST API"]
    K --> M["RAM Queue<br/>/dev/shm"]
    
    N["Weather Lexicon Database"] --> E
    O["City Database"] --> E
    P["Noise Filters"] --> E
    Q["Number Words Database"] --> E

    style A fill:#1e3a5f,color:#fff
    style J fill:#14532d,color:#fff
    style L fill:#14532d,color:#fff
```

### Project Directory

```text
.
├── src/
│   ├── __init__.py
│   ├── stt_engine.py
│   ├── weather_parser.py
│   └── telemetry_worker.py
├── db/
│   ├── cities_tr.json
│   ├── weather_lexicon.json
│   ├── noise_filters.json
│   └── number_words.json
├── systemd/
│   └── fm-telemetri.service
├── tests/
│   └── test_acceptance.py
├── requirements.txt
└── .gitignore
```

### Core Modules

| Module | Description |
|---|---|
| `stt_engine.py` | Offline Turkish STT engine using sherpa-onnx and job contract execution. |
| `weather_parser.py` | Lexicon-based city, temperature, and weather condition extraction (R3/R8). |
| `telemetry_worker.py` | `/dev/shm` RAM queue monitoring and local REST API dispatching. |
| `cities_tr.json` | 81 Turkish provinces and phonetic STT variations. |
| `weather_lexicon.json` | Meteorological terminology and condition mappings. |
| `noise_filters.json` | Filters for non-bulletin content such as music, news, and advertisements. |
| `number_words.json` | Turkish written-number to integer conversion mappings. |

---

## Key Features

- **100% Offline Edge Inference:** Runs entirely on Raspberry Pi 5 without cloud dependencies using `sherpa-onnx` for Turkish STT and a local `qwen3.5:0.8b` fallback via Ollama for complex maritime and storm warnings.
- **Deterministic Lexicon Extraction:** Extracts cities, temperatures (including negative-value STT corrections), and weather conditions in **4–7 ms** per bulletin with segment-level deduplication.
- **Real-Time Efficiency:** Processes 90-second FM broadcast segments in approximately **3.7 seconds** (`RTF ≈ 0.04x`), leaving CPU and memory resources available for concurrent capture and backend services.
- **Production Service Ready:** Runs as a `systemd` background daemon, monitoring `/dev/shm` for RAM-based audio segment ingestion and automatically restarting after failures.

---

## Processing Workflow

```mermaid
flowchart TD
    A["Incoming FM Audio"] --> B["Segment Creation"]
    B --> C["Offline STT Processing"]
    C --> D{"Weather Bulletin Detected?"}
    D -->|No| E["Discard Non-Bulletin Content"]
    D -->|Yes| F["Extract Weather Information"]
    F --> G["Identify Turkish Cities"]
    G --> H["Extract Temperatures"]
    H --> I["Identify Weather Conditions"]
    I --> J["Apply Noise Filters"]
    J --> K["Validate JSON Schema"]
    K --> L{"Schema Valid?"}
    L -->|No| M["Reject Invalid Telemetry"]
    L -->|Yes| N["Generate JSON Output"]
    N --> O["Dispatch to Local REST API"]

    style N fill:#14532d,color:#fff
    style O fill:#1e3a5f,color:#fff
```

---

## Validation Summary (R1–R6)

The system was tested against **60 minutes of real FM radio broadcasts**, alongside the automated acceptance test suite (`tests/test_acceptance.py`).

| Requirement | Target | Measured Result |
|---|---:|---:|
| **R1 — Bulletin Detection** | ≥ 80% | **100.0% (20/20)** |
| **R2 — City-Temperature Accuracy** | ≥ 80% | **95.1% (39/41)** |
| **R3 — Schema Compliance** | 100% | **100% (20/20)** |
| **R6 — Peak RAM Usage** | < 4096 MB | **~200 MB** |
| **R6 — Processing Time** | Real-time (< 90s / segment) | **~3.7s / 90s audio** |

---

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run Acceptance Tests

```bash
python tests/test_acceptance.py
```

### 3. Run the Telemetry Worker

Set the required environment variables and start the telemetry worker:

```bash
export HF_HUB_OFFLINE=1
export FM_WATCH_DIR=/dev/shm/gelen_sesler
export BACKEND_API_URL=http://127.0.0.1:5000/api/telemetri

python -m src.telemetry_worker
```

---

## Systemd Deployment

The application can run automatically in the background using `systemd`.

Copy the service file to the system directory, reload the daemon, and enable the service:

```bash
sudo cp systemd/fm-telemetri.service /etc/systemd/system/

sudo systemctl daemon-reload

sudo systemctl enable --now fm-telemetri.service
```

### Service Management

```bash
# Check service status
sudo systemctl status fm-telemetri.service

# View service logs
sudo journalctl -u fm-telemetri.service -f

# Restart service
sudo systemctl restart fm-telemetri.service

# Stop service
sudo systemctl stop fm-telemetri.service
```

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| sherpa-onnx | Offline Turkish speech recognition |
| Ollama | Local LLM fallback |
| Qwen 3.5 0.8B | Complex weather warning interpretation |
| JSON | Structured weather telemetry |
| Raspberry Pi 5 | Edge computing platform |
| systemd | Background service management |
| REST API | Local backend communication |
| `/dev/shm` | RAM-based audio segment processing |
| Mermaid | Architecture and workflow diagrams |

---

## GitHub Deployment

To commit and push the updated README file to GitHub, run:

```powershell
git add README.md
git commit -m "Update README.md in English"
git push
```

---

**Project:** FM Weather Telemetry  
**Platform:** Raspberry Pi 5  
**Processing Mode:** Fully Offline  
**Primary Language:** Turkish  
**Output:** Schema-Validated JSON Weather Telemetry

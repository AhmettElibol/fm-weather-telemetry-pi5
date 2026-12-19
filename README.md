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

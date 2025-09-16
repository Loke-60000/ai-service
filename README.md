# AI Service Stack

Docker Compose setup for VLLM models with Open WebUI frontend.

## Quick Start

1. Copy `.env-exemple` to `.env` and configure
2. Generate secret key: `openssl rand -hex 32`
3. Start: `docker compose up -d`

## Services

- **Main LLM**: `http://localhost:8000` - Chat completions
- **Embedding**: `http://localhost:8081` - Text embeddings  
- **Web UI**: `https://chat.your-domain.com`

## API Usage

OpenAI-compatible endpoints. Use API keys from `.env`:
- Main LLM: `EMPTY`
- Embedding: `EMPTYTOKEN`

## Management

- Start: `docker compose up -d`
- Logs: `docker logs -f qwen`
- Stop: `docker compose down`

## Requirements

- Docker + Docker Compose
- NVIDIA GPU + Container Toolkit
- 80GB+ VRAM for current model configuration
- Models are easily swappable via `.env` configuration

## Model Configuration

Change models by editing `.env`:
- `LLM_MODEL`: Any HuggingFace model path
- `EMBED_MODEL`: Any embedding model
- Restart containers to apply changes

**Important**: Arguments may differ depending on the model. Always deploy with recommended settings from the model's documentation. Check HuggingFace model cards for optimal configuration parameters.

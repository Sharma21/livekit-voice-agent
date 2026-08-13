# LiveKit Voice Agent

A real-time voice AI assistant built with **LiveKit Agents** and Python. The project demonstrates a production-style voice pipeline with model fallbacks, semantic turn detection, custom tools, MCP integration, metrics, observability, and LiveKit Cloud deployment.

## Features

- Real-time speech-to-speech interaction with LiveKit Agents
- **STT fallback:** AssemblyAI Universal Streaming → Deepgram Nova-3
- **LLM fallback:** OpenAI GPT-4.1 Mini → Google Gemini 2.5 Flash
- **TTS fallback:** Cartesia Sonic-3 → Inworld TTS
- Semantic turn detection for natural end-of-utterance handling
- Preemptive generation for lower perceived latency
- AI-Coustics audio enhancement
- Custom weather tool using Open-Meteo
- MCP connection to LiveKit documentation
- Session metrics and usage collection
- End-of-utterance / time-to-first-audio latency logging
- Audio, transcript, traces, and logs enabled for observability
- Deployable to LiveKit Cloud

## Architecture

```text
User microphone
      |
      v
Audio enhancement
      |
      v
STT: AssemblyAI
      | fallback
      v
Deepgram Nova-3
      |
      v
Semantic turn detection
      |
      v
LLM: GPT-4.1 Mini
      | fallback
      v
Gemini 2.5 Flash
      |
      +----> Python function tools
      |        - Weather lookup
      |
      +----> MCP server
      |        - LiveKit documentation
      |
      v
TTS: Cartesia Sonic-3
      | fallback
      v
Inworld TTS
      |
      v
User hears response
```

## Tech Stack

- Python 3.13+
- LiveKit Agents
- LiveKit Inference
- uv
- httpx
- python-dotenv
- Open-Meteo API
- LiveKit MCP
- AI-Coustics audio enhancement

## Project Structure

```text
livekit-voice-agent/
├── agent.py
├── pyproject.toml
├── uv.lock
├── livekit.toml
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sharma21/livekit-voice-agent.git
cd livekit-voice-agent
```

### 2. Install uv

Verify that `uv` is available:

```bash
uv --version
```

### 3. Install dependencies

```bash
uv sync
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_api_secret
```

Do **not** commit your `.env` file or API credentials to Git.

### 5. Download required model files

```bash
uv run agent.py download-files
```

### 6. Run locally

```bash
uv run agent.py console
```

## Weather Tool

The assistant exposes a Python function using LiveKit's `@function_tool()` decorator.

When a user asks about the weather, the tool:

1. Receives the location from the LLM.
2. Uses Open-Meteo geocoding to resolve latitude and longitude.
3. Fetches the current weather.
4. Returns structured weather data to the LLM.
5. Lets the LLM turn the result into a natural spoken response.

## MCP Integration

The agent connects to the LiveKit documentation MCP server:

```python
mcp_servers=[
    mcp.MCPServerHTTP(url="https://docs.livekit.io/mcp")
]
```

This allows the LLM to use tools exposed by the MCP server when answering LiveKit-related questions.

## Reliability with Fallback Models

Each stage of the voice pipeline has a fallback provider:

```text
STT: AssemblyAI  -> Deepgram
LLM: OpenAI      -> Gemini
TTS: Cartesia    -> Inworld
```

If a primary provider fails, the fallback adapter can switch to the secondary provider.

## Metrics and Observability

The agent collects session metrics using `metrics.UsageCollector()` and logs individual metrics as they arrive.

Tracked areas include:

- STT usage and audio duration
- LLM token usage
- TTS usage
- End-of-utterance metrics
- Time to first agent audio
- Per-session usage summary

The session also enables recording of:

- Audio
- Transcript
- Traces
- Logs

## Deploy to LiveKit Cloud

Authenticate the LiveKit CLI:

```bash
lk cloud auth
```

Deploy the agent:

```bash
lk agent deploy
```

Check status:

```bash
lk agent status
```

View logs:

```bash
lk agent logs
```

After deployment, test the agent from the LiveKit Agent Console.

## Development Workflow

Test locally:

```bash
uv run agent.py console
```

Deploy updated code:

```bash
lk agent deploy
```

Push Git changes:

```bash
git add .
git commit -m "Describe your change"
git push
```

## Security

Never commit secrets such as:

- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `.env`
- Third-party provider API keys

Keep secrets in environment variables or a local `.env` file excluded by `.gitignore`.

## Status

This project is a hands-on implementation of a real-time, tool-enabled, observable voice AI agent using LiveKit.

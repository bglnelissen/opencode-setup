# opencode-setup
Config voor [OpenCode](https://opencode.ai) verbonden met een remote Ollama server to run my local models on my RTX4080 with 16gb VRAM.

## Installatie

Kopieer de config naar de juiste locatie:

```bash
mkdir -p ~/.config/opencode
cp opencode.json ~/.config/opencode/opencode.json
```

Pas de `baseURL` aan naar jouw Ollama server als die afwijkt.

## Configuratie

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/devstral-small-2:24b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (10.0.0.20)",
      "options": {
        "baseURL": "http://10.0.0.20:11434/v1"
      },
      "models": {
        "wizardlm2:latest":                       { "name": "WizardLM2",             "tools": true },
        "qwen3-coder:30b":                        { "name": "Qwen3 Coder 30B",       "tools": true },
        "qwen3:14b":                              { "name": "Qwen3 14B",             "tools": true },
        "qwen2.5-coder:14b":                      { "name": "Qwen2.5 Coder 14B",     "tools": true },
        "gpt-oss:20b":                            { "name": "GPT-OSS 20B",           "tools": true },
        "deepseek-r1:14b":                        { "name": "DeepSeek R1 14B",       "tools": true },
        "devstral-small-2:24b":                   { "name": "Devstral Small 2 24B",  "tools": true },
        "jobautomation/OpenEuroLLM-Dutch:latest": { "name": "OpenEuroLLM Dutch",     "tools": true }
      }
    }
  }
}
```

## Modellen

| Model | Geschikt voor | Past in 16GB VRAM? |
|---|---|---|
| `devstral-small-2:24b` | Coding (standaard) | Ja (~14GB) |
| `qwen2.5-coder:14b` | Coding | Ja (~9GB) |
| `qwen3-coder:30b` | Coding | Nee (~19GB) |
| `qwen3:14b` | Algemeen | Ja (~9GB) |
| `gpt-oss:20b` | Algemeen | Ja (~12GB) |
| `deepseek-r1:14b` | Redeneren | Ja (~9GB) |
| `wizardlm2:latest` | Algemeen | Ja |
| `OpenEuroLLM-Dutch` | Nederlands | Ja |

## Gebruik

Wissel van model binnen OpenCode met `/models`.

## Vereisten

- [OpenCode](https://opencode.ai) geïnstalleerd
- Ollama draaiend op `10.0.0.20:11434`
- Modellen gepulld op de Ollama server

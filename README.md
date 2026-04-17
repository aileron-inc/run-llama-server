# opencode-llm

Ollama で Qwen2.5-Coder-Tools を動かし、opencode から tool calling で使うためのローカル LLM 環境。

## Requirements

- macOS (Apple Silicon)
- [mise](https://mise.jdx.dev/)
- [Ollama](https://ollama.com/) (`brew install ollama`)

## Setup

```bash
mise install
mise run pull       # 14B (デフォルト)
mise run pull:7b    # 7B
mise run pull:32b   # 32B
```

## Usage

Ollama はバックグラウンドで自動起動される。pull 後は opencode からすぐ使える。

```bash
mise run list       # ダウンロード済みモデル一覧
mise run chat       # 動作確認
```

## Model Sizes

| タスク | モデル | VRAM 目安 | 用途 |
|--------|--------|-----------|------|
| `pull:7b` | 7B | ~6 GB | 軽量タスク |
| `pull` | 14B (default) | ~10 GB | バランス重視 |
| `pull:32b` | 32B | ~22 GB | 高精度 |

Mac M4 32GB なら 14B 〜 32B がおすすめ。

## opencode 連携

`opencode.jsonc` に以下を追加する:

```jsonc
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "hhao/qwen2.5-coder-tools:14b": {
          "name": "Qwen2.5-Coder-Tools 14B (local)",
          "tools": true
        }
      }
    }
  },
  "instructions": ["AGENTS.md"]
}
```

ポイント:

- `"tools": true` — opencode の tool calling を有効化する（これがないとエージェントが動かない）
- `instructions` に AGENTS.md を指定するとプロジェクト固有のルールがモデルに渡される
- `limit` は省略可能。モデルのコンテキスト窓に合わせて自動設定される

起動後、opencode で `/models` → `Ollama (local)` / `Qwen2.5-Coder-Tools 14B (local)` を選択。

## Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="not-needed")
resp = client.chat.completions.create(
    model="hhao/qwen2.5-coder-tools:14b",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

## curl

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"hhao/qwen2.5-coder-tools:14b","messages":[{"role":"user","content":"Hello"}]}'
```

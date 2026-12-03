<h1 align="center">✍️ Scribe</h1>

<p align="center">
  <strong>AI-Powered Git Commit Assistant</strong>
</p>

<p align="center">
  Turn staged Git changes into clean, meaningful commit messages<br/>
  using your preferred AI provider.
</p>

<p align="center">
  <a href="https://github.com/alan-shabrandi/scribe/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/alan-shabrandi/scribe/ci.yml?branch=main&style=flat-square&label=CI" alt="Scribe CI Status"/>
  </a>
  <a href="https://github.com/alan-shabrandi/scribe/actions/workflows/release.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/alan-shabrandi/scribe/release.yml?style=flat-square&label=Release" alt="Scribe Release Status"/>
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/alan-shabrandi/scribe?style=flat-square" alt="MIT License"/>
  </a>
  <a href="https://marketplace.visualstudio.com/items?itemName=alan-shabrandi.scribe-vscode">
    <img src="https://img.shields.io/visual-studio-marketplace/v/alan-shabrandi.scribe-vscode?style=flat-square&label=VS%20Code%20Extension" alt="VS Code Marketplace Version"/>
  </a>
  <img src="https://img.shields.io/badge/Go-CLI-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go CLI"/>
  <img src="https://img.shields.io/badge/AI-Multi--Provider-8A2BE2?style=flat-square" alt="Multi-provider AI"/>
</p>

<p align="center">
  <a href="#-demo">Demo</a>
  &nbsp;·&nbsp;
  <a href="#-installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#-quick-start">Quick Start</a>
  &nbsp;·&nbsp;
  <a href="#-configuration">Configuration</a>
  &nbsp;·&nbsp;
  <a href="https://marketplace.visualstudio.com/items?itemName=alan-shabrandi.scribe-vscode">VS Code Marketplace</a>
</p>

---

## 🎬 Demo

### CLI Workflow

Generate AI-powered commit messages directly from your terminal.

<p align="center">
  <img
    src="docs/demo.gif"
    alt="Scribe CLI generating and committing AI-powered Git messages"
    width="850"
  />
</p>

### Git Hook Integration

Automatically generate commit messages as part of your Git workflow.

<p align="center">
  <img
    src="docs/demo-hook.gif"
    alt="Scribe Git hook integration with interactive commit selection"
    width="850"
  />
</p>

---

## 📖 Overview

Scribe integrates AI-powered commit generation into your existing development workflow.

### Three Ways to Use Scribe

| Interface | Description |
| :--- | :--- |
| 💻 **CLI** | Generate commit messages directly from your terminal |
| 🪝 **Git Hook** | Integrate AI-powered generation into your Git workflow |
| 🧩 **VS Code Extension** | Generate messages directly from the Source Control panel |

### Supported AI Providers

| Provider | Type |
| :--- | :--- |
| OpenAI | Hosted |
| Anthropic Claude | Hosted |
| Google Gemini | Hosted |
| Ollama | Local models |

---

## 📑 Table of Contents

- [Demo](#-demo)
- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
  - [Secret Scanning](#secret-scanning)
  - [API Key Storage](#api-key-storage)
- [Usage](#-usage)
- [Git Hook Integration](#-git-hook-integration)
- [Ignoring Files](#-ignoring-files)
- [Performance](#-performance)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| 🤖 **Multi-provider** | Supports OpenAI, Claude, Gemini, and Ollama |
| 🛡️ **Secret Scanner** | Detects accidentally staged API keys or credentials and blocks sending them to the LLM |
| 🔐 **OS Keyring Integration** | Stores API keys in your OS credential store (macOS Keychain, Windows Credential Manager, Linux Secret Service) instead of plaintext files |
| 🖥️ **Interactive CLI** | Built with Cobra and Survey |
| 🎫 **Ticket detection** | Detects ticket IDs from branch names |
| ⚡ **Smart caching** | SHA-256 caching for identical staged diffs |
| 📦 **Large diff handling** | Chunking and summarization for big changes |
| 🔌 **Flexible usage** | Works as a CLI, a Git hook, and a VS Code extension |
| 🙈 **`.scribeignore`** | Skip custom files or patterns during diff analysis |

---

## 🏗️ Architecture

Scribe follows a modular architecture that separates user interfaces, Git operations, security, caching, diff processing, and LLM provider integrations.

```mermaid
flowchart TD
    Developer["Developer"]

    subgraph Interfaces["User Interfaces"]
        CLI["Go CLI<br/>Cobra / Survey"]
        Hook["Git Hook"]
        VSCode["VS Code Extension"]
    end

    Developer --> CLI
    Developer --> Hook
    Developer --> VSCode

    Hook --> Core["Scribe Core"]
    CLI --> Core
    VSCode --> Core

    subgraph Processing["Core Processing Pipeline"]
        Core --> Git["Git Integration<br/>Read Staged Diff"]
        Git --> Ignore[".scribeignore<br/>File Filtering"]
        Ignore --> Scanner{"Secret Scanner"}

        Scanner -->|"Secrets detected"| Block["Block Request<br/>Mask Findings"]
        Scanner -->|"Safe Diff"| Cache["SHA-256 Cache"]

        Cache -->|"Cache Hit"| Cached["Reuse Cached Result"]
        Cache -->|"Cache Miss"| Chunk["Diff Chunking<br/>& Summarization"]

        Chunk --> Provider["LLM Provider Adapter"]
        Provider --> Result["Commit Message Candidates"]
        Result --> CacheStore["Cache Result"]
    end

    subgraph Providers["Supported LLM Providers"]
        OpenAI["OpenAI"]
        Claude["Anthropic Claude"]
        Gemini["Google Gemini"]
        Ollama["Ollama"]
    end

    Provider --> OpenAI
    Provider --> Claude
    Provider --> Gemini
    Provider --> Ollama

    OpenAI --> Result
    Claude --> Result
    Gemini --> Result
    Ollama --> Result

    Cached --> Output["Output / Clipboard"]
    CacheStore --> Output

    Output --> CLI
    Output --> VSCode

    subgraph Security["Configuration & Credentials"]
        Config["~/.scribe.yaml<br/>Provider / Model / Style"]
        Keyring["OS Credential Store"]
        Env["Environment Variables"]
    end

    Config -.-> Core
    Keyring -.-> Provider
    Env -.-> Provider
```

### Architectural Highlights

- 🛡️ **Security first:** Local secret scanning prevents detected credentials from being sent to external LLM providers.
- 🔀 **Provider abstraction:** Multiple hosted and local LLM providers share a unified workflow.
- ⚡ **Efficient processing:** SHA-256 caching avoids unnecessary repeated LLM requests for identical staged diffs.
- 📦 **Large diff handling:** Chunking and summarization support large code changes.
- 🧑‍💻 **Developer experience:** The CLI, Git hook, and VS Code extension provide multiple entry points.
- 🔐 **Secure credentials:** API keys can be stored in native operating system credential stores.

---

## 📦 Installation

### Requirements

- Git
- Go 1.25.5 or later (for Go installation and source builds)

### Option 1: Install with Go

```bash
go install github.com/alan-shabrandi/scribe/cmd/scribe@latest
```

Make sure your Go binary directory is available in your system `PATH`, then verify the installation:

```bash
scribe --help
```

### Option 2: Download a Pre-built Binary

[**⬇️ Download the latest release**](https://github.com/alan-shabrandi/scribe/releases/latest)

| OS | Architectures |
| :--- | :--- |
| Linux | AMD64 / ARM64 |
| Windows | AMD64 / ARM64 |
| macOS | AMD64 / ARM64 |

Extract the archive and make the `scribe` binary available in your `PATH`.

### Option 3: Build from Source

```bash
git clone https://github.com/alan-shabrandi/scribe.git
cd scribe

go build -o scribe ./cmd/scribe
```

---

## 🚀 Quick Start

### 1. Configure your AI provider

For OpenAI:

```bash
scribe config set provider openai
scribe config set api_key YOUR_API_KEY
```

> [!NOTE]
> Scribe stores API keys in your operating system's native credential store by default.

### 2. Stage your changes

```bash
git add .
```

### 3. Generate commit message suggestions

```bash
scribe generate
```

Scribe analyzes your staged changes and generates commit message candidates.

### 4. Copy the generated message

```bash
scribe generate -c
```

> [!TIP]
> The `-c` flag automatically copies the generated commit message to your clipboard.

Supported providers: **OpenAI**, **Anthropic Claude**, **Google Gemini**, and **Ollama**.
For advanced provider configuration, see [Configuration](#-configuration).

---

## ⚙️ Configuration

Configuration is stored in:

```text
~/.scribe.yaml
```

Common settings:

| Setting | Notes |
| :--- | :--- |
| `provider` | The AI provider to use |
| `model` | The model to use with that provider |
| `style` | The commit message style |
| `auto_copy` | Automatically copy the generated message |
| `secret_scan` | Local secret scanning. Default: `true` (see [Secret Scanning](#secret-scanning)) |

> [!IMPORTANT]
> `api_key` is deliberately absent from that list: it is stored outside the config file. See [API Key Storage](#api-key-storage).

Inspect the current configuration (keys are always masked):

```bash
scribe config show
```

### Secret Scanning

Before `scribe generate` sends your staged diff to an LLM provider, it scans the diff **locally** for credentials. If it finds any, it stops, sends nothing, and lists each offending line with its file, line number, and matching rule. The secret itself is masked in that output.

**Detected:**

- AWS access key IDs and secret access keys
- GitHub tokens (classic and fine-grained), Slack tokens, and webhook URLs
- Generic API keys and tokens assigned to names like `api_key` or `client_secret`
- PEM private keys (RSA, DSA, EC, OpenSSH, PGP)
- Database connection strings with an embedded password (Postgres, MySQL, MongoDB, Redis, AMQP, SQL Server)

Obvious placeholders such as `${DB_PASSWORD}`, `<your-key>`, or `xxxx` are ignored.

If a finding is a false positive, skip the scan for a single run:

```bash
scribe generate --skip-secret-scan
```

Or turn it off entirely:

```bash
scribe config set secret_scan false
```

> [!WARNING]
> Disabling secret scanning means staged credentials can be sent to your LLM provider. Prefer `--skip-secret-scan` for one-off false positives.

### API Key Storage

Scribe keeps API keys in your operating system's native credential store instead of in plaintext:

| Platform | Store |
| :--- | :--- |
| macOS | Keychain |
| Windows | Credential Manager |
| Linux | Secret Service (GNOME Keyring, KWallet, ...) |

`scribe config set api_key` and `scribe init` write there by default. Keys are stored per provider under the entry name `scribe`, so keys for OpenAI, Claude, and Gemini can coexist, and switching `provider` picks up the matching key.

```bash
# Store a key for the configured provider
scribe config set api_key YOUR_API_KEY

# Store a key for another provider without switching to it
scribe config set api_key YOUR_API_KEY --provider claude

# See what is stored, and which key is actually in use
scribe config keyring status

# Move an existing plaintext api_key out of ~/.scribe.yaml
scribe config keyring migrate

# Remove a stored key
scribe config keyring delete openai
```

#### Where Scribe looks for a key

Highest precedence first:

1. **`SCRIBE_API_KEY`**: a deliberate per-shell override.
2. **`api_key` in `~/.scribe.yaml`**: plaintext, but explicit, so editing the file always has the effect you expect.
3. **The OS credential store**, keyed by provider.
4. **The provider's own variable**: `OPENAI_API_KEY` or `GEMINI_API_KEY`.

> [!NOTE]
> Because the config file outranks the credential store, `scribe config set api_key` removes a plaintext `api_key` from `~/.scribe.yaml` after storing the new key, so the old one cannot keep being used silently.

#### When the credential store is not available

Headless Linux machines, containers, and CI runners often have no Secret Service running. Scribe does not fail there: it falls through to the environment variables above, and `scribe config keyring status` explains what it found.

To write a key to the config file anyway:

```bash
scribe config set api_key YOUR_API_KEY --plaintext
```

> [!WARNING]
> The file is written with `0600` permissions, but it is still plaintext. Anything able to read it can read the key.

---

## 🧭 Usage

### CLI

```bash
git add .
scribe generate

# Display help and available commands
scribe --help
scribe config --help
```

### VS Code Extension

Install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=alan-shabrandi.scribe-vscode), then use any of the following:

| Action | How |
| :--- | :--- |
| Keyboard shortcut | `Ctrl+Alt+C` (`Cmd+Alt+C` on macOS) |
| Source Control panel | Click the **Scribe** button |
| Command Palette | `Ctrl+Shift+P` / `Cmd+Shift+P` → `Scribe: Generate Commit Message` |

---

## 🪝 Git Hook Integration

Install the hook:

```bash
scribe hook install
```

Remove the hook:

```bash
scribe hook uninstall
```

---

## 🙈 Ignoring Files

Create a `.scribeignore` file in the root of your repository to exclude specific files or patterns from being processed by Scribe (similar to `.gitignore`):

```text
# Ignore lockfiles and generated files
*.lock
docs/*.md
vendor/
```

---

## ⚡ Performance

Scribe caches responses for identical staged diffs using SHA-256, reducing unnecessary LLM requests.

Cache location:

```text
~/.scribe_cache.json
```

---

## 🗂️ Project Structure

```text
scribe/
├── cmd/                  # CLI entry points
├── internal/             # Core logic
│   ├── config/           # Configuration management
│   ├── git/              # Git operations
│   ├── llm/              # LLM provider integrations
│   ├── secrets/          # OS keyring integration
│   └── secretscan/       # Local secret scanning logic
├── vscode-extension/     # VS Code extension source
├── go.mod
└── README.md
```

---

## 🤝 Contributing

Issues and pull requests are welcome.

If Scribe is useful to you, consider giving the repository a ⭐.

---

## 📄 License

Released under the [MIT License](LICENSE).

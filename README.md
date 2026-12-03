
<h1 align="center">Scribe</h1>

<p align="center">
  <strong>AI-Powered Git Commit Assistant</strong>
</p>

<p align="center">
  Turn staged Git changes into clean, meaningful commit messages
  using your preferred AI provider.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-CLI-00ADD8?style=flat-square&logo=go" alt="Go CLI"/>
  <img src="https://img.shields.io/badge/AI-Multi--Provider-8A2BE2?style=flat-square" alt="Multi-provider AI"/>
  <img src="https://img.shields.io/github/license/alan-shabrandi/scribe?style=flat-square" alt="MIT License"/>
  <a href="https://marketplace.visualstudio.com/items?itemName=alan-shabrandi.scribe-vscode">
    <img src="https://img.shields.io/visual-studio-marketplace/v/alan-shabrandi.scribe-vscode?style=flat-square&label=VS%20Code%20Extension" alt="VS Code Marketplace Version"/>
  </a>  
  <a href="https://github.com/alan-shabrandi/scribe/actions/workflows/ci.yml">
    <img
      src="https://github.com/alan-shabrandi/scribe/actions/workflows/ci.yml/badge.svg?branch=main"
      alt="Scribe CI Status"
    />
  </a>
  <a href="https://github.com/alan-shabrandi/scribe/actions/workflows/release.yml">
    <img
      src="https://github.com/alan-shabrandi/scribe/actions/workflows/release.yml/badge.svg"
      alt="Scribe Release Status"
    />
  </a>

</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=alan-shabrandi.scribe-vscode">
    VS Code Marketplace
  </a>
  ·
  <a href="#installation">Installation</a>
  ·
  <a href="#quick-start">Quick Start</a>
  ·
  <a href="#configuration">Configuration</a>
</p>

---

## Overview

Scribe integrates AI-powered commit generation into your existing development workflow.

### Three Ways to Use Scribe

| Interface | Description |
|---|---|
| CLI | Generate commit messages directly from your terminal |
| Git Hook | Integrate AI-powered generation into your Git workflow |
| VS Code Extension | Generate messages directly from the Source Control panel |

### Supported AI Providers

- OpenAI
- Anthropic Claude
- Google Gemini
- Ollama (local models)

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [Git Hook Integration](#git-hook-integration)
- [Ignoring Files](#ignoring-files)
- [Performance](#performance)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- Supports OpenAI, Claude, Gemini, and Ollama.
- **Secret Scanner:** Detects accidentally staged API keys or credentials and blocks sending them to the LLM.
- **OS Keyring Integration:** Stores API keys securely in your OS credential store (macOS Keychain, Windows Credential Manager, Linux Secret Service) instead of plaintext files.
- Interactive CLI built with Cobra and Survey.
- Detects ticket IDs from branch names.
- SHA-256 caching for identical staged diffs.
- Handles large diffs through chunking and summarization.
- Can be used as both a CLI and Git hook.
- Supports `.scribeignore` to skip custom files or patterns from diff analysis.


---

## Architecture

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

- **Security First:** Local secret scanning prevents detected credentials from being sent to external LLM providers.
- **Provider Abstraction:** Supports multiple hosted and local LLM providers through a unified workflow.
- **Efficient Processing:** SHA-256 caching avoids unnecessary repeated LLM requests for identical staged diffs.
- **Large Diff Handling:** Chunking and summarization support large code changes.
- **Developer Experience:** CLI, Git Hooks, and VS Code Extension provide multiple entry points.
- **Secure Credentials:** API keys can be stored in native operating system credential stores.

## Installation

### Requirements

- Git
- Go 1.25.5 or later (for Go installation and source builds)

### Option 1: Install with Go

```bash
go install github.com/alan-shabrandi/scribe/cmd/scribe@latest
```

Make sure your Go binary directory is available in your system PATH.

Verify installation:

```bash
scribe --help
```

### Option 2: Download a Pre-built Binary

Download the latest release for your operating system and architecture:

[**Download Scribe Releases**](https://github.com/alan-shabrandi/scribe/releases/latest)

Available release targets include:

- Linux: AMD64 / ARM64
- Windows: AMD64 / ARM64
- macOS: AMD64 / ARM64

Extract the archive and make the `scribe` binary available in your PATH.

### Option 3: Build from Source

```bash
git clone https://github.com/alan-shabrandi/scribe.git
cd scribe

go build -o scribe ./cmd/scribe
```


## Demo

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

## Quick Start

### 1. Configure your AI provider

For OpenAI:

```bash
scribe config set provider openai
scribe config set api_key YOUR_API_KEY
```

Scribe stores API keys in your operating system's native credential store by default.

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

The `-c` flag automatically copies the generated commit message to your clipboard.

### Supported Providers

- OpenAI
- Anthropic Claude
- Google Gemini
- Ollama

For advanced provider configuration, see the [Configuration](#configuration) section.

## Configuration

Configuration is stored in:

```text
~/.scribe.yaml
```

Common settings:

- `provider`
- `model`
- `style`
- `auto_copy`
- `secret_scan` (default `true`; see [Secret Scanning](#secret-scanning))

`api_key` is deliberately absent from that list: it is stored outside the config file. See [API Key Storage](#api-key-storage).

## Secret Scanning

Before `scribe generate` sends your staged diff to an LLM provider, it scans the diff locally for credentials. If it finds any, it stops, sends nothing, and lists each offending line with its file, line number, and matching rule. The secret itself is masked in that output.

Detected:

- AWS access key IDs and secret access keys.
- GitHub tokens (classic and fine-grained), Slack tokens, and webhook URLs.
- Generic API keys and tokens assigned to names like `api_key` or `client_secret`.
- PEM private keys (RSA, DSA, EC, OpenSSH, PGP).
- Database connection strings with an embedded password (Postgres, MySQL, MongoDB, Redis, AMQP, SQL Server).

Obvious placeholders such as `${DB_PASSWORD}`, `<your-key>`, or `xxxx` are ignored.

If a finding is a false positive, skip the scan for one run:

```bash
scribe generate --skip-secret-scan
```

Or turn it off entirely:

```bash
scribe config set secret_scan false
```

Inspect the current configuration (keys are always masked):

```bash
scribe config show
```

## API Key Storage

Scribe keeps API keys in your operating system's native credential store instead of in plaintext:

| Platform | Store                                        |
| -------- | -------------------------------------------- |
| macOS    | Keychain                                     |
| Windows  | Credential Manager                           |
| Linux    | Secret Service (GNOME Keyring, KWallet, ...) |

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

### Where Scribe looks for a key

Highest precedence first:

1. `SCRIBE_API_KEY` — a deliberate per-shell override.
2. `api_key` in `~/.scribe.yaml` — plaintext, but explicit, so editing the file always has the effect you expect.
3. The OS credential store, keyed by provider.
4. The provider's own variable: `OPENAI_API_KEY` or `GEMINI_API_KEY`.

Because the config file outranks the credential store, `scribe config set api_key` removes a plaintext `api_key` from `~/.scribe.yaml` after storing the new key, so the old one cannot keep being used silently.

### When the credential store is not available

Headless Linux machines, containers, and CI runners often have no Secret Service running. Scribe does not fail there: it falls through to the environment variables above, and `scribe config keyring status` explains what it found. To write a key to the config file anyway:

```bash
scribe config set api_key YOUR_API_KEY --plaintext
```

That file is written with `0600` permissions, but it is still plaintext — anything able to read it can read the key.

## Usage

### CLI

```bash
git add .
scribe generate

# Display help and available commands
scribe --help
scribe config --help
```

### VS Code Extension

Once the extension is installed, you can:

- Press `Ctrl+Alt+C` (`Cmd+Alt+C` on macOS).
- Click the Scribe button in the Source Control panel.
- Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run `Scribe: Generate Commit Message`.

## Git Hook Integration

Install the hook:

```bash
scribe hook install
```

Remove the hook:

```bash
scribe hook uninstall
```

## Ignoring Files

You can create a `.scribeignore` file in the root of your repository to ignore specific files or patterns from being processed by Scribe (similar to `.gitignore`):

```text
# Ignore lockfiles and generated files
*.lock
docs/*.md
vendor/
```

## Performance

Scribe caches responses for identical staged diffs using SHA-256, reducing unnecessary LLM requests.

Cache location:

```text
~/.scribe_cache.json
```

## Project Structure

```text
scribe/
├── cmd/                 # CLI entry points
├── internal/            # Core logic
│   ├── config/           # Configuration management
│   ├── git/              # Git operations
│   ├── llm/              # LLM provider integrations
│   ├── secrets/          # OS Keyring integration
│   └── secretscan/       # Local secret scanning logic
├── vscode-extension/    # VS Code extension source
├── go.mod
└── README.md
```

## Contributing

Issues and pull requests are welcome.

If Scribe is useful to you, consider giving the repository a star.


## License

Released under the MIT License.

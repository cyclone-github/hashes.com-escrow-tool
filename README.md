[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=hashes.com-escrow-tool&theme=gruvbox)](https://github.com/cyclone-github/hashes.com-escrow-tool/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/hashes.com-escrow-tool.svg)](https://github.com/cyclone-github/hashes.com-escrow-tool/issues)
[![License](https://img.shields.io/github/license/cyclone-github/hashes.com-escrow-tool.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/hashes.com-escrow-tool.svg)](https://github.com/cyclone-github/hashes.com-escrow-tool/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/hashes.com-escrow-tool.svg)](https://pkg.go.dev/github.com/cyclone-github/hashes.com-escrow-tool)
[![CI](https://github.com/cyclone-github/hashes.com-escrow-tool/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/hashes.com-escrow-tool/actions/workflows/deps-ci.yml)

# Cyclone's Hashes.com API Escrow Tool

A cross-platform command-line tool written in Go for interacting with the Hashes.com escrow API.

The tool provides an interactive menu for uploading founds, downloading left lists, searching hashes, monitoring escrow jobs, viewing wallet balances, tracking profits and more.

A valid API key from https://hashes.com is required. The Search Hashes feature requires Hashes.com credits.

```
 ######################################################################
#              Cyclone's Hashes.com API Escrow Tool v1.1.4             #
#           github.com/cyclone-github/hashes.com-escrow-tool           #
#            This tool requires an API key from hashes.com             #
#                   'Search Hashes' requires credits                   #
#                     See hashes.com for more info                     #
 ######################################################################

API key verified

Select an option:
1.  Upload Founds
2.  Upload History
3.  Download Left Lists
4.  Search Hashes
5.  Hash Identifier
6.  Wallet Balance
7.  Show Profit
8.  Withdrawal History
9.  Monitor Escrow WebSocket
n.  Enter New API
r.  Remove API Key
c.  Clear Screen
q.  Quit
```

## Installation

Hashes.com Escrow Tool can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/hashes.com-escrow-tool/releases/latest

- Linux: `hashes.com-escrow-tool.bin`
- Windows: `hashes.com-escrow-tool.exe`

### Option 2: Install the latest stable release using Go

If you have Go installed, the following command will automatically download, compile and install the latest stable release of hashes.com-escrow-tool.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/hashes.com-escrow-tool@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install hashes.com-escrow-tool directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/hashes.com-escrow-tool@main
```

### Features:

- Upload Founds
  - Select from file list
  - Paste custom file path
  - Paste hash:plaintext
- Show Upload History
- Download Left Lists
- Search Hashes (requires credits from hashes.com)
- Hash Identifier
- Wallet Balance
- Show Profit
- Withdrawal History
- Monitor Escrow WebSocket
- Automatic WebSocket reconnection
- WebSocket JSON output for external programs
- Saves API key locally in an AES-GCM encrypted key file
- Interactive command-line menu
- Linux and Windows support

#### Upload Founds:

![Upload Founds](https://i.imgur.com/GzRN3lE.png)

### Usage Examples:

| Usage | Command Line |
|---|---|
| Start interactive menu | `hashes.com-escrow-tool` |
| Start escrow WebSocket monitor | `hashes.com-escrow-tool -websocket` |
| Format escrow job JSON using jq | `hashes.com-escrow-tool -websocket \| jq` |
| Pipe escrow job JSON into an external program | `hashes.com-escrow-tool -websocket \| escrow_cracking_bot` |
| Display version information | `hashes.com-escrow-tool -version` |
| Display available command-line options | `hashes.com-escrow-tool -help` |

### Supported Options:

| Flag | Description |
|---|---|
| -websocket | Start directly in escrow WebSocket monitor mode (menu option 9) |
| -version | Displays version information |
| -help | Displays available command-line options |

### API Key:

A valid Hashes.com API key is required to use the escrow tool.

The tool verifies the API key and saves it locally in an AES-GCM encrypted key file.

To manage your API key, use the following menu options:

- `n` - Enter New API
- `r` - Remove API Key

Hashes.com API documentation:

- https://hashes.com/docs

### Escrow WebSocket Monitor:

The WebSocket monitor can be accessed through menu option 9 or started directly using the `-websocket` flag.

```bash
hashes.com-escrow-tool -websocket
```

The monitor automatically reconnects if the WebSocket connection is interrupted.

Escrow job JSON is written to stdout, while diagnostic messages are written to stderr. This allows the JSON output to be piped into external programs for processing.

For formatted JSON output:

```bash
hashes.com-escrow-tool -websocket | jq
```

For integration with an external program:

```bash
hashes.com-escrow-tool -websocket | escrow_cracking_bot
```

### Compile from source:

If you want the latest features and improvements, you can compile hashes.com-escrow-tool directly from source code.

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/hashes.com-escrow-tool.git
cd hashes.com-escrow-tool
```

Compile the binary:

```bash
go build -trimpath -ldflags="-s -w" -o hashes.com-escrow-tool .
```

To compile and install the binary to your Go binary directory:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Changelog:

- https://github.com/cyclone-github/hashes.com-escrow-tool/blob/main/CHANGELOG.md

### Related Projects:

- [hashgen](https://github.com/cyclone-github/hashgen) - High-performance hash generator written in Go
- [spider](https://github.com/cyclone-github/spider) - Web crawler and local wordlist processor
- [pcfg-go](https://github.com/cyclone-github/pcfg-go) - High-performance PCFG password generator and trainer written in pure Go
- [wordlist](https://github.com/cyclone-github/wordlist) - Collection of password recovery wordlists
- [rules](https://github.com/cyclone-github/rules) - Collection of password cracking rules

### Mentions:

- Hashes.com official documentation: https://hashes.com/docs
- Hashpwn forum: https://forum.hashpwn.net/post/76

### Credits:

- Hashes.com Escrow Tool was written by cyclone in Go.
- Inspiration from Plum's Python3 CLI tool: https://github.com/PlumLulz/hashes.com-cli

### License:

See [LICENSE](LICENSE) for licensing information.

If you found this tool to be helpful, please consider giving this repository a star!

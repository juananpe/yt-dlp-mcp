# YouTube Downloader MCP Server

A Model Context Protocol (MCP) server that exposes YouTube video download functionality via [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Project Structure

```
.
├── mcp_server.py     # MCP server implementation (FastMCP)
├── download.py       # Standalone CLI download script
└── requirements.txt  # Python dependencies
```

## Requirements

- Windows 10/11 (macOS and Linux work too, see [macOS / Linux](#macos--linux))
- Python 3.10+ (3.12 recommended)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [FastMCP](https://github.com/jlowin/fastmcp)
- Optional: [ffmpeg](https://ffmpeg.org/), needed only to extract MP3 audio or to merge separate video/audio streams (`bestvideo+bestaudio`)

## Quick Start on Windows

Open this folder in VS Code and use a **PowerShell** terminal (*Terminal → New Terminal*) for every step below.

### 1. Install Python

Download the installer from [python.org](https://www.python.org/downloads/windows/) and, **before clicking Install**, tick **"Add python.exe to PATH"**.

Verify it:

```powershell
python --version
```

If this opens the Microsoft Store instead of printing a version, see [Troubleshooting](#troubleshooting).

### 2. Create the virtual environment and install dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell refuses to run the activation script with a message about `running scripts is disabled`, allow it for this terminal only and try again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Activating the environment is optional: calling `.\.venv\Scripts\python.exe <script>` uses the same interpreter.

### 3. (Optional) Install ffmpeg

Only required for MP3 extraction or for merging `bestvideo+bestaudio`:

```powershell
winget install --id Gyan.FFmpeg -e --accept-source-agreements
```

Open a new terminal and check `ffmpeg -version`. If `winget` is unavailable, download a build from [ffmpeg.org](https://ffmpeg.org/download.html) and add its `bin` folder to `PATH`.

### 4. Register the MCP server in VS Code

VS Code (Copilot agent mode) reads MCP servers from a `.mcp.json` file at the workspace root. Paths must be absolute, so generate the file with your own paths:

```powershell
$json = @"
{
  "mcpServers": {
    "youtubeDownloader": {
      "type": "stdio",
      "command": "$((Resolve-Path .\.venv\Scripts\python.exe).Path -replace '\\','/')",
      "args": ["$((Resolve-Path .\mcp_server.py).Path -replace '\\','/')"]
    }
  }
}
"@
[System.IO.File]::WriteAllText("$PWD\.mcp.json", $json)
```

The generated file looks like this (your user name will differ):

```json
{
  "mcpServers": {
    "youtubeDownloader": {
      "type": "stdio",
      "command": "C:/Users/your-user/yt-dlp-mcp/.venv/Scripts/python.exe",
      "args": ["C:/Users/your-user/yt-dlp-mcp/mcp_server.py"]
    }
  }
}
```

Use forward slashes in JSON paths (or double every backslash: `C:\\Users\\...`); a single backslash makes the JSON invalid.

Then open Copilot Chat, make sure the server is started (**MCP: List Servers** in the Command Palette) and approve the tool the first time it is used.

### 5. Verify it works

In Copilot Chat, switch to **Agent** mode and ask:

```
List the tools you have available for downloading YouTube videos.
```

or simply:

```
Download the video at https://www.youtube.com/watch?v=... in best quality.
```

### macOS / Linux

The same steps apply with a few path changes:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

and the MCP entry points to the venv interpreter:

```json
{
  "mcpServers": {
    "youtubeDownloader": {
      "type": "stdio",
      "command": "/opt/yt_dlp/.venv/bin/python",
      "args": ["/opt/yt_dlp/mcp_server.py"]
    }
  }
}
```

### Using a `settings.json` or a global Copilot config

To make the server available in every workspace, add the same block to your user-level Copilot MCP configuration (`%USERPROFILE%\.copilot\mcp-config.json` on Windows, `~/.copilot/mcp-config.json` on macOS/Linux).

Older VS Code versions use `.vscode/mcp.json` with a `servers` key instead of `mcpServers`. Only one of the two files is needed.

## Available Tools

### `download_video`

Download a YouTube video from a given URL.

| Parameter         | Type   | Default             | Description                                               |
| ----------------- | ------ | ------------------- | --------------------------------------------------------- |
| `url`             | string | _(required)_        | The YouTube video URL to download                         |
| `output_template` | string | `%(title)s.%(ext)s` | Output filename template                                  |
| `format`          | string | `best`              | Video quality/format. Use `bestaudio/best` for audio only |

Downloads are written relative to the working directory of the server process. Pass an absolute path in `output_template` to control where files are saved, for example `C:/Users/your-user/Downloads/%(title)s.%(ext)s`.

**Example usage in chat:**

```
Download the video at https://www.youtube.com/watch?v=... in best quality.
Download the audio from https://www.youtube.com/watch?v=... as MP3.
```

## Standalone Usage

You can also run the download script directly from the command line:

```powershell
.\.venv\Scripts\python.exe download.py
# Then paste the YouTube URL when prompted
```

## Format Options

Common `format` values:

| Value                 | Description                                      |
| --------------------- | ------------------------------------------------ |
| `best`                | Best available video+audio                       |
| `bestvideo+bestaudio` | Best video and best audio separately (needs ffmpeg) |
| `bestaudio/best`      | Audio only (falls back to best if no audio-only) |
| `worst`               | Worst quality (smallest file size)               |
| `mp4`                 | MP4 format only                                  |

See the [yt-dlp format documentation](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#format-selection) for more options.

## Troubleshooting

- **`python` opens the Microsoft Store.** The Windows execution alias is intercepting the command. Go to *Settings → Apps → Advanced app settings → App execution aliases* and turn off `python.exe` and `python3.exe`, then reinstall Python with *"Add python.exe to PATH"* checked. As a workaround, call the interpreter directly: `"$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" --version`.
- **`Activate.ps1 cannot be loaded because running scripts is disabled`.** Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, or skip activation and use `.\.venv\Scripts\python.exe`.
- **`python` is not found inside VS Code terminals.** Close and reopen the terminal, or select the interpreter with *Ctrl+Shift+P → Python: Select Interpreter → `.\.venv\Scripts\python.exe`*.
- **The server does not appear in Copilot Chat.** Validate the file with `Get-Content .mcp.json | ConvertFrom-Json` and check that the paths exist (`Test-Path .\.venv\Scripts\python.exe`). Invalid JSON — usually a single backslash in a path — is the most common cause. Make sure the file has no byte-order mark: some editors add one, while the command in step 4 does not.
- **The tool fails with `ffmpeg not found`.** Install ffmpeg (step 3), or stick to the `best` format, which usually picks a stream that already contains audio and video.
- **Downloads are not where you expected.** Set an absolute `output_template`, as explained in [Available Tools](#available-tools).
- **Downloads fail for some videos.** Update yt-dlp: `.\.venv\Scripts\python.exe -m pip install --upgrade yt-dlp`.
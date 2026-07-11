# MCP Video Downloader

A Model Context Protocol (MCP) server that provides video downloading capabilities 
using yt-dlp. This server allows AI assistants like Claude to download videos from 
various platforms directly to your local filesystem using Docker volumes.

## Features

- 🎥 Download videos from 100+ platforms (YouTube, Vimeo, TikTok, etc.)
- 📐 Quality selection (best, 720p, 480p, 360p)
- 💾 Direct filesystem access — via Docker volumes **or** a plain local directory
- ✅ No file size limitations
- 🐳 Containerized for easy deployment and secure isolated environment
- 🖥️ Runs without Docker for quick local setup (see [Running Without Docker](#running-without-docker-local-install))
- 🔧 Claude Desktop integration ready

## Configuration Options

### Video Quality

- `best` - Highest available quality
- `worst` - Lowest available quality
- `720p` - Maximum 720p resolution (default)
- `480p` - Maximum 480p resolution
- `360p` - Maximum 360p resolution

## Prerequisites

There are two ways to run this server. Pick one:

**Docker (isolated, recommended for deployment):**

- Docker installed and running
- Basic knowledge of file system paths
- Claude Desktop (for MCP integration)
- ~200MB disk space for the Docker image

**Local / without Docker (quick setup, no container):**

- Python 3.13+
- [`uv`](https://docs.astral.sh/uv/) installed (`brew install uv` on macOS)
- Basic knowledge of file system paths
- Claude Desktop (for MCP integration)

See [Running Without Docker](#running-without-docker-local-install) for the local setup.

## File Structure

```
mcp-video-downloader/
├── src/mcp_video_downloader/
│   ├── __init__.py
│   ├── __main__.py
│   └── server.py          # Main MCP server implementation
├── Dockerfile             # Container configuration
├── pyproject.toml         # Python dependencies
├── uv.lock                # Dependency lock file
└── README.md              # This file
```

## Quick Start (Docker)
This guide shows you how to configure the MCP Video Downloader server with 
Claude Desktop using Docker volumes for file access.

> Prefer not to use Docker? Jump to [Running Without Docker](#running-without-docker-local-install).

### Step 1: Choose Your Downloads Directory

First, decide where on your local machine you want downloaded videos to be saved. For example:

- **macOS/Linux**: `/Users/yourusername/Downloads/mcp-videos` or `~/Downloads/mcp-videos`
- **Windows**: `C:\Users\yourusername\Downloads\mcp-videos`

Create this directory if it doesn't exist:

```bash
# macOS/Linux
mkdir -p ~/Downloads/mcp-videos

# Windows (PowerShell)
New-Item -ItemType Directory -Path "C:\Users\$env:USERNAME\Downloads\mcp-videos" -Force
```

### Step 2: Build the Docker Image

Navigate to the MCP Video Downloader project directory and build the Docker image:

```bash
git clone <repository-url>
cd mcp-video-downloader
docker build -t mcp-video-downloader .
```

### Step 3: Configure Claude Desktop

Edit your Claude Desktop MCP configuration file:

#### Configuration File Locations

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/claude/claude_desktop_config.json`

#### Configuration Content

Add the following configuration to your `claude_desktop_config.json` file:

##### For macOS/Linux:

```json
{
  "mcpServers": {
    "mcp-video-downloader": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--volume",
        "/Users/yourusername/Downloads/mcp-videos:/downloads",
        "mcp-video-downloader",
        "--safe-mode"
      ]
    }
  }
}
```

##### For Windows:

```json
{
  "mcpServers": {
    "mcp-video-downloader": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--volume",
        "C:\\Users\\yourusername\\Downloads\\mcp-videos:/downloads",
        "mcp-video-downloader",
        "--safe-mode"
      ]
    }
  }
}
```

**Important**: Replace `yourusername` with your actual username and adjust the path to match your chosen downloads directory.

##### Configuration Explanation

- `--rm`: Automatically removes the container when it stops
- `-i`: Keeps STDIN open for MCP communication
- `--volume`: Mounts your local directory to `/downloads` in the container
- `--safe-mode`: Uses the JSON-safe output wrapper for MCP protocol

### Step 4: Complete Example Configurations

#### macOS Example

```json
{
  "mcpServers": {
    "mcp-video-downloader": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--volume",
        "/Users/jane-doe/Downloads/mcp-videos:/downloads",
        "mcp-video-downloader",
        "--safe-mode"
      ]
    }
  }
}
```

#### Windows Example

```json
{
  "mcpServers": {
    "mcp-video-downloader": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--volume",
        "C:\\Users\\jane-doe\\Downloads\\mcp-videos:/downloads",
        "mcp-video-downloader",
        "--safe-mode"
      ]
    }
  }
}
```

#### Linux Example

```json
{
  "mcpServers": {
    "mcp-video-downloader": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--volume",
        "/home/jane-doe/Downloads/mcp-videos:/downloads",
        "mcp-video-downloader",
        "--safe-mode"
      ]
    }
  }
}
```

### Step 5: Restart Claude Desktop

After saving the configuration file, restart Claude Desktop completely:

1. Quit Claude Desktop
2. Wait a few seconds
3. Restart Claude Desktop

### Step 6: Test the Setup

In a new Claude Desktop conversation, try downloading a video:

```
Please download this YouTube video: https://www.youtube.com/watch?v=VIDEO_ID
```

Claude should be able to use the download_video tool, and the downloaded file will appear in your configured downloads directory.

### Tool Usage Examples

#### Download a video in 720p quality (default)

```
Download this video: https://www.youtube.com/watch?v=VIDEO_ID
```

#### Download in specific quality

```
Download this video in 480p quality: https://www.youtube.com/watch?v=VIDEO_ID
```

#### Download best quality available

```
Download this video in best quality: https://www.youtube.com/watch?v=VIDEO_ID
```

### Local Development

```bash
# Install dependencies with uv
uv sync

# Run the server locally
uv run python -m mcp_video_downloader
```

### Docker Development

```bash
# Build development image
docker build -t mcp-video-downloader:dev .

# Run with volume mount
docker run --rm -it \
  --volume "/path/to/downloads:/downloads" \
  mcp-video-downloader:dev
```

### Troubleshooting

#### Docker Permission Issues (Linux)

If you encounter permission issues on Linux, you may need to run Docker commands with `sudo` or add your user to the docker group:

```bash
sudo usermod -aG docker $USER
```

Then log out and log back in.

#### Downloads Directory Permissions

Ensure the downloads directory has proper write permissions:

```bash
# macOS/Linux
chmod 755 ~/Downloads/mcp-videos

# Windows - usually not needed
```

#### MCP Server Not Starting

1. Check that Docker is running
2. Verify the Docker image was built successfully:
   ```bash
   docker images | grep mcp-video-downloader
   ```
3. Test the Docker container manually:
   ```bash
   docker run --rm -it --volume "/path/to/your/downloads:/downloads" mcp-video-downloader --safe-mode
   ```

#### Files Not Appearing

1. Check that the volume mount path is correct in your configuration
2. Verify the downloads directory exists and has write permissions
3. Test with a simple video download to ensure the tool is working
4. When running without Docker, confirm the resolved downloads directory printed
   on startup matches where you expect files (see [Running Without Docker](#running-without-docker-local-install))

#### "No video formats found!" or "Video unavailable"

This almost always means the bundled `yt-dlp` is out of date — sites change and
older releases stop working. Upgrade it and rebuild if using Docker:

```bash
uv lock --upgrade-package yt-dlp
uv sync
```

See [Keep yt-dlp Up to Date](#keep-yt-dlp-up-to-date-important) for details.

### Security Considerations

- The MCP server only has access to the specific directory you mount
- Downloaded files are saved with standard file permissions
- The Docker container runs with default user privileges
- Consider using a dedicated downloads directory for MCP videos

### Supported Platforms

The MCP Video Downloader supports hundreds of video platforms through yt-dlp, including:

- YouTube
- Vimeo
- Twitch
- Facebook
- Instagram
- TikTok
- And many more

For a complete list, see the [yt-dlp supported sites documentation](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

## Running Without Docker (Local Install)

You can run the server directly on your machine with no container. Instead of a
Docker volume, the server writes downloads to a normal local directory, chosen in
this order of precedence:

1. The `--downloads-dir PATH` command-line flag
2. The `MCP_VIDEO_DOWNLOADS_DIR` environment variable
3. The Docker volume path `/downloads`, if it exists
4. `~/Downloads/mcp-videos` (the default when running on a host)

### Step 1: Install

```bash
git clone https://github.com/velosomarcus/mcp-video-downloader.git
cd mcp-video-downloader

# Create the virtual environment and install dependencies
uv sync
```

### Step 2: Choose Your Downloads Directory

```bash
# macOS/Linux
mkdir -p ~/Downloads/mcp-videos
```

### Step 3: Try It From the Command Line

```bash
# Uses the default (~/Downloads/mcp-videos)
uv run python -m mcp_video_downloader

# Or point it at a specific directory
uv run python -m mcp_video_downloader --downloads-dir ~/Downloads/mcp-videos
```

The server prints the resolved downloads directory to stderr on startup and then
waits for MCP messages on stdin. Press `Ctrl+C` to stop it.

### Step 4: Configure Claude Desktop (Local)

Edit your Claude Desktop config (see [file locations](#configuration-file-locations)
above) and add a server that runs `uv` directly instead of Docker. Replace
`/absolute/path/to/mcp-video-downloader` with the folder you cloned, and set the
downloads directory to your chosen path:

```json
{
  "mcpServers": {
    "mcp-video-downloader-local": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/to/mcp-video-downloader",
        "run",
        "python",
        "-m",
        "mcp_video_downloader",
        "--downloads-dir",
        "/Users/yourusername/Downloads/mcp-videos"
      ]
    }
  }
}
```

If `uv` is not on Claude Desktop's `PATH`, use its absolute path (find it with
`which uv`, e.g. `/opt/homebrew/bin/uv` on Apple Silicon macOS).

Restart Claude Desktop, then test with a prompt like:

```
Please download this YouTube video: https://www.youtube.com/watch?v=jNQXAC9IVRw
```

## Maintenance

### Keep yt-dlp Up to Date (Important)

Video sites (especially YouTube) frequently change how they serve content, which
breaks older `yt-dlp` releases with errors like `No video formats found!` or
`Video unavailable`. The pinned version in `uv.lock` will go stale over time, so
refresh it periodically — and before building a new Docker image:

```bash
# Upgrade only yt-dlp to the latest release and update the lock file
uv lock --upgrade-package yt-dlp
uv sync

# Verify the version
uv run python -c "import yt_dlp; print(yt_dlp.version.__version__)"
```

If you already have the Docker image built, rebuild it after upgrading so the
container ships the newer `yt-dlp`:

```bash
docker build -t mcp-video-downloader .
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with Claude Desktop
5. Submit a pull request

## License
This project is licensed under the MIT License.

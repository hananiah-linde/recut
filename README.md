# recut

A bash CLI tool that automatically detects and removes silent segments from screen recordings using FFmpeg. Designed for the workflow: **Screen Studio export → recut → Descript upload**.

Uses stream copy (`-c copy`) instead of re-encoding, so it runs near-instantly even on large 4K files.

## Requirements

- [FFmpeg](https://ffmpeg.org/) (includes `ffmpeg` and `ffprobe`)

```bash
brew install ffmpeg
```

## Installation

Clone the repo and add it to your PATH:

```bash
git clone <repo-url> && cd recut
chmod +x recut

# Add to PATH (pick one)
export PATH="$PWD:$PATH"            # temporary
ln -s "$PWD/recut" /usr/local/bin/  # permanent
```

Or just run it directly with `./recut`.

## Usage

```
recut <input> [output] [options]
```

If no output filename is given, defaults to `<input>_recut.<ext>`.

### Examples

```bash
# Basic usage
recut ~/Downloads/recording.mp4

# Specify output filename
recut ~/Downloads/recording.mp4 ~/Downloads/final.mp4

# Preview detected segments without cutting
recut ~/Downloads/recording.mp4 --dry-run

# More aggressive silence detection (catch quieter parts)
recut ~/Downloads/recording.mp4 -t -25dB

# Only cut longer pauses (1 second+)
recut ~/Downloads/recording.mp4 -d 1.0

# More padding around cuts for smoother transitions
recut ~/Downloads/recording.mp4 -p 0.3
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `-t, --threshold <dB>` | Silence threshold | `-30dB` |
| `-d, --duration <seconds>` | Minimum silence duration to detect | `0.5` |
| `-p, --padding <seconds>` | Padding kept around each cut boundary | `0.15` |
| `--dry-run` | Show detected segments without cutting | |
| `-h, --help` | Show help | |
| `--version` | Show version | |

### Tuning tips

- **Too much is being cut?** Raise the threshold (e.g. `-t -35dB`) or increase the minimum duration (e.g. `-d 1.0`).
- **Not enough is being cut?** Lower the threshold (e.g. `-t -25dB`) or decrease the minimum duration (e.g. `-d 0.3`).
- **Cuts feel abrupt?** Increase padding (e.g. `-p 0.3`).

## How it works

1. **Detect silence** — runs FFmpeg's `silencedetect` audio filter to find silent ranges
2. **Compute speech segments** — inverts the silence ranges and applies padding at cut boundaries
3. **Extract segments** — pulls each speech segment using `ffmpeg -c copy` (no re-encoding)
4. **Concatenate** — stitches segments together using FFmpeg's concat demuxer

Because it uses stream copy, cuts align to the nearest keyframe. This means cuts may be off by a fraction of a second, which is fine when the next step is Descript for fine editing.

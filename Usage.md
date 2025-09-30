# ⚡ Usage

This page covers how to run **cin-dl** and explains the available options.

---

## Basic Command
The general command format is:

```bash
cin-dl --url <VIDEO_URL> [options]
````

---

## Options

| Option              | Description                                                              | Example                                  |
| ------------------- | ------------------------------------------------------------------------ | ---------------------------------------- |
| `--url <VIDEO_URL>` | URL of the video you want to download (required).                        | `--url "https://cinemana/api/video/123"` |
| `--output <path>`   | Save the file with a custom name or location.                            | `--output ./movies/myfile.mp4`           |
| `--quality <value>` | Choose video quality (e.g., 480p, 720p, 1080p).                          | `--quality 720p`                         |
| `--info`            | Display metadata (title, duration, quality options) without downloading. | `--info`                                 |
| `--help`            | Show all available options.                                              | `--help`                                 |

---

## Show Help

Run the following command for the latest options:

```bash
cin-dl --help
```

Example output:

```
Usage: cin-dl --url <VIDEO_URL> [options]

Options:
  --url       Video URL (required)
  --output    Save path or filename
  --quality   Video quality (480p, 720p, 1080p)
  --info      Show video metadata
  --help      Show help menu
```

---

## Notes

* If no quality is specified, cin-dl will try to download the **best available**.
* If no output is specified, the file will be saved in the current directory.
* `--info` is useful to check available qualities before downloading.

---

➡️ Next: See [Examples](Examples) for real-world commands.

```


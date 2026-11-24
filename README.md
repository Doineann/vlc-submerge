# SubMerge

<p align="center">
  <img src="images/Logo.png" width="180" alt="SubMerge logo" />
</p>

A **VLC 3** Lua extension that merges two external `.srt` subtitle files into one dual-language track. The primary language appears at the bottom in standard text, and the secondary language appears above it in yellow. The merged subtitle will be loaded and activated automatically.

## Gallery

<table role="presentation" align="center">
  <tr>
    <td align="center"><a href="images/00-screenshot-files-before.png"><img src="images/00-screenshot-files-before.png" width="220" alt="Matching .srt files" /></a></td>
    <td align="center"><a href="images/01-screenshot-submerge.png"><img src="images/01-screenshot-submerge.png" width="220" alt="SubMerge dialog" /></a></td>
    <td align="center"><a href="images/02-screenshot-subs.png"><img src="images/02-screenshot-subs.png" width="220" alt="Dual-language subtitles during playback" /></a></td>
    <td align="center"><a href="images/03-screenshot-files-after.png"><img src="images/03-screenshot-files-after.png" width="220" alt="Merged file saved" /></a></td>
  </tr>
  <tr>
    <td align="center"><em>Matching `.srt` files</em></td>
    <td align="center"><em>SubMerge dialog</em></td>
    <td align="center"><em>Dual-language subtitles<br>during playback</em></td>
    <td align="center"><em>Merged file saved</em></td>
  </tr>
</table>

## Usage

The plugin expects the filename of the subtitles to be the same as the video, for example:

`<videoname>.<any-video-extension>`<br>
`<videoname>.<first-language>.srt`<br>
`<videoname>.<second-language>.srt`<br>

Then:

1. Open the video in VLC.
2. Go to **View → SubMerge**.
3. Select your **First language** (primary) and **Second language** (yellow).
4. Click **Merge and load**.

SubMerge saves `<video-name>.<first-language>-<second-language>.srt` next to your video, activates it automatically, and closes the dialog. 

- **Existing files:** Prompts you to **Overwrite** or **Skip** if the merged file already exists.
- **Rescanning:** Click **Refresh** if you add or rename subtitle files while VLC is open.

SubMerge scans the video's folder as well as `Subs`, `Subtitles`, `Subtitle`, and `Sub` subfolders.

## Requirements

- **VLC 3.x** (desktop, opened at least once)
- A **local** video file called `<video-name>.<video-extension>`
- At least two matching `.srt` files formatted as `<video-name>.<language>.srt` (e.g., `movie.en.srt`, `movie.de.srt`, or `movie.en-US.srt`)

## Installation

### Via script

Run the included installer script for your OS, then **restart VLC**:

- **Linux / macOS:** Run `./install.sh` in your terminal.
- **Windows:** Double-click `install.bat`.

### Manual

Copy `submerge.lua` to your VLC extensions folder, then **restart VLC**:

| OS | Extension Directory |
| :--- | :--- |
| **Linux** | `~/.local/share/vlc/lua/extensions/` |
| **macOS** | `~/Library/Application Support/org.videolan.vlc/lua/extensions/` |
| **Windows** | `%APPDATA%\vlc\lua\extensions\` |

## Uninstall

### Via script

Run the included installer script for your OS, then **restart VLC**:

- **Linux / macOS:** Run `./uninstall.sh` in your terminal.
- **Windows:** Double-click `uninstall.bat`.

### Manual

Delete `submerge.lua` from your VLC extensions directory (see above) and restart VLC.

## Troubleshooting

- **SubMerge isn't in the View menu:** Ensure `submerge.lua` is directly inside the `lua/extensions/` folder and completely restart VLC.
- **No subtitles found:** Verify the video is local, filenames match `<video-name>.<lang>.srt`, and click **Refresh**.
- **Subtitles aren't showing:** Enable subtitles in VLC and select the new track under **Subtitle → Subtitle Track**.
- **Dialog stays open after merging:** The file was created, but VLC couldn't auto-load it. Check the `STATUS:` line in the dialog for details.

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) for details.

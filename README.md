# CineXDR Player: open-source components

CineXDR Player uses the FFmpeg and mpv libraries as separate, unchanged DLLs. This page offers their source code, as their licences ask. It does not contain the source code of CineXDR Player itself.

**Download: [Releases](../../releases)**

| File | What it is | Licence |
|---|---|---|
| `FFmpeg-a35157abb9.tar.gz` | Source of the FFmpeg DLLs (n8.1.3-34-ga35157abb9) | LGPL 3.0 or later |
| `mpv-0.42.0.tar.gz` | Source of `libmpv-2.dll` | LGPL 2.1 or later |
| `FFmpeg-baa68e6-inside-libmpv.tar.gz` | Source of the FFmpeg copy inside `libmpv-2.dll` | LGPL |
| `FFmpeg-Builds-c9fe511.tar.gz` | Build scripts for the FFmpeg DLLs. They name the other libraries built into them, and where their source is | MIT |

The DLLs were not built by us. They come from the FFmpeg-Builds project (win64, lgpl-shared, 9 November 2026) and from the mpv project's v0.42.0 release (lgpl). The build scripts are the last public commit before that FFmpeg build. The archives here come unchanged from the projects' own GitHub pages.

## Replacing the libraries

You may replace the DLLs in the `runtime` folder of CineXDR Player with your own compatible builds of the same libraries.

## Projects

- FFmpeg: https://ffmpeg.org
- mpv: https://mpv.io
- FFmpeg-Builds: https://github.com/FFmpeg-Builds/FFmpeg-Builds

FFmpeg is a trademark of Fabrice Bellard. CineXDR Player is not affiliated with these projects.
# Pre-Setup

As a general good practice, servers should be kept up to date with the latest OS updates. Windows versions prior to Windows 10 should obtain the Universal CRT by using Windows Update.

If your server lacks the Universal CRT, you can install [the Visual C++ Redistributable for VS 2015-2019](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads), however, _this is NOT recommended_. Please only do this as a last resort, at your own risk, and only if you know you need to do this.

# Installation
- For Falcon BMS 4.34: place F4DXWrapper's `d3d9.dll` in the server's `Falcon BMS 4.34\bin\x64`
- For Falcon BMS 4.35: place F4DXWrapper's `d3d11.dll` in the server's `Falcon BMS 4.35\bin\x64`

# Server Settings
## -logfps
If a server admin is trying to benchmark server performance, he should consider running Falcon BMS with the `-logfps` command line switch. This will cause BMS to output two files with FPS logging information located in `\User\Logs`:
1. fr_summary.csv
2. framerate.csv
These files are overwritten every time the server is launched with this command line switch.

Having these files enables you to see how BMS recorded its FPS. By comparing two different executions of the same mission, server admins can get an idea as to how much performance gain this DLL is bringing. More FPS is better performance.

## -window and Resolution

- It is highly recommended to run Falcon BMS with the `-window` command line switch. As the server administrator may have to tab out frequently, this should make it much easier.
- Resolution should be set at 1024x768.
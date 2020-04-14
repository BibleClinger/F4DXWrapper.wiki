# vcruntime140_1.dll

If Falcon BMS fails to load with the new F4DXWrapper d3d9.dll because of a missing "vcruntime140_1.dll," this is most likely because:

1. The server is running a version of Windows earlier than Windows 10, and has not run Windows Updates to obtain the Universal CRT. **Solution:** Run Windows Updates.
2. The server is running Windows 10, but the Universal CRT is corrupted.

Running Windows Updates is now covered by the [[Getting Started: Pre-Setup|Getting-Started#Pre-Setup]] instructions.

# Freezing at the Loading Screen

Most likely the server is not frozen. Instead, BMS is reporting that it is in 3D before rendering of the cockpit has begun. This means that F4DXWrapper has detected this change in status and disabled drawing before the server has made it visually into the pit. This is actually a good thing.

If sound is enabled on the server, the server administrator should be able to hear the 3D noises (ie. wind). The server is successfully in 3D.

# Installed on Client and My Screen is Black

This project is intended only for server administrators and server instances that going to remain in RAMP on the ground without flying.

A client that intends to fly can't benefit from installing this DLL directly.
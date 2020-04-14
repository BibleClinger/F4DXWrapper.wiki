# Console Window

If the DLL has been installed and loaded successfully, a console window (a black DOS-like window) should exist when the server is launched. The DLL's method of input and output is this console window. Output from the DLL will appear in the title bar. The title bar of the console window will have the name of the DLL project and the version. In addition, it will have the current draw state.

# Enable/Disable Drawing Manually

Server admins can enable and disable drawing by doing the following:

1. Placing the focus on the aforementioned console window (and NOT the BMS window).
2. Press either [`CTRL+BREAK`] or [`CTRL+C`].

# 

## Freezing at the Loading Screen

Most likely the server is not frozen. Instead, F4DXWrapper has detected that BMS is reporting that it is in 3D before rendering of the cockpit has begun. This means that drawing has been disabled before the server has made it into the pit.

If sound is enabled on the server, the server administrator should be able to hear the 3D noises (ie. wind). The server is successfully in 3D.

## Exiting from 3D

When it comes time to exit the server from 3D, this may be difficult as the server admin will be blind. Nevertheless this can still be done.

1. Ensure that focus is on the BMS window (and NOT the aforementioned console window).
2. Press `ESC->E` to exit, just as if you drawing was enabled.

Drawing will re-enable automatically within 30 seconds (worst case).

If all else fails, and the server admin is hopelessly lost or playing with the Element menu by accident, it is possible to re-enable drawing manually.
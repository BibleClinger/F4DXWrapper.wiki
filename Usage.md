# Console Window

If the DLL has been installed and loaded successfully, a console window (a black DOS-like window) should exist when the server is launched. The DLL's method of input and output is this console window. Output from the DLL will appear in the title bar. The title bar of the console window will have the name of the DLL project and the version. In addition, it will have the current draw state.

# Running a BMS MP Session

## 2D

Nothing has changed in terms of 2D operations. Server admins can host missions however they want in 2D. Drawing is completely functional. This can be a bit hard on the system if a server with no graphics card recons something in the 2D world.

## Loading in 3D

Servers that are hosting Tactical Engagements or Campaigns must be the first in 3D.

Drawing should automatically stop some time during the loading screen before the server appears to enter the 3D world. When the server has entered 3D, if the server has audio still enabled, sounds from the 3D world should still be heard.

The mission can be continued how it normally would.

## Exiting from 3D

When it comes time to exit the server from 3D, this may be difficult as the server admin will be blind. Nevertheless this can still be done.

1. Ensure that focus is on the BMS window (and NOT the aforementioned console window).
2. Press `ESC->E` to exit, just as if you drawing was enabled.

Drawing will re-enable automatically within 30 seconds (worst case) of leaving 3D.

If all else fails, and the server admin is hopelessly lost or playing with the Element menu by accident, it is possible to re-enable drawing manually.

## Enable/Disable Drawing Manually

Server admins can enable and disable drawing by doing the following:

1. Placing the focus on the aforementioned console window (and NOT the BMS window).
2. Press either [`CTRL+BREAK`] or [`CTRL+C`]. Either key combination will work.
F4DXWrapper is an open source D3D wrapper designed for Falcon BMS 4.34 U3, 4.34 U4, and 4.35 servers.

# Installation

- For Falcon BMS 4.34: Place F4DXWrapper's `d3d9.dll` in the server's `Falcon BMS 4.34\bin\x64`
- For Falcon BMS 4.35: Place F4DXWrapper's `d3d11.dll` in the server's `Falcon BMS 4.35\bin\x64`

# How does it work?

1. This DLL intercepts certain function calls from BMS to DirectX, and monitors part of BMS' shared memory.
2. When the server is in 2D, the DLL allows all calls to proceed to DirectX.
3. When the server goes to 3D, the DLL stops passing certain calls to DirectX.
4. When the server goes back to 2D, the DLL resumes allowing all calls to proceed to DirectX.
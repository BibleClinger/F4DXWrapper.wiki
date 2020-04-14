# Background

Although simplified, it is accurate to say that DirectX games draw to the screen by calling DirectX functions. DirectX does the low level actions with respect to the video drivers, enabling the GPU to render according to the intentions of the programmer.

This is a simplified diagram as to how Falcon BMS would draw to the screen normally:

![F4DXWrapper_NormalOperations](https://user-images.githubusercontent.com/58237926/79204433-8ab34a80-7e0a-11ea-9779-6f8da344b7a8.png)

The time it takes for d3d9.dll to perform its own computations and pass on the necessary information to the OS and drivers can be lengthy, especially on older hardware. This used time can drive down the frame rate, sometimes significantly. When Falcon BMS has a low frame rate, performance on the server begins to suffer. If server performance becomes too degraded, unexpected things can begin to happen, and the simulation fidelity becomes degraded.

## Dedicated Servers

Servers generally don't need to draw the game world to the screen. In fact, many games come with dedicated server programs for this very reason. In order to maintain high performance, these dedicated servers don't render anything graphically. Instead of spending time drawing, the server can use that extra time to compute more calculations relating to the game engine.

For stability, Falcon BMS requires the server to enter 3D first prior to all the players due to dependencies on certain legacy sections of 3D world code. Unfortunately Falcon BMS does not have a dedicated server option as of yet. F4DXWrapper is a 3rd party attempt to help mitigate the impact that the graphics code has on server performance.

# Why the New d3d9.dll?

F4DXWrapper's d3d9.dll impersonates the real d3d9.dll to Falcon BMS. When Falcon BMS wishes to draw something to the screen, it sends its intentions to the F4DXWrapper d3d9.dll. F4DXWrapper is able to control what requests get sent from Falcon BMS to the real d3d9.dll.

## Shared Memory and 3D Status

F4DXWrapper d3d9.dll is able to read from Falcon BMS' shared memory, which is public to all programs. In this shared memory, Falcon BMS says when it is in 3D and when it is not in 3D.

## Drawing in 2D; Not Drawing in 3D

When Falcon BMS is in 2D, F4DXWrapper's d3d9.dll sends the draw requests from Falcon BMS to the real d3d9.dll. This results in normal drawing operations.

When Falcon BMS is in 3D, F4DXWrapper's d3d9.dll ceases to send these requests. As far as Falcon BMS is concerned, it thinks it's finishing drawing in record time and receiving a boost in FPS. It has no idea that its drawing requests are being discarded. This enables the server to focus more resources on the simulation aspects, such as AI calculations and network code.

A simplified diagram of how the new dll works is provided here:

![F4DXWrapper_NewOperations](https://user-images.githubusercontent.com/58237926/79204444-8d15a480-7e0a-11ea-8eb4-ce547d810ba2.png)
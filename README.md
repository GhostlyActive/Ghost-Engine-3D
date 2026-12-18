# Ghost Engine 3D

A small 3D engine for Windows, written in C+&NoBreak;+ with DirectX 11. It loads a 3D model from a file, covers it with a texture and lights it, and you can fly around it with a camera.

<p align="center">
  <img src="Media/Ghost_Engine_3D_Mesh.gif" width="690" alt="The camera flies towards a temple made of marble, goes up the steps and moves through it between the columns"><br>
  Watch the <a href="https://www.youtube.com/watch?v=ZwqW2sLskIs">first part</a> or the <a href="https://www.youtube.com/playlist?list=PLcM3ti5Eo5i8KT7U_PYS-lkBVErrjgMPQ">whole series</a> on YouTube
</p>

No finished engine like Unity or Unreal is used here. The window, the camera, the drawing and the controls are all part of the code, and DirectX only provides the connection to the graphics card. The engine was made from January to March 2021.

[What it can do](#what-it-can-do) · [How a picture is made](#how-a-picture-is-made) · [Controls](#controls) · [Building it](#building-it) · [Code overview](#code-overview) · [Sources](#sources)


## What it can do

| Feature        | What it does                                                                 |
| -------------- | ---------------------------------------------------------------------------- |
| 3D models      | Loads models from `.obj` files, which most 3D programs can write             |
| Textures       | Puts an image on the surface of the model                                    |
| Light          | Basic light from all sides, and light from one direction                     |
| Camera         | Moves and turns in all directions, and speeds up and slows down smoothly     |
| User interface | Small windows with sliders for the camera and the light, and a frame counter |
| Window         | Can be resized, and the picture adapts                                       |

<p align="center">
  <img src="Media/Ghost_Engine_Light.gif" width="640" alt="The temple on a black background. Sliders at the top change the direction of the light, then the strength and the color of the basic light."><br>
  <sub>The light can be changed while the engine is running</sub>
</p>

The engine grew step by step. It began with colored shapes, then came the first texture and the user interface, and after that 3D models and light:

<p align="center">
  <img src="Media/Pyramid_1.PNG" width="200" alt="A pyramid with a different color at each corner">
  <img src="Media/Cube_2.PNG" width="200" alt="A cube with a different color at each corner">
  <img src="Media/Cube_Texture.PNG" width="200" alt="A cube with the photo of a jellyfish on every side">
  <img src="Media/Cube_GUI.PNG" width="200" alt="The same cube, with small windows for the frame counter and the camera in the corner">
</p>


## How a picture is made

<p align="center">
  <img src="Media/Rendering_Steps.png" alt="The same temple in four steps. 1: only the lines between the corners. 2: a gray picture in which near parts are bright and distant ones are dark. 3: the temple with a marble texture. 4: the finished temple, with a bright front and dark sides."><br>
  <sub>The four steps, shown with the temple from this repository and calculated with the formulas of the engine</sub>
</p>

This happens for every single frame:

1. **Corners:** A model consists of triangles. The file lists their corners, each with a position, a point on the texture and the direction in which the surface faces. The vertex shader, a small program on the graphics card, multiplies every position by three matrices. The first one places the model in the world. The second one moves the world so that the camera is in the middle. The third one makes distant things smaller.
2. **Depth:** The graphics card fills the triangles with pixels. For every pixel, the depth buffer remembers how far away it is. A triangle that is further away than that is not drawn.
3. **Texture:** The pixel shader is a second small program that runs once for every pixel. It starts by looking up the color in the texture.
4. **Light:** The more directly a surface faces the light, the brighter it gets:

```
color = texture × (basic light + 2 × directional light)
```

The directional light is 1 if the surface faces the light, and 0 if it is turned away from it. The basic light makes sure that the other side is not completely black.

The new picture is drawn in a hidden buffer and shown when it is complete. This is called a swap chain, and it prevents half-finished pictures on the screen. Both shaders are short and easy to read: [`VertexShader.hlsl`](Ghost_Engine_3D/VertexShader.hlsl) and [`PixelShader.hlsl`](Ghost_Engine_3D/PixelShader.hlsl).


## Controls

| Keys                            | Camera                   |
| ------------------------------- | ------------------------ |
| `W` and `S`                     | Forward and backward     |
| `A` and `D`                     | Left and right           |
| `Q` and `Y`                     | Up and down              |
| `O` and `P`                     | Turn left and right      |
| `I` and `K`                     | Look up and down         |
| Mouse, right button held        | Left, right, up and down |

The keys are arranged for a German keyboard, where `Y` is next to `X`. The camera does not start and stop abruptly. Its speed increases while you hold a key, and decreases after you let go.

The windows at the top contain sliders for the position of the camera, the color and strength of the basic light, and the direction of the other light.


## Building it

You need Windows and Visual Studio 2019 with the workload *Desktop development with C+&NoBreak;+*. All libraries are included in this repository.

1. Clone the repository and open [`Ghost_Engine_3D/DirectXGame.sln`](Ghost_Engine_3D/DirectXGame.sln).
2. Select **Debug** and **x64** at the top. The other configurations are not set up for the libraries.
3. Press F5.

**Using your own model:** The engine loads the file [`temple.obj`](Ghost_Engine_3D/Graphics/Objects/temple.obj) when it starts. It is a simple temple that looks similar to the one in the videos. Replace it with your own model, but keep the name. The file must contain a single object with texture coordinates and normals. In Blender, for example, both can be selected when you export it. If the file is missing, the engine crashes.

To use another file name or another texture, change the two paths in `AppWindow::onCreate` in [`AppWindow.cpp`](Ghost_Engine_3D/AppWindow.cpp).


## Code overview

All files are in the folder [`Ghost_Engine_3D`](Ghost_Engine_3D):

| File                                                                                                             | Content                                                  |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [`AppWindow.cpp`](Ghost_Engine_3D/AppWindow.cpp)                                                                 | Loads everything at the start and draws the frames       |
| [`Window.cpp`](Ghost_Engine_3D/Window.cpp)                                                                       | Window, and messages from Windows such as key presses    |
| [`GraphicsEngine.cpp`](Ghost_Engine_3D/GraphicsEngine.cpp)                                                       | Connection to the graphics card, creates all other parts |
| [`DeviceContext.cpp`](Ghost_Engine_3D/DeviceContext.cpp)                                                         | Sends the drawing commands                               |
| [`SwapChain.cpp`](Ghost_Engine_3D/SwapChain.cpp)                                                                 | Picture buffers and depth buffer                         |
| [`MeshModel.cpp`](Ghost_Engine_3D/MeshModel.cpp)                                                                 | Loads the model                                          |
| [`TextureShader.cpp`](Ghost_Engine_3D/TextureShader.cpp)                                                         | Loads the texture                                        |
| [`Input.cpp`](Ghost_Engine_3D/Input.cpp)                                                                         | Keyboard, mouse and the movement of the camera           |
| [`Matrix4x4.h`](Ghost_Engine_3D/Matrix4x4.h)                                                                     | Calculations with matrices                               |
| [`VertexShader.hlsl`](Ghost_Engine_3D/VertexShader.hlsl), [`PixelShader.hlsl`](Ghost_Engine_3D/PixelShader.hlsl) | The programs for the graphics card                       |

A good starting point is `AppWindow::onUpdate`. It shows one complete frame from the first to the last command.


## Sources

The foundation follows the [C+&NoBreak;+ 3D Game Tutorial Series](https://github.com/PardCode/CPP-3D-Game-Tutorial-Series) by PardCode, from the window to the swap chain, the buffers, the shaders and the transformations. The second source was the book *Introduction to 3D Game Programming with DirectX 11* by [Frank D. Luna](http://www.d3dcoder.net/).

Three libraries are used: [Dear ImGui](https://github.com/ocornut/imgui) for the user interface, [DirectXTex](https://github.com/microsoft/DirectXTex) for textures, and [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) for 3D models.


## License

The project is released under the [MIT License](LICENSE), like the tutorial it is based on. The libraries are under the MIT License as well, and their license texts are in their folders.

# Window
The `Window` class is used for many functions/methods.

## Extra Methods
`bool WindowShouldClose()` - Returns if the game window should be open or not.

`void SetWindowShouldClose(bool value)` - Close the window.

`int GetWidth()` - Get the width of the window.

`int GetHeight()` - Get the height of the window.

`GLFWwindow* GetWindow()` - Get the window object.

`void FillColor(float r, float g, float b, float a)` - Change the background color of the window.

`void Update()` - Updates the gameloop. Uses shader, swaps buffers and get the window events like dragging, closing, ect.

`void Destory()` - Terminates GLFW
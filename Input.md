# Input
The `Input.h` file contains a namespace called `Input` to get user input.

## Key Input

Using `Input.h` It is quite easy to get input of the keyboard. In the `Input` namespace there is a function called `IsKeyPressed(Window window, int keyCode)` this takes the `window` object in `Game.cpp` and a key code which can be easily retrieved from the definitions set up `GAME_KEY_(key)`

Example:
```
if (Input::IsKeyPressed(window, GAME_KEY_TAB))
{
    std::cout << "tab key pressed!" << std::endl;
}
```

## Mouse Input

Using `Input.h` It is quite easy to get input of the mouse. In the `Input` namespace there is a function called `IsMouseButtonPressed(window, int mouseCode)` this takes the `window` object in `Game.cpp` and a mouse code which can be easily retrieved from the definitions set up `GAME_MOUSE_(mouse button number)`

Example:
```
if (Input::IsMouseButtonPressed(window, GAME_MOUSE_BUTTON_1))
{
    std::cout << "left mouse button pressed!" << std::endl;
}
```

##### Mouse Position
To get the mouse position it is in the `Input` namespace and the function returns a `double` the function is `GetCursorX(Window window)`
Example:
```
std::cout << Input::GetCursorX(window) << " " << Input::GetCursorY(window) << std::endl;
```
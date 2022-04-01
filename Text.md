# Text
The `Text` class stores positions, scaling and color when drawing geometry that is the main reason of them.

## Create and Drawing Text
##### Step one
The first step is to create a 'Text' object using the constructor looks something like this: `Text(glm::vec2 position, std::string fontPath, Window window) : x(position.x), y(position.y)` note that `glm` is already included therefore for that reason it is unnecessary to include the header files for it. Here is an example of what this might look like:
```
Text text(glm::vec2(10.0f, 10.0f), "res/fonts/Orbitron/Orbitron-VariableFont_wght.ttf", window);
```
##### Step Two
The next step is the draw the text using the method: `Draw(glm::vec4 color, float scale, std::string text, Window window)` which is very straight forward. Example:
```
text.Draw(glm::vec4(255.0f, 255.0f, 255.0f, 255.0f), 0.5f, "Hello, world!", window);
```
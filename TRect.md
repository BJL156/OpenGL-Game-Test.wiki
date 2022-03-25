# TRect
The `RRect` class stores positions, scaling and color when drawing geometry that is the main reason of them.

## Creating and Drawing Textured Entities
##### Step One
Step one is to create a new instance of the `TRect` class. The constructor look like this: `TRect(glm::vec2 position, glm::vec2 scale)` and also there is no need to include `glm` as it is already included in the header file.
This is an example:
```
TRect r1(glm::vec2(0.0f, 0.0f), glm::vec2(100.0f, 100.0f));
```

##### Step Two
the next step is to load a texture this can be done by using the `textureRenderer` in the window class (this should not be called in the game loop): `window.textureRenderer.LoadTexture(const char* textureName)`
Example:
```
window.textureRenderer.LoadTexture("res/textures/dirt.jpg", "dirt");
```

##### Step Three
The final step is to draw the Rect using the method `Draw(glm::vec4 color, int textureUnit, Window window)` and the `textureUnit` is found with the method: `window.textureRenderer.GetTexture(const char* textureName)` and this method should be called in the game loop.
```
r1.Draw(glm::vec4(255.0f, 255.0f, 255.0f, 255.0f), window.textureRenderer.GetTexture("dirt"), window);
```

## Extra Methods

`IsColliding(Rect otherRect)` is used to check if one `Rect` is colliding with another. Here is an example:
```
if (r1.IsColliding(r2))
    {
        // do stuff
    }
```
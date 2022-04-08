# Sound
The `Sound` class plays audio.

## Playing Sound
All that is needed to play a sound is the method that is from the 'soundEngine' the sound engine is a public variable in the `Window` class: `Play(filePath, repeat = false);`

**note that this method should not be constantly called**

## Example
```
Window window(860, 600, "OpenGL C++ Game");

window.soundEngine.Play("res/audio/LupusNocte.mp3", true);
```

## Extra Methods
`SetVolume(float volume);` - Set that volume of the sound (from 0.0f to 1.0f)



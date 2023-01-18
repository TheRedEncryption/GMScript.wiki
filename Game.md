###### Represents a game

<table>
<tr>
<td>

### [Properties](#properties)
- canvas
- scenes
- currentScene
- left, right, top, and bottom
- backgroundColor
</td>
<td>

### [Methods](#methods)
- createCanvas
- createScene
- updateScene
- onStep
</td>
</tr>
</table>

### Properties
**.canvas**
###### The HTML canvas the game is being played on.
###### Type: [HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement)
**.scenes**
###### The scenes array containing all game scenes.
###### Type: [Scene](Scene)
**.currentScene** 
###### the Scene object the game is currently showing
**.left, .top, .right, .bottom** 
###### the left, top, right, or bottom of the canvas
**.backgroundColor** 
###### the background color of the canvas

### Methods
**.createCanvas()**
###### Creates a default canvas for the Game object
###### Returns: [HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement)
**.createScene()**
###### Creates a default, undefined Scene object
###### Returns: [[Scene]](Scene)
**.updateScene()** 
###### Updates the current scene in the Game object
**.onStep(function, stepsPerSecond)** 
###### Runs the provided function a set amount of times per second
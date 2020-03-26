```java
GameView extends android.view.View
```
**GameView** is the game drawing area. It can be used to draw and destroy [Scenes](Scene)

#### Usage
```java
GameView game = new GameView(android.content.Context);
```

### Methods

#### drawScene([Scene](Scene))
Destroy the current [Scene](Scene) and draw the new in to the screen.

#### destroyScene()
Just destroy the current [Scene](Scene).

#### getCanvas()
Retuns the game canvas;
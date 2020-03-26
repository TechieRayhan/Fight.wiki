```java
class Scene implements object.Drawable, object.Destroyable, object.Updateable
```
See:
* [object.Drawable](object.Drawable)
* [object.Destroyable](object.Destroyable)
* [object.Updateable](object.Updateable)

A **Scene** is a drawing space.
#### Usage
```java
Scene scene = new Scene(Canvas);
```
```java
GameView.drawScene(new Scene(Canvas));
```
### Methods

#### draw()
_This function was implemented by [object.Drawable](object.Drawable)_

#### destroy()
_This function was implemented by [object.Destroyable](object.Destroyable)_

#### update()
_This function was implemented by [object.Updateable](object.Updateable)_
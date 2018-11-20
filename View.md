In this section we'll explore a few of the extensions on the ui and view components included on this Pod.

# Animation
The following functions are extensions of the UIView class. 

### fadeTransition
This function adds a fading layer animation to the view, it receives the time interval in wich the animation will take place, it should be used right before the update of the view contents.

```swift
self.view.fadeTransition(10.0)
```

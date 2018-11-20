In this section we'll explore a few of the extensions on the ui components included on this Pod.

# Activity Indicator
The following functions are extensions of the Activity Indicator view component. 

### fadeTransition
This function adds a fading layer animation to the view, it receives the time interval in wich the animation will take place, it should be used right before the update of the view contents.

```swift
self.view.fadeTransition(10.0)
```
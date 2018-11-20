In this section we'll explore a few of the extensions on the ui and view components included on this Pod.

# Animation
The following functions are extensions of the UIView class. 

### fadeTransition
This function adds a fading layer animation to the view, it receives the time interval in wich the animation will take place, it should be used right before the update of the view contents.

```swift
self.view.fadeTransition(10.0)
```

***
# Layout
There's a few utility functions included on the pod that helps with some layout features.

### getTopSafeArea
This function extends the UIViewController class, it returns a CGFloat with the top area information.

```swift
class ViewController: UIViewController {
     let top = self.getTopSafeArea()
}
```

### isIphoneX
This is a variable extended from the UIDevice class, and it's set to true if the current device is a iPhone X.

```swift
class ViewController: UIViewController {
     let iphoneX = UIDevice.isIphoneX
}
```

### isSimulator
This is a variable extended from the UIDevice class, it returns true if the current device is actually a simulator.

```swift
class ViewController: UIViewController {
     let simulator = UIDevice.isSimulator
}
```








 
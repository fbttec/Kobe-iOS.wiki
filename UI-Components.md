In this section we'll explore a few of the extensions on the ui components included on this Pod.

# Activity Indicator
The following functions are extensions of the Activity Indicator view component. 

### fadeTransition
This function adds a fading layer animation to the view, it receives the time interval in wich the animation will take place, it should be used right before the update of the view contents.

```swift
self.view.fadeTransition(10.0)
```

***
# UILabel
The following functions are extensions of the UILabel component.

### setCharacterSpacing
This function alters the space amongst characters of the UILabel text.

```swift
  let label = UILabel()
  label.text = "some random text"
  label.setCharacterSpacing(1.0)
```

### setLineSpacing
This function alters the space amongst lines of the UILabel text.

```swift
  let label = UILabel()
  label.text = "some random text\nanother random text"
  label.setLineSpacing(lineSpacing: 1.0, lineHeightMultiple: 2.0)
```
***
# UIKeyboard
Exists a protocol, wich you can conform to in your viewControllers, that has some helper functions.

### registerForKeyboardNotifications
This function registers the current viewController to receive notifications from keyboard actions. More specifically the `keyboardWillShowNotification` and the `keyboardWillHideNotification` actions.

```swift
class ViewController: UIViewController, Keyboardable {
  self.registerForKeyboardNotifications()
}
```

### deregisterFromKeyboardNotifications
This function deregisters the current viewController to receive notifications from keyboard actions. More specifically the `keyboardWillShowNotification` and the `keyboardWillHideNotification` actions.

```swift
class ViewController: UIViewController, Keyboardable {
  self.deregisterFromKeyboardNotifications()
}
```

***
# UIColor
The UIColor class has been extended to include a convenience init in wich you cans pass in a `String` with the HEX name of the desired color.

```swift
class ViewController: UIViewController {
  let color = UIColor(hexString: "#FFFFFF")
}
```

***
# UIButton
There's an extended function on the UIButton class that can easily change the background color of the button on a specific state.

```swift
class ViewController: UIViewController {
   let button = UIButton()
   button.setBackgroundColor(color: UIColor.white, forState: UIControl.State.focused)
}
```

# GradientButton
There's also a new version of UIButton that is the `GradientButton`. This type of button is built to have a gradient background set on the horizontal or on the diagonal. It also has it's properties set conforming the `@IBInspectable` notation. 

![](https://github.com/fbttec/Kobe-iOS/blob/refactor/Example/docs/gradient_button.png)

***
# UIAlert
The UIViewController has been extended in order to display alerts in a more ease way. Below you can have more details on these specific functions.

### displayAlert
This method has two possibilities of input parameters, wich you can see on the below list, and it's result is a alert view presented on top of your viewController.

Input parameters:
* Title : String ( optional )
* Message : String ( required )
* Action : UIAlertAction ( optional )

Return values:
* Void

```swift
class ViewController: UIViewController {
  let action: UIAlertAction = UIAlertAction(title: "ok", style: UIAlertAction.Style.default)
  self.displayAlert(title: "some alert", message: "some message", action: action)
}
```

### displayConfirmationAlert
This method has two possibilities of input parameters, wich you can see on the below list, and it's result is a alert view presented on top of your viewController. Notice that in this case the UIAlertAction is required since it's the handler for the `ok` option of your confirmation controller.

Input parameters:
* Message : String ( required )
* okTitle : String ( optional )
* CancelTitle : String ( optional )
* Action : UIAlertAction ( required )

Return values:
* Void

```swift
class ViewController: UIViewController {
   let action : UIAlertAction = UIAlertAction(title: "a", style: UIAlertAction.Style.default) { 
         (action) in
            foo()
   }
  self.displayAlert(title: "some alert", message: "some message", action: action)
}
```

***
# UITextView
There's an extended variable on the UITextView named `placeholder`, by setting this value your textView will automatically receive a gray text placeholder wich will automatically adjusts itself to the view.

```swift
class ViewController: UIViewController {
 override func viewDidLoad() {
   let text : UITextView = UITextView(frame: self.view.bounds)
   text.placeholder = "this is a placeholder text"
   self.view.addSubview(text)
 }
}
```

***
# PickerImageController
The PickerImageController is a utility ViewController that has the function of getting images from the users's photo collection or the camera, it's very important to set the `imageClosure` variable since it's called on the user selection of 


```swift
class ViewController: UIViewController {
 override func viewDidLoad() {
     let imagePicker : PickerImageController = PickerImageController()
     imagePicker.imageClosure = {(image : UIImage?) in foo() }
     self.present(imagePicker, animated: true) {
        bar()
     }
 }
}
```

***
# GradientView
The GradientView is a new component extended from the UIView in wich there's a gradient background, the background can be set in diagonal or horizontal, plus you can set the colors of it using the Storyboard since it's properties conforms to the IBInspectable annotation.

![](https://github.com/fbttec/Kobe-iOS/blob/refactor/Example/docs/gradient_view.png)

***
# UIView
The UIView has been extended to have a few more design options avaliable in an ease way, can set the new properties using the Storyboard since it conforms to the IBInspectable annotation. On the screenshoot below you can see a few of these properties.

![](https://github.com/fbttec/Kobe-iOS/blob/refactor/Example/docs/view_extended.png)







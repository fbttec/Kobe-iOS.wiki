In this section we'll explore a few of the extensions on the primitive types that's included on this Pod.

# String
The primitive string type has the following extended functions.

### toDate
This function converts a string to a optional date object, the actual supported date format is `yyyy-MM-dd'T'HH:mm:ss.SSSZZZZZ`.

```swift
class ViewController: UIViewController {
        let dateString = ""2018-10-01'T'12:30:40.970ZZZZZ""
        let date = dateString.toDate()!
}
```

## Stringable protocol
In the string type we have the `Stringable` protocol. This protocol adds two functions to it's parent.

### isValidEmail
This function receives a string as parameter and verifies if it corresponds to an e-mail address, accordingly to the following regular expression `[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}`. It's usage is very simple as we can see below.

```swift
class ViewController: UIViewController, Stringable {
        let email = "an@email.com"
        let isValid = isValidEmail(email: email)
}
```

### isPasswordValid
This function receives a string, and returns a boolean corresponding to the minimal size of the string, wich currently is 5.

```swift
class ViewController: UIViewController, Stringable {
        let password = "12345"
        let isValid = isPasswordValid(password: password)
}
```

***
# Int
The int type has the following extended functions.

### asWord
The `asWord` function returns a string with the spelling of the integer number.
```swift
class ViewController: UIViewController {
        let number = 100
        let numberSpelled = number.asWord()
}
```

***
# Double
The double type has the following extended functions.

### formatPoints
The this function returns a string with the correct formatting to the thousand and million separators.
```swift
class ViewController: UIViewController {
        let number = 1000.00
        let numberFormated = number.formatPoints()
}
```

***
# Date
The date type has the following extended functions.

### daysBetween
The this function returns a int that represents the amount of days between the provided date and the date passed in the parameters.

```swift
class ViewController: UIViewController {
        let tomorrow = Calendar.current.date(byAdding: .day, value: 1, to: Date().noon)!
        let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: Date().noon)!
        let numOfDays = tomorrow.daysBetween(yesterday)
}
```

### hoursBetween
The this function returns a int that represents the amount of hours between the provided date and the date passed in the parameters.

```swift
class ViewController: UIViewController {
        let tomorrow = Calendar.current.date(byAdding: .day, value: 1, to: Date().noon)!
        let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: Date().noon)!
        let numOfDays = tomorrow.hoursBetween(yesterday)
}
```

### truncateDate
The this function returns a date formatted with only the day, month and year information.

```swift
class ViewController: UIViewController {
        let tomorrow = Calendar.current.date(byAdding: .day, value: 1, to: Date().noon)!
        let numOfDays = tomorrow.truncateDate()
}
```

***
# Struct
The following structs are included on the pod.

### Messages
```swift
public struct StringMessages {
    public static var okButton = "Ok"
    public static var cancelButton = "Cancel"
    public static var takePhoto = "Take Photo"
    public static var choosePhoto = "Choose Photo"
}
```

***
# Enum
The following enums are included on the pod.

### Result
```swift
public enum Result<T> {
    case success(T)
    case failure(Error)
}
```





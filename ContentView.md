This is the single page of the app that the user actually accesses. The other screens are contained within this one.

This screen contains the following elements:

* A VStack, with the background colour `bg`
    * [[CalcScreen]]—has `appData.value` passed as a parameter, and horizontal padding.
    * [[Keyboard]]—has `buttonSize` and `spacing` passed as parameters, which are class properties of this screen.

The ContentView structure also contains:

* `buttonSize: CGFloat = 75.0` a constant property used to specify the size of CalcButtons
* `spacing: CGFloat = 10.0` a constant property used to specify the space between CalcButtons
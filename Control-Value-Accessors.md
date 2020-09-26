Reactive Forms introduces **ControlValueAccessor** as a mechanism to convert control's *value* data type to an UI data type and vice versa. It acts as a brigde beetwen controls and UI reactive widgets.

For example supose you have the following definition:
```dart
final form = fb.group({
  'quantity': FormControl<int>(value: 0),
});
```
And you want to bind the *quantity* control to a **ReactiveTextField**:
```dart
ReactiveTextField(
  formControlName: 'quantity'
),
```
How is possible that the text field show the number and also let you write any digits as simple text and it updates the *control* with the correct **int** number? The answer is the **ControlValueAccessor**.

By default all reactive widgets use a *Control Value Accessor* to read and write values from the *control*.  

When a control value accessor is not provided to a **ReactiveTextField** its try to determine the implementation that best fits the target *control* data type.

**Reactive Forms** includes some default control value accessor implementations:
* DefaultValueAccessor
* DoubleValueAccessor
* IntValueAccessor
* DateTimeValueAccessor
* TimeOfDayValueAccessor
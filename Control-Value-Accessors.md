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

By default all reactive widgets use a control value accessor to read and write values from the *control*.
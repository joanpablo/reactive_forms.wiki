Reactive Forms introduces **ControlValueAccessor** as a mechanism to convert control's *value* data type to an UI data type and vice versa. It acts as a brigde beetwen controls and UI reactive widgets.

For example supose you have the following definition:
```dart
final form = fb.group({
  'quantity': FormControl<int>(value: 0),
});
```
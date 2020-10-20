# Migrate from 1.x to 2.x

Events renamed:

- In **AbstractControl**
  - *onValueChanged* to **valueChanges**
  - *onStatusChanged* to **statusChanges**
  - *onTouched* to **touchChanges**  

- In **FormGroup** and **FormArray**
  - *onCollectionChanged* to **collectionChanges**

- In **FormControl**
  - *onFocusChanged* to **focusChanges**  

All events are now **Streams** so previous codes like the following one:

```dart
final control = FormControl<String>();

// listen to control changes
control.onValueChanged.addListener((){
  // must access the control to get the value 
  print(control.value);
});

control.value = 'Hello Reactive Forms!';
```

converts now to:

```dart
final control = FormControl<String>();

// listen to control changes
control.valueChanges.listen((String value){
  // the value arrives from the arguments :)
  print(value);
});

control.value = 'Hello Reactive Forms!';
```

# Migrate From 2.x to 3.x

Set a value directly to a **FormControl** from code do not marks the control as **touched**,
you must explicitly call **FormControl.markAsTouched()** to show up validation messages in UI. Example:

```dart
set name(String newName) {
  final formControl = this.form.control('name');
  formControl.value = newName;
  formControl.markAsTouched();// if newName is invalid then validation messages will show up in UI
}
```
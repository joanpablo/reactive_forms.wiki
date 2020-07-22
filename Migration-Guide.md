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

All events are now **Streams** so the following code:

```dart
final control = FormControl<String>();

control.onValueChanged.addListener((){
  print(control.value);
});
```

converts to:

```dart
final control = FormControl<String>();

control.valueChanges.listen((String value){
  print(value);
});
```
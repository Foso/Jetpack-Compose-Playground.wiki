<p align="left">
  <img src ="https://github.com/Foso/Jetpack-Compose-Playground/blob/master/docs/screenshots/CheckboxDemo.png" height=500 />
</p>

```kotlin
@Composable
fun CheckBoxDemo() {
    MaterialTheme {
        val checkedState = +state { true }
        Checkbox(
            checked = checkedState.value,
            onCheckedChange = { checkedState.value = it }
        )
    }
}
```
<p align="left">
  <img src ="https://github.com/Foso/Jetpack-Compose-Playground/blob/master/docs/screenshots/SwtichDemo.png" height=500 />
</p>


```kotlin
@Composable
fun SwitchDemo() {
    MaterialTheme {
        val checkedState = +state { true }
        Switch(
            checked = checkedState.value,
            onCheckedChange = { checkedState.value = it }
        )
    }
}
```
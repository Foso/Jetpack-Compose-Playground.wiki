# I moved the wiki to a Github Page https://foso.github.io/Jetpack-Compose-Playground/material/checkbox/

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
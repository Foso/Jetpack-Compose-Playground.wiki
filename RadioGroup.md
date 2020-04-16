# I moved the wiki to a Github Page https://foso.github.io/Jetpack-Compose-Playground/material/radiogroup/
<p align="left">
  <img src ="https://raw.githubusercontent.com/Foso/Jetpack-Compose-Playground/master/docs/images/material/radiogroup/RadioGroupExample.png" height=500 />
</p>

```kotlin
@Composable
fun RadioGroupSample() {
    MaterialTheme {
        val radioOptions = listOf("A", "B", "C")
        val (selectedOption, onOptionSelected) = +state { radioOptions[0] }
        RadioGroup(
            options = radioOptions,
            selectedOption = selectedOption,
            onSelectedChange = onOptionSelected
        )
    }
}
```
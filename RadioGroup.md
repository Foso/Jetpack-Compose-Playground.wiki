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
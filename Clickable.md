Childrens of Clickable will become clickable
 
```kotlin
@Composable
fun ClickableSample() {

    val count = +state { 0 }
    Clickable(onClick = { count.value += 1 }) {
        // content that you want to make clickable
        Text(text = "You have clicked this text: "+count.value.toString())
    }
}

```
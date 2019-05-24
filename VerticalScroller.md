# VerticalScroller

```kotlin
@Composable
fun VerticalScrollerDemo() {
    CraneWrapper {
        MaterialTheme {
            VerticalScroller {
                //Only one child is allowed in a VerticalScroller
                Column {
                    for (i in 0..6) {
                        Text(text = "Hello World!", style = +themeTextStyle { h1 })
                    }
                }
            }
        }
    }
}
```
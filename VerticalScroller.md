# VerticalScroller
https://github.com/Foso/Jetpack-Compose-Playground/blob/master/compose/src/main/java/de/jensklingenberg/jetpackcomposeplayground/samples/layout/ScrollerExample.kt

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
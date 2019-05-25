# VerticalScroller
When an app has layout content that might be longer than the height of the device and that content should be vertically scrollable, then we need to use a VerticalScroller.

https://github.com/Foso/Jetpack-Compose-Playground/blob/master/compose/src/main/java/de/jensklingenberg/jetpackcomposeplayground/samples/layout/ScrollerExample.kt

```kotlin
@Composable
        /**
         * @see wiki [https://github.com/Foso/Jetpack-Compose-Playground/wiki/VerticalScroller]
         */
fun VerticalScrollerDemo() {
    CraneWrapper {
        MaterialTheme {
            VerticalScrollerExample()
        }
    }
}

@Composable
fun VerticalScrollerExample() {
    VerticalScroller {
        //Only one child is allowed in a VerticalScroller
        Column {
            for (i in 0..6) {
                Text(text = "Hello World!", style = +themeTextStyle { h1 })
            }
        }
    }
}
```
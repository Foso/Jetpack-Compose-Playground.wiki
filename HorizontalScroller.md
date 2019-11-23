When an app has layout content that might be longer than the widht of the device and that content should be horizontal scrollable, then we need to use a HorizontalScroller. It is the horizontal equivalent of [VerticalScroller](https://github.com/Foso/Jetpack-Compose-Playground/wiki/VerticalScroller)

```kotlin

@Composable
        /**
         * @see wiki [https://github.com/Foso/Jetpack-Compose-Playground/wiki/HorizontalScroller]
         */
fun HorizontalScrollerDemo() {

    MaterialTheme {
        FlexColumn {
            HorizontalScrollerExample()
        }
    }

}

@Composable
fun HorizontalScrollerExample() {
    HorizontalScroller {
        //Only one child is allowed in a HorizontalScroller
        Row {
            for (i in 0..100) {
                Text(text = "$i Hello World!", style = +themeTextStyle { body1 })
            }
        }
    }
}
```
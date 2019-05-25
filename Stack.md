# Stack
<p align="left">
  <img src ="https://github.com/Foso/Jetpack-Compose-Playground/blob/master/docs/screenshots/StackExample.png" height=500 />
</p>

```kotlin

@Composable
        /**
         * @see wiki [https://github.com/Foso/Jetpack-Compose-Playground/wiki/Stack]
         */
fun StackDemo() {
    CraneWrapper {
        MaterialTheme {
            StackExample()
        }
    }
}

@Composable
fun StackExample() {
    Stack {

        aligned(Alignment.TopCenter) {
            Text(
                text = "This text is drawed first ",
                style = +themeTextStyle { h4 },
                textAlign = TextAlign.Center
            )
        }

        aligned(Alignment.BottomRight) {
            Padding(padding = EdgeInsets(0.dp, 12.dp, 12.dp, 12.dp)) {
                FloatingActionButton(
                    text = "+",
                    color = materialBlue
                )
            }
        }
        positioned(null, 20.dp, null, 20.dp) {
            ColoredRect(
                width = 50.dp,
                height = 50.dp,
                color = materialBlue
            )
        }
        aligned(Alignment.Center) {
            Text(
                text = "This text is drawed last ",
                style = +themeTextStyle { h4 },
                textAlign = TextAlign.Center
            )
        }

    }
}
```
<p align="left">
  <img src ="https://github.com/Foso/Jetpack-Compose-Playground/blob/master/docs/screenshots/PaddingExample.png" height=500 />
</p>
```kotlin
@Composable
fun PaddingDemo() {

   Column {
       Text("TextWithoutPadding")
       Padding(left = 80.dp){
           Text("TextWith80dpOnlyLeftPadding")
       }
       Padding(80.dp){
           Text("TextWith80dpPadding")
       }


   }

}
```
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
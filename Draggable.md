```kotlin
@Composable
fun DraggableDemo(){

    val max = 300.dp
    val min = 0.dp
    val (minPx, maxPx) = withDensity(+ambientDensity()) {
        min.toPx().value to max.toPx().value
    }
    Draggable(DragDirection.Horizontal, minPx, maxPx) { dragValue ->
        // dragValue is the current value in progress of dragging
        val draggedDp = withDensity(+ambientDensity()) {
            dragValue.toDp()
        }

       Column {
           Padding(left = draggedDp){
               Text("Drag me ")
           }
           Text("Dragvalue: "+dragValue.dp)
       }
    }
}
```
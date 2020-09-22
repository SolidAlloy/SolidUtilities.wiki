<table>
<tbody>
<tr>
<td><a href="#floatextensions">FloatExtensions</a></td>
<td><a href="#rectextensions">RectExtensions</a></td>
</tr>
<tr>
<td><a href="#texture2dextensions">Texture2DExtensions</a></td>
<td><a href="#fuzzysearch">FuzzySearch</a></td>
</tr>
<tr>
<td><a href="#serializabledictionary`2">SerializableDictionary`2</a></td>
<td><a href="#timer">Timer</a></td>
</tr>
</tbody>
</table>


## FloatExtensions

Different useful extensions for <a href="#system.single">System.Single</a>.

### ApproximatelyEquals(firstNum, secondNum, tolerance)

Determines if the numbers are equal with a certain tolerance.

| Name | Description |
| ---- | ----------- |
| firstNum | *System.Single*<br>First number. |
| secondNum | *System.Single*<br>Second number. |
| tolerance | *System.Single*<br>Tolerance by which to determine if the numbers are equal. Default is 0.01f. |

#### Returns

Whether numbers are equal with tolerance.


## RectExtensions

Different useful extensions for <a href="#unityengine.rect">UnityEngine.Rect</a>

### CutVertically(originalRect, cutDistance, fromRightBorder)

Cuts a big rect into two smaller ones by placing a vertical cut at cutDistance from the left or right border of the rect.

| Name | Description |
| ---- | ----------- |
| originalRect | *UnityEngine.Rect*<br>The rect that should be split. |
| cutDistance | *System.Single*<br>The distance from the left or right border of the rect where to place vertical cut. |
| fromRightBorder | *System.Boolean*<br>Whether to count the distance from left or right border. |

#### Returns

Left and right rects that appeared after the cut.

### RoundUpCoordinates(rect)

Rounds up x, y, width, and height of the rect.

| Name | Description |
| ---- | ----------- |
| rect | *UnityEngine.Rect@*<br>Rect to round coordinates for. |


## Texture2DExtensions

Different useful extensions for <a href="#unityengine.texture2d">UnityEngine.Texture2D</a>

### Rotate(texture, clockwise)

Rotates the input texture by 90 degrees and returns the new rotated texture.

| Name | Description |
| ---- | ----------- |
| texture | *UnityEngine.Texture2D*<br>Texture to rotate. |
| clockwise | *System.Boolean*<br>Whether to rotate the texture clockwise. |

#### Returns

The rotated texture.


## FuzzySearch

Implementation of the fuzzy search algorithm.

### CanBeIncluded(searchString, itemName, score)

Determines if an item should be included in the search result and outputs its score (its position in the list of matching items.)

| Name | Description |
| ---- | ----------- |
| searchString | *System.String*<br>Search string to compare the item to. |
| itemName | *System.String*<br>Name of the item to include in the result list. |
| score | *System.Int32@*<br>Score of the item that determines how high in the result list it should be placed. |

#### Returns

Whether to include the result in the list.


## SerializableDictionary\`2

Dictionary that can be serialized by Unity and shown in the inspector.

#### Type Parameters

- TKey - Key type.
- TValue - Value type.

#### Remarks

This is a fork of https://github.com/azixMcAze/Unity-SerializableDictionary. I cleaned it up and refactored a bit.


## Timer

Basic timer that logs execution time of a method or part of the method. It does not warm up the execution and runs the actions only once.

### LogTime(actionName, action)

Log time in ms the action took.

| Name | Description |
| ---- | ----------- |
| actionName | *System.String*<br>Name of the action which execution is measured. |
| action | *System.Action*<br>Action to execute. |

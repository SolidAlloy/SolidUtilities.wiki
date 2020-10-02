<table>
<tbody>
<tr>
<td><a href="#floatextensions">FloatExtensions</a></td>
<td><a href="#objectextensions">ObjectExtensions</a></td>
</tr>
<tr>
<td><a href="#rectextensions">RectExtensions</a></td>
<td><a href="#texture2dextensions">Texture2DExtensions</a></td>
</tr>
<tr>
<td><a href="#typeextensions">TypeExtensions</a></td>
<td><a href="#fuzzysearch">FuzzySearch</a></td>
</tr>
<tr>
<td><a href="#serializabledictionary\`2">SerializableDictionary`2</a></td>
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

#### Example


```
if (contentHeight.ApproximatelyEquals(position.height))
    return true;
```


## ObjectExtensions

Different useful extensions for <a href="#system.object">System.Object</a>.

### CastOrDefault\`\`1(obj)

Casts obj to T or returns a default instance of T if the cast fails.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>The object to cast. |

#### Type Parameters

- T - The type to cast to.

#### Returns

The cast object of type T or default instance.


## RectExtensions

Different useful extensions for <a href="#unityengine.rect">UnityEngine.Rect</a>

### AddHorizontalPadding(rect, leftPadding, rightPadding)

Creates padding to the left and right of a rectangle by narrowing it down.

| Name | Description |
| ---- | ----------- |
| rect | *UnityEngine.Rect*<br>The bigger rect to create padding for. |
| leftPadding | *System.Single*<br>Width of the left padding in pixels. |
| rightPadding | *System.Single*<br>Width of the right padding in pixels. |

#### Returns

The smaller rect that appeared after creating paddings.

#### Example


```
Rect innerToolbarArea = outerToolbarArea.AddHorizontalPadding(10f, 2f);
```


### AlignMiddleVertically(rect, height)

Places a rect with a smaller height vertically in the middle of a bigger rect.

| Name | Description |
| ---- | ----------- |
| rect | *UnityEngine.Rect*<br>The bigger rect. |
| height | *System.Single*<br>The height of a smaller rect. |

#### Returns

The smaller rect with a given height that was aligned vertically in the middle of a bigger rect.

#### Example


```
Rect innerToolbarArea = outerToolbarArea.AlignMiddleVertically(DropdownStyle.LabelHeight);
```


### CutVertically(originalRect, cutDistance, fromRightBorder)

Cuts a big rect into two smaller ones by placing a vertical cut at cutDistance from the left or right border of the rect.

| Name | Description |
| ---- | ----------- |
| originalRect | *UnityEngine.Rect*<br>The rect that should be split. |
| cutDistance | *System.Single*<br>The distance from the left or right border of the rect where to place vertical cut. |
| fromRightBorder | *System.Boolean*<br>Whether to count the distance from left or right border. |

#### Returns

Left and right rects that appeared after the cut.

#### Example


```
(Rect searchFieldArea, Rect buttonArea) = innerToolbarArea.CutVertically(DropdownStyle.IconSize, true);
```


### RoundUpCoordinates(rect)

Rounds up x, y, width, and height of the rect.

| Name | Description |
| ---- | ----------- |
| rect | *UnityEngine.Rect@*<br>Rect to round coordinates for. |

#### Example


```
popupArea.RoundUpCoordinates();
```



## Texture2DExtensions

Different useful extensions for <a href="#unityengine.texture2d">UnityEngine.Texture2D</a>.

### Draw(texture, rect)

Draws the texture in a given rect.

| Name | Description |
| ---- | ----------- |
| texture | *UnityEngine.Texture2D*<br>The texture to draw. |
| rect | *UnityEngine.Rect*<br>Rectangle in which to draw the texture. |

#### Example


```
tintedIcon.Draw(triangleRect);
```


### Rotate(texture, clockwise)

Rotates the input texture by 90 degrees and returns the new rotated texture.

| Name | Description |
| ---- | ----------- |
| texture | *UnityEngine.Texture2D*<br>Texture to rotate. |
| clockwise | *System.Boolean*<br>Whether to rotate the texture clockwise. |

#### Returns

The rotated texture.

#### Example


```
EditorIcon TriangleDown = new EditorIcon(Database.TriangleRight.Rotate());
```


## TypeExtensions

Different useful extensions for <a href="#system.type">System.Type</a>.

### GetFieldAtPath(parentType, path)

Finds a field recursively in the fields of a class.

| Name | Description |
| ---- | ----------- |
| parentType | *System.Type*<br>The class type to start the search from. |
| path | *System.String*<br>The path to a field, separated by dot. |

#### Returns

Field info if the field is found, and null if not.

#### Example


```
FieldInfo nestedField = targetType.GetFieldAtPath("parentField.nestedField");
Debug.Log((string)nestedField.GetValue(obj));
```


### GetSerializedFields(type)

Collects all the serializable fields of a class: private ones with SerializeField attribute and public ones.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Class type to collect the fields from. |

#### Returns

Collection of the serializable fields of a class.

#### Example


```
var fields = objectType.GetSerializedFields();
foreach (var field in fields)
{
	string fieldLabel = ObjectNames.NicifyVariableName(field.Name);
	object fieldValue = field.GetValue(serializedObject);
	object newValue = DrawField(fieldLabel, fieldValue);
	field.SetValue(serializedObject, newValue);
}
```


### InheritsFrom(typeToCheck, baseType)

Checks whether the type inherits from the base type.

| Name | Description |
| ---- | ----------- |
| typeToCheck | *System.Type*<br>The type to check. |
| baseType | *System.Type*<br>The base type to check inheritance from. It can be a generic type without the type parameter. |

#### Returns

Whether typeToCheck> inherits baseType.

#### Example


```
class Base<T> { }
class IntDerivative : Base<int> { }

bool isAssignableWithTypeParam = typeof(typeof(Base<int>).IsAssignableFrom(IntDerivative)); // true
bool isAssignableWithoutTypeParam = typeof(typeof(Base<>)).IsAssignableFrom(IntDerivative); // false
bool inherits = typeof(IntDerivative).Inherits(typeof(Base<>)); // true
```


### IsNullable(type)

Checks whether the type is nullable.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type to check. |

#### Returns

True if the type is nullable.

### IsSubclassOfRawGeneric(typeToCheck, generic)

Checks whether the type is derivative of a generic class without specifying its type parameter.

| Name | Description |
| ---- | ----------- |
| typeToCheck | *System.Type*<br>The type to check. |
| generic | *System.Type*<br>The generic class without type parameter. |

#### Returns

True if the type is a subclass of the generic class.

#### Example


```
class Base<T> { }
class IntDerivative : Base<int> { }
class StringDerivative : Base<string> { }

bool intIsSubclass = typeof(IntDerivative).IsSubclassOfRawGeneric(typeof(Base<>)); // true
bool stringIsSubclass = typeof(StringDerivative).IsSubclassOfRawGeneric(typeof(Base<>)); // true
```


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

#### Example


```
EnumerateTree()
    .Where(node => node.Type != null)
    .Select(node =>
    {
        bool includeInSearch = FuzzySearch.CanBeIncluded(_searchString, node.FullTypeName, out int score);
        return new { score, item = node, include = includeInSearch };
    })
    .Where(x => x.include)
    .OrderByDescending(x => x.score)
    .Select(x => x.item));
```



## SerializableDictionary\`2

A dictionary that can be serialized by Unity and shown in the inspector.

#### Type Parameters

- TKey - Key type.
- TValue - Value type.

#### Remarks

This is a fork of https://github.com/azixMcAze/Unity-SerializableDictionary. I cleaned it up and refactored a bit.

#### Example


```
public class Animals : MonoBehaviour
{
    [SerializeField] private SerializableDictionary<string, Animal> _animals;
}
```



## Timer

Basic timer that logs execution time of a method or part of the method. It does not warm up the execution and runs the actions only once.

### LogTime(actionName, action)

Log time in ms the action took.

| Name | Description |
| ---- | ----------- |
| actionName | *System.String*<br>Name of the action which execution is measured. |
| action | *System.Action*<br>Action to execute. |

#### Example


```
LogTime("Show popup", () =>
{
    var dropdownWindow = new DropdownWindow(rect);
    dropdownWindow.ShowInPopup();
});
```
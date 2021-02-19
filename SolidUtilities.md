# SolidUtilities

# All types

|                                                              |                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [ReadOnlyAttribute Class](#readonlyattribute-class)          | [StringExtensions Class](#stringextensions-class)            | [Hash Class](#hash-class)                                    |
| [ResizableTextAreaAttribute Class](#resizabletextareaattribute-class) | [Texture2DExtensions Class](#texture2dextensions-class)      | [HorizontalBlock Struct](#horizontalblock-struct)            |
| [EnumerableExtensions Class](#enumerableextensions-class)    | [TypeExtensions Class](#typeextensions-class)                | [Timer Struct](#timer-struct)                                |
| [EnumExtensions Class](#enumextensions-class)                | [Vector2Extensions Class](#vector2extensions-class)          | [TimeUnit Enum](#timeunit-enum)                              |
| [FloatExtensions Class](#floatextensions-class)              | [ArrayEqualityComparer\<T\> Class](#arrayequalitycomparert-class) | [TypeHelper Class](#typehelper-class)                        |
| [HashSetExtensions Class](#hashsetextensions-class)          | [DrawHelper Class](#drawhelper-class)                        | [VerticalBlock Struct](#verticalblock-struct)                |
| [MemberInfoExtensions Class](#memberinfoextensions-class)    | [Enumerator Struct](#enumerator-struct)                      | [SerializableDictionary\<TKey, TValue\> Class](#serializabledictionarytkey-tvalue-class) |
| [RectExtensions Class](#rectextensions-class)                | [FastIterationDictionary\<TKey, TValue\> Class](#fastiterationdictionarytkey-tvalue-class) |                                                              |
| [RegexExtensions Class](#regexextensions-class)              | [FuzzySearch Class](#fuzzysearch-class)                      |                                                              |

# ReadOnlyAttribute Class

Namespace: SolidUtilities.Attributes

Base class: PropertyAttribute

Shows a field as disabled preventing it from being changed from the inspector.

## Properties

| Name       | Type   | Summary |
| ---------- | ------ | ------- |
| **order**  | int    |         |
| **TypeId** | Object |         |

# ResizableTextAreaAttribute Class

Namespace: SolidUtilities.Attributes

Base class: PropertyAttribute

Draws text in a wide field with lines wrap and auto-adjusting height.

## Properties

| Name       | Type   | Summary |
| ---------- | ------ | ------- |
| **order**  | int    |         |
| **TypeId** | Object |         |

# EnumerableExtensions Class

Namespace: SolidUtilities.Extensions


## Methods

| Name                                                         | Returns      | Summary                             |
| ------------------------------------------------------------ | ------------ | ----------------------------------- |
| [**ToHashSet(IEnumerable\<T\> source)**](#tohashsetienumerablet-source) | HashSet\<T\> | Converts the collection to HashSet. |

## Methods

### ToHashSet(IEnumerable\<T\> source)

Converts the collection to HashSet.

| Parameter | Type             | Description            |
| --------- | ---------------- | ---------------------- |
| source    | IEnumerable\<T\> | The source collection. |


### Returns

HashSet<T>

HashSet containing of the collection items.

# EnumExtensions Class

Namespace: SolidUtilities.Extensions


## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**ContainsFlag(TEnum thisEnum, TEnum flag)**](#containsflagtenum-thisenum-tenum-flag) | bool    | Allocation-less version of **System.Enum.HasFlag(System.Enum)** that still runs very fast. |

## Methods

### ContainsFlag(TEnum thisEnum, TEnum flag)

Allocation-less version of **System.Enum.HasFlag(System.Enum)** that still runs very fast.

| Parameter | Type  | Description                             |
| --------- | ----- | --------------------------------------- |
| thisEnum  | TEnum | The enum to check for flags.            |
| flag      | TEnum | The flag to search for in **thisEnum**. |


### Returns

bool

Whether **thisEnum** contains the specified **flag**.

# FloatExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **System.Single**.

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**ApproximatelyEquals(float firstNum, float secondNum, float tolerance)**](#approximatelyequalsfloat-firstnum-float-secondnum-float-tolerance) | bool    | Determines if the numbers are equal with a certain tolerance. |
| [**DoesNotEqualApproximately(float firstNum, float secondNum, float tolerance)**](#doesnotequalapproximatelyfloat-firstnum-float-secondnum-float-tolerance) | bool    | Determines if the number are not equal with a certain tolerance. |

## Methods

### ApproximatelyEquals(float firstNum, float secondNum, float tolerance)

Determines if the numbers are equal with a certain tolerance.

| Parameter | Type  | Description                                                  |
| --------- | ----- | ------------------------------------------------------------ |
| firstNum  | float | First number.                                                |
| secondNum | float | Second number.                                               |
| tolerance | float | Tolerance by which to determine if the numbers are equal. Default is 0.01f. |


### Returns

bool

Whether the numbers are equal with tolerance.

## Examples

```
            if (contentHeight.ApproximatelyEquals(position.height))
               return true;
            
```

### DoesNotEqualApproximately(float firstNum, float secondNum, float tolerance)

Determines if the number are not equal with a certain tolerance.

| Parameter | Type  | Description                                                  |
| --------- | ----- | ------------------------------------------------------------ |
| firstNum  | float | First number.                                                |
| secondNum | float | Second number.                                               |
| tolerance | float | Tolerance by which to determine if the numbers are equal. Default is 0.01f. |


### Returns

bool

Whether the numbers are not equal with tolerance.

## Examples

```
            if (_optimalWidth.DoesNotEqualApproximately(position.width))
                this.Resize(_optimalWidth);
            
```

# HashSetExtensions Class

Namespace: SolidUtilities.Extensions


## Methods

| Name                                                         | Returns      | Summary                                                      |
| ------------------------------------------------------------ | ------------ | ------------------------------------------------------------ |
| [**ExceptWith(HashSet\<T\> thisSet, HashSet\<T\> otherSet, EqualityComparer\<T\> comparer)**](#exceptwithhashsett-thisset-hashsett-otherset-equalitycomparert-comparer) | HashSet\<T\> | Generates a new set that contains only the elements located in **thisSet** and not in **otherSet**. |
| [**ExceptWithAndCreateNew(HashSet\<T\> thisSet, HashSet\<T\> otherSet)**](#exceptwithandcreatenewhashsett-thisset-hashsett-otherset) | HashSet\<T\> | Generates a new set that contains only the elements located in **thisSet** and not in **otherSet**. |
| [**IntersectWith(HashSet\<T\> thisSet, HashSet\<T\> otherSet, EqualityComparer\<T\> comparer)**](#intersectwithhashsett-thisset-hashsett-otherset-equalitycomparert-comparer) | HashSet\<T\> | Generates a new set that contains elements located in both **thisSet** and **otherSet**. |
| [**IntersectWithAndCreateNew(HashSet\<T\> thisSet, HashSet\<T\> otherSet)**](#intersectwithandcreatenewhashsett-thisset-hashsett-otherset) | HashSet\<T\> | Generates a new set that contains elements located in both **thisSet** and **otherSet**. |
| [**SetEqualsArray(HashSet\<T\> thisSet, T[] array)**](#setequalsarrayhashsett-thisset-t-array) | bool         |                                                              |
| [**SetEqualsList(HashSet\<T\> thisSet, List\<T\> list)**](#setequalslisthashsett-thisset-listt-list) | bool         | Checks if **thisSet** contains the same elements as **list**. Works faster<br>than the default **System.Collections.Generic.HashSet`1.SetEquals(System.Collections.Generic.IEnumerable{`0})** method because it does not access items through interface. |

## Methods

### ExceptWith(HashSet\<T\> thisSet, HashSet\<T\> otherSet, EqualityComparer\<T\> comparer)

Generates a new set that contains only the elements located in **thisSet** and not in **otherSet**.

| Parameter | Type                  | Description                      |
| --------- | --------------------- | -------------------------------- |
| thisSet   | HashSet\<T\>          | This set.                        |
| otherSet  | HashSet\<T\>          | Other set.                       |
| comparer  | EqualityComparer\<T\> | Comparer to use for the new set. |


### Returns

HashSet<T>

New set that contains only the elements located in **thisSet** and not in **otherSet**.

### ExceptWithAndCreateNew(HashSet\<T\> thisSet, HashSet\<T\> otherSet)

Generates a new set that contains only the elements located in **thisSet** and not in **otherSet**.

| Parameter | Type         | Description |
| --------- | ------------ | ----------- |
| thisSet   | HashSet\<T\> | This set.   |
| otherSet  | HashSet\<T\> | Other set.  |


### Returns

HashSet<T>

New set that contains only the elements located in **thisSet** and not in **otherSet**.

### IntersectWith(HashSet\<T\> thisSet, HashSet\<T\> otherSet, EqualityComparer\<T\> comparer)

Generates a new set that contains elements located in both **thisSet** and **otherSet**.

| Parameter | Type                  | Description                      |
| --------- | --------------------- | -------------------------------- |
| thisSet   | HashSet\<T\>          | This set.                        |
| otherSet  | HashSet\<T\>          | Other set.                       |
| comparer  | EqualityComparer\<T\> | Comparer to use for the new set. |


### Returns

HashSet<T>

New set that contains elements located in both **thisSet** and **otherSet**.

### IntersectWithAndCreateNew(HashSet\<T\> thisSet, HashSet\<T\> otherSet)

Generates a new set that contains elements located in both **thisSet** and **otherSet**.

| Parameter | Type         | Description |
| --------- | ------------ | ----------- |
| thisSet   | HashSet\<T\> | This set.   |
| otherSet  | HashSet\<T\> | Other set.  |


### Returns

HashSet<T>

New set that contains elements located in both **thisSet** and **otherSet**.

### SetEqualsArray(HashSet\<T\> thisSet, T[] array)




### Returns

bool


### SetEqualsList(HashSet\<T\> thisSet, List\<T\> list)

Checks if **thisSet** contains the same elements as **list**. Works faster
than the default **System.Collections.Generic.HashSet`1.SetEquals(System.Collections.Generic.IEnumerable{`0})** method because it does not access items through interface.

| Parameter | Type         | Description          |
| --------- | ------------ | -------------------- |
| thisSet   | HashSet\<T\> | The set to compare.  |
| list      | List\<T\>    | The list to compare. |


### Returns

bool

Whether **thisSet** and **list** contain the same elements.

# MemberInfoExtensions Class

Namespace: SolidUtilities.Extensions


## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**HasAttribute(MemberInfo member)**](#hasattributememberinfo-member) | bool    | Checks whether the member has a custom attribute of type \<typeparamref name="T" /\>. |

## Methods

### HasAttribute(MemberInfo member)

Checks whether the member has a custom attribute of type **T**.

| Parameter | Type       | Description          |
| --------- | ---------- | -------------------- |
| member    | MemberInfo | The member to check. |


### Returns

bool

`true` if the type has a custom attribute of type **T**.

# RectExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **UnityEngine.Rect**.

## Methods

| Name                                                         | Returns                         | Summary                                                      |
| ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| [**AddHorizontalPadding(Rect rect, float leftPadding, float rightPadding)**](#addhorizontalpaddingrect-rect-float-leftpadding-float-rightpadding) | Rect                            | Creates padding to the left and right of a rectangle by narrowing it down. |
| [**AlignMiddleVertically(Rect rect, float height)**](#alignmiddleverticallyrect-rect-float-height) | Rect                            | Places a rect with a smaller height vertically in the middle of a bigger rect. |
| [**CutVertically(Rect originalRect, float cutDistance, bool fromRightBorder)**](#cutverticallyrect-originalrect-float-cutdistance-bool-fromrightborder) | (Rect leftRect, Rect rightRect) | Cuts a big rect into two smaller ones by placing a vertical cut at **cutDistance** from the<br>left or right border of the rect. |
| [**RoundUpCoordinates(ref Rect rect)**](#roundupcoordinatesref-rect-rect) | void                            | Rounds up x, y, width, and height of the rect.               |

## Methods

### AddHorizontalPadding(Rect rect, float leftPadding, float rightPadding)

Creates padding to the left and right of a rectangle by narrowing it down.

| Parameter    | Type  | Description                            |
| ------------ | ----- | -------------------------------------- |
| rect         | Rect  | The bigger rect to create padding for. |
| leftPadding  | float | Width of the left padding in pixels.   |
| rightPadding | float | Width of the right padding in pixels.  |


### Returns

Rect

The smaller rect that appeared after creating paddings.

## Examples

```
Rect innerToolbarArea = outerToolbarArea.AddHorizontalPadding(10f, 2f);
```

### AlignMiddleVertically(Rect rect, float height)

Places a rect with a smaller height vertically in the middle of a bigger rect.

| Parameter | Type  | Description                   |
| --------- | ----- | ----------------------------- |
| rect      | Rect  | The bigger rect.              |
| height    | float | The height of a smaller rect. |


### Returns

Rect

The smaller rect with a given height that was aligned vertically in the middle of a bigger rect.

## Examples

```
            Rect innerToolbarArea = outerToolbarArea.AlignMiddleVertically(DropdownStyle.LabelHeight);
            
```

### CutVertically(Rect originalRect, float cutDistance, bool fromRightBorder)

Cuts a big rect into two smaller ones by placing a vertical cut at **cutDistance** from the
left or right border of the rect.

| Parameter       | Type  | Description                                                  |
| --------------- | ----- | ------------------------------------------------------------ |
| originalRect    | Rect  | The rect that should be split.                               |
| cutDistance     | float | The distance from the left or right border of the rect where to place vertical cut. |
| fromRightBorder | bool  | Whether to count the distance from left or right border.     |


### Returns

(Rect leftRect, Rect rightRect)

Left and right rects that appeared after the cut.

## Examples

```
            (Rect searchFieldArea, Rect buttonArea) = innerToolbarArea.CutVertically(DropdownStyle.IconSize, true);
            
```

### RoundUpCoordinates(ref Rect rect)

Rounds up x, y, width, and height of the rect.

| Parameter | Type     | Description                    |
| --------- | -------- | ------------------------------ |
| rect      | ref Rect | Rect to round coordinates for. |


## Examples

```
popupArea.RoundUpCoordinates();
```

# RegexExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extension methods for **System.Text.RegularExpressions.Regex**.

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**Find(Regex regex, string text)**](#findregex-regex-string-text) | string  | Searches for a match in **text** and returns it. If there is no match, throws **System.ArgumentException**. |

## Methods

### Find(Regex regex, string text)

Searches for a match in **text** and returns it. If there is no match, throws **System.ArgumentException**.

| Parameter | Type   | Description                  |
| --------- | ------ | ---------------------------- |
| regex     | Regex  | The regex to use for search. |
| text      | string | The text to search in.       |


### Returns

string

Match that was found in the **text**.

# StringExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **System.String**.

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**CountChars(string text, char character)**](#countcharsstring-text-char-character) | int     |                                                              |
| [**CountSubstrings(string text, string substring)**](#countsubstringsstring-text-string-substring) | int     | Counts the number of times **substring** occured in **text**. |
| [**GetSubstringAfterLast(string text, char character)**](#getsubstringafterlaststring-text-char-character) | string  | Returns a substring that follows the last occurence of **character**. |
| [**IsValidIdentifier(string identifier)**](#isvalididentifierstring-identifier) | bool    | Checks whether a string is a valid identifier (class name, namespace name, etc.) |
| [**IsValidPath(string path)**](#isvalidpathstring-path)      | bool    | Checks if the path is a valid Unity path.                    |

## Methods

### CountChars(string text, char character)




### Returns

int


### CountSubstrings(string text, string substring)

Counts the number of times **substring** occurred in **text**.

| Parameter | Type   | Description                  |
| --------- | ------ | ---------------------------- |
| text      | string | The string to search in.     |
| substring | string | The substring to search for. |


### Returns

int

The number of times **substring** occurred in **text**.

### GetSubstringAfterLast(string text, char character)

Returns a substring that follows the last occurrence of **character**.

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| text      | string | The string to search in. |
| character | char   | The char to search for.  |


### Returns

string

A substring that follows the last occurence of **character**.

### IsValidIdentifier(string identifier)

Checks whether a string is a valid identifier (class name, namespace name, etc.)

| Parameter  | Type   | Description          |
| ---------- | ------ | -------------------- |
| identifier | string | The string to check. |


### Returns

bool

`true` if the string is a valid identifier.

### IsValidPath(string path)

Checks if the path is a valid Unity path.

| Parameter | Type   | Description        |
| --------- | ------ | ------------------ |
| path      | string | The path to check. |


### Returns

bool

`true` if the path is a valid Unity path.

# Texture2DExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **UnityEngine.Texture2D**.

## Methods

| Name                                                         | Returns   | Summary                                                      |
| ------------------------------------------------------------ | --------- | ------------------------------------------------------------ |
| [**Draw(Texture2D texture, Rect rect)**](#drawtexture2d-texture-rect-rect) | void      | Draws the texture in a given rect.                           |
| [**Rotate(Texture2D texture, bool clockwise)**](#rotatetexture2d-texture-bool-clockwise) | Texture2D | Rotates the input texture by 90 degrees and returns the new rotated texture. |

## Methods

### Draw(Texture2D texture, Rect rect)

Draws the texture in a given rect.

| Parameter | Type      | Description                             |
| --------- | --------- | --------------------------------------- |
| texture   | Texture2D | The texture to draw.                    |
| rect      | Rect      | Rectangle in which to draw the texture. |


## Examples

```
tintedIcon.Draw(triangleRect);
```

### Rotate(Texture2D texture, bool clockwise)

Rotates the input texture by 90 degrees and returns the new rotated texture.

| Parameter | Type      | Description                              |
| --------- | --------- | ---------------------------------------- |
| texture   | Texture2D | Texture to rotate.                       |
| clockwise | bool      | Whether to rotate the texture clockwise. |


### Returns

Texture2D

The rotated texture.

## Examples

```
EditorIcon TriangleDown = new EditorIcon(Database.TriangleRight.Rotate());
```

# TypeExtensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **System.Type**.

## Methods

| Name                                                         | Returns                  | Summary                                                      |
| ------------------------------------------------------------ | ------------------------ | ------------------------------------------------------------ |
| [**GetFieldAtPath(Type parentType, string path, BindingFlags flags)**](#getfieldatpathtype-parenttype-string-path-bindingflags-flags) | FieldInfo                | Finds a field recursively in the fields of a class.          |
| [**GetFieldRecursive(Type type, string name, BindingFlags flags)**](#getfieldrecursivetype-type-string-name-bindingflags-flags) | FieldInfo                | Searches for the specified field in the type and all its base types. |
| [**GetSerializedFields(Type type)**](#getserializedfieldstype-type) | IEnumerable\<FieldInfo\> | Collects all the serializable fields of a class: private ones with SerializeField attribute and public ones. |
| [**GetShortAssemblyName(Type type)**](#getshortassemblynametype-type) | string                   | Gets the short name of the assembly where the type is defined. For example, typeof(string) will return "mscorlib". |
| [**InheritsFrom(Type typeToCheck, Type baseType)**](#inheritsfromtype-typetocheck-type-basetype) | bool                     | Checks whether the type inherits from the base type.         |
| [**IsEmpty(Type type)**](#isemptytype-type)                  | bool                     | Checks whether the type has no fields, methods, and other members. |
| [**IsNullable(Type type)**](#isnullabletype-type)            | bool                     | Checks whether the type is nullable.                         |
| [**IsSubclassOfRawGeneric(Type typeToCheck, Type generic)**](#issubclassofrawgenerictype-typetocheck-type-generic) | bool                     | Checks whether the type is derivative of a generic class without specifying its type parameter. |
| [**IsUnitySerializable(Type type)**](#isunityserializabletype-type) | bool                     | Checks if the type is serializable by Unity.                 |

## Methods

### GetFieldAtPath(Type parentType, string path, BindingFlags flags)

Finds a field recursively in the fields of a class.

| Parameter  | Type         | Description                              |
| ---------- | ------------ | ---------------------------------------- |
| parentType | Type         | The class type to start the search from. |
| path       | string       | The path to a field, separated by dot.   |
| flags      | BindingFlags | Custom flags to search the field.        |


### Returns

FieldInfo

Field info if the field is found, and null if not.

## Examples

```
            FieldInfo nestedField = targetType.GetFieldAtPath("parentField.nestedField");
            Debug.Log((string)nestedField.GetValue(obj));
            
```

### GetFieldRecursive(Type type, string name, BindingFlags flags)

Searches for the specified field in the type and all its base types.

| Parameter | Type         | Description                                                  |
| --------- | ------------ | ------------------------------------------------------------ |
| type      | Type         | The type to search in.                                       |
| name      | string       | The name of the field.                                       |
| flags     | BindingFlags | A bitmask comprised of one or more **System.Reflection.BindingFlags** |


### Returns

FieldInfo

The field found in the class hierarchy, or null if the field was not found.

### GetSerializedFields(Type type)

Collects all the serializable fields of a class: private ones with SerializeField attribute and public ones.

| Parameter | Type | Description                            |
| --------- | ---- | -------------------------------------- |
| type      | Type | Class type to collect the fields from. |


### Returns

IEnumerable<FieldInfo>

Collection of the serializable fields of a class.

## Examples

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

### GetShortAssemblyName(Type type)

Gets the short name of the assembly where the type is defined. For example, typeof(string) will return "mscorlib".

| Parameter | Type | Description                                 |
| --------- | ---- | ------------------------------------------- |
| type      | Type | The type which assembly name to search for. |


### Returns

string

Assembly name without the .dll extension.

### InheritsFrom(Type typeToCheck, Type baseType)

Checks whether the type inherits from the base type.

| Parameter   | Type | Description                                                  |
| ----------- | ---- | ------------------------------------------------------------ |
| typeToCheck | Type | The type to check.                                           |
| baseType    | Type | The base type to check inheritance from. It can be a generic type without the type parameter. |


### Returns

bool

Whether **typeToCheck**&gt; inherits **baseType**.

## Examples

```
             class Base&lt;T&gt; { }
             class IntDerivative : Base&lt;int&gt; { }
            
             bool isAssignableWithTypeParam = typeof(typeof(Base&lt;int&gt;).IsAssignableFrom(IntDerivative)); // true
             bool isAssignableWithoutTypeParam = typeof(typeof(Base&lt;&gt;)).IsAssignableFrom(IntDerivative); // false
             bool inherits = typeof(IntDerivative).InheritsFrom(typeof(Base&lt;&gt;)); // true
             
```

### IsEmpty(Type type)

Checks whether the type has no fields, methods, and other members.

| Parameter | Type | Description        |
| --------- | ---- | ------------------ |
| type      | Type | The type to check. |


### Returns

bool

`true` if the type is empty.

### IsNullable(Type type)

Checks whether the type is nullable.

| Parameter | Type | Description        |
| --------- | ---- | ------------------ |
| type      | Type | The type to check. |


### Returns

bool

True if the type is nullable.

### IsSubclassOfRawGeneric(Type typeToCheck, Type generic)

Checks whether the type is derivative of a generic class without specifying its type parameter.

| Parameter   | Type | Description                               |
| ----------- | ---- | ----------------------------------------- |
| typeToCheck | Type | The type to check.                        |
| generic     | Type | The generic class without type parameter. |


### Returns

bool

True if the type is subclass of the generic class.

## Examples

```
             class Base&lt;T&gt; { }
             class IntDerivative : Base&lt;int&gt; { }
             class StringDerivative : Base&lt;string&gt; { }
            
             bool intIsSubclass = typeof(IntDerivative).IsSubclassOfRawGeneric(typeof(Base&lt;&gt;)); // true
             bool stringIsSubclass = typeof(StringDerivative).IsSubclassOfRawGeneric(typeof(Base&lt;&gt;)); // true
             
```

### IsUnitySerializable(Type type)

Checks if the type is serializable by Unity.

| Parameter | Type | Description        |
| --------- | ---- | ------------------ |
| type      | Type | The type to check. |


### Returns

bool

`true` if the type can be serialized by Unity.

# Vector2Extensions Class

Namespace: SolidUtilities.Extensions

Different useful extensions for **UnityEngine.Vector2**.

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**Center(Vector2 smallerRectSize, Rect outerRect)**](#centervector2-smallerrectsize-rect-outerrect) | Rect    | Creates a smaller rect with the given size inside of a bigger rect. |
| [**RoundUp(Vector2 vector)**](#roundupvector2-vector)        | Vector2 | Returns a new vector with values rounded up to the nearest integers. |

## Methods

### Center(Vector2 smallerRectSize, Rect outerRect)

Creates a smaller rect with the given size inside of a bigger rect.

| Parameter       | Type    | Description                             |
| --------------- | ------- | --------------------------------------- |
| smallerRectSize | Vector2 | The width and height of a smaller rect. |
| outerRect       | Rect    | The bigger rect.                        |


### Returns

Rect

A rect centered inside of **outerRect**.

### RoundUp(Vector2 vector)

Returns a new vector with values rounded up to the nearest integers.

| Parameter | Type    | Description                          |
| --------- | ------- | ------------------------------------ |
| vector    | Vector2 | The vector which values to round up. |


### Returns

Vector2

New vector with rounded values.

# ArrayEqualityComparer\<T\> Class

Namespace: SolidUtilities.Helpers

Generic EqualityComparer for an array of **T** that allows for quick equality check of arrays
and enables using them as keys in collections (provides GetHashCode method).
Note that elements of the array must correctly pass equality check for this (override **System.Object.Equals(System.Object)**).

## Constructors

| Name                                                         | Summary                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [**ArrayEqualityComparer\<T\>(EqualityComparer\<T\> customElementComparer)**](#arrayequalitycomparertequalitycomparert-customelementcomparer) | Initializes a new instance of the **SolidUtilities.Helpers.ArrayEqualityComparer`1** class. |

## Methods

| Name                                                         | Returns | Summary |
| ------------------------------------------------------------ | ------- | ------- |
| [**Equals(T[] first, T[] second)**](#equalst-first-t-second) | bool    |         |
| [**GetHashCode(T[] array)**](#gethashcodet-array)            | int     |         |

## Constructors

### ArrayEqualityComparer\<T\>(EqualityComparer\<T\> customElementComparer)

Initializes a new instance of the **SolidUtilities.Helpers.ArrayEqualityComparer`1** class.

| Parameter             | Type                  | Description                                                  |
| --------------------- | --------------------- | ------------------------------------------------------------ |
| customElementComparer | EqualityComparer\<T\> | Custom element comparer. Uses **System.Collections.Generic.EqualityComparer`1.Default** by default. |


## Methods

### Equals(T[] first, T[] second)




### Returns

bool


### GetHashCode(T[] array)




### Returns

int


# DrawHelper Class

Namespace: SolidUtilities.Helpers

Different useful methods that simplify **UnityEngine.GUILayout** API.

## Methods

| Name                                                         | Returns         | Summary                                                      |
| ------------------------------------------------------------ | --------------- | ------------------------------------------------------------ |
| [**CloseButton(Rect buttonRect)**](#closebuttonrect-buttonrect) | bool            | Draws the close button.                                      |
| [**DrawHorizontally(Action drawContent)**](#drawhorizontallyaction-drawcontent) | void            | Draws content in the horizontal direction.                   |
| [**DrawVertically(Action drawContent)**](#drawverticallyaction-drawcontent) | void            | Draws content in the vertical direction.                     |
| [**ExpandWidth(bool expand)**](#expandwidthbool-expand)      | GUILayoutOption | **UnityEngine.GUILayout.ExpandWidth(System.Boolean)** that is instantiated only once, reducing the garbage collection overhead. |

## Methods

### CloseButton(Rect buttonRect)

Draws the close button.

| Parameter  | Type | Description                           |
| ---------- | ---- | ------------------------------------- |
| buttonRect | Rect | Rect the button should be located in. |


### Returns

bool

Whether the button was pressed.

## Examples

```
            if (DrawHelper.CloseButton(buttonRect))
            {
                searchText = string.Empty;
                GUI.FocusControl(null);
            }
            
```

### DrawHorizontally(Action drawContent)

Draws content in the horizontal direction.

| Parameter   | Type   | Description                    |
| ----------- | ------ | ------------------------------ |
| drawContent | Action | Action that draws the content. |


## Examples

```
             DrawHelper.DrawHorizontally(() =&gt;
             {
                 selectedValue = DrawSelectorDropdownAndGetSelectedValue();
            
                 if (Event.current.type == EventType.Repaint)
                     DrawHamburgerMenuButton();
             });
             
```

### DrawVertically(Action drawContent)

Draws content in the vertical direction.

| Parameter   | Type   | Description                    |
| ----------- | ------ | ------------------------------ |
| drawContent | Action | Action that draws the content. |


## Examples

```
            DrawHelper.DrawVertically(() =&gt;
            {
                EditorDrawHelper.DrawInfoMessage("No types to select.");
            });
            
```

### ExpandWidth(bool expand)

**UnityEngine.GUILayout.ExpandWidth(System.Boolean)** that is instantiated only once, reducing the garbage collection overhead.

| Parameter | Type | Description              |
| --------- | ---- | ------------------------ |
| expand    | bool | Whether to expand width. |


### Returns

GUILayoutOption

**UnityEngine.GUILayout.ExpandWidth(System.Boolean)** with the given expand bool.

## Examples

```
            EditorGUILayout.BeginHorizontal(
                SearchToolbarStyle,
                GUILayout.Height(toolbarHeight),
                DrawHelper.ExpandWidth(false));
            
```

# Enumerator Struct

Namespace: SolidUtilities.Helpers


## Properties

| Name                                       | Type                         | Summary |
| ------------------------------------------ | ---------------------------- | ------- |
| **Current**                                | KeyValuePair\<TKey, TValue\> |         |
| **System.Collections.IEnumerator.Current** | Object                       |         |

## Constructors

| Name                                                         | Summary |
| ------------------------------------------------------------ | ------- |
| [**Enumerator([FastIterationDictionary](#fastiterationdictionarytkey-tvalue-class)\<TKey, TValue\> dictionary)**](#enumeratorfastiterationdictionaryfastiterationdictionarytkey-tvalue-classtkey-tvalue-dictionary) |         |

## Methods

| Name                        | Returns | Summary |
| --------------------------- | ------- | ------- |
| [**Dispose()**](#dispose)   | void    |         |
| [**MoveNext()**](#movenext) | bool    |         |
| [**Reset()**](#reset)       | void    |         |

## Constructors

### Enumerator([FastIterationDictionary](#fastiterationdictionarytkey-tvalue-class)\<TKey, TValue\> dictionary)




## Methods

### Dispose()




### MoveNext()




### Returns

bool


### Reset()




# FastIterationDictionary\<TKey, TValue\> Class

Namespace: SolidUtilities.Helpers

A dictionary that can be iterated as fast as a List at the cost of a larger memory footprint and
slower **SolidUtilities.Helpers.FastIterationDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})** execution.

## Remarks

Besides making iteration faster, the speed of **SolidUtilities.Helpers.FastIterationDictionary`2.Count**, **SolidUtilities.Helpers.FastIterationDictionary`2.KeysCollection**, and
**SolidUtilities.Helpers.FastIterationDictionary`2.ValuesCollection** is also increased (note that they must be used instead of
**SolidUtilities.Helpers.FastIterationDictionary`2.Keys** and **SolidUtilities.Helpers.FastIterationDictionary`2.Values**)

## Properties

| Name                 | Type                  | Summary |
| -------------------- | --------------------- | ------- |
| **Keys**             | ICollection\<TKey\>   |         |
| **KeysCollection**   | TKey[]                |         |
| **Values**           | ICollection\<TValue\> |         |
| **ValuesCollection** | TValue[]              |         |
| **Item**             | TValue                |         |
| **Count**            | int                   |         |
| **IsReadOnly**       | bool                  |         |

## Constructors

| Name                                                         | Summary |
| ------------------------------------------------------------ | ------- |
| [**FastIterationDictionary\<TKey, TValue\>(int capacity)**](#fastiterationdictionarytkey-tvalueint-capacity) |         |

## Methods

| Name                                                         | Returns    | Summary                                                      |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ |
| [**Add(TKey key, TValue value)**](#addtkey-key-tvalue-value) | void       |                                                              |
| [**Clear()**](#clear)                                        | void       |                                                              |
| [**Contains(KeyValuePair\<TKey, TValue\> item)**](#containskeyvaluepairtkey-tvalue-item) | bool       |                                                              |
| [**ContainsKey(TKey key)**](#containskeytkey-key)            | bool       |                                                              |
| [**GetEnumerator()**](#getenumerator)                        | Enumerator |                                                              |
| [**Remove(KeyValuePair\<TKey, TValue\> item)**](#removekeyvaluepairtkey-tvalue-item) | bool       |                                                              |
| [**Remove(TKey key)**](#removetkey-key)                      | bool       |                                                              |
| [**TryGetValue(TKey key, out TValue value)**](#trygetvaluetkey-key-out-tvalue-value) | bool       |                                                              |
| [**UpdateKey(TKey key, Action updateKey)**](#updatekeytkey-key-action-updatekey) | void       | Allows to update fields of a **key** that take part in calculating hash of the object without losing reference to the object in the dictionary. |

## Constructors

### FastIterationDictionary\<TKey, TValue\>(int capacity)




## Methods

### Add(TKey key, TValue value)




### Clear()




### Contains(KeyValuePair\<TKey, TValue\> item)




### Returns

bool


### ContainsKey(TKey key)




### Returns

bool


### GetEnumerator()




### Returns

Enumerator


### Remove(KeyValuePair\<TKey, TValue\> item)




### Returns

bool


### Remove(TKey key)




### Returns

bool


### TryGetValue(TKey key, out TValue value)




### Returns

bool


### UpdateKey(TKey key, Action updateKey)

Allows to update fields of a **key** that take part in calculating hash of the object without
losing reference to the object in the dictionary.

| Parameter | Type   | Description                |
| --------- | ------ | -------------------------- |
| key       | TKey   | A key to update.           |
| updateKey | Action | The action to take on key. |


# FuzzySearch Class

Namespace: SolidUtilities.Helpers

Implementation of the fuzzy search algorithm.

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**CanBeIncluded(string searchString, string itemName, out int score)**](#canbeincludedstring-searchstring-string-itemname-out-int-score) | bool    | Determines if an item should be included in the search result and outputs its score (its position in the<br>list of matching items.) |

## Methods

### CanBeIncluded(string searchString, string itemName, out int score)

Determines if an item should be included in the search result and outputs its score (its position in the
list of matching items.)

| Parameter    | Type    | Description                                                  |
| ------------ | ------- | ------------------------------------------------------------ |
| searchString | string  | Search string to compare the item to.                        |
| itemName     | string  | Name of the item to include in the result list.              |
| score        | out int | Score of the item that determines how high in the result list it should be placed. |


### Returns

bool

Whether to include the result in the list.

## Examples

```
            EnumerateTree()
            .Where(node =&gt; node.Type != null)
            .Select(node =&gt;
            {
                bool includeInSearch = FuzzySearch.CanBeIncluded(_searchString, node.FullTypeName, out int score);
                return new { score, item = node, include = includeInSearch };
            })
            .Where(x =&gt; x.include)
            .OrderByDescending(x =&gt; x.score)
            .Select(x =&gt; x.item));
            
```

# Hash Class

Namespace: SolidUtilities.Helpers

Collection of useful hashing methods.

## Methods

| Name                                        | Returns | Summary                                                      |
| ------------------------------------------- | ------- | ------------------------------------------------------------ |
| [**SHA1(string input)**](#sha1string-input) | string  | Hashes **input** using **System.Security.Cryptography.SHA1Managed** and converts bytes array to string. |

## Methods

### SHA1(string input)

Hashes **input** using **System.Security.Cryptography.SHA1Managed** and converts bytes array to string.

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| input     | string | The string to hash. |


### Returns

string

SHA1 hash converted to string.

# HorizontalBlock Struct

Namespace: SolidUtilities.Helpers

Draws content in the horizontal direction.

## Constructors

| Name                                                         | Summary                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [**HorizontalBlock(GUIStyle style)**](#horizontalblockguistyle-style) | Starts drawing content in the horizontal direction. Pass null if you don't want any GC allocation. |

## Methods

| Name                      | Returns | Summary |
| ------------------------- | ------- | ------- |
| [**Dispose()**](#dispose) | void    |         |

## Constructors

### HorizontalBlock(GUIStyle style)

Starts drawing content in the horizontal direction. Pass null if you don't want any GC allocation.

| Parameter | Type     | Description             |
| --------- | -------- | ----------------------- |
| style     | GUIStyle | The style to draw with. |


## Methods

### Dispose()




# Timer Struct

Namespace: SolidUtilities.Helpers

Basic timer that logs execution time of a method or part of the method. It does not warm up the execution and
runs the actions only once.

## Methods

| Name                                                         | Returns                | Summary                                   |
| ------------------------------------------------------------ | ---------------------- | ----------------------------------------- |
| [**CheckInMilliseconds(string actionName)**](#checkinmillisecondsstring-actionname) | [Timer](#timer-struct) | Log time the action took in milliseconds. |
| [**CheckInNanoseconds(string actionName)**](#checkinnanosecondsstring-actionname) | [Timer](#timer-struct) | Log time the action took in nanoseconds.  |
| [**Dispose()**](#dispose)                                    | void                   |                                           |

## Methods

### CheckInMilliseconds(string actionName)

Log time the action took in milliseconds.

| Parameter  | Type   | Description                                     |
| ---------- | ------ | ----------------------------------------------- |
| actionName | string | Name of the action which execution is measured. |


### Returns

[Timer](#timer-struct)

New instance of timer.

## Examples

```
            using (Timer.CheckInMilliseconds("Show popup"))
            {
                var dropdownWindow = new DropdownWindow(rect);
                dropdownWindow.ShowInPopup();
            }
            
```

### CheckInNanoseconds(string actionName)

Log time the action took in nanoseconds.

| Parameter  | Type   | Description                                     |
| ---------- | ------ | ----------------------------------------------- |
| actionName | string | Name of the action which execution is measured. |


### Returns

[Timer](#timer-struct)

New instance of timer.

## Examples

```
            using (Timer.CheckInNanoseconds("Show popup"))
            {
                var dropdownWindow = new DropdownWindow(rect);
                dropdownWindow.ShowInPopup();
            }
            
```

### Dispose()




# TimeUnit Enum

Namespace: SolidUtilities.Helpers


## Values

| Name             | Summary |
| ---------------- | ------- |
| **Milliseconds** |         |
| **Nanoseconds**  |         |

# TypeHelper Class

Namespace: SolidUtilities.Helpers

Different helper functions for **System.Type**

## Methods

| Name                                                         | Returns | Summary                                                      |
| ------------------------------------------------------------ | ------- | ------------------------------------------------------------ |
| [**MakeClassFriendly(string rawTypeName)**](#makeclassfriendlystring-rawtypename) | string  | Returns a type name without restricted characters. It can then be used as a class/field name. |
| [**MakeGenericTypeDefinition(Type typeToCheck)**](#makegenerictypedefinitiontype-typetocheck) | Type    | Makes the type a generic type definition if it is not.       |
| [**ReplaceWithBuiltInName(string fullTypeName, bool withFolder)**](#replacewithbuiltinnamestring-fulltypename-bool-withfolder) | string  | Returns a built-in name for **fullTypeName** if the built-in analogue exists. |
| [**StripGenericSuffix(string typeName)**](#stripgenericsuffixstring-typename) | string  | Strips the generic suffix from **typeName** and leaves only the type name itself. |

## Methods

### MakeClassFriendly(string rawTypeName)

Returns a type name without restricted characters. It can then be used as a class/field name.

| Parameter   | Type   | Description                     |
| ----------- | ------ | ------------------------------- |
| rawTypeName | string | Short or full name of the type. |


### Returns

string

A type name without restricted characters.

### MakeGenericTypeDefinition(Type typeToCheck)

Makes the type a generic type definition if it is not.

| Parameter   | Type | Description                                   |
| ----------- | ---- | --------------------------------------------- |
| typeToCheck | Type | The type to get generic type definition from. |


### Returns

Type

A type that was made GenericTypeDefinition.

## Examples

```
             void UseGenericType(Type genericType)
             {
                 genericType = TypeHelper.MakeSureIsGenericTypeDefinition(genericType);
                 // Use genericType
             }
            
             UseGenericType(typeof(GenericClass&lt;&gt;)); // is the right way to use the method
             UseGenericType(typeof(GenericClass&lt;int&gt;)); // but this works too now
             
```

### ReplaceWithBuiltInName(string fullTypeName, bool withFolder)

Returns a built-in name for **fullTypeName** if the built-in analogue exists.

| Parameter    | Type   | Description                                            |
| ------------ | ------ | ------------------------------------------------------ |
| fullTypeName | string | Full name of the type.                                 |
| withFolder   | bool   | Whether to prepend the built-in type with "Built-in.". |


### Returns

string

A built-in name for **fullTypeName** if the built-in analogue exists.

## Examples

```
             string intName = typeof(System.Int32).FullName;
             Debug.Log(intName.TryReplaceWithBuiltInName()); // prints "Built-in.int"
            
             string intName = typeof(System.Int32).FullName;
             Debug.Log(intName.TryReplaceWithBuiltInName(true)); // prints "int"
             
```

### StripGenericSuffix(string typeName)

Strips the generic suffix from **typeName** and leaves only the type name itself.

| Parameter | Type   | Description                                    |
| --------- | ------ | ---------------------------------------------- |
| typeName  | string | The name of the type to strip the suffix from. |


### Returns

string

Type name without a generic suffix.

# VerticalBlock Struct

Namespace: SolidUtilities.Helpers

Draws content in the vertical direction.

## Constructors

| Name                                                         | Summary                                           |
| ------------------------------------------------------------ | ------------------------------------------------- |
| [**VerticalBlock(GUIStyle style)**](#verticalblockguistyle-style) | Starts drawing content in the vertical direction. |

## Methods

| Name                      | Returns | Summary |
| ------------------------- | ------- | ------- |
| [**Dispose()**](#dispose) | void    |         |

## Constructors

### VerticalBlock(GUIStyle style)

Starts drawing content in the vertical direction.

| Parameter | Type     | Description                                                  |
| --------- | -------- | ------------------------------------------------------------ |
| style     | GUIStyle | The style to draw with. Pass null to draw with default style. |


## Methods

### Dispose()




# SerializableDictionary\<TKey, TValue\> Class

Namespace: SolidUtilities.SerializableCollections

Dictionary that can be serialized by Unity and shown in the inspector.

## Examples

```
            public class Animals : MonoBehaviour
            {
                [SerializeField] private SerializableDictionary&lt;string, Animal&gt; _animals;
            }
            
```

## Remarks

This is a fork of https://github.com/azixMcAze/Unity-SerializableDictionary. I cleaned it up and refactored a bit.

## Properties

| Name                                      | Type                  | Summary |
| ----------------------------------------- | --------------------- | ------- |
| **Keys**                                  | ICollection\<TKey\>   |         |
| **Values**                                | ICollection\<TValue\> |         |
| **Count**                                 | int                   |         |
| **IsReadOnly**                            | bool                  |         |
| **IsFixedSize**                           | bool                  |         |
| **System.Collections.IDictionary.Keys**   | ICollection           |         |
| **System.Collections.IDictionary.Values** | ICollection           |         |
| **IsSynchronized**                        | bool                  |         |
| **SyncRoot**                              | Object                |         |
| **Item**                                  | Object                |         |
| **Item**                                  | TValue                |         |

## Constructors

| Name                                                         | Summary |
| ------------------------------------------------------------ | ------- |
| [**SerializableDictionary\<TKey, TValue\>(IDictionary\<TKey, TValue\> dict)**](#serializabledictionarytkey-tvalueidictionarytkey-tvalue-dict) |         |

## Methods

| Name                                                         | Returns                                     | Summary |
| ------------------------------------------------------------ | ------------------------------------------- | ------- |
| [**Add(KeyValuePair\<TKey, TValue\> item)**](#addkeyvaluepairtkey-tvalue-item) | void                                        |         |
| [**Add(TKey key, TValue value)**](#addtkey-key-tvalue-value) | void                                        |         |
| [**Add(Object key, Object value)**](#addobject-key-object-value) | void                                        |         |
| [**Clear()**](#clear)                                        | void                                        |         |
| [**Contains(KeyValuePair\<TKey, TValue\> item)**](#containskeyvaluepairtkey-tvalue-item) | bool                                        |         |
| [**Contains(Object key)**](#containsobject-key)              | bool                                        |         |
| [**ContainsKey(TKey key)**](#containskeytkey-key)            | bool                                        |         |
| [**CopyFrom(IDictionary\<TKey, TValue\> dict)**](#copyfromidictionarytkey-tvalue-dict) | void                                        |         |
| [**CopyTo(KeyValuePair\<TKey, TValue\>[] array, int arrayIndex)**](#copytokeyvaluepairtkey-tvalue-array-int-arrayindex) | void                                        |         |
| [**CopyTo(Array array, int index)**](#copytoarray-array-int-index) | void                                        |         |
| [**GetEnumerator()**](#getenumerator)                        | IEnumerator\<KeyValuePair\<TKey, TValue\>\> |         |
| [**GetObjectData(SerializationInfo info, StreamingContext context)**](#getobjectdataserializationinfo-info-streamingcontext-context) | void                                        |         |
| [**OnAfterDeserialize()**](#onafterdeserialize)              | void                                        |         |
| [**OnBeforeSerialize()**](#onbeforeserialize)                | void                                        |         |
| [**OnDeserialization(Object sender)**](#ondeserializationobject-sender) | void                                        |         |
| [**Remove(TKey key)**](#removetkey-key)                      | bool                                        |         |
| [**Remove(KeyValuePair\<TKey, TValue\> item)**](#removekeyvaluepairtkey-tvalue-item) | bool                                        |         |
| [**Remove(Object key)**](#removeobject-key)                  | void                                        |         |
| [**TryGetValue(TKey key, out TValue value)**](#trygetvaluetkey-key-out-tvalue-value) | bool                                        |         |

## Constructors

### SerializableDictionary\<TKey, TValue\>(IDictionary\<TKey, TValue\> dict)




## Methods

### Add(KeyValuePair\<TKey, TValue\> item)




### Add(TKey key, TValue value)




### Add(Object key, Object value)




### Clear()




### Contains(KeyValuePair\<TKey, TValue\> item)




### Returns

bool


### Contains(Object key)




### Returns

bool


### ContainsKey(TKey key)




### Returns

bool


### CopyFrom(IDictionary\<TKey, TValue\> dict)




### CopyTo(KeyValuePair\<TKey, TValue\>[] array, int arrayIndex)




### CopyTo(Array array, int index)




### GetEnumerator()




### Returns

IEnumerator<KeyValuePair<TKey, TValue>>


### GetObjectData(SerializationInfo info, StreamingContext context)




### OnAfterDeserialize()




### OnBeforeSerialize()




### OnDeserialization(Object sender)




### Remove(TKey key)




### Returns

bool


### Remove(KeyValuePair\<TKey, TValue\> item)




### Returns

bool


### Remove(Object key)




### TryGetValue(TKey key, out TValue value)




### Returns

bool


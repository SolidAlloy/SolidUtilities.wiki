<table>
<tbody>
<tr>
<td><a href="#editoricons">EditorIcons</a></td>
<td><a href="#editoricon">EditorIcon</a></td>
</tr>
<tr>
<td><a href="#editoriconsdatabase">EditorIconsDatabase</a></td>
<td><a href="#contentcache">ContentCache</a></td>
</tr>
<tr>
<td><a href="#drawhelper">DrawHelper</a></td>
<td><a href="#editordrawhelper">EditorDrawHelper</a></td>
</tr>
<tr>
<td><a href="#popuphelper">PopupHelper</a></td>
<td><a href="#texturehelper">TextureHelper</a></td>
</tr>
<tr>
<td><a href="#serializabledictionarypropertydrawer">SerializableDictionaryPropertyDrawer</a></td>
</tr>
</tbody>
</table>


## EditorIcons

Collection of icons to use for creating custom inspectors and drawers. Icons can have different tints depending on their state: active, highlighted, etc.

#### Example


```
var messageContent = new GUIContent(message, EditorIcons.Info);
EditorIcon triangleIcon = Expanded ? EditorIcons.TriangleDown : EditorIcons.TriangleRight;
```


### Database

Scriptable object that holds references to textures, materials, and other resources used in <a href="#editoricons">EditorIcons</a>.

### Info

The default Unity info icon.

### TriangleDown

Triangle with one of the vertices looking to the bottom. Useful in foldout menus.

### TriangleRight

Triangle with one of the vertices looking to the right. Useful in foldout menus.


## EditorIcon

Icon that can have different tints depending on its state: active, highlighted, etc. Useful for creating custom inspectors and drawers.

### Active

Icon with the active state tint.

### Default

Icon with the default color.

### Highlighted

Icon with the highlighted state tint.


## EditorIconsDatabase

Scriptable object that holds references to resources needed for <a href="#solidutilities.editor.editoricons">SolidUtilities.Editor.EditorIcons</a>. With this database, we only need to know a GUID of the scriptable object instead of GUIDS or paths to all the resources used in <a href="#solidutilities.editor.editoricons">SolidUtilities.Editor.EditorIcons</a>.


## ContentCache

Allows to create a <a href="#unityengine.guicontent">UnityEngine.GUIContent</a> instance and keep it in cache, reducing the garbage collection overhead.

### GetItem(text)

Get cached GUIContent or create a new one and cache it.

| Name | Description |
| ---- | ----------- |
| text | *System.String*<br>Text in GUIContent. |

#### Returns

GUIContent instance containing the text.

#### Example


```
GUI.Label(placeHolderArea, ContentCache.GetItem(placeholder), PlaceholderStyle);
```



## DrawHelper

Different useful methods that simplify <a href="#unityengine.guilayout">UnityEngine.GUILayout</a> API.

### CloseButton(buttonRect)

Draws the close button.

| Name | Description |
| ---- | ----------- |
| buttonRect | *UnityEngine.Rect*<br>Rect the button should be located in. |

#### Returns

Whether the button was pressed.

#### Example


```
if (DrawHelper.CloseButton(buttonRect))
{
    searchText = string.Empty;
    GUI.FocusControl(null);
}
```


### DrawHorizontally(drawContent)

Draws content in the horizontal direction.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action*<br>Action that draws the content. |

#### Example


```
DrawHelper.DrawHorizontally(() =>
{
    selectedValue = DrawSelectorDropdownAndGetSelectedValue();

    if (Event.current.type == EventType.Repaint)
        DrawHamburgerMenuButton();
});
```


### DrawVertically(drawContent)

Draws content in the vertical direction.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action*<br>Action that draws the content. |

#### Example


```
DrawHelper.DrawVertically(() =>
{
    EditorDrawHelper.DrawInfoMessage("No types to select.");
});
```


### DrawVertically(style, drawContent)

Draws content in the vertical direction.

| Name | Description |
| ---- | ----------- |
| style | *UnityEngine.GUIStyle*<br>Style to draw the content with. |
| drawContent | *System.Action*<br>Action that draws the content. |

#### Example


```
DrawHelper.DrawVertically(DropdownStyle.NoPadding, () =>
{
    EditorDrawHelper.DrawInfoMessage("No types to select.");
});
```


### ExpandWidth(expand)

<a href="#unityengine.guilayout.expandwidth(system.boolean)">UnityEngine.GUILayout.ExpandWidth(System.Boolean)</a> that is instantiated only once, reducing the garbage collection overhead.

| Name | Description |
| ---- | ----------- |
| expand | *System.Boolean*<br>Whether to expand width. |

#### Returns

<a href="#unityengine.guilayout.expandwidth(system.boolean)">UnityEngine.GUILayout.ExpandWidth(System.Boolean)</a> with the given expand bool.

#### Example


```
EditorGUILayout.BeginHorizontal(
    SearchToolbarStyle,
    GUILayout.Height(toolbarHeight),
    DrawHelper.ExpandWidth(false));
```



## EditorDrawHelper

Different useful methods that simplify <a href="#unityeditor.editorguilayout">UnityEditor.EditorGUILayout</a> API.

### CheckIfChanged(drawContent)

Draws content and checks if it was changed.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action*<br>Action that draws the content. |

#### Returns

Whether the content was changed.

#### Example


```
bool changed = EditorDrawHelper.CheckIfChanged(() =>
{
    _searchString = DrawSearchField(innerToolbarArea, _searchString);
});
```


### ContentCache

Cache that creates <a href="#unityengine.guicontent">UnityEngine.GUIContent</a> instances and keeps them, reducing the garbage collection overhead.

### DrawBorders(rectWidth, rectHeight, color, borderWidth)

Draws borders with a given color and width around a rectangle.

| Name | Description |
| ---- | ----------- |
| rectWidth | *System.Single*<br>Width of the rectangle. |
| rectHeight | *System.Single*<br>Height of the rectangle. |
| color | *UnityEngine.Color*<br>Color of the borders. |
| borderWidth | *System.Single*<br>Width of the borders. |

#### Example


```
EditorDrawHelper.DrawBorders(position.width, position.height, DropdownStyle.BorderColor);
```


### DrawInfoMessage(message)

Shows the info message.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>The message to output. |

#### Example


```
EditorDrawHelper.DrawInfoMessage("No types to select.");
```


### DrawInScrollView(scrollPos, drawContent)

Draws content in an automatically laid out scroll view.

| Name | Description |
| ---- | ----------- |
| scrollPos | *UnityEngine.Vector2*<br>Position of the thumb. |
| drawContent | *System.Action*<br>Action that draws the content in the scroll view. |

#### Returns

The new thumb position.

#### Example


```
_thumbPos = EditorDrawHelper.DrawInScrollView(_thumbPos, () =>
{
    float contentHeight = EditorDrawHelper.DrawVertically(_selectionTree.Draw, _preventExpandingHeight,
        DropdownStyle.BackgroundColor);
});
```


### DrawVertically(drawContent, option, backgroundColor)

Draws content in the vertical direction.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action*<br>Action that draws the content. |
| option | *UnityEngine.GUILayoutOption*<br>Option to draw the vertical group with. |
| backgroundColor | *UnityEngine.Color*<br>Background of the vertical group rectangle. |

#### Returns

Height of the vertical group rectangle.

#### Example


```
float contentHeight = EditorDrawHelper.DrawVertically(_selectionTree.Draw, _preventExpandingHeight,
    DropdownStyle.BackgroundColor);
```


### DrawVertically(drawContent)

Draws content in the vertical direction.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action*<br>Action that draws the content. |

#### Returns

Rectangle of the vertical group.

#### Example


```
Rect newWholeListRect = EditorDrawHelper.DrawVertically(() =>
{
    for (int index = 0; index < nodes.Count; ++index)
        nodes[index].DrawSelfAndChildren(0, visibleRect);
});
```


### DrawVertically(drawContent)

Draws content in the vertical direction.

| Name | Description |
| ---- | ----------- |
| drawContent | *System.Action{UnityEngine.Rect}*<br>Action that draws the content. |

#### Example


```
EditorDrawHelper.DrawVertically(windowRect =>
{
    if (Event.current.type == EventType.Repaint)
        _windowRect = windowRect;

    for (int index = 0; index < nodes.Count; ++index)
        nodes[index].DrawSelfAndChildren(0, visibleRect);
});
```


### DrawWithSearchToolbarStyle(drawToolbar, toolbarHeight)

Draws search toolbar with the search toolbar style.

| Name | Description |
| ---- | ----------- |
| drawToolbar | *System.Action*<br>Action that draws the toolbar. |
| toolbarHeight | *System.Single*<br>Height of the toolbar. |

#### Example


```
EditorDrawHelper.DrawWithSearchToolbarStyle(DrawSearchToolbar, DropdownStyle.SearchToolbarHeight);
```


### FocusedTextField(rect, text, placeholder, style, controlName)

Draws a text field that is always focused.

| Name | Description |
| ---- | ----------- |
| rect | *UnityEngine.Rect*<br>Rectangle to draw the field in. |
| text | *System.String*<br>The text to show in the field. |
| placeholder | *System.String*<br>Placeholder to show if the field is empty. |
| style | *UnityEngine.GUIStyle*<br>Style to draw the field with. |
| controlName | *System.String*<br>Unique control name of the field. |

#### Returns

The text that was written to the field.

#### Example


```
searchText = EditorDrawHelper.FocusedTextField(searchFieldArea, searchText, "Search",
                DropdownStyle.SearchToolbarStyle, _searchFieldControlName);
```



## PopupHelper

Helps to draw a popup window.

### CalculatePopupWidth(items, style, globalOffsetWidth, indentWidth, flatTree)

Calculates recommended width for a popup window with a tree of items so that all items in the tree are readable.

| Name | Description |
| ---- | ----------- |
| items | *System.Collections.Generic.IEnumerable{System.String}*<br>Paths to the items in popup. Parts of the path should be separated by slashes. |
| style | *UnityEngine.GUIStyle*<br>Style of the items' labels. |
| globalOffsetWidth | *System.Int32*<br>Global offset in pixels all items have, if any. |
| indentWidth | *System.Int32*<br>Indent width in pixels each new subfolder has in the path. |
| flatTree | *System.Boolean*<br>Calculate recommended width for a flat tree. |

#### Returns

The recommended width a popup window should have.

#### Example


```
float windowWidth = PopupHelper.CalculatePopupWidth(
    _selectionTree.SelectionPaths,
    DropdownStyle.DefaultLabelStyle,
    (int) DropdownStyle.GlobalOffset,
    (int) DropdownStyle.IndentWidth,
    false);
```


### RightIndent

This makes a little indent after the longest item so that it is readable.


## TextureHelper

Helps to create new textures.

### WithSRGBWrite(createTexture)

Temporarily sets <a href="#unityengine.gl.srgbwrite">UnityEngine.GL.sRGBWrite</a> to true, then executes the action.

| Name | Description |
| ---- | ----------- |
| createTexture | *System.Action*<br>Action that creates a texture while <a href="#unityengine.gl.srgbwrite">UnityEngine.GL.sRGBWrite</a> is set to true. |

#### Example


```
TextureHelper.WithSRGBWrite(() =>
{
    GL.Clear(false, true, new Color(1f, 1f, 1f, 0f));
    Graphics.Blit(Default, temporary, material);
});
```


### WithTemporaryActiveTexture(width, height, depthBuffer, useTexture)

Creates a temporary texture, sets it as active in <a href="#unityengine.rendertexture.active">UnityEngine.RenderTexture.active</a>, executes an action, then returns the previous active texture.

| Name | Description |
| ---- | ----------- |
| width | *System.Int32*<br>Width of the temporary texture in pixels. |
| height | *System.Int32*<br>Height of the temporary texture in pixels. |
| depthBuffer | *System.Int32*<br>Depth buffer of the temporary texture. |
| useTexture | *System.Action{UnityEngine.RenderTexture}*<br>Action that uses the temporary texture. |

#### Example


```
TextureHelper.WithTemporaryActiveTexture(icon.width, icon.height, 0, temporary =>
{
    Graphics.Blit(icon, temporary, material);
});
```


### WithTemporaryTexture(width, height, depthBuffer, useTexture)

Creates a temporary texture, executes an action that uses it, then removes it.

| Name | Description |
| ---- | ----------- |
| width | *System.Int32*<br>Width of the temporary texture in pixels. |
| height | *System.Int32*<br>Height of the temporary texture in pixels. |
| depthBuffer | *System.Int32*<br>Depth buffer of the temporary texture. |
| useTexture | *System.Action{UnityEngine.RenderTexture}*<br>Action that uses the temporary texture. |

#### Example


```
WithTemporaryTexture(icon.width, icon.height, 0, temporary =>
{
    Graphics.Blit(icon, temporary, material);
});
```



## SerializableDictionaryPropertyDrawer

Property drawer for <a href="#solidutilities.serializablecollections.serializabledictionary\`2">SolidUtilities.SerializableCollections.SerializableDictionary\`2</a>.

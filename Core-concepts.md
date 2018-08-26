# `Config` class
Static config class which holds all the configuration

# `TagCreator` class
Static utility class for creating all tags

Use static import:
```
using static DotNet2HTML.TagCreator;
```

## `TagCreator.Join()`
Method for joining small snippets like:
```cs
P(Join("This paragraph has", B("bold"), "and", I("italic"), "text."))
```

## `TagCreator.If(bool condition, T ifValue)`
If-expression for use in method calls
```cs
Div().WithClasses("menu-element", If(isActive, "active"))
```

## `TagCreator.IfElse(bool condition, T ifValue, T elseValue)`
If/else-expression for use in method calls
```cs
Div().WithClasses("menu-element", IfElse(isActive, "active", "not-active"))
```

# `Tag` class
Is extended by `ContainerTag` (ex `<div></div>`) and `EmptyTag` (ex `<br>`)

## `Tag.Attr(string attribute, object value)`
Set an attribute on the tag

## `Tag.WithXXX(string value)`
Calls Attr with the predefined attribute (ex `.WithId`, `.WithClass`, etc.)
Using C# Lambda syntax, you can write loops using the Each method, inside your HTML-builder:

```cs
Body(
    Div(Attrs("#employees"),
        P("Some sibling element"),
        Each(employees, (employee) => 
            Div(Attrs(".employee"),
                H2(employee.Name),
                Img().WithSrc(employee.ImgPath),
                P(employee.Title)
            )
        )
    )
)
```

If you need to filter you collection, DotNet2HTML has a built in Filter function too:
```cs
Body(
    Div(Attrs("#employees"),
        P("Some sibling element"),
        Each(Filter(employees, (employee) => employee != null), (employee) => 
            Div(Attrs(".employee"),
                H2(employee.Name),
                Img().WithSrc(employee.ImgPath),
                P(employee.Title)
            )
        )
    )
)
```

Since this is pure C#, all the Employee properties/methods (Name, ImgPath, Title) are available to you, and you get autocomplete suggestions and compile time errors.

Given three random employees, all the above approaches would give the same HTML:
```html
<body>
    <div id="employees">
        <div class="employee">
            <h2>David</h2>
            <img src="/img/david.png">
            <p>Creator of Bad Libraries</p>
        </div>
        <div class="employee">
            <h2>Christian</h2>
            <img src="/img/christian.png">
            <p>Fanboi of Jenkins</p>
        </div>
        <div class="employee">
            <h2>Paul</h2>
            <img src="/img/paul.png">
            <p>Hater of Lambda Expressions</p>
        </div>
    </div>
</body>
```
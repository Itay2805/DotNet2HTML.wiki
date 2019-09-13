Creating a basic HTML structure in DotNet2HTML is pretty similar to plain HTML. This C# Code:

```CS
Html(
    Head(
        Title("Title"),
        Link().WithRel("stylesheet").WithHref("/css/main.css")
    ),
    Body(
        Main(Attrs("#main.content"),
            H1("Heading!")
    )
)
```

Becomes this HTML:
```html
<html>
    <head>
        <title>Title</title>
        <link rel="stylesheet" href="/css/main.css">
    </head>
    <body>
        <main id="main" class="content">
            <h1>Heading!</h1>
        </main>
    </body>
<html>
```

It's literally impossible to forget to close a div, mistype an attribute name, or forget an attribute quote! Remember to include the C# wrapping code though, dotnet2html is not a template language, all files are .cs.
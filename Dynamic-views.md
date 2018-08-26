Once you've set up [partials](Partials), you can call them from wherever, which greatly reduces potential errors. Let's say we want to include the form from the partials-example in our webpage. We want a header above and a footer below. A lot of templating languages make you do this:
```html
#include("/path/to/header")
#setTitle("Signup page")
<h1>Please sign up</h1>
<form>
...
</form>
#include("/path/to/footer")
```
This is a pain to work with. You have no idea what the header and footer expects, and you have no way to affect how they treat your content. You can easily break the site by forgetting to close divs, or by forgetting to include either the header or the footer in one of your views. In DotNet2HTML you can specify the context in which a view is rendered, and supply the rendering method with type safe parameters! If we want to insert our form in a header/footer frame, we simply create a MainView and make it take our view as an argument:
```cs
class MainView
{
    public static string Render(string pageTitle, params DomContent[] tags)
    {
        return Document(
                    Html(
                        Head(
                            Title(pageTitle)
                        ),
                        Body(
                            Header(
                                ...
                            ),
                            DotNet2HTML.TagCreator.Main(
                                tags
                            ),
                            Footer(
                                ...
                            )
                        )
                    )
                );
    }
}

MainView.Render(
    "Signup page",
    H1("Please sign up"),
    Form().WithMethod("post").With(
        EmailInput("Email address"),
        ChoosePasswordInput("Choose password"),
        RepeatPasswordInput("Repeat password"),
        SubmitButton("Sign up")
    )
);
```
Which will result in the rendered HTML:
```html
<html>
    <head>
        <title>Signup page</title>
    </head>
    <body>
    <header>
        ...
    </header>
    <main>
        <h1>Please sign up</h1>
        <form method="post">
            <input type="email" id="email" name="email" placeholder="Email address" required>
            <input type="password" id="choosePassword" name="choosePassword" placeholder="Choose password" required>
            <input type="password" id="repeatPassword" name="repeatPassword" placeholder="Repeat password" required>
            <button type="submit">Sign up</button>
        </form>
    </main>
    <footer>
        ...
    </footer>
    </body>
</html>
```
We would now get a compilation error if we forgot to include a title, and there is 0 chance of forgetting either header or footer, mistyping paths, forgetting to close divs, or anything else.
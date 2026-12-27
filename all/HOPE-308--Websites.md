# HOPE 308 -- Websites

| | |
| --- | --- |
| HOPE: | 308 |
| Title: | Websites |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 27-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Renderer decision

[HOPE 330](HOPE-330--Flutter-Application-Rendering.md) selects Flutter for
desktop, mobile and browser applications and hug studio. Semantic HTML
remains first-class for websites, docs and progressive enhancement.

## First page

A website author should control the URL, markup and navigation. Add this to
`timer.py` from the [roadmap](HOPE-300--Hug-3-Roadmap.md) to give the tool a home page.

```python
@hug.page("/")
def home():
    """Time tools."""
    return hug.html('<h1>Time tools</h1><a href="/timer">Convert a duration</a>')
```

A page registers an HTTP GET route with an HTML response. The function
runs on GET, so keep it read-only. A generated [UI](HOPE-307--Browser-UI.md)
runs its calculation on POST. Both use the same HTTP app. A website needs
neither a generated form nor a JSON API.

`hug.html` marks trusted author-written markup. Never interpolate user data
into it. Plain strings are escaped. The default document supplies a doctype,
language, UTF-8 charset, viewport and a title from the docstring or function
name. Authors who need the full document can supply a template.

## Grow into a site

Replace the first page with the following definitions. Keep the timer.
Create `templates/` and `assets/` beside the module.

```python
@hug.page("/", template="home.html")
def home():
    return {"title": "Time tools"}


@hug.page("/about", template="about.html")
def about():
    return {"title": "About"}


hug.assets("/assets", directory="assets")
```

Try Jinja for inheritance and escaping. Load it only for templated pages.
The example describes the required behavior. Choose the template adapter
and distribution model after measuring install size and startup.

In `templates/base.html` put the shared navigation and stylesheet.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ title }}</title>
    <link rel="stylesheet" href="/assets/site.css">
  </head>
  <body>
    <nav><a href="/">Home</a> <a href="/about">About</a></nav>
    <main>{% block content %}{% endblock %}</main>
  </body>
</html>
```

In `templates/home.html` link to the tool.

```html
{% extends "base.html" %}
{% block content %}
  <h1>{{ title }}</h1>
  <a href="/timer">Convert a duration</a>
{% endblock %}
```

In `templates/about.html` explain the calculation.

```html
{% extends "base.html" %}
{% block content %}
  <h1>{{ title }}</h1>
  <p>Multiply minutes by 60 and add leftover seconds.</p>
{% endblock %}
```

In `assets/site.css` set a readable line length.

```css
body { max-width: 65ch; margin: 2rem auto; padding: 0 1rem; font: 1.125rem/1.5 system-ui; }
```

## Embedding a tool

A page without an explicit template may also return a
[component tree](HOPE-309--Composable-Interfaces.md). The default renderer
supplies the document shell. A generated form inside the tree registers a
page-local submission handler. GET builds the description and reads declared
views. Only a validated POST invokes the form action. Reserve component
routes during app setup and reject collisions with authored routes.
See the [board example](HOPE-316--The-Fifteen-Minute-Application.md).

## A page per resource

```python
@hug.page("/books/{book_id}")
def book(book_id: int, edition: str = "current"):
    return hug.heading(f"Book {book_id} · {edition}")
```

At `/books/7?edition=first`, the page receives the integer 7 and the
string "first". Each segment placeholder names a required public scalar.
Share this rule with JSON and streaming routes. Reject ambiguous
patterns, asset conflicts and repeated input across sources before
dispatch. Keep type conversion consistent with query fields. Report
path fields separately from query and body fields in OpenAPI.

A page author who requires positive book IDs can declare that
[invariant](HOPE-332--First-Class-Invariants.md) once on the input.
Check that `/books/0` then fails before a page read. A plain integer
capture alone allows zero. Changing a template or linking to the page
must never change that decision.

Carry the concrete address through paging, form actions, redirects and
error recovery. A form opened on one resource must never silently
retarget another. Include actor, concrete path and page arguments when
checking submission scope and returning feedback. Keep concrete URL
values out of framework diagnostics and metrics. A path identifies a
resource. It grants no authority to read or edit it.

See the [installed contracts](https://github.com/hugapi/hug/blob/0898ef1b/docs/routes.md)
and [stale form tests](https://github.com/hugapi/hug/blob/0898ef1b/tests/test_page_paths.py).

## Routing and rendering contract

- A page uses the HTTP adapter's path and query binding, middleware and
  error handlers. Render as `text/html; charset=utf-8`.
- An explicit home page takes precedence over an automatic documentation
  fallback. Use `hug docs .` for project documentation. Reject duplicate
  explicit method/path pairs at startup, including collisions with forms.
  Keep generated pages and forms out of JSON API documentation by default.
- Template names come from registration. Resolve them under the module's
  template directory, require a mapping result, autoescape HTML and fail
  on undefined variables. Show file and line locally and a generic error
  in production. Watch templates and stylesheets in development.
- Resolve the asset directory relative to the app file. Only the named asset root is public.
  No implicit serving of the working directory, source or templates.

## Acceptance walk

Start from a different working directory. Follow Home → About → Home →
Convert a duration. Check the stylesheet, submit the form, then fetch
`/seconds?minutes=2` and verify JSON 120. Change the base navigation once
and check both pages. Put `<em>test</em>` in the title value and verify
literal text. Check that missing assets, parent paths and symlinks outside
the asset root cannot serve source files. Remove the UI decorator and its
link and verify that the two pages still work independently.

## Local pictures and page links

A picture in a composed page needs a mounted public URL and an explicit
accessibility decision.

```python
hug.assets("/assets", directory="public")

@hug.page("/returns")
def returns():
    return hug.column(
        hug.heading("Returns"),
        hug.image("/assets/desk.png", alt="Return slot below the counter"),
        hug.link("Back to checkout", "/"),
    )
```

Choose an empty text alternative only for decoration. Keep the initial
image vocabulary to PNG, JPEG, GIF and WebP under a registered mount.
Mounting the directory is a publication decision in the application.
A guarded page gives no protection to a publicly mounted file. The
editor may display the declared alternative without fetching a file.

The inline link can point to an existing fixed composed or template
page. The source page discloses its destination. Access is checked at
the destination. A site-wide navigation menu applies to composed pages
only. Keep templates in charge of their own surrounding markup.

## Review website styling

Offer scoped CSS for an HTML site or component. Show the matching scope and
external resource references before applying it. Keep untrusted previews
inert. Verify the semantic reading order and working form without CSS.
See [Visual Application Authoring](HOPE-333--Visual-Application-Authoring.md).

# HOPE 9999 -- Websites

| | |
| --- | --- |
| HOPE | 9999 |
| Title | Websites |
| Author(s) | Champion to be confirmed |
| Status | Draft |
| Type | Standards Track |
| Created | 24-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](README.md). All new syntax is proposed.

## First page

A website author should control the URL, markup and navigation. Add this to
`timer.py` from the [roadmap](README.md) to give the tool a home page.

```python
@hug.page("/")
def home():
    """Time tools."""
    return hug.html('<h1>Time tools</h1><a href="/timer">Convert a duration</a>')
```

A page registers an HTTP GET route with an HTML response. The function
runs on GET, so keep it read-only. A generated [UI](HOPE-9999--Browser-UI.md)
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


@hug.static("/assets")
def assets():
    from pathlib import Path

    return (str(Path(__file__).parent / "assets"),)
```

Use Jinja as the proposed default template adapter for its inheritance
and escaping support. Load it only for templated pages. The umbrella
install includes it. A CLI-only install has no template dependency.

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
[component tree](HOPE-9999--Composable-Interfaces.md). The default renderer
supplies the document shell. A generated form inside the tree registers a
page-local submission handler. GET builds the description and reads declared
views. Only a validated POST invokes the form action. Reserve component
routes during app setup and reject collisions with authored routes.
See the [board example](HOPE-9999--The-Fifteen-Minute-Application.md).

## Routing and rendering contract

- A page uses the HTTP adapter's path and query binding, middleware and
  error handlers. Render as `text/html; charset=utf-8`. Keep existing
  `@hug.get(..., output=hug.output_format.html)` behavior unchanged.
- An explicit home page takes precedence over an automatic documentation
  fallback. Show documentation through `hug inspect`. Reject duplicate
  explicit method/path pairs at startup, including collisions with forms.
  Keep generated pages and forms out of JSON API documentation by default.
- Template names come from registration. Resolve them under the module's
  template directory, require a mapping result, autoescape HTML and fail
  on undefined variables. Show file and line locally and a generic error
  in production. Watch templates and stylesheets in development.
- Reuse Hug's static directory handling. Only the named asset root is public.
  No implicit serving of the working directory, source or templates.

## Acceptance walk

Start from a different working directory. Follow Home → About → Home →
Convert a duration. Check the stylesheet, submit the form, then fetch
`/seconds?minutes=2` and verify JSON 120. Change the base navigation once
and check both pages. Put `<em>test</em>` in the title value and verify
literal text. Check that missing assets, parent paths and symlinks outside
the asset root cannot serve source files. Remove the UI decorator and its
link and verify that the two pages still work independently.

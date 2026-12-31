н

## Use the solid-color fallback to diagnose the gradient

[main.css](main.css) sets `background-color: #ff99ad` before `background-image: radial-gradient(at 86% 45%, hsla)`. The bare `hsla` token is not a color function or valid color stop, so that image declaration is invalid. Inspect the computed background image separately from the solid pink fallback; when completing the gradient, provide valid color stops rather than changing the recorder markup.

н

## Keep a visible focus indicator for the recorder controls

[main.css](main.css) applies `outline: none` globally, including the language selector and record, clear and download buttons in [index.html](index.html). Restore a visible `:focus-visible` style before wiring recording logic; Tab through the static mockup without enabling a microphone to verify the current control is identifiable.

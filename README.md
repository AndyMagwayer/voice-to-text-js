н

## Give the language picker an accessible name

The visible `Language :` text in [index.html](index.html) is a paragraph, not an associated label for `#language`. Before populating locales, associate a proper `<label for="language">` with the existing select. Verify its name in the browser accessibility inspector and click the label to focus the control. This static markup check requires no microphone access.

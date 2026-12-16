н

## Icons and the stylesheet

The base interface styles are in [`main.css`](main.css), but the entry page loads Boxicons from unpkg for its controls. If the buttons render but their icons do not, isolate that stylesheet request before diagnosing the local layout or microphone UI.

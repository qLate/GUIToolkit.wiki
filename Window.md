## Window : Component
Window is the root of the component hierarchy. You can create multiple windows, but only one can be active at a time.

<br>

```WindoW(const std::string& title, glm::vec2 size = {500, 500})```
- **title**: title of the window
- **size**: size of the window

<br>

```void switchFullscreen()```
- switches between fullscreen and windowed mode

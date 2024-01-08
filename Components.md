# Components

## Component
Abstract class that represents a component of the UI. It can be a window, a button, a text, etc.  

<br>

```resize(glm::vec2 size)```
- **size**: new size

<br>

```void setColor(Color color)```
- **color**: new color

<br>

```setImage(const std::string& path)```
- **path**: relative path to the image

<br>

## SubComponent : Component
Abstract class that represents a component that can be added to another component. It can be a button, a text, an input field, etc.

<br>

```SubComponent(Component* parent, glm::vec2 size)```
- **parent**: parent component
- **size**: size of the component

<br>

```void setLocalPos(glm::vec2 pos)```  
- **pos**: new position, relative to the parent

<br>

```void setAnchoredPos(glm::vec2 pos);```  
- **pos**: new position, relative to anchors

<br>

```void setAnchors(glm::vec2 min, glm::vec2 max);```  
- **min**: anchor min
- **max**: anchor max

<br>

```void setPivot(glm::vec2 pivot);```  
- **pivot**: new pivot

<br>

```	void setActive(bool isActive)```
- **isActive**: new active state

<br>

## Button : SubComponent
Buttons can be clicked and have a callback event.

<br>

```Button(const std::string& text, Component* parent, glm::vec2 size)```
- **text**: text to display on the button
- **parent**: parent component
- **size**: size of the button

<br>

```void setTextColor(Color color) const```
- **color**: color of the text

<br>

## InputField : SubComponent
Input fields can be used to enter text.

<br>

```InputField(Component* parent, glm::vec2 size)```
- **parent**: parent component
- **size**: size of the field

<br>

```void setTextColor(Color color) const;```
- **color**: color of the text

<br>

## Text : SubComponent
Text component is used to, well, display text.

```Text(const std::string& text, Component* parent, glm::vec2 size)```
- **text**: text to display
- **parent**: parent component
- **size**: size of the text box

<br>

```void setBgColor(Color color) const```
- **color**: color of the background

<br>

```void setText(const std::string& text, float fontSize = 24, Color color = Color::black())```
- **text**: new text to display
- **fontSize**: font size
- **color**: text color

<br>

## Window : Component
Window is the root of the component hierarchy. You can create multiple windows, but only one can be active at a time.

<br>

```WindoW(const std::string& title, glm::vec2 size = {500, 500})```
- **title**: title of the window
- **size**: size of the window

<br>

```void switchFullscreen()```
- switches between fullscreen and windowed mode

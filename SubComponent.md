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
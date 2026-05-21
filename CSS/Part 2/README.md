# CSS Complete Guide + Cheatsheet

## Part 2 — Layouts, Effects & Responsive Design

---

# 📚 Topics Covered

- Flexbox
- CSS Grid
- Pseudo Classes
- Pseudo Elements
- Overflow
- Z-index
- Shadows
- Transform
- Transitions
- Animations
- Hover Effects
- Responsive Design
- Media Queries
- Quick Cheatsheet

---

# 📦 Flexbox

Flexbox is used for **alignment and layouts**.

Enable Flexbox:

```css
.container {
  display: flex;
}
```

---

## Flex Direction

### Row (Default)

```css
flex-direction: row;
```

---

### Column

```css
flex-direction: column;
```

---

## Justify Content

Horizontal alignment.

```css
justify-content: center;
```

Options:

```css
center
space-between
space-around
space-evenly
flex-start
flex-end
```

Example:

```css
.container {
  display: flex;
  justify-content: center;
}
```

---

## Align Items

Vertical alignment.

```css
align-items: center;
```

Options:

```css
center
flex-start
flex-end
stretch
```

---

## Gap

Spacing between items.

```css
gap: 20px;
```

---

## Flex Wrap

Allows wrapping.

```css
flex-wrap: wrap;
```

---

## Flex Example

```html
<div class="container">
  <div class="box">1</div>

  <div class="box">2</div>

  <div class="box">3</div>
</div>
```

```css
.container {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.box {
  width: 100px;
  height: 100px;
  background: red;
}
```

---

# 🧱 CSS Grid

Grid = 2D layout system.

Enable grid:

```css
.container {
  display: grid;
}
```

---

## Grid Columns

```css
grid-template-columns: 1fr 1fr 1fr;
```

---

## Repeat Method

```css
grid-template-columns: repeat(3, 1fr);
```

---

## Gap

```css
gap: 20px;
```

---

## Grid Example

```css
.container {
  display: grid;

  grid-template-columns: repeat(3, 1fr);

  gap: 20px;
}
```

---

# 🎭 Pseudo Classes

Add style on action.

---

## Hover

```css
button:hover {
  background: red;
}
```

---

## Focus

```css
input:focus {
  outline: none;
}
```

---

## First Child

```css
li:first-child {
  color: red;
}
```

---

## Last Child

```css
li:last-child {
  color: blue;
}
```

---

# ✨ Pseudo Elements

---

## Before

```css
h1::before {
  content: "🔥";
}
```

---

## After

```css
h1::after {
  content: "🚀";
}
```

---

# 📦 Overflow

Controls extra content.

---

## Hidden

```css
overflow: hidden;
```

---

## Scroll

```css
overflow: scroll;
```

---

## Auto

```css
overflow: auto;
```

---

# 🔢 Z-index

Controls stack order.

```css
z-index: 10;
```

Higher number = top.

Example:

```css
.box {
  position: absolute;
  z-index: 100;
}
```

---

# 🌑 Shadows

---

## Box Shadow

```css
box-shadow: 0 0 10px black;
```

Example:

```css
box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.3);
```

---

## Text Shadow

```css
text-shadow: 2px 2px 5px gray;
```

---

# 🔄 Transform

Used to move/scale elements.

---

## Rotate

```css
transform: rotate(45deg);
```

---

## Scale

```css
transform: scale(1.2);
```

---

## Translate

```css
transform: translateX(50px);
```

---

## Skew

```css
transform: skew(10deg);
```

---

# ⚡ Transitions

Smooth effect.

```css
button {
  transition: 0.3s;
}
```

Example:

```css
button:hover {
  background: red;
}
```

---

# 🎞 Animations

---

## Create Animation

```css
@keyframes move {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(200px);
  }
}
```

---

## Apply Animation

```css
.box {
  animation: move 2s infinite;
}
```

---

# 🎯 Hover Effects

Card hover example:

```css
.card {
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-10px);

  box-shadow: 0 10px 20px gray;
}
```

---

# 📱 Responsive Design

Makes website work on all devices.

---

## Responsive Image

```css
img {
  max-width: 100%;
}
```

---

## Responsive Container

```css
.container {
  width: 90%;
  margin: auto;
}
```

---

# 📐 Media Queries

Used for responsiveness.

---

## Mobile Screen

```css
@media (max-width: 768px) {
  h1 {
    font-size: 20px;
  }
}
```

---

## Tablet

```css
@media (max-width: 992px) {
  .container {
    flex-direction: column;
  }
}
```

---

## Desktop

```css
@media (min-width: 1200px) {
  .container {
    max-width: 1200px;
  }
}
```

---

# 💡 Mini Responsive Example

```css
.container {
  display: flex;
  gap: 20px;
}

@media (max-width: 768px) {
  .container {
    flex-direction: column;
  }
}
```

---

# ⚡ Quick Cheatsheet

## Flexbox

```css
display: flex justify-content align-items gap flex-wrap;
```

---

## Grid

```css
display: grid grid-template-columns repeat() gap;
```

---

## Hover

```css
:hover;
```

---

## Pseudo Elements

```css
::before
::after
```

---

## Transform

```css
rotate()
scale()
translate()
skew()
```

---

## Transition

```css
transition: 0.3s;
```

---

## Animation

```css
@keyframes animation;
```

---

## Responsive

```css
@media () max-width min-width;
```

---

# ✅ End of Part 2

Next Part Includes:

- CSS Variables
- Advanced Selectors
- Gradients
- Glassmorphism
- Neumorphism
- CSS Best Practices
- Website Layout Projects
- Interview Questions
- Mega Cheatsheet

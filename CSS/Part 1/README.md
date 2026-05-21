# CSS Complete Guide + Cheatsheet

## Part 1 — Fundamentals

A complete **CSS beginner → advanced guide** with examples, quick revision, and practical usage.

![CSS](https://img.shields.io/badge/CSS-3-blue?logo=css3)
![HTML](https://img.shields.io/badge/Frontend-Styling-orange)

---

# 📚 Table of Contents

- Introduction
- Why CSS?
- CSS Syntax
- Ways to Add CSS
- Selectors
- Colors
- Backgrounds
- Text Styling
- Fonts
- Borders
- Margin & Padding
- Box Model
- Width & Height
- Units
- Display Property
- Position Property
- Quick Cheatsheet

---

# 📌 What is CSS?

CSS (**Cascading Style Sheets**) is used to style HTML elements.

CSS helps with:

✅ Colors  
✅ Layouts  
✅ Animations  
✅ Responsive Design  
✅ Fonts  
✅ Positioning

Without CSS:

❌ Websites look plain.

Example:

```css
h1 {
  color: blue;
}
```

---

# 🚀 Why Learn CSS?

Benefits:

✅ Makes websites beautiful  
✅ Controls layout  
✅ Responsive design  
✅ Required for frontend development  
✅ Works with Bootstrap, Tailwind, React

---

# ⚙️ CSS Syntax

Basic Syntax:

```css
selector {
  property: value;
}
```

Example:

```css
h1 {
  color: red;
  font-size: 40px;
}
```

---

# 🔗 Ways to Add CSS

---

## 1. Inline CSS

Inside element.

```html
<h1 style="color:red;">Hello</h1>
```

---

## 2. Internal CSS

Inside `<style>`.

```html
<style>
  h1 {
    color: blue;
  }
</style>
```

---

## 3. External CSS (Recommended)

### HTML

```html
<link rel="stylesheet" href="style.css" />
```

### style.css

```css
h1 {
  color: green;
}
```

---

# 🎯 Selectors

Selectors target HTML elements.

---

## Element Selector

```css
h1 {
  color: red;
}
```

---

## Class Selector

HTML:

```html
<h1 class="title">Hello</h1>
```

CSS:

```css
.title {
  color: blue;
}
```

---

## ID Selector

HTML:

```html
<h1 id="main">Hello</h1>
```

CSS:

```css
#main {
  color: green;
}
```

---

## Universal Selector

Targets all elements.

```css
* {
  margin: 0;
  padding: 0;
}
```

---

## Group Selector

```css
h1,
p,
button {
  font-family: Arial;
}
```

---

# 🎨 Colors

---

## Named Colors

```css
color: red;
color: blue;
```

---

## HEX Colors

```css
color: #ff0000;
```

---

## RGB

```css
color: rgb(255, 0, 0);
```

---

## RGBA

Opacity supported.

```css
color: rgba(255, 0, 0, 0.5);
```

---

## HSL

```css
color: hsl(0, 100%, 50%);
```

---

# 🖼 Backgrounds

---

## Background Color

```css
background-color: yellow;
```

---

## Background Image

```css
background-image: url("image.jpg");
```

---

## Background Repeat

```css
background-repeat: no-repeat;
```

---

## Background Position

```css
background-position: center;
```

---

## Background Size

```css
background-size: cover;
```

---

# ✍ Text Styling

---

## Text Color

```css
color: blue;
```

---

## Text Alignment

```css
text-align: center;
```

---

## Text Decoration

```css
text-decoration: none;
```

---

## Text Transform

```css
text-transform: uppercase;
```

Options:

```css
uppercase
lowercase
capitalize
```

---

## Line Height

```css
line-height: 2;
```

---

## Letter Spacing

```css
letter-spacing: 5px;
```

---

# 🔤 Fonts

---

## Font Family

```css
font-family: Arial, sans-serif;
```

---

## Font Size

```css
font-size: 20px;
```

---

## Font Weight

```css
font-weight: bold;
```

---

## Font Style

```css
font-style: italic;
```

---

# 🟦 Borders

---

## Basic Border

```css
border: 2px solid red;
```

---

## Border Radius

Rounded corners.

```css
border-radius: 10px;
```

---

## Circle

```css
border-radius: 50%;
```

---

# 📏 Margin & Padding

---

## Margin

Outside spacing.

```css
margin: 20px;
```

---

## Padding

Inside spacing.

```css
padding: 20px;
```

---

## Individual Sides

```css
margin-top
margin-bottom
margin-left
margin-right
```

Example:

```css
margin-top: 20px;
```

---

# 📦 Box Model

Every element has:

```txt
Content
Padding
Border
Margin
```

Example:

```css
div {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 20px;
}
```

---

# 📐 Width & Height

```css
width: 300px;
height: 200px;
```

---

## Max Width

```css
max-width: 100%;
```

---

## Min Height

```css
min-height: 100vh;
```

---

# 📊 Units

---

## px

Fixed size.

```css
font-size: 20px;
```

---

## %

Responsive.

```css
width: 50%;
```

---

## rem

Based on root font size.

```css
font-size: 2rem;
```

---

## em

Relative to parent.

```css
font-size: 2em;
```

---

## vh

Viewport height.

```css
height: 100vh;
```

---

## vw

Viewport width.

```css
width: 100vw;
```

---

# 🖥 Display Property

---

## Block

Takes full width.

```css
display: block;
```

Examples:

```txt
div
h1
p
```

---

## Inline

No width/height.

```css
display: inline;
```

Examples:

```txt
span
a
```

---

## Inline Block

Combination.

```css
display: inline-block;
```

---

## None

Hide element.

```css
display: none;
```

---

# 📍 Position Property

---

## Static

Default.

```css
position: static;
```

---

## Relative

Moves relative to itself.

```css
position: relative;
top: 20px;
```

---

## Absolute

Moves relative parent.

```css
position: absolute;
top: 0;
left: 0;
```

---

## Fixed

Fixed on screen.

```css
position: fixed;
bottom: 0;
```

---

## Sticky

Sticks when scrolling.

```css
position: sticky;
top: 0;
```

---

# ⚡ Quick Cheatsheet

## Selectors

```css
.class
#id
*
h1
```

---

## Colors

```css
red
#ff0000
rgb()
rgba()
hsl()
```

---

## Text

```css
text-align
text-transform
text-decoration
```

---

## Fonts

```css
font-family
font-size
font-weight
```

---

## Spacing

```css
margin
padding
```

---

## Display

```css
block
inline
inline-block
none
```

---

## Position

```css
relative
absolute
fixed
sticky
```

---

# ✅ End of Part 1

Next Part Includes:

- Flexbox
- CSS Grid
- Pseudo Classes
- Pseudo Elements
- Transitions
- Animations
- Transform
- Hover Effects
- Shadows
- Overflow
- Z-index
- Responsive Design
- Media Queries

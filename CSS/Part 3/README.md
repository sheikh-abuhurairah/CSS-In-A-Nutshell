# CSS Complete Guide + Cheatsheet

## Part 3 — Advanced CSS + Projects + Interview Prep

---

# 📚 Topics Covered

- CSS Variables
- Advanced Selectors
- Gradients
- Opacity & Filters
- Glassmorphism
- Neumorphism
- Best Practices
- Full Website Layout Example
- Common Mistakes
- Interview Questions
- Mega Cheatsheet

---

# 🎨 CSS Variables (Custom Properties)

CSS variables help reuse values.

---

## Define Variables

```css
:root {
  --main-color: blue;
  --text-size: 18px;
}
```

---

## Use Variables

```css
h1 {
  color: var(--main-color);
  font-size: var(--text-size);
}
```

---

## Why Use?

✅ Easy theme change  
✅ Reusable code  
✅ Cleaner CSS

---

# 🔍 Advanced Selectors

---

## Descendant Selector

```css
div p {
  color: red;
}
```

---

## Child Selector

```css
div > p {
  color: blue;
}
```

---

## Adjacent Sibling

```css
h1 + p {
  color: green;
}
```

---

## General Sibling

```css
h1 ~ p {
  color: gray;
}
```

---

# 🌈 Gradients

---

## Linear Gradient

```css
background: linear-gradient(to right, red, blue);
```

---

## Vertical Gradient

```css
background: linear-gradient(to bottom, yellow, orange);
```

---

## Radial Gradient

```css
background: radial-gradient(red, blue);
```

---

# 🌫 Opacity & Filters

---

## Opacity

```css
opacity: 0.5;
```

---

## Blur Filter

```css
filter: blur(5px);
```

---

## Brightness

```css
filter: brightness(1.2);
```

---

## Grayscale

```css
filter: grayscale(100%);
```

---

# 🪟 Glassmorphism Effect

Modern UI design style.

```css
.glass {
  background: rgba(255, 255, 255, 0.1);

  backdrop-filter: blur(10px);

  border: 1px solid rgba(255, 255, 255, 0.2);

  border-radius: 10px;
}
```

---

# 🧊 Neumorphism Effect

Soft UI design.

```css
.box {
  background: #e0e0e0;

  box-shadow:
    5px 5px 10px #bebebe,
    -5px -5px 10px #ffffff;

  border-radius: 10px;
}
```

---

# 🧠 Best Practices

---

## 1. Use External CSS

❌ Avoid inline CSS

```html
style=""
```

---

## 2. Use Classes Instead of IDs

Better reuse.

---

## 3. Keep Code Organized

Group by:

- Layout
- Typography
- Components

---

## 4. Use Variables

```css
:root {
  --primary: blue;
}
```

---

## 5. Mobile First Design

Start small screen first.

---

## 6. Avoid Overusing !important

❌ Bad practice

```css
color: red !important;
```

---

# ❌ Common Mistakes

---

## Forgetting Units

❌ Wrong:

```css
width: 100;
```

✔ Correct:

```css
width: 100px;
```

---

## Overusing Position Absolute

Breaks layout.

---

## Not Using Responsive Design

Website not mobile friendly.

---

## Too Many Nested Elements

Makes CSS messy.

---

# 💻 Full Mini Website Layout

---

## HTML

```html
<div class="container">
  <h1 class="title">My Website</h1>

  <p class="desc">Welcome to my site</p>

  <button class="btn">Click Me</button>
</div>
```

---

## CSS

```css
.container {
  text-align: center;
  padding: 50px;
}

.title {
  font-size: 40px;
  color: var(--main-color);
}

.desc {
  font-size: 18px;
  color: gray;
}

.btn {
  padding: 10px 20px;
  background: blue;
  color: white;
  border: none;
  border-radius: 5px;
  transition: 0.3s;
}

.btn:hover {
  background: darkblue;
}
```

---

# 💼 CSS Interview Questions

---

## 1. What is CSS?

CSS is used to style HTML elements.

---

## 2. Difference Between Class and ID?

### Class

Reusable

### ID

Unique

---

## 3. What is Box Model?

Content, padding, border, margin.

---

## 4. Difference Between Relative and Absolute?

### Relative

Moves relative to itself

### Absolute

Moves relative to parent

---

## 5. What is Flexbox?

Layout system for alignment.

---

## 6. What is Grid?

2D layout system.

---

## 7. What is Z-index?

Controls stacking order.

---

## 8. What are Media Queries?

Used for responsive design.

---

## 9. Difference Between Margin and Padding?

### Margin

Outside spacing

### Padding

Inside spacing

---

## 10. What is CSS Specificity?

Rule priority system.

---

# ⚡ Mega CSS Cheatsheet

---

## Layout

```css
display: flex;
display: grid;
position: relative;
position: absolute;
```

---

## Flexbox

```css
justify-content
align-items
gap
flex-direction
```

---

## Grid

```css
grid-template-columns
repeat()
gap
```

---

## Colors

```css
color
background
gradient
```

---

## Text

```css
font-size
font-weight
text-align
```

---

## Box Model

```css
margin
padding
border
```

---

## Effects

```css
box-shadow
text-shadow
filter
opacity
```

---

## Animation

```css
transition
@keyframes
animation
```

---

## Responsive

```css
@media max-width min-width;
```

---

## Advanced

```css
variables (--var)
pseudo classes
pseudo elements
```

---

# 🏁 Final Conclusion

You now understand:

✅ CSS Fundamentals  
✅ Layout Systems (Flex + Grid)  
✅ Styling Techniques  
✅ Responsive Design  
✅ Animations & Effects  
✅ Advanced UI Design  
✅ Real Website Structure  
✅ Interview Preparation

---

# 🎉 Congratulations

You completed the **CSS Complete Course + Cheatsheet README**.

You can now build:

🔥 Landing Pages  
🔥 Portfolios  
🔥 E-commerce Websites  
🔥 Dashboards  
🔥 Modern UI Designs

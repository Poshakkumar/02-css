# CSS Flexbox & Layouts

## 📖 Introduction

Flexbox (Flexible Box Layout) is a one-dimensional layout system used to align, distribute, and organize elements efficiently.

It simplifies responsive layouts without using floats or positioning.

---

# Enable Flexbox

```css
.container{
    display:flex;
}
```

---

# Flex Container

The parent element becomes a flex container.

```css
.container{
    display:flex;
}
```

---

# Flex Items

All direct children become flex items.

```html
<div class="container">

<div>1</div>

<div>2</div>

<div>3</div>

</div>
```

---

# Main Axis

Default Direction

Left → Right

```css
flex-direction:row;
```

---

# Cross Axis

Perpendicular to the main axis.

---

# flex-direction

```css
flex-direction:row;
flex-direction:column;
flex-direction:row-reverse;
flex-direction:column-reverse;
```

---

# justify-content

Controls alignment on the Main Axis.

```css
justify-content:flex-start;
justify-content:center;
justify-content:flex-end;
justify-content:space-between;
justify-content:space-around;
justify-content:space-evenly;
```

---

# align-items

Controls alignment on the Cross Axis.

```css
align-items:flex-start;
align-items:center;
align-items:flex-end;
align-items:stretch;
```

---

# flex-wrap

```css
flex-wrap:wrap;
```

Values

- nowrap
- wrap
- wrap-reverse

---

# gap

```css
gap:20px;
```

---

# order

Changes item order.

```css
order:2;
```

---

# flex-grow

Controls extra space.

```css
flex-grow:1;
```

---

# flex-shrink

Controls shrinking.

```css
flex-shrink:0;
```

---

# flex-basis

Initial size.

```css
flex-basis:250px;
```

---

# align-self

Overrides align-items.

```css
align-self:center;
```

---

# Common Layouts

- Navigation Bar
- Hero Section
- Card Layout
- Pricing Cards
- Sidebar
- Footer
- Dashboard
- Gallery
- Centered Content
- Responsive Sections

---

# Best Practices

- Prefer Flexbox for one-dimensional layouts.
- Use gap instead of margins.
- Avoid unnecessary nesting.
- Combine Flexbox with Grid when needed.

---

# Interview Questions

### What is Flexbox?

A one-dimensional layout system for arranging elements.

---

### Difference between justify-content and align-items?

justify-content → Main Axis

align-items → Cross Axis

---

### When should you use Flexbox?

For navigation bars, cards, alignment, responsive rows, and one-dimensional layouts.
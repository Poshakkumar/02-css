# CSS Grid & Positioning

## 📖 Introduction

CSS Grid is a two-dimensional layout system that controls rows and columns.

Positioning controls how elements are placed on a webpage.

---

# CSS Grid

Enable Grid

```css
.container{

display:grid;

}
```

---

# Grid Container

Parent element.

```css
.container{

display:grid;

}
```

---

# Grid Items

Direct children become Grid Items.

---

# grid-template-columns

```css
grid-template-columns:1fr 1fr 1fr;
```

Example

```css
grid-template-columns:200px 1fr 2fr;
```

---

# grid-template-rows

```css
grid-template-rows:100px auto;
```

---

# gap

```css
gap:20px;
```

---

# repeat()

```css
grid-template-columns:repeat(3,1fr);
```

---

# minmax()

```css
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
```

---

# auto-fit

Automatically fills available space.

---

# auto-fill

Creates as many columns as possible.

---

# grid-column

```css
grid-column:1 / 3;
```

---

# grid-row

```css
grid-row:1 / 3;
```

---

# grid-area

```css
grid-area:1 / 1 / 3 / 3;
```

---

# Position

## Static

Default position.

```css
position:static;
```

---

## Relative

Moves relative to its normal position.

```css
position:relative;

top:20px;
```

---

## Absolute

Positioned relative to nearest positioned parent.

```css
position:absolute;
```

---

## Fixed

Fixed to viewport.

```css
position:fixed;
```

---

## Sticky

Acts relative until scrolling.

```css
position:sticky;

top:0;
```

---

# z-index

Controls stacking order.

```css
z-index:100;
```

Higher value appears above lower value.

---

# Best Practices

- Use Grid for two-dimensional layouts.
- Use Flexbox for one-dimensional layouts.
- Avoid unnecessary absolute positioning.
- Use sticky for navigation bars.
- Use z-index carefully.

---

# Interview Questions

### Difference between Grid and Flexbox?

Grid → Two-dimensional layouts

Flexbox → One-dimensional layouts

---

### Difference between Relative and Absolute?

Relative moves from its original position.

Absolute removes the element from normal document flow.

---

### When should you use Grid?

Dashboards, galleries, page layouts, admin panels, and complex responsive designs.
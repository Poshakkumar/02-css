# CSS Box Model

## 📖 What is the CSS Box Model?

Every HTML element is treated as a rectangular box.

The CSS Box Model describes how the size and spacing of an element are calculated.

Every box consists of four parts:

1. Content
2. Padding
3. Border
4. Margin

---

## Box Model Structure

+---------------------------+
|          Margin           |
|  +---------------------+  |
|  |      Border         |  |
|  | +---------------+   |  |
|  | |    Padding    |   |  |
|  | | +-----------+ |   |  |
|  | | | Content   | |   |  |
|  | | +-----------+ |   |  |
|  | +---------------+   |  |
|  +---------------------+  |
+---------------------------+

---

## 1. Content

The actual content inside the element.

Example:

```css
width:300px;
height:200px;
```

---

## 2. Padding

Space between content and border.

```css
padding:20px;
```

---

## 3. Border

Border around padding.

```css
border:2px solid black;
```

---

## 4. Margin

Space outside the border.

```css
margin:30px;
```

---

## box-sizing

### content-box (Default)

Width only includes content.

### border-box (Recommended)

Width includes:

- Content
- Padding
- Border

```css
*{
    box-sizing:border-box;
}
```

---

## Best Practices

- Always use border-box.
- Avoid unnecessary margins.
- Use padding for internal spacing.
- Use margin for external spacing.

---

## Interview Questions

### What are the four parts of the Box Model?

- Content
- Padding
- Border
- Margin

---

### Why use box-sizing:border-box?

It makes width and height calculations easier and predictable.

---

### Difference between Padding and Margin?

Padding → Inside spacing

Margin → Outside spacing
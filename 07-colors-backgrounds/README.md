# CSS Colors & Backgrounds

## 📖 Introduction

Colors and backgrounds are used to improve the appearance of web pages and create visually appealing user interfaces.

CSS provides multiple ways to define colors and backgrounds.

---

# CSS Colors

## 1. Named Colors

```css
color: red;
color: blue;
color: green;
```

---

## 2. HEX Colors

```css
color: #2563eb;
color: #ffffff;
color: #000000;
```

---

## 3. RGB Colors

```css
color: rgb(37,99,235);
```

---

## 4. RGBA Colors

RGBA adds transparency.

```css
color: rgba(37,99,235,0.6);
```

---

## 5. HSL Colors

```css
color:hsl(221,83%,53%);
```

---

## 6. HSLA Colors

```css
color:hsla(221,83%,53%,0.6);
```

---

# Opacity

```css
opacity:0.5;
```

Range:

0 → Invisible

1 → Fully Visible

---

# Background Properties

## Background Color

```css
background-color:#2563eb;
```

---

## Background Image

```css
background-image:url("image.jpg");
```

---

## Background Repeat

```css
background-repeat:no-repeat;
```

Values

- repeat
- no-repeat
- repeat-x
- repeat-y

---

## Background Size

```css
background-size:cover;
```

Values

- cover
- contain
- auto

---

## Background Position

```css
background-position:center;
```

Examples

- top
- bottom
- left
- right
- center

---

## Background Attachment

```css
background-attachment:fixed;
```

Values

- scroll
- fixed
- local

---

# CSS Gradients

## Linear Gradient

```css
background:linear-gradient(to right,#2563eb,#7c3aed);
```

---

## Radial Gradient

```css
background:radial-gradient(circle,#2563eb,#1e293b);
```

---

# Multiple Backgrounds

```css
background-image:

url("pattern.png"),

linear-gradient(to right,#2563eb,#7c3aed);
```

---

# Background Shorthand

```css
background:#2563eb url("image.jpg") no-repeat center/cover;
```

---

# Best Practices

- Prefer HEX or HSL for design systems.
- Use gradients carefully.
- Optimize background images.
- Maintain sufficient color contrast.
- Avoid overly bright colors.

---

# Interview Questions

### Name different ways to define colors in CSS.

- Named
- HEX
- RGB
- RGBA
- HSL
- HSLA

---

### Difference between RGB and RGBA?

RGBA supports transparency using the Alpha value.

---

### Difference between cover and contain?

Cover fills the container.

Contain fits the entire image inside the container.
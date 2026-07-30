# CSS Typography & Functions

## 📖 Introduction

Typography controls how text looks and improves readability, accessibility, and user experience.

CSS Functions help create dynamic, responsive, and reusable styles.

---

# Typography

## Font Family

Defines the font used for text.

```css
font-family: Arial, sans-serif;
```

---

## Font Size

Controls text size.

```css
font-size:16px;
```

Units commonly used:

- px
- rem
- em

---

## Font Weight

Controls text thickness.

```css
font-weight:400;
font-weight:700;
font-weight:bold;
```

---

## Font Style

```css
font-style:italic;
```

Values

- normal
- italic
- oblique

---

## Text Align

```css
text-align:center;
```

Values

- left
- right
- center
- justify

---

## Text Transform

```css
text-transform:uppercase;
```

Values

- uppercase
- lowercase
- capitalize

---

## Text Decoration

```css
text-decoration:underline;
```

Values

- none
- underline
- overline
- line-through

---

## Letter Spacing

```css
letter-spacing:2px;
```

---

## Word Spacing

```css
word-spacing:8px;
```

---

## Line Height

```css
line-height:1.8;
```

---

## Text Shadow

```css
text-shadow:2px 2px 5px gray;
```

---

## Google Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
```

```css
font-family:'Poppins',sans-serif;
```

---

## Font Stack

```css
font-family:Arial, Helvetica, sans-serif;
```

---

# CSS Functions

## calc()

Performs calculations.

```css
width:calc(100% - 40px);
```

---

## min()

Uses the smaller value.

```css
width:min(600px,100%);
```

---

## max()

Uses the larger value.

```css
width:max(300px,50%);
```

---

## clamp()

Creates fluid responsive values.

```css
font-size:clamp(1rem,3vw,2rem);
```

---

## rgb()

```css
color:rgb(37,99,235);
```

---

## rgba()

```css
color:rgba(37,99,235,.7);
```

---

## hsl()

```css
color:hsl(221,83%,53%);
```

---

## hsla()

```css
color:hsla(221,83%,53%,.6);
```

---

## var()

Access CSS Variables.

```css
color:var(--primary-color);
```

---

## Best Practices

- Use rem for typography.
- Maintain readable line-height.
- Use clamp() for responsive text.
- Limit font families.
- Prefer web-safe or optimized fonts.

---

# Interview Questions

### Difference between px and rem?

px is fixed.

rem is relative to the root font size.

---

### Why use clamp()?

To create fluid responsive typography without multiple media queries.

---

### What does calc() do?

It performs mathematical calculations in CSS.
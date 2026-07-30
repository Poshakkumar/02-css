# CSS Variables & Design System

## 📖 Introduction

CSS Variables (Custom Properties) allow developers to store reusable values such as colors, spacing, fonts, and shadows. They make CSS easier to maintain, scale, and update.

A Design System is a collection of reusable design rules and tokens that ensure consistency across an application.

---

# CSS Variables

CSS Variables are declared using two hyphens (--).

```css
:root{

    --primary-color:#2563eb;

}
```

Use variables with var().

```css
color:var(--primary-color);
```

---

# :root

The :root selector represents the highest-level element (HTML document).

Variables declared inside :root are available globally.

```css
:root{

    --primary:#2563eb;

    --secondary:#7c3aed;

}
```

---

# Variable Syntax

```css
--variable-name:value;
```

Example

```css
--border-radius:10px;
```

---

# Using Variables

```css
button{

background:var(--primary);

border-radius:var(--border-radius);

}
```

---

# Fallback Values

```css
color:var(--text-color,black);
```

If the variable does not exist, black is used.

---

# Design Tokens

Design Tokens are reusable values.

Examples

Colors

Typography

Spacing

Border Radius

Shadow

Animation

---

# Color Tokens

```css
:root{

--primary:#2563eb;

--secondary:#7c3aed;

--success:#16a34a;

--danger:#dc2626;

}
```

---

# Spacing Tokens

```css
:root{

--space-xs:4px;

--space-sm:8px;

--space-md:16px;

--space-lg:24px;

--space-xl:40px;

}
```

---

# Typography Tokens

```css
:root{

--font-sm:14px;

--font-md:16px;

--font-lg:24px;

--font-xl:40px;

}
```

---

# Shadow Tokens

```css
:root{

--shadow:0 10px 20px rgba(0,0,0,.15);

}
```

---

# Border Radius Tokens

```css
:root{

--radius-sm:6px;

--radius-md:10px;

--radius-lg:20px;

}
```

---

# Theme Example

```css
body{

background:var(--background);

color:var(--text);

}
```

---

# Best Practices

- Store reusable values in :root.
- Use meaningful variable names.
- Build a consistent spacing system.
- Reuse colors throughout the project.
- Avoid hardcoding values repeatedly.

---

# Interview Questions

### What are CSS Variables?

Reusable custom properties used to store values.

---

### Why use :root?

It creates global variables.

---

### What are Design Tokens?

Reusable values like colors, spacing, typography, shadows, and border radius used to maintain consistency across projects.
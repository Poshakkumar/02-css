# CSS Responsive Design

## 📖 Introduction

Responsive Web Design (RWD) is a design approach that makes websites adapt to different screen sizes and devices such as mobiles, tablets, laptops, and desktops.

The goal is to provide the best user experience regardless of screen size.

---

# Why Responsive Design?

- Better User Experience
- Mobile Friendly
- Improved SEO
- Faster Maintenance
- One Website for All Devices

---

# Mobile First Approach

Design for small screens first, then enhance for larger screens.

Example:

```css
.card{

width:100%;

}

@media(min-width:768px){

.card{

width:50%;

}

}
```

---

# Desktop First Approach

Design for desktop first, then adjust for smaller screens.

```css
.card{

width:50%;

}

@media(max-width:768px){

.card{

width:100%;

}

}
```

---

# Media Queries

Media Queries apply styles based on screen size.

```css
@media(max-width:768px){

body{

background:#f5f5f5;

}

}
```

---

# Common Breakpoints

Mobile

480px

Tablet

768px

Laptop

1024px

Desktop

1200px+

---

# Responsive Units

Use

- %
- rem
- vw
- vh
- clamp()

Avoid fixed widths whenever possible.

---

# Responsive Images

```css
img{

max-width:100%;

height:auto;

}
```

---

# Fluid Typography

```css
h1{

font-size:clamp(2rem,5vw,4rem);

}
```

---

# Flexbox & Grid

Use Flexbox and Grid to build responsive layouts.

```css
display:flex;

display:grid;
```

---

# Container Queries

Apply styles based on the parent container instead of viewport.

```css
@container(min-width:500px){

.card{

display:flex;

}

}
```

---

# Best Practices

- Mobile First
- Flexible Layouts
- Responsive Images
- Use Grid & Flexbox
- Test on Different Devices
- Avoid Fixed Widths

---

# Interview Questions

### What is Responsive Design?

A technique that makes websites adapt to different screen sizes.

---

### What are Media Queries?

Media Queries apply CSS based on screen size or device characteristics.

---

### Why is Mobile First preferred?

It improves performance, accessibility, and scalability.
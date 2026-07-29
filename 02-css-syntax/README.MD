# CSS Syntax

## 📖 What is CSS Syntax?

CSS syntax defines how styles are written and applied to HTML elements.

A CSS rule consists of:

- Selector
- Property
- Value

---

## Basic Syntax

```css
selector {
    property: value;
}
```

Example:

```css
h1 {
    color: blue;
}
```

---

## Parts of CSS Rule

### Selector

Selects the HTML element.

Example:

```css
h1
```

---

### Property

Defines what you want to change.

Examples:

- color
- background-color
- font-size
- margin
- padding

---

### Value

Defines the value of a property.

Examples:

```css
color: red;

font-size: 32px;

background-color: yellow;
```

---

## Multiple Properties

```css
h1{

    color: blue;

    font-size:40px;

    text-align:center;

}
```

---

## Multiple Selectors

```css
h1,
p,
button{

    color:black;

}
```

---

## CSS Comments

Single line

```css
/* This is a comment */
```

Comments help document code.

---

## Code Formatting

✅ Good

```css
h1{

    color:blue;

    font-size:40px;

}
```

❌ Bad

```css
h1{color:blue;font-size:40px;}
```

---

## Best Practices

- One property per line
- Proper indentation
- Meaningful comments
- Group related properties
- Keep code readable

---

## Interview Questions

### What are the three parts of CSS syntax?

Selector

Property

Value

---

### What is a selector?

A selector identifies the HTML element that will receive the styles.

---

### Why are comments used in CSS?

To improve code readability and documentation.
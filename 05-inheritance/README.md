# CSS Inheritance

## 📖 What is Inheritance?

Inheritance is the process where child elements automatically receive certain CSS properties from their parent element.

This helps reduce repetitive CSS and keeps styles consistent.

---

## How Inheritance Works

Some CSS properties automatically pass from parent to child.

Example:

```css
body{
    color: blue;
    font-family: Arial;
}
```

All text inside the body inherits these properties unless overridden.

---

## Common Inherited Properties

- color
- font-family
- font-size
- font-style
- font-weight
- letter-spacing
- line-height
- text-align
- visibility

---

## Non-Inherited Properties

These properties do NOT inherit automatically.

- margin
- padding
- border
- width
- height
- background
- display
- position

---

## inherit Keyword

Force an element to inherit a property.

```css
button{
    color: inherit;
}
```

---

## initial Keyword

Resets a property to its default CSS value.

```css
p{
    color: initial;
}
```

---

## unset Keyword

Acts as:

- inherit (for inherited properties)
- initial (for non-inherited properties)

```css
p{
    color: unset;
}
```

---

## Best Practices

- Use inheritance for fonts and colors.
- Don't rely on inheritance for layout.
- Override styles only when needed.
- Keep styles reusable.

---

## Interview Questions

### What is CSS Inheritance?

Inheritance allows child elements to receive certain CSS properties from their parent automatically.

---

### Does margin inherit?

No.

---

### Name three inherited properties.

- color
- font-family
- line-height
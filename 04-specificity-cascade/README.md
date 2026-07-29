# CSS Specificity & Cascade

## 📖 What is the Cascade?

Cascade is the process the browser uses to determine which CSS rule should be applied when multiple rules target the same element.

The browser decides based on:

1. Importance
2. Specificity
3. Source Order

---

# What is Specificity?

Specificity is a scoring system used by browsers to decide which CSS selector has higher priority.

Higher specificity wins.

---

# Specificity Priority

1. Inline Style
2. ID Selector
3. Class, Attribute & Pseudo-class
4. Element & Pseudo-element
5. Universal Selector

---

## Example

```css
p{
color:blue;
}

.text{
color:red;
}

#para{
color:green;
}
```

```html
<p id="para" class="text">
Hello
</p>
```

Output:

Green

Because ID has higher specificity.

---

# Inline Style

```html
<p style="color:red;">
Hello
</p>
```

Inline style overrides almost everything except !important.

---

# !important

```css
p{

color:red !important;

}
```

Avoid using it unless absolutely necessary.

---

# Source Order

If specificity is the same,

the last rule wins.

Example

```css
p{

color:red;

}

p{

color:blue;

}
```

Output:

Blue

---

# Specificity Order

Inline Style

↓

ID Selector

↓

Class Selector

↓

Element Selector

↓

Universal Selector

---

# Best Practices

- Prefer class selectors.
- Avoid unnecessary IDs.
- Avoid !important.
- Keep selectors simple.
- Write reusable CSS.

---

# Interview Questions

### What is CSS Specificity?

A priority system used to determine which CSS rule will be applied.

---

### Which has higher specificity?

ID > Class > Element

---

### When should !important be used?

Only as a last resort.
# CSS Selectors

## 📖 What are CSS Selectors?

CSS selectors are used to target HTML elements so that styles can be applied to them.

Without selectors, CSS cannot identify which element should be styled.

---

# Types of CSS Selectors

## 1. Universal Selector

Selects every element.

```css
*{
    margin:0;
    padding:0;
}
```

---

## 2. Element Selector

Selects elements by tag name.

```css
h1{
    color:blue;
}
```

---

## 3. Class Selector

Selects elements using the class attribute.

```css
.title{
    color:red;
}
```

```html
<h1 class="title">Hello</h1>
```

---

## 4. ID Selector

Selects an element using its unique id.

```css
#heading{
    color:green;
}
```

```html
<h1 id="heading">Hello</h1>
```

---

## 5. Group Selector

Apply the same styles to multiple elements.

```css
h1,
p,
button{

    color:black;

}
```

---

## 6. Descendant Selector

Targets elements inside another element.

```css
div p{

    color:blue;

}
```

---

## 7. Child Selector

Targets direct children only.

```css
div > p{

    color:red;

}
```

---

## 8. Adjacent Sibling Selector

Targets the immediate next sibling.

```css
h1 + p{

    color:green;

}
```

---

## 9. General Sibling Selector

Targets all following siblings.

```css
h1 ~ p{

    color:orange;

}
```

---

## 10. Attribute Selector

Select elements based on attributes.

```css
input[type="text"]{

    border:2px solid blue;

}
```

---

## Best Practices

- Prefer class selectors.
- Avoid excessive nesting.
- Use IDs only when necessary.
- Keep selectors simple.
- Write reusable CSS.

---

## Interview Questions

### Difference between Class and ID?

Class can be reused.

ID should be unique.

---

### Which selector has the highest priority?

ID selector has higher specificity than Class and Element selectors.
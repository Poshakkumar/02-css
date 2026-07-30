# CSS Animations & Transitions

## 📖 Introduction

Animations and Transitions make websites interactive and improve user experience by adding smooth visual effects.

Transitions animate changes between two states, while Animations allow multiple stages using keyframes.

---

# CSS Transition

Transition creates a smooth effect when a property changes.

```css
transition: property duration timing-function delay;
```

Example

```css
button{

transition:background .3s ease;

}
```

---

# Transition Properties

## transition-property

```css
transition-property:background-color;
```

---

## transition-duration

```css
transition-duration:.5s;
```

---

## transition-delay

```css
transition-delay:.2s;
```

---

## transition-timing-function

```css
ease

ease-in

ease-out

ease-in-out

linear
```

---

# Transform

Transform changes an element's position, size, or rotation.

---

## translate()

```css
transform:translate(20px,10px);
```

---

## rotate()

```css
transform:rotate(45deg);
```

---

## scale()

```css
transform:scale(1.2);
```

---

## skew()

```css
transform:skew(20deg);
```

---

# 3D Transform

```css
rotateX()

rotateY()

rotateZ()

perspective()
```

---

# CSS Animation

Animations use @keyframes.

```css
@keyframes move{

from{

transform:translateX(0);

}

to{

transform:translateX(200px);

}

}
```

---

# animation-name

```css
animation-name:move;
```

---

# animation-duration

```css
animation-duration:2s;
```

---

# animation-delay

```css
animation-delay:1s;
```

---

# animation-iteration-count

```css
animation-iteration-count:infinite;
```

---

# animation-direction

```css
animation-direction:alternate;
```

---

# animation-fill-mode

```css
animation-fill-mode:forwards;
```

---

# animation-play-state

```css
animation-play-state:paused;
```

---

# animation shorthand

```css
animation:move 2s ease infinite;
```

---

# Best Practices

- Use transform for animations.
- Keep animations smooth.
- Avoid excessive animations.
- Prefer GPU-friendly properties.
- Keep duration between 200ms–500ms for UI interactions.

---

# Interview Questions

### Difference between Transition and Animation?

Transition works between two states.

Animation can have multiple stages using keyframes.

---

### What is @keyframes?

Defines animation steps.

---

### Which properties are best for performance?

transform and opacity.
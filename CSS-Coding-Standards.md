## 1. Consistent Indentation
- Use consistent indentation, preferably **2 or 4 spaces**.
- Keep nested rules and properties properly indented for better readability.

### Example:
```css
body {
  margin: 0;
  padding: 0;
  font-family: 'Arial', sans-serif;
}
```

---

## 2. Class Naming Conventions
- Use **kebab-case** for class names (lowercase letters separated by hyphens).
- Ensure class names are meaningful and descriptive.

### Correct:
```css
.hero-banner {
  background-color: #f0f0f0;
}
```

### Incorrect:
```css
.heroBanner {  /* camelCase */
  background-color: #f0f0f0;
}
```

---

## 3. Avoid Inline Styles
- Define all styles in external stylesheets to maintain separation of concerns.

### Incorrect:
```html
<div style="color: red; font-size: 16px;">Inline styles</div>
```

### Correct:
```css
.text-danger {
  color: red;
  font-size: 16px;
}
```
```html
<div class="text-danger">Styled text</div>
```

---

## 4. Use Variables for Consistency
- Use CSS custom properties (variables) for maintaining consistent values across the project.

### Example:
```css
:root {
  --primary-color: #B0764A;
  --font-family: 'Brockmann', sans-serif;
}

body {
  font-family: var(--font-family);
  color: var(--primary-color);
}
```

---

## 5. Use Shorthand Properties Where Possible
- Minimize redundancy by using shorthand properties.

### Correct:
```css
margin: 10px 15px 20px;
background: #ffffff url('image.png') no-repeat center;
```

### Incorrect:
```css
margin-top: 10px;
margin-right: 15px;
margin-bottom: 20px;
background-color: #ffffff;
background-image: url('image.png');
background-repeat: no-repeat;
background-position: center;
```

---

## 6. Maintain a Logical Property Order
- Arrange CSS properties in a logical and consistent order.

### Recommended Order:
1. **Positioning** (position, top, right, bottom, left, z-index)
2. **Box Model** (display, width, height, margin, padding)
3. **Typography** (font-family, font-size, color, text-align)
4. **Background and Borders** (background, border)
5. **Other properties** (animations, transitions, etc.)

### Example:
```css
.card {
  position: relative;
  display: block;
  width: 300px;
  padding: 15px;
  font-size: 16px;
  background-color: #fff;
  border: 1px solid #ddd;
  transition: all 0.3s ease;
}
```

---

## 7. Avoid Using IDs for Styling
- Avoid applying styles directly to IDs. Prefer classes to avoid specificity conflicts.

### Incorrect:
```css
#main-title {
  color: blue;
}
```

### Correct:
```css
.main-title {
  color: blue;
}
```

---

## 8. Use Comments to Explain Complex Code
- Add comments to explain complex or non-obvious styles.

### Example:
```css
/* Center align the hero content */
.hero {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## 9. Minimize Use of `!important`
- Avoid overusing `!important` as it can make the code difficult to maintain.
- Use it only when absolutely necessary.

### Incorrect:
```css
.btn {
  background-color: red !important;
}
```

### Correct:
```css
.btn {
  background-color: red;
}
```

---

## 10. Organize Media Queries
- Place media queries near the relevant rule or group them at the end of the file.
- Ensure media queries follow a mobile-first approach.

### Example:
```css
.card {
  padding: 20px;
}

@media (max-width: 768px) {
  .card {
    padding: 10px;
  }
}
```

---

## 11. Use Flexbox or Grid for Layout
- Prefer CSS Grid or Flexbox for building layouts instead of floats.

### Flexbox Example:
```css
.container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

### Grid Example:
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```

---

## 12. Avoid Overriding Bootstrap Classes
- When using Bootstrap, avoid overriding its core classes directly. Instead, create custom classes to extend or customize styles.

### Incorrect:
```css
.btn {
  background-color: red;
}
```

### Correct:
```css
.custom-btn {
  background-color: red;
}
```

---

## 13. Keep Files Manageable
- Organize styles into multiple CSS files if the project becomes large.

### Example:
- **base.css** (general styles)
- **components.css** (buttons, cards, etc.)
- **layout.css** (grid, containers)
- **responsive.css** (media queries and responsive design rules)

---

## 14. Lint and Format CSS Automatically
- Use CSS linters like **stylelint** and formatters like **Prettier** to maintain consistency and catch potential issues.

---

## 15. Responsive Design Principles
- Follow a **mobile-first** approach by writing styles for smaller screens first and adding media queries for larger screens.
- Use Bootstrap’s responsive utility classes when possible to minimize custom breakpoints.

### Example Media Query Strategy:
```css
/* Default (mobile-first) */
.container {
  padding: 10px;
}

/* Tablets */
@media (min-width: 768px) {
  .container {
    padding: 20px;
  }
}

/* Desktops */
@media (min-width: 1200px) {
  .container {
    padding: 40px;
  }
}
```

These standards ensure your CSS remains clean, maintainable, and scalable, especially when integrating frameworks like Bootstrap or working with large teams.

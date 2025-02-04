# 🛠 HTML Coding Standards

## 1. Consistent Indentation
- Use consistent indentation, preferably **2 or 4 spaces**.
- Always indent nested elements to improve code readability.

### Example:
```html
<section class="hero">
  <div class="container">
    <div class="row">
      <div class="col-12">
        <h1>Hero Title</h1>
      </div>
    </div>
  </div>
</section>
```

---

## 2. Class Naming Conventions (CSS Classes)
- Use meaningful and descriptive class names (preferably in English).
- Follow **kebab-case** (lowercase letters separated by hyphens) instead of camelCase.

### Correct:
```html
<div class="section-title"></div>
<div class="btn-group"></div>
```

### Incorrect:
```html
<div class="sectionTitle"></div> <!-- camelCase -->
<div class="btnGroup"></div> <!-- mixed case -->
```

---

## 3. Use Semantic Elements
- Use HTML5 semantic tags wherever possible, such as:
  - **`<header>`, `<footer>`, `<main>`, `<section>`, `<article>`, `<aside>`**

### Example:
```html
<section class="features">
  <div class="container">
    <h2>Our Features</h2>
    <p>Discover our amazing features.</p>
  </div>
</section>
```

> **Note:** Avoid using generic tags like `<div>` if a semantic alternative is available.

---

## 4. Alt Attributes for Images
- Always include an **alt** attribute for images to improve accessibility and SEO.

### Example:
```html
<img src="image.jpg" alt="Description of the image">
```

---

## 5. Proper Closing of HTML Tags
- Ensure all HTML tags are properly closed, especially self-closing tags like `<img>`, `<input>`, and `<br>`.

### Example:
```html
<img src="image.jpg" alt="Description of the image" />
```

---

## 6. Organizing and Structuring Files
- Structure the code into logical sections and modules.
- Use comments to indicate the beginning and end of sections.

### Example:
```html
<!-- Hero Section -->
<section class="hero">
  <!-- Content -->
</section>
<!-- End of Hero Section -->
```

---

## 7. Use of Comments
- Use comments to explain important or complex parts of the code.

### Example:
```html
<!-- Main navigation menu -->
<nav class="main-nav">
  <!-- Navigation items go here -->
</nav>
```

---

## 8. Accessibility Considerations
- Ensure that elements like buttons and links have appropriate **aria-labels** or descriptive text.
- Make sure that forms have labels associated with inputs.

### Example:
```html
<button aria-label="Submit form">Submit</button>
```

---

## 9. Avoid Inline Styles
- Use external stylesheets instead of inline styles to maintain a clean and maintainable structure.

### Incorrect:
```html
<div style="color: red; font-size: 20px;">Inline styles</div>
```

### Correct:
```html
<div class="alert-message">Styled message</div>

<style>
  .alert-message {
    color: red;
    font-size: 20px;
  }
</style>
```

---

## 10. Minimize Use of IDs for Styling
- Use classes instead of IDs for styling to avoid specificity issues and improve flexibility.

### Incorrect:
```html
<div id="main-title">Title</div>
```

### Correct:
```html
<div class="main-title">Title</div>
```

---

## 11. Meaningful Link Text
- Ensure that links have descriptive text to improve usability and SEO.

### Incorrect:
```html
<a href="#">Click here</a>
```

### Correct:
```html
<a href="/services">View our services</a>
```

---

## 12. Avoid Deprecated HTML Tags
- Do not use deprecated tags like `<b>`, `<i>`, or `<center>`. Instead, use modern alternatives such as:
  - **`<strong>`** for bold text
  - **`<em>`** for italic text
  - CSS for centering content

### Incorrect:
```html
<b>Bold Text</b>
<i>Italic Text</i>
<center>Centered Text</center>
```

### Correct:
```html
<strong>Bold Text</strong>
<em>Italic Text</em>
<div class="text-center">Centered Text</div>
```

---

## 13. Consistent Attribute Quoting
- Always use double quotes (`"`) for attributes.

### Correct:
```html
<a href="https://example.com" target="_blank">Visit</a>
```

### Incorrect:
```html
<a href='https://example.com' target='_blank'>Visit</a>
```

---

## 14. Keep Code DRY (Don’t Repeat Yourself)
- Avoid duplicate code by reusing components or partials where possible.

### Example:
```html
<!-- Reusing a button component -->
<a href="#" class="btn btn-primary">Learn More</a>
<a href="#" class="btn btn-primary">Contact Us</a>
```

---

## 15. Validate Your HTML
- Regularly validate your HTML using tools like the **W3C Markup Validation Service** to ensure correctness and avoid rendering issues.

---

## 16. Bootstrap Guidelines
When working with Bootstrap, follow these additional guidelines to maintain consistency and proper structure:

### a) Use Bootstrap Grid System Correctly
- Utilize Bootstrap's **grid system** (`container`, `row`, and `col-`) to create responsive layouts.
- Avoid using custom widths and paddings unless necessary.

### Example:
```html
<div class="container">
  <div class="row">
    <div class="col-md-6">Column 1</div>
    <div class="col-md-6">Column 2</div>
  </div>
</div>
```

### b) Use Bootstrap Utility Classes
- Prefer Bootstrap's built-in **utility classes** (e.g., `mt-3`, `d-flex`, `text-center`) instead of writing custom CSS for common tasks.

### Example:
```html
<div class="d-flex justify-content-center mt-3">
  <button class="btn btn-primary">Click Me</button>
</div>
```

### d) Use Bootstrap Components When Available
- Take advantage of Bootstrap’s prebuilt components (e.g., buttons, cards, modals) to ensure consistency and reduce development time.

### Example:
```html
<div class="card" style="width: 18rem;">
  <img src="image.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Card Title</h5>
    <p class="card-text">Some quick example text to build on the card title.</p>
    <a href="#" class="btn btn-primary">Go somewhere</a>
  </div>
</div>
```

These Bootstrap-specific guidelines, when combined with general HTML standards, will help ensure clean, maintainable, and scalable code for your projects.
